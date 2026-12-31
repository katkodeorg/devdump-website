# Probabilistic data structures: Bloom, cuckoo, HyperLogLog, Count-Min

Trade exactness for tiny memory. Size Bloom, cuckoo, xor and ribbon filters, count distinct items with HyperLogLog, and estimate frequencies with Count-Min. Know each error and when it breaks.

Storage, I/O and distributed · Core · 13 lessons · about 165 minutes · https://devdump.katkode.com/courses/probabilistic-data-structures

Why it matters: Databases, caches and analytics systems trade exactness for tiny memory with these structures; picking parameters wrong silently breaks them.

Prerequisites: [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Size a Bloom filter from the item count and the false positive rate, and explain its 1.44x gap to the lower bound
- Explain why overfilling, deletes and mismatched seeds break filters, and choose counting, cuckoo or static filters instead
- Trace cuckoo filter insertion with partial-key cuckoo hashing, and xor filter construction by peeling
- Explain how HyperLogLog turns rare hash patterns into a distinct count, and compute its 1.04/sqrt(m) standard error
- Merge HyperLogLog sketches correctly, and explain why intersections from inclusion-exclusion are unreliable
- Derive the Count-Min (epsilon, delta) guarantee, and size w and d for a stream
- Compare plain Count-Min, conservative update and Count sketch for accuracy, merging and deletions

## Lesson 1: Why trade exactness for memory: what a sketch promises

Picture a web crawler that must never fetch the same URL twice. After a few weeks, the crawler has seen 1 billion URLs. An exact set of these URLs is expensive. Even if we store only a 64-bit hash of each URL, the set takes 8 GB. The real strings take far more.

Now suppose we accept one kind of mistake. Once in a hundred times, the crawler wrongly decides that a new URL is one it has seen before, and it skips that URL. In exchange, the structure never says "new" for a URL that it has seen. A **Bloom filter** gives exactly that deal in about 1.2 GB, which is about a seventh of the hash list. That trade is what this course is about: a small, controlled error for a large memory saving.

People often call structures that make this trade **probabilistic data structures** or **sketches**. A sketch is a small summary of a large data set. It answers one kind of question, and the answer is approximate. This course covers three questions:

- **Membership**: is $x$ in the set? (Bloom, cuckoo, xor and ribbon filters)
- **Distinct count**: how many different items have we seen? (linear counting, HyperLogLog)
- **Frequency**: how many times did $x$ occur? (Count-Min sketch, Count sketch)

A fourth family is quantile sketches, which answer "what is the p99 latency?". They belong to the course *Observability: metrics, traces, dashboards and SLOs*, so this course does not repeat them.

**Animation: Memory to answer one question about 1 billion items**
1. Exact list of 64-bit hashes (8,000 MB) versus Bloom filters at 1% and 0.1% false positives (1,198 and 1,797 MB). All three answer membership.
2. The last two bars are not empty: a HyperLogLog distinct count needs 12 KB (0.012 MB), and a Count-Min sketch with error at most 0.1% of all events (99% of the time, 4-byte counters) needs about 54 KB.

Three words recur in every lesson.

- A **false positive** is a wrong "yes": the filter says $x$ is present when it is not. A **false negative** is a wrong "no".
- An error is **one-sided** when only one kind of error can happen. Bloom filters only produce false positives. Count-Min sketches only overestimate.
- An **$(\varepsilon, \delta)$ guarantee** says that the error is at most $\varepsilon$ (some measure of size), except with probability at most $\delta$. A **standard error** is the standard deviation of an estimate, as in the course *Probability and statistics basics for machine learning*. HyperLogLog reports its accuracy as a standard error.

**Animation: Which sketch answers which question**
1. Start from the question. Each question has its own family of structures; none of them answers the others' questions.
2. Membership splits by whether the set changes. Bloom and cuckoo filters accept inserts over time; xor and ribbon filters are built once from a known set and are smaller.
3. Distinct counts and frequencies use different sketches. Quantile questions (p99 latency) use yet another family, covered in the observability course.

Every structure here rests on one assumption about the **hash function**. A good hash function turns each item into a number that behaves like a uniformly random draw. The same item always gets the same number. The randomness in "probabilistic" comes from the hash, not from the data. Lesson 2 looks at what the hash must provide.

A second property makes sketches useful in distributed systems: many of them are **mergeable**. Suppose two machines build two Bloom filters, two HyperLogLogs or two Count-Min sketches with the same parameters, on different data. You can combine the two sketches into the sketch of the combined data. You do not need to see the data again.

> **warn:** "Probabilistic" does not mean that the answer changes from call to call. With a fixed hash function, the structure is deterministic. If key $x$ is a false positive, then $x$ is a false positive every time you ask. The probability comes from the choice of hash function and from which keys happen to collide. It does not come from repeated queries.

> **key:** A sketch fixes its memory in advance. In exchange, it accepts a bounded error, which is usually one-sided. To use a sketch well, know three things: which error it makes, how big that error is, and what the error does in your system.

**Quiz:** The crawler above uses a Bloom filter of visited URLs. It skips any URL that the filter reports as seen. What does a false positive cost?
A. The crawler fetches a URL twice and wastes bandwidth
B. The crawler skips a never-visited URL and never crawls its page
C. The filter crashes when it fills up
D. Nothing, because Bloom filters never make errors on URLs

*Answer:* B. The crawler skips a never-visited URL and never crawls its page. A false positive is a wrong "yes, seen". The crawler then skips a URL that it has never fetched, so it misses that page. A double fetch would need a false negative, and a Bloom filter never produces one. When you know which way the error falls, you can check that the error is harmless for the application.

**Quiz:** Fifty web servers each see part of the traffic. You want the number of unique visitors per day across all of them, with a few kilobytes per server. Which structure fits?
A. A Bloom filter per server, then count the 1 bits
B. A Count-Min sketch per server
C. A HyperLogLog per server, merged at the end
D. An exact hash set per server, unioned at the end

*Answer:* C. A HyperLogLog per server, merged at the end. Distinct counting is the job of HyperLogLog. HyperLogLogs also merge: the merged sketch estimates the size of the union. So the merged sketch counts a visitor once, even if many servers saw that visitor. A Count-Min sketch answers "how often". Exact sets need memory proportional to the number of visitors.

## Lesson 2: Hashing: where the randomness comes from

Hash the word `apple` with a 64-bit hash, and you get `0xdfaef547a0b50e96`. Throughout this course we use BLAKE2b truncated to 8 bytes, because it is easy to reproduce. Production sketches usually use fast non-cryptographic hashes such as xxHash or MurmurHash3. Hash `apple` again and you get the same number. Hash `apples` and you get a number that looks unrelated.

The analysis of every sketch assumes the **uniform hashing model**. In this model, each distinct item gets a hash that behaves like an independent, uniformly random number. Equal items always get equal hashes. Real hash functions only approximate this model. Good ones approximate it well enough that measured error rates match the formulas, as you will see in lesson 3.

A sketch asks four things of its hash.

1. **Uniformity**: every slot is equally likely, so no part of the structure fills first.
2. **Several independent hashes**: a Bloom filter needs $k$ positions per key, and a Count-Min sketch needs one column per row.
3. **The same function everywhere**: two sketches merge only if they use the same hash function and seed. A **seed** is an extra input that selects one member of a family of hash functions.
4. **Enough bits**: with too few output bits, distinct keys collide on the whole hash. No amount of table space fixes those collisions.

Computing $k$ separate hashes per key is slow. Adam Kirsch and Michael Mitzenmacher showed that two hashes are enough. You build the $i$-th position from two base hashes $h_1$ and $h_2$. Open-addressed hash tables use the same trick to choose a probe sequence, under the name double hashing.

Kirsch and Mitzenmacher proved two results. A Bloom filter built this way has the same asymptotic false positive rate as one with $k$ fully random hash functions. The trick also works for Count-Min sketches.

$$
g_i(x) = \big(h_1(x) + i \cdot h_2(x)\big) \bmod m, \qquad i = 0, 1, \ldots, k-1
$$
*Kirsch and Mitzenmacher's double hashing for Bloom filters: two hashes simulate k. In practice, code splits one 64-bit hash into two 32-bit halves.*

```
import hashlib

def h64(key, seed=0):
    d = hashlib.blake2b(key.encode(), digest_size=8, salt=seed.to_bytes(16, "little"))
    return int.from_bytes(d.digest(), "little")

def positions(key, k, m, seed=0):
    x = h64(key, seed)
    h1, h2 = x & 0xFFFFFFFF, x >> 32          # two 32-bit halves of one hash
    return [(h1 + i * h2) % m for i in range(k)]

for key in ["apple", "banana", "bee"]:
    print(key, "h2 % 16 =", (h64(key) >> 32) % 16, "positions:", positions(key, 4, 16))
print("apple with seed 1:", positions("apple", 4, 16, seed=1))
```
*Output: apple h2 % 16 = 7 positions: [6, 13, 4, 11] / banana h2 % 16 = 9 positions: [0, 9, 2, 11] / bee h2 % 16 = 0 positions: [9, 9, 9, 9] / apple with seed 1: [6, 11, 0, 5]*

**Animation: Four probe positions from one hash (m = 16, k = 4)**
1. apple: h1 mod 16 = 6 and h2 mod 16 = 7, so the probes step by 7: positions 6, 13, 4 (20 mod 16) and 11.
2. banana steps by 9 from 0: positions 0, 9, 2, 11. Position 11 is shared with apple. Sharing is normal; the formulas account for it.
3. bee has h2 mod 16 = 0, so every step adds 0 and all four probes hit position 9. This key effectively gets k = 1.

> **warn:** Double hashing has a trap when $m$ is a power of two. The probes $h_1 + i h_2$ repeat after $m / \gcd(h_2, m)$ steps. So an even $h_2$ gives fewer distinct positions, and $h_2 \equiv 0 \pmod m$ gives only one position, as `bee` shows. The fix is to force $h_2$ to be odd (set its lowest bit). Then all $k \le m$ probes are distinct.

How many hash bits are enough? The **birthday bound** gives the answer. Among $n$ keys with $b$-bit hashes, the expected number of colliding pairs is about $n^2 / 2^{b+1}$. No sketch can tell colliding keys apart: a Bloom filter treats them as one key, and HyperLogLog counts them once.

With 32-bit hashes, 1 million keys already give about 116 colliding pairs, and 1 billion keys give about 116 million. With 64-bit hashes, 1 billion keys give about 0.03 expected pairs. The limit matters in practice. The RocksDB wiki says its original full-filter Bloom implementation would have degraded with millions of keys "because of inherent limitations of 32-bit hashing". The newer format uses a 64-bit hash. The original HyperLogLog paper needed a special correction near $2^{32}$ for the same reason (lesson 9).

$$
\mathbb{E}[\text{colliding pairs}] = \binom{n}{2} \frac{1}{2^{b}} \approx \frac{n^2}{2^{b+1}}
$$
*Each of the n(n-1)/2 pairs collides with probability 1/2^b under uniform hashing. For n = 10^9: about 1.2 x 10^8 pairs at b = 32, and about 0.027 at b = 64.*

Seeds also matter for security. Suppose the inputs come from an attacker who knows your hash function and seed. The attacker can then search offline for keys that land where they want. For example, they can find keys that all hit the same Count-Min counters, or keys that are false positives of your filter. When an attacker controls the inputs, use a keyed hash with a secret seed, such as SipHash. The tension: every sketch that you plan to merge must share that seed.

The course *Hash table internals: hashing, open addressing, Robin Hood and Swiss tables* covers hash function design, including keyed hashes.

**Quiz:** Two services each build a Bloom filter with the same m = 8 million bits and k = 6. Service A seeds its hash with 1, and service B seeds its hash with 2. You OR the two bit arrays to get a filter of both sets. What happens?
A. It works: OR is the union operation for Bloom filters
B. Lookups with seed 1 can miss B's keys, so the merged filter can return false negatives
C. The false positive rate stays the same as either filter alone
D. The merged filter uses 16 million bits

*Answer:* B. Lookups with seed 1 can miss B's keys, so the merged filter can return false negatives. OR is the union only when both filters map each key to the same positions. With different seeds, B's keys set bits at seed-2 positions. A lookup of a B key with seed 1 checks other bits. Those bits may be 0, which gives a false negative. Sketches merge only with identical size, k and hash seed.

**Quiz:** A Bloom filter uses m = 1024 and double hashing with k = 7. For one key, h2 mod 1024 = 512. How many distinct bit positions does that key use?
A. 7
B. 4
C. 2
D. 1

*Answer:* C. 2. The probes are h1, h1 + 512, h1 + 1024 = h1, h1 + 512, and so on, modulo 1024. They alternate between two positions. The period is m / gcd(h2, m) = 1024 / 512 = 2. If you force h2 to be odd, the key gets 7 distinct positions.

## Lesson 3: Bloom filters: sizing from item count and error rate

A **Bloom filter** is an array of $m$ bits, all 0 at the start, plus $k$ hash functions. The two operations work like this:

- To insert a key, compute its $k$ positions with the double hashing from lesson 2. Set those bits to 1.
- To query, check the same $k$ bits. If any bit is 0, the key was certainly never inserted. If all are 1, the answer is "maybe present".

If you took *B-trees vs LSM-trees and compaction*, you have seen Bloom filters guard SSTable reads. Nothing here depends on that course.

This lesson derives how often "maybe" is wrong. Then it answers the sizing question. Given the number of keys and the error you can accept, how many bits do you need? And how close is that number to the best that any structure can do?

**Animation: A 16-bit Bloom filter with k = 3**
1. Start: 16 bits, all 0. Each key will set 3 positions computed with double hashing from lesson 2.
2. Insert cat: positions 3, 14 and 9 become 1.
3. Insert dog: positions 9, 11, 13. Position 9 was already 1, so only two new bits are set. Five bits are now 1.
4. Insert emu: positions 5, 14, 7; 14 was already set. Seven of the 16 bits are 1.
5. Query cow: positions 3, 9, 15. Bit 15 is 0, so cow was certainly never inserted. One zero is proof of absence.
6. Query rat: positions 7, 13, 3 are all 1 (set by emu, dog and cat). The filter says "maybe present" for a key never inserted: a false positive.

**Predict:** After the three inserts, 7 of the 16 bits are 1. A key that was never inserted probes 3 positions that behave like random picks. What fraction of such keys will be false positives?

*Answer:* Each probe hits a 1 with probability 7/16, so all three probes hit a 1 with probability $(7/16)^3$, about 8.4%. The textbook formula below predicts 8.0% for $n = 3, m = 16, k = 3$. The small gap comes mostly from one step in the formula. The formula replaces $(1 - 1/m)^{kn}$ with $e^{-kn/m}$, which is rough for a 16-bit array. The exact expected fill is $16(1 - (15/16)^9) \approx 7.05$ bits, almost exactly the 7 bits that this filter got. In large filters, the approximation is close enough for sizing.

$$
p \approx \left(1 - e^{-kn/m}\right)^{k}, \qquad k_{\text{best}} = \frac{m}{n}\ln 2, \qquad p_{\text{best}} = 2^{-k_{\text{best}}} \approx 0.6185^{\,m/n}
$$
*After n inserts, a given bit is still 0 with probability (1 - 1/m)^(kn), about e^(-kn/m). An absent key is a false positive when all k of its bits are 1. At the best k, the expected fraction of 1 bits is exactly one half (Broder and Mitzenmacher's survey).*

Why is that $k$ the best? At $k = (m/n)\ln 2$, each bit is 0 with probability $e^{-\ln 2} = 1/2$. So each of the $k$ probes of a missing key lands on a 1 with probability 1/2, and $p = 2^{-k}$.

Engineers usually know $n$ and a target $p$, and they want $m$. To get $m$, set $k$ to its best value and solve $p = 2^{-(m/n)\ln 2}$ for $m$. The result: the bits per key depend only on $p$, not on $n$. The number of hashes is about $\log_2(1/p)$.

Redis's Bloom filter documentation uses exactly these formulas. An error rate of 1% needs 7 hash functions and 9.585 bits per item. An error rate of 0.1% needs 10 and 14.378, and 0.01% needs 14 and 19.170. Each extra 4.8 bits per key cuts false positives tenfold.

$$
\frac{m}{n} = \frac{-\ln p}{(\ln 2)^2} \approx 1.44 \log_2 \frac{1}{p}, \qquad k = \left\lceil \log_2 \frac{1}{p} \right\rceil
$$
*Sizing a Bloom filter from n and p. For p = 0.01: 9.585 bits per key and k = 7.*

**Animation: Bits per key: Bloom filter versus the lower bound**
1. A Bloom filter at the best k needs 9.585, 14.378 and 19.170 bits per key for 1%, 0.1% and 0.01% false positives.
2. No structure with that false positive rate and no false negatives can use fewer than log2(1/p) bits per key: 6.644, 9.966, 13.288. Bloom filters pay a constant 44% extra.

Where does the lower bound come from? Broder and Mitzenmacher's survey gives a counting argument:

1. A structure of $m$ bits has $2^m$ possible states.
2. Each state must represent every $n$-key set that it is used for, without false negatives.
3. A state can accept at most $n + p(u - n)$ keys of a universe of size $u$. So each state can stand for only a limited number of $n$-key sets.
4. Count how many states you need to cover all sets. The count gives $m \ge n \log_2(1/p)$ when $n$ is small compared to $u$.

A Bloom filter needs $\log_2(1/p) / \ln 2$ bits per key. This number is $\log_2 e \approx 1.44$ times the bound. Lessons 6 and 7 show structures that get closer.

**Animation: False positive rate versus number of hash functions**
1. With 10 bits per key the curve bottoms out at k = 7 (about 0.82%). Fewer hashes check too few bits; more hashes fill the array with ones.
2. With 5 bits per key the best k drops to about 3.5 and the best rate rises to about 9%. Memory, not cleverness, sets the floor.
3. With 16 bits per key the best k is about 11 and the rate falls below 0.05%. The bottom of the curve is flat: k a little off the best costs little.

```
import hashlib, math

def positions(key, k, m):
    x = int.from_bytes(hashlib.blake2b(key.encode(), digest_size=8,
                       salt=bytes(16)).digest(), "little")
    h1, h2 = x & 0xFFFFFFFF, x >> 32
    return [(h1 + i * h2) % m for i in range(k)]

n, bits_per_key, k = 10_000, 10, 7
m = n * bits_per_key
bits = bytearray(m)
for i in range(n):
    for p in positions(f"user-{i}", k, m):
        bits[p] = 1

trials = 100_000
fp = sum(all(bits[p] for p in positions(f"other-{j}", k, m)) for j in range(trials))
print(f"fraction of bits set: {sum(bits) / m:.4f}")
print(f"measured FPR: {fp / trials:.4%}")
print(f"formula (1 - e^(-kn/m))^k: {(1 - math.exp(-k * n / m)) ** k:.4%}")
```
*Output of one run: fraction of bits set: 0.5046 / measured FPR: 0.8110% / formula (1 - e^(-kn/m))^k: 0.8194%*

The simulation inserts 10,000 keys into a 100,000-bit filter with $k = 7$. Then it asks about 100,000 keys that were never inserted. At the end, half the bits are 1, as the theory predicts at the best $k$. The measured false positive rate (0.811%) is within sampling noise of the formula (0.819%). A real hash function behaves like the uniform model here.

> **key:** Sizing rule: bits per key = 1.44 log2(1/p), and hashes = log2(1/p). The rule does not depend on how many keys you have, only on the error you accept. But you must choose $m$ for the largest $n$ that the filter will ever hold.

**Quiz:** You need a Bloom filter for 50 million keys with a 0.1% false positive rate. About how much memory does the filter take?
A. About 6 MB
B. About 90 MB
C. About 400 MB
D. About 1.8 GB

*Answer:* B. About 90 MB. At 0.1%, the filter needs 14.378 bits per key: 50,000,000 x 14.378 = 719 million bits, about 90 MB. The size does not depend on key length: a key of 10 bytes or 10 KB costs the same.

**Quiz:** A filter has 10 bits per key. A developer raises k from 7 to 14 "to check more bits and be safer". What happens to the false positive rate?
A. It drops, because a false positive must now pass 14 checks
B. It stays the same, because the memory is the same
C. It rises, from about 0.82% to about 1.9%, because keys set twice as many bits
D. It becomes zero

*Answer:* C. It rises, from about 0.82% to about 1.9%, because keys set twice as many bits. Each key now sets 14 bits. So far more than half of the array becomes ones, and each check is much more likely to pass. The formula gives (1 - e^(-1.4))^14, about 1.9%, versus 0.82% at k = 7. Past the best k, more hashing hurts.

## Lesson 4: Bloom filters in practice: overfilling, layout and set operations

A service sizes a Bloom filter for 1 million keys at 1%: 9,585,059 bits (1.2 MB) and $k = 7$. The product succeeds, and 2 million keys arrive. Nothing fails. Inserts keep succeeding, lookups keep answering, and nothing logs an error. The filter quietly gets worse, because a Bloom filter has no notion of "full".

This lesson covers that failure mode and how to notice it. It also covers two other practical issues: how memory layout affects speed, and what you can and cannot do with two filters.

**Animation: One filter sized for 1 million keys at 1%, holding more**
1. At half the design load the false positive rate is 0.025%; at the design load, 1.00%. A quarter more keys (1.25x) already gives 2.8%.
2. At double the design load, 15.7% of absent keys pass; at 4x, 68%. The filter still never gives a false negative, but it filters out less and less.

You can see overfilling coming if you count bits. At the design load, about half the bits are 1: 51.8% here, because $k = 7$ is slightly above the ideal 6.64. At 2x load, 76.8% of the bits are 1. Broder and Mitzenmacher's survey also shows that the number of 0 bits stays tightly concentrated around its expectation $m(1 - 1/m)^{kn}$. If you invert that expectation, you get an estimate of how many distinct keys a filter holds, from nothing but its bits.

$$
\hat n = -\frac{m}{k} \ln\!\left(\frac{Z}{m}\right)
$$
*Estimated number of distinct keys from Z zero bits. For the filter above, 75% ones (Z/m = 0.25) means about 1.9 million keys: time to rebuild.*

You cannot enlarge an overfilled Bloom filter in place. A larger $m$ changes the positions of every key, and the filter does not store the keys. The survey notes one exception, shrinking. If $m$ is a power of two, OR the two halves together and mask the top bit of each position. The result is a filter of half the size, with a higher error. To grow, you either rebuild from the source data, or stack a second filter on top (lesson 5).

Speed has its own trap. A lookup probes $k$ positions scattered over the whole array. So a filter larger than the CPU caches can cost up to $k$ cache misses per lookup. A **blocked Bloom filter** first hashes a key to one block the size of a cache line (64 bytes, 512 bits). Then it puts all $k$ probes inside that block.

The RocksDB wiki puts a number on the price. Keys spread over blocks unevenly, so some blocks are fuller than average. At 10 bits per key with 6 probes, its cache-local filter has a false positive rate of 0.95%, versus 0.84% for a standard filter. That rate is about 1.13x worse, in exchange for one cache miss per lookup instead of up to six.

**Animation: Standard versus blocked probes (simplified: 3 blocks of 8 bits)**
1. Standard filter: a key's 4 probes land anywhere in the array, here in three different blocks. If each block is a different cache line, that is up to 3 memory fetches.
2. Blocked filter: one hash picks block 1, and all 4 probes fall inside it. One cache line is fetched per lookup; the cost is a slightly higher false positive rate.

Two filters with the same $m$, the same $k$ and the same hash functions combine cheaply.

- **Union**: OR the bit arrays. The result is exactly the filter that you would build from the union of the two sets.
- **Intersection**: AND the arrays. The result never misses a key that is in both sets. But different keys can set the same bit in both arrays. So the result has more false positives than a filter that you build from the intersection directly.
- **Overlap size**: the survey derives an estimate of $|S_1 \cap S_2|$ from the number of zeros in each filter and in their AND.

**Animation: Union by bitwise OR**
1. Filter A holds cat, dog and emu (the 16-bit filter from lesson 3).
2. Filter B, same size, k and hash, holds ant (6, 7, 8) and fox (2, 12, 6).
3. A OR B is bit for bit the filter of all five keys. Eleven bits are set, so this tiny filter's false positive rate rises to about (11/16)^3, 32%.

> **warn:** Two older implementation limits are worth a check in any library that you adopt. The RocksDB wiki notes two limits of its original full filter. The filter could not get below about 0.1% false positives, even at 100 bits per key. It could also degrade with millions of keys because of 32-bit hashing. The newer format (format_version 5) fixed both limits. The on-disk format of a filter is part of its accuracy.

**Quiz:** Monitoring shows that the fraction of 1 bits in a filter has drifted from 0.5 to 0.8. The service cannot afford the higher false positive rate. What is the right fix?
A. Double m in place and keep the existing bits
B. Increase k so each lookup checks more bits
C. Rebuild a larger filter from the source keys (or add a new filter for new keys)
D. Clear a random half of the bits

*Answer:* C. Rebuild a larger filter from the source keys (or add a new filter for new keys). The filter holds far more keys than its design load. Without the keys, you cannot rehash its bits into a larger array. A higher k makes a full array worse. Clearing bits creates false negatives. Rebuild from the source data, or stack a new filter for new keys, as in the next lesson.

**Quiz:** A team moves from a standard Bloom filter to a cache-line-blocked one with the same bits per key. What do they gain and lose?
A. Gain: one cache miss per lookup instead of up to k. Lose: a slightly higher false positive rate
B. Gain: lower false positive rate. Lose: slower lookups
C. Gain: support for deletes. Lose: twice the memory
D. Nothing changes; blocking only affects how the file is stored

*Answer:* A. Gain: one cache miss per lookup instead of up to k. Lose: a slightly higher false positive rate. Blocking puts all k probes in one 64-byte line, so a lookup touches one cache line. Keys spread unevenly over blocks, so some blocks are overfull. As a result, the false positive rate rises a little: RocksDB computes 0.95% versus 0.84% at 10 bits per key.

## Lesson 5: Deletes and growth: counting and scalable Bloom filters

Take the filter from lesson 3, which holds cat (3, 14, 9), dog (9, 11, 13) and emu (5, 14, 7). Try to delete dog by clearing its three bits. Bit 9 is also one of cat's bits. After the delete, a lookup of cat finds a 0 at position 9 and answers "definitely not present". The filter now produces a **false negative**, the one error it promised never to make. Plain Bloom filters cannot delete.

**Animation: Deleting from bits versus counters**
1. After inserting cat, dog and emu. The counter row stores how many keys set each position: positions 9 and 14 were set by two keys each.
2. Delete dog from the bit array: clearing 9, 11 and 13 also clears cat's bit 9, so cat now looks absent. In the counters, 9 drops from 2 to 1 and cat is still found.
3. Back to all three keys. rat (7, 13, 3) was never inserted but passes as a false positive. Deleting it decrements 7, 13 and 3 to 0, and now cat, dog and emu all look absent.

The fix is the **counting Bloom filter**, which replaces each bit with a small counter. The idea comes from the Summary Cache work of Fan, Cao, Almeida and Broder, as Broder and Mitzenmacher's survey describes it.

- Insert increments the $k$ counters.
- Delete decrements them.
- A lookup checks that all $k$ counters are nonzero.

How big must a counter be? With the best $k$, the survey bounds the chance that any counter reaches 16, which overflows 4 bits. The bound is $1.37 \times 10^{-15}$ times the number of counters. So 4 bits per counter are enough for most uses, at 4 times the memory of a plain filter. The cuckoo filter paper lists counting Bloom filters at 3x to 4x the space.

$$
\Pr\Big[\max_i c(i) \ge 16\Big] \le m \left(\frac{e \ln 2}{16}\right)^{16} \approx 1.37 \times 10^{-15}\, m
$$
*Overflow bound for 4-bit counters with k at most (ln 2) m/n, from Broder and Mitzenmacher's survey.*

> **warn:** A counting filter can only delete keys that you inserted. A delete of a false positive, such as rat above, decrements counters that belong to other keys. That delete creates false negatives. Check against the source of truth before you delete, or use a structure where this problem cannot happen.

The second limit is growth. A **scalable Bloom filter** (Almeida, Baquero, Preguiça and Hutchison, 2007) handles the case where you cannot predict $n$. It starts with one filter sized for an initial capacity. When that filter reaches capacity, the scalable filter freezes it and stacks a new, larger filter on top. Inserts go to the newest filter. A lookup checks every filter and answers yes if any filter does.

Redis's Bloom filter type works this way. When a sub-filter reaches capacity, Redis adds a new sub-filter. The new size is the last size multiplied by EXPANSION (default 2). Redis also uses more hash functions in each new sub-filter, to keep the overall error near the requested error. The Redis docs note that adds stay as fast. But lookups get slower as sub-filters accumulate, because a negative answer must check all of them.

$$
\Pr[\text{false positive}] \le \sum_{i \ge 0} p_0 r^{i} = \frac{p_0}{1 - r}
$$
*A lookup is a false positive if any sub-filter errs. The union bound says that the chance of at least one event is at most the sum of their chances. So if each new filter tightens its error by a factor r, the total stays bounded.*

**Animation: A scalable Bloom filter after growing to 15,000 keys**
1. Four sub-filters with capacities 1k, 2k, 4k and 8k and errors halving each time (our example's choice of r = 0.5). Their errors sum to 1.875%, under the 2% bound.
2. An insert always goes to the newest sub-filter, which has room.
3. A lookup for an absent key must ask every sub-filter before it can say no: four filters, 7 + 8 + 9 + 10 = 34 probes, versus 7 for one filter.

What does not knowing $n$ cost? We can compute the cost with the sizing formula from lesson 3. The four sub-filters above take 192,828 bits (24.1 KB) for 15,000 keys, with a total error bound of 2%. A single filter sized for 15,000 keys at 1% would take 18.0 KB, and at 2% only 15.3 KB.

Growth on demand costs memory and lookup time. If you can bound $n$ in advance, a single filter is better. The Redis docs give the same advice. Use EXPANSION 1 when you know the size roughly, to save memory. Use 2 or more when you do not.

**Quiz:** A counting Bloom filter holds a set of banned user IDs. An admin runs "unban" for an ID that was never banned. The filter reported that ID as banned (a false positive). What happens after the delete?
A. Nothing: deleting an absent key is a no-op
B. The false positive goes away and nothing else changes
C. The delete decrements counters shared with real banned IDs, so some banned IDs may now pass as not banned
D. The filter detects the problem and refuses the delete

*Answer:* C. The delete decrements counters shared with real banned IDs, so some banned IDs may now pass as not banned. The filter cannot tell a false positive from a real member. So the delete decrements k counters, and some of them count real members. If any counter reaches 0, those members look absent: false negatives. Check the source of truth before you delete.

**Quiz:** Someone creates a Redis Bloom filter with a small capacity and the default expansion. The filter grows to 12 sub-filters. Which operation got slower, and why?
A. Inserts, because each insert writes to all 12 sub-filters
B. Lookups of absent keys, because each must check all 12 sub-filters
C. Neither; Redis merges the sub-filters into one automatically
D. Both equally, because the hash must be computed 12 times

*Answer:* B. Lookups of absent keys, because each must check all 12 sub-filters. Inserts go only to the newest sub-filter. A lookup can stop at the first sub-filter that says yes. But every sub-filter must reject an absent key, so negative lookups pay for all 12. The Redis docs describe exactly this behavior.

## Lesson 6: Cuckoo filters: small fingerprints that can move

Here is a different way to build a filter. Instead of setting bits, store a short **fingerprint** of each key in a small hash table. A fingerprint is a few bits taken from the key's hash, say 8 bits. A lookup computes the key's fingerprint and checks whether the fingerprint is in the table. A delete removes one copy of the fingerprint, so deletes work without counters.

The **cuckoo filter**, by Bin Fan, David Andersen, Michael Kaminsky and Michael Mitzenmacher (2014), makes this idea compact. The table is an array of **buckets**, and each bucket holds $b$ fingerprints. The paper's default is $b = 4$. Every key has exactly two candidate buckets, and a lookup reads both. So a lookup reads at most two memory locations, whatever the error rate.

The two candidate buckets come from **cuckoo hashing**. If both buckets are full, evict a resident to *its* other bucket. That move can evict another resident, and so on. A cuckoo chick does something similar when it pushes eggs out of a nest. The problem: to move a resident, you need its other bucket. But the filter stored only the resident's fingerprint, not the key.

The paper's answer is **partial-key cuckoo hashing**: derive the second bucket from the first bucket and the fingerprint alone.

$$
i_1 = \text{hash}(x), \qquad i_2 = i_1 \oplus \text{hash}(f_x), \qquad \text{and so} \quad i_1 = i_2 \oplus \text{hash}(f_x)
$$
*Partial-key cuckoo hashing. XOR is its own inverse. So from either bucket and the stored fingerprint f, you compute the other bucket without the key.*

Two details matter. First, the filter hashes the fingerprint before the XOR. With raw 8-bit fingerprints, XOR would change only the low 8 bits of the bucket index. Evicted items would then land within 256 buckets of where they started. The hash spreads them over the whole table.

Second, $i_1 \oplus \text{hash}(f)$ must stay a valid index. So take both terms modulo a power-of-two table size, as the code below does: the XOR of two numbers below $2^r$ is below $2^r$.

**Animation: Inserting into a full spot: a chain of evictions (8 buckets x 2 slots)**
1. Eleven keys stored as 8-bit fingerprints in 8 buckets of 2 slots (simplified: the paper uses 4 slots). Next: yak, fingerprint 150, candidate buckets 1 and 5. Both are full.
2. Kick 1: put 150 in bucket 1, slot 0, evicting 210 (dog). Its other bucket is 1 XOR hash(210) = 5.
3. Kick 2: bucket 5 is full, so 210 evicts 77 (hen) from slot 1. 77's other bucket is 1.
4. Kick 3: bucket 1 is full again; 77 evicts 93 (jay), whose other bucket is 5.
5. Kick 4: 93 evicts 153 (emu) from bucket 5, slot 0. emu's other bucket is 3.
6. Kick 5: 153 evicts 123 (cat) from bucket 3; cat's other bucket is 6, which has a free slot.
7. Done after 5 evictions: every fingerprint sits in one of its own two buckets. If no free slot is found within a kick limit (500 in the paper), the filter is considered full.

Bucket size sets how full the table can get. The **load factor** is the fraction of slots filled. The paper reports the achievable load factor with two candidate buckets. The load factor is 50% with $b = 1$, and it rises to 84%, 95% and 98% with $b = 2, 4, 8$.

False positives come from fingerprint matches. A lookup for an absent key compares against at most $2b$ stored fingerprints. Each one matches by chance with probability $1/2^f$ for $f$-bit fingerprints. So the rate is at most about $2b/2^f$. To reach a target $\varepsilon$, a fingerprint needs $f \ge \log_2(1/\varepsilon) + \log_2(2b)$ bits. The space per item is that number of bits divided by the load factor $\alpha$.

$$
\varepsilon \approx \frac{2b}{2^{f}}, \qquad \text{bits per item} = \frac{\log_2(1/\varepsilon) + 3}{\alpha} \ \ (b = 4,\ \alpha \approx 95.5\%)
$$
*Cuckoo filter false positive rate and space, from Fan et al. A semi-sorting trick saves one more bit per item. The trick encodes the sorted fingerprints of each 4-slot bucket.*

```
import random
from hashing import h64  # lesson 2 h64, saved

class CuckooFilter:
    def __init__(self, nb_log2, b=4, fbits=8, max_kicks=500):
        self.nb, self.b, self.fbits = 1 << nb_log2, b, fbits
        self.kicks = max_kicks
        self.t = [[] for _ in range(self.nb)]
        self.rng = random.Random(1)

    def fp_i1(self, key):
        x = h64(key)
        f = (x >> 32) & ((1 << self.fbits) - 1)
        return f or 1, x % self.nb            # 0 is reserved

    def alt(self, i, f):                      # works in both directions
        return i ^ (h64(str(f), 7) % self.nb)

    def insert(self, key):
        f, i = self.fp_i1(key)
        for j in (i, self.alt(i, f)):
            if len(self.t[j]) < self.b:
                self.t[j].append(f); return True
        j = self.rng.choice((i, self.alt(i, f)))
        for _ in range(self.kicks):
            e = self.rng.randrange(self.b)
            f, self.t[j][e] = self.t[j][e], f  # evict
            j = self.alt(j, f)
            if len(self.t[j]) < self.b:
                self.t[j].append(f); return True
        return False                          # full: f is homeless

    def contains(self, key):
        f, i = self.fp_i1(key)
        return f in self.t[i] or f in self.t[self.alt(i, f)]

for fbits in (8, 12):
    cf, n = CuckooFilter(12, fbits=fbits), 0
    while cf.insert(f"user-{n}"):
        n += 1
    fp = sum(cf.contains(f"other-{j}") for j in range(100_000))
    print(f"f={fbits}: {n} items, load {n / (cf.nb * cf.b):.1%}, "
          f"FPR {fp / 1e5:.3%}, bound 2b/2^f {2 * cf.b / 2 ** fbits:.3%}")
```
*Output: f=8: 15907 items, load 97.1%, FPR 2.990%, bound 2b/2^f 3.125% / f=12: 15891 items, load 97.0%, FPR 0.187%, bound 2b/2^f 0.195%*

This run filled 4,096 buckets of 4 slots to 97% before the first insert failed. That result fits the paper's 95% "with high probability" for $b = 4$. The measured false positive rates sit slightly under the $2b/2^f$ bound, which assumes every slot is full. Four extra fingerprint bits cut false positives 16x.

Note what happens on failure. The last evicted fingerprint has nowhere to go. In this toy, the code loses that fingerprint, and its key would become a false negative. For that reason, the toy stops at the first failure. Production code must keep the homeless fingerprint (or refuse inserts before the table gets that full).

Cuckoo filters are not the only fingerprint table. The **quotient filter** (Bender and colleagues, 2012) keeps fingerprints in one array with three metadata bits per slot. A lookup in a quotient filter scans a short contiguous run. The quotient filter also supports deletes, resizing and merging two filters.

**Animation: Space per item versus target false positive rate**
1. x is log2(1/error): 7 means about 1%, 10 about 0.1%. The lower bound is x bits; Bloom filters need 1.44x.
2. The plain cuckoo filter, (x + 3)/0.955, crosses below Bloom near x = 7.9 (about 0.4%). With semi-sorting, (x + 2)/0.955, it crosses near x = 5.3 (about 2.5%), consistent with the paper's "less space than Bloom when the error is below 3%".

> **warn:** Two caveats from the paper. First, if you insert the same key more than $2b$ times, its two buckets overflow. So either deduplicate the keys, or do not use the filter as a multiset. Second, as with counting Bloom filters, a delete of a key that was never inserted can remove another key's matching fingerprint. That delete creates a false negative.

**Quiz:** Why does the cuckoo filter compute the alternate bucket as i XOR hash(f), not as i XOR f?
A. XOR with the raw fingerprint would not be reversible
B. With short fingerprints, i XOR f changes only the low bits of i, so evicted fingerprints would crowd into nearby buckets
C. hash(f) makes the fingerprint shorter
D. The false positive rate formula 2b/2^f requires it

*Answer:* B. With short fingerprints, i XOR f changes only the low bits of i, so evicted fingerprints would crowd into nearby buckets. XOR with an 8-bit value can change only the low 8 bits of the index. So an evicted fingerprint could move only within 256 buckets, and the fingerprints would crowd one region. With a hashed fingerprint, an evicted fingerprint can jump anywhere. Both forms are reversible, because XOR is its own inverse.

**Quiz:** A cuckoo filter with b = 4 and 8-bit fingerprints has about 3.1% false positives. You need about 0.1%. Roughly how many fingerprint bits do you need?
A. 10
B. 11
C. 13
D. 20

*Answer:* C. 13. Solve 2b/2^f = 0.001: f = log2(8 / 0.001), about 12.97, so 13 bits. Each added bit halves the rate. Going from 3.1% to 0.1% is a factor of about 31, roughly 5 halvings: 8 + 5 = 13.

## Lesson 7: Static filters: xor, binary fuse and ribbon

Many filters never change after the build. An LSM-tree writes each SSTable once, with a fixed set of keys. The tree writes the SSTable's filter at the same time. Sometimes you know all keys before the build. Then you can compute the filter as the solution of a small puzzle, instead of growing the filter one insert at a time. That approach gets much closer to the $\log_2(1/\varepsilon)$ bound from lesson 3.

The **xor filter** (Thomas Mueller Graf and Daniel Lemire, 2019) stores an array $B$ of $c = \lfloor 1.23 n \rfloor + 32$ fingerprint-sized slots. The array has three equal segments. Each key has three positions, one per segment. The build fills the array so that the XOR of a key's three slots equals its fingerprint.

$$
\text{fingerprint}(x) = B[h_0(x)] \oplus B[h_1(x)] \oplus B[h_2(x)]
$$
*The xor filter's invariant for every key in the set. A lookup computes the right side and compares it with the fingerprint. An absent key matches by chance with probability 1/2^k for k-bit fingerprints.*

How can one array satisfy $n$ equations at once? The answer is **peeling**. Find a slot used by exactly one key. You can satisfy that key's equation last: write that slot, whatever the other two slots hold. Remove the key, which may leave other slots with only one user, and repeat. If peeling removes every key, assign slots in reverse peeling order.

Here is a tiny example with 4 keys, 9 slots and 8-bit fingerprints. The segments are slots 0 to 2, 3 to 5 and 6 to 8. Each key's slots: cat 2, 5, 6 (fingerprint 22), dog 0, 3, 7 (153), emu 0, 3, 8 (134), rat 1, 3, 6 (56).

**Animation: Building a 9-slot xor filter by peeling**
1. Count how many keys use each slot. Slots 1, 2, 5, 7 and 8 have exactly one user. Slot 1 is used only by rat.
2. Peel rat via slot 1: remove rat from slots 1, 3 and 6. Slot 2 still has one user (cat), so cat can go next.
3. Peel cat via slot 2: remove it from 2, 5 and 6.
4. Peel dog via slot 7: remove it from 0, 3 and 7. Slot 0 now has only emu.
5. Peel emu via slot 0. Every key is peeled, so construction will succeed. Peel order: rat, cat, dog, emu.
6. Assign in reverse. emu first: B[0] = 134 XOR B[3] XOR B[8] = 134 XOR 0 XOR 0 = 134.
7. dog: B[7] = 153 XOR B[0] XOR B[3] = 153 XOR 134 XOR 0 = 31. emu's equation still holds, because no later key writes slots 0, 3 or 8.
8. cat: B[2] = 22 XOR B[5] XOR B[6] = 22. rat: B[1] = 56 XOR B[3] XOR B[6] = 56. All four equations hold.
9. Query cow (slots 1, 4, 7; fingerprint 71): 56 XOR 0 XOR 31 = 39, not 71, so cow is rejected. A random key would match with probability 1/256.

Reverse order works for a simple reason. When the build peeled a key, no remaining key used that key's chosen slot. Those remaining keys are exactly the ones assigned *before* this key in reverse order. So none of them depends on the chosen slot, and a write to that slot cannot break their equations. Keys assigned later write only their own chosen slots, and those slots are not in this key's triple.

Peeling can get stuck: a group of keys can all share slots. The paper then retries with new hash seeds. With $c = 1.23n + 32$, the paper measured a success probability above 0.8 per attempt, even for small sets. The probability approaches 1 for large sets.

Space: with $k$-bit fingerprints, the filter needs $1.23k$ bits per key for a false positive rate of $2^{-k}$. For $k = 8$, that is 9.84 bits per key at 0.39%. A Bloom filter at the same rate needs 11.54. The binary fuse paper describes xor filters as within 23% of the lower bound, versus 44% for Bloom. Lookups always read exactly three slots.

Two successors push further. **Binary fuse filters** (same authors, 2022) restrict each key's three positions to nearby segments. They need about $1.125n$ slots for large sets, which is within 13% of the bound. A 4-wise variant gets within 8%. Construction of binary fuse filters can be more than twice as fast.

**Ribbon filters** (Peter Dillinger and Stefan Walzer, 2021) solve a banded system of linear equations over bits. RocksDB ships one as a direct replacement for Bloom filters.

**Animation: Bits per key at a false positive rate of 1/256 (0.39%)**
1. From the papers' formulas: lower bound 8; Bloom 11.54; cuckoo with semi-sorting 10.47; xor 9.84; binary fuse (3-wise) about 9.0 and (4-wise) about 8.6.

RocksDB's wiki gives the practical trade for Ribbon. `NewRibbonFilterPolicy(9.9)` has the same 1% false positive rate as the RocksDB Bloom filter, at about 7 bits per key instead of about 10. That saves roughly 30% of filter memory, for 3 to 4 times the CPU spent on filters. Most of that CPU goes to background jobs that build filters. The wiki notes that SST filters commonly use about 10% of RAM and well under 1% of CPU, which makes the trade worth it. Construction also needs more temporary memory: about 231 bits per key versus 74 for Bloom.

> **tip:** Use a static filter when the key set is fixed at build time and memory matters more than build CPU. Examples are SST files, read-only indexes and shipped blocklists. Use Bloom or cuckoo filters when keys arrive over time. If a static filter must change, you rebuild it from scratch.

**Quiz:** An xor filter for a file's keys is in use. A late write adds one key to the file. What must happen to the filter?
A. Set the new key's three slots so their XOR equals its fingerprint
B. Nothing; the filter answers maybe for unknown keys anyway
C. Rebuild the filter from the full key set
D. OR in a one-key Bloom filter

*Answer:* C. Rebuild the filter from the full key set. If you write slots for the new key, you change values that the equations of existing keys depend on. That breaks those equations and causes false negatives. Doing nothing is also wrong: the filter would usually reject the new key. Xor, binary fuse and ribbon filters are static: any change means a rebuild.

**Quiz:** In a 9-slot xor filter, key A uses slots 0, 3, 6, key B uses 0, 4, 6 and key C uses 1, 4, 7. Which key can you peel first?
A. A, through slot 3
B. B, through slot 0
C. None; peeling is stuck
D. B, through slot 6

*Answer:* A. A, through slot 3. Only A uses slot 3, so you can peel A first (slots 1 and 7, which only C uses, would also work). Slots 0 and 6 have two users (A and B), and slot 4 has two (B and C). After you peel A, slots 0 and 6 have only B, and peeling finishes.

## Lesson 8: Counting distinct items: bitmaps and rare hash patterns

How many different users visited today? An exact answer has to remember every user seen so far, because the next event might be a repeat. With a billion users, that memory is gigabytes per question.

Hashing solves this problem with one key property: equal items have equal hashes. So anything computed only from the *set of hash values* ignores duplicates automatically. A user who visits 500 times leaves the same trace as a user who visits once. Every distinct-count sketch builds on this property.

The simplest sketch is **linear counting** (Whang and colleagues). The HyperLogLog paper describes linear counting as throwing balls into bins. Keep $m$ bits. For each item, set bit $h(x) \bmod m$. After $n$ distinct items, each bit is still 0 with probability about $e^{-n/m}$. Observe the fraction $V$ of zero bits and invert that relation.

$$
V \approx e^{-n/m} \quad \Longrightarrow \quad \hat n = -m \ln V
$$
*Linear counting. Duplicates set an already-set bit, so they change nothing.*

**Animation: Linear counting with m = 1,024 bits (one run each)**
1. True distinct counts of 500, 2,000 and 5,000 items.
2. Estimates: 484.5, 1,933.4 and 5,263.1. Good while zeros remain. At 10,000 items every bit was set, V = 0, and the estimate is infinite.

Linear counting is accurate, but its memory must grow with $n$. Once nearly all bits are 1, the sketch knows nothing. We want memory that grows like $\log \log n$.

The key idea, from Philippe Flajolet and Nigel Martin (1985), is to watch for **rare patterns**. A uniform hash starts with a 1 bit half the time. The hash starts with 01 a quarter of the time, and with 001 an eighth of the time.

Define $\rho(x)$ as the position of the leftmost 1 in the hash. So $\rho = 1$ for 1..., and $\rho = 4$ for 0001.... Seeing $\rho = r$ is a 1-in-$2^r$ event. So if the largest $\rho$ among all items is $r$, there were probably around $2^r$ distinct items. One small remembered number estimates $n$.

$$
\Pr[\rho = r] = 2^{-r}, \qquad \Pr\Big[\max_{x} \rho(x) \le r\Big] = \left(1 - 2^{-r}\right)^{n}
$$
*Under uniform hashing, for n distinct items. Duplicates repeat a hash, so they cannot raise the maximum.*

**Animation: Distribution of the largest rho among n = 1,000 distinct items**
1. Exact probabilities from the formula. The maximum is 10 or 11 about 47% of the time, and 2^10 = 1,024 is close to 1,000.
2. But the right tail is long: about 22% of the time the maximum is 13 or more, which would estimate 8,192 or more. One rare hash pattern is enough to overshoot by 8x.

**Predict:** You stream 1,000 distinct items and keep only the largest $\rho$. You repeat with 20 different hash seeds and estimate $2^{\max \rho}$ each time. What range of estimates do you expect?

*Answer:* The code below did exactly this. For a true count of 1,000, the 20 estimates ranged from 256 to 131,072. Most landed between 512 and 4,096. The maximum has a long right tail.

Flajolet and Martin did not keep only the maximum. They kept a small bitmap of which $\rho$ values had appeared, and they used the first missing position. That method behaves better. But even its standard deviation is about 1.12 binary orders of magnitude: a single observation is good only to within a factor of about 2.

```
from hashing import h64   # save lesson 2's h64 as hashing.py

n = 1000                                  # true number of distinct items
for seed in range(20):
    max_rho = 0
    for i in range(n):
        x = h64(f"user-{i}", 100 + seed)  # a fresh hash function per seed
        rho = 64 - x.bit_length() + 1     # position of the leftmost 1-bit
        max_rho = max(max_rho, rho)
    print(2 ** max_rho, end=" ")
```
*Output: 4096 2048 2048 512 256 131072 1024 2048 8192 16384 1024 1024 256 512 512 4096 1024 4096 32768 2048*

The fix is to average many independent observations, as for any noisy estimate. The standard error shrinks like $1/\sqrt{m}$ for $m$ observations. With $m$ hash functions, each item would cost $m$ times the work. So Flajolet and Martin used **stochastic averaging** instead:

1. Use a few bits of one hash to send each item to one of $m$ substreams.
2. Keep a separate observation per substream.
3. Combine the observations.

Their algorithm, PCSA, has a standard error of about $0.78/\sqrt{m}$. Their analysis also found that the expected value of the first missing position is close to $\log_2(\varphi n)$, with $\varphi = 0.77351$. That result is why correction constants appear in every estimator of this family. HyperLogLog, next, is the refined version.

> **key:** Distinct counting works for two reasons. A hash makes duplicates invisible, and rare bit patterns encode scale. One observation is too noisy. Many cheap observations from one hash, averaged, are not.

**Quiz:** A stream contains 1 million events from 10,000 distinct users. Some users send thousands of events. What does a linear-counting bitmap with m = 100,000 bits estimate?
A. About 10,000, because repeated events set bits that are already set
B. About 1 million, because every event sets a bit
C. About 100,000, the size of the bitmap
D. It cannot work, because the events are not uniform

*Answer:* A. About 10,000, because repeated events set bits that are already set. Each user hashes to the same bit every time, so only the first event from a user can change the bitmap. The sketch sees 10,000 distinct hash values, however skewed the event counts are. So the sketch estimates about 10,000.

**Quiz:** A linear-counting sketch with m = 1,024 bits reports that every bit is set. What should you conclude?
A. There are exactly 1,024 distinct items
B. The hash function is broken
C. There are about 1,024 x ln 2 items
D. The estimate is undefined; there are probably many more items than the bitmap can resolve, so use a larger m or a log-scale sketch

*Answer:* D. The estimate is undefined; there are probably many more items than the bitmap can resolve, so use a larger m or a log-scale sketch. With V = 0, the estimate -m ln V is infinite. All bits set is very likely once n is several times m. At n = 10,000, the expected fraction of zeros is about 0.00006, about 0.06 of a bit. So the sketch has saturated. Linear counting works only while zeros remain.

## Lesson 9: HyperLogLog: registers, harmonic mean and 1.04/sqrt(m)

**HyperLogLog** (Flajolet, Fusy, Gandouet and Meunier, 2007) combines the rare-pattern idea with stochastic averaging. Like the earlier LogLog algorithm, HyperLogLog goes back to keeping the maximum $\rho$ rather than a bitmap. A maximum fits in a 5- or 6-bit register. HyperLogLog keeps $m = 2^p$ small **registers**, all starting at 0. For each item:

1. Hash the item.
2. The first $p$ bits pick a register $j$.
3. $\rho$ is the position of the leftmost 1 in the remaining bits.
4. Set $M[j] = \max(M[j], \rho)$.

That is the whole update: one hash, one comparison, one small write.

The paper's headline: estimate cardinalities (numbers of distinct items) well beyond $10^9$ with about 2% typical error, using 1.5 KB.

**Animation: Adding three items to a 16-register HyperLogLog (p = 4)**
1. item-1 hashes to 0x4b10c621215f7e07. Its first 4 bits are 0100, so it goes to register 4.
2. The remaining 60 bits start with 1, so rho = 1. Register 4 goes from 0 to 1.
3. item-2 (0x66df...) starts with 0110: register 6. The rest starts with 01, so rho = 2.
4. item-3 (0x01f35f...) starts with 0000: register 0. The rest starts 0001, so rho = 4, a 1-in-16 event. Register 0 becomes 4.

**Animation: 16 registers as 200 distinct items arrive**
1. After 3 items: three registers set. The raw estimate is 12.5, but with 13 registers still 0 the small-range rule switches to linear counting, which gives 3.3.
2. After 10 items: linear counting on the 7 empty registers gives 13.2.
3. After 50 items: no empty registers, so the raw HyperLogLog estimate is used: 64.7.
4. After 100 items: estimate 99.7. Register 9 has jumped to 10, a 1-in-1,024 pattern.
5. After 200 items: estimate 154.1, 23% low. With only 16 registers the standard error is 1.04/4 = 26%, so this is a typical miss.

$$
E = \alpha_m\, m^2 \left( \sum_{j=1}^{m} 2^{-M[j]} \right)^{-1}, \qquad \alpha_{16} = 0.673,\ \ \alpha_m = \frac{0.7213}{1 + 1.079/m}\ (m \ge 128)
$$
*The raw HyperLogLog estimate: alpha times m times the harmonic mean of 2^M[j]. Alpha is a bias-correction constant (0.673 for m = 16). Each register sees about n/m items, so 2^M[j] estimates n/m.*

Why a **harmonic mean** (the reciprocal of the average of reciprocals)? Each register's $2^{M[j]}$ is a noisy estimate of $n/m$. The noise is mostly huge overshoots, like register 9 above. In the 200-item state, the arithmetic mean of the $2^{M[j]}$ is 89, because register 9 alone contributes 1,024 of the total 1,424. With that mean, the formula would give about 958. The harmonic mean is 14.3, which gives 154.

Reciprocals turn a giant $2^{10}$ into a tiny $2^{-10}$, so one outlier barely moves the sum. The earlier LogLog algorithm used what amounts to a geometric mean, and it has a standard error of $1.30/\sqrt{m}$. HyperLogLog's harmonic mean gives $1.04/\sqrt{m}$. So HyperLogLog matches LogLog's accuracy with 64% of its memory.

**Animation: Standard error versus number of registers**
1. Error falls like 1/sqrt(m): 4x the registers for half the error. At m = 16,384 (p = 14) HyperLogLog's standard error is 0.81%.
2. LogLog's 1.30/sqrt(m) needs about 1.56x the registers for the same error, which is where the 64% figure comes from.

Two corrections handle the ends of the range.

- **Small range**: with few items, many registers are still 0 and the raw estimate is biased. With all registers 0, the raw estimate returns $\alpha_m m \approx 0.7m$, not 0. If $E \le \frac{5}{2}m$ and $V$ registers are 0, the paper uses linear counting, $m \ln(m/V)$, and treats registers as bins.
- **Large range**: with 32-bit hashes, distinct items start to collide on the whole hash near $2^{32}$. So above $2^{32}/30$, the paper corrects with $-2^{32} \ln(1 - E/2^{32})$.

Registers are tiny. A register holds at most $L + 1 - p$ for an $L$-bit hash. So 5 bits are enough for 32-bit hashes, and 6 bits for 64-bit hashes. The estimates are roughly Gaussian. Per the paper, they fall within one, two and three standard errors in about 65%, 95% and 99% of cases.

```
import math
from hashing import h64   # save lesson 2's h64 as hashing.py

class HLL:
    def __init__(self, p, seed=0):
        self.p, self.m, self.seed = p, 1 << p, seed
        self.M = bytearray(self.m)
        self.alpha = 0.7213 / (1 + 1.079 / self.m)   # for m >= 128

    def add(self, item):
        x = h64(item, self.seed)
        j = x >> (64 - self.p)                       # first p bits: register
        w = x & ((1 << (64 - self.p)) - 1)           # remaining bits
        rho = (64 - self.p) - w.bit_length() + 1     # leftmost 1 position
        self.M[j] = max(self.M[j], rho)

    def count(self):
        E = self.alpha * self.m ** 2 / sum(2.0 ** -r for r in self.M)
        V = self.M.count(0)
        if E <= 2.5 * self.m and V:                  # small-range correction
            return self.m * math.log(self.m / V)
        return E

n = 1_000_000
for seed in range(3):
    h = HLL(p=12, seed=seed)
    for i in range(n):
        h.add(f"user-{i}")
    est = h.count()
    print(f"seed {seed}: estimate {est:,.0f}  error {(est - n) / n:+.2%}")
print(f"expected standard error 1.04/sqrt(4096) = {1.04 / 64:.2%}")
```
*Output: seed 0: estimate 993,085 error -0.69% / seed 1: estimate 981,771 error -1.82% / seed 2: estimate 1,004,097 error +0.41% / expected standard error 1.04/sqrt(4096) = 1.62%*

With $p = 12$ (4,096 registers, 3,072 bytes at 6 bits each), three independent hash seeds estimate 1 million distinct items. The errors are -0.69%, -1.82% and +0.41%. Two are within one standard error (1.62%), and one is slightly outside. A roughly Gaussian error predicts that pattern. An exact set of the same million 64-bit hashes would take 8 MB.

> **key:** The accuracy you want sets HyperLogLog's memory, not the number of items you count. You need $m = (1.04/\sigma)^2$ registers of 5 or 6 bits. Twice the accuracy costs four times the registers.

**Quiz:** You need a standard error of at most 0.5%. What is the smallest power-of-two register count that meets this target?
A. m = 2^12 = 4,096
B. m = 2^14 = 16,384
C. m = 2^15 = 32,768
D. m = 2^16 = 65,536

*Answer:* D. m = 2^16 = 65,536. Solve 1.04/sqrt(m) = 0.005: m = (1.04/0.005)^2 = 43,264. 2^15 gives 1.04/181 = 0.57%, which is not enough. 2^16 gives 0.41%. At 6 bits per register, that is 48 KB.

**Quiz:** Why does HyperLogLog combine registers with a harmonic mean instead of an arithmetic mean of 2^M[j]?
A. The harmonic mean is faster to compute
B. Register values are mostly overshoots by rare patterns, and small values dominate the harmonic mean, so a few huge registers barely move it
C. The arithmetic mean would underestimate
D. The harmonic mean makes the sketch mergeable

*Answer:* B. Register values are mostly overshoots by rare patterns, and small values dominate the harmonic mean, so a few huge registers barely move it. A single register with a rare pattern contributes 2^10 or more to an arithmetic mean. That mean then overshoots badly (958 instead of about 200 in the lesson's example). In the harmonic mean, the register contributes 2^-10 to the sum of reciprocals, which is nearly nothing. Mergeability comes from the max per register, not from the estimator.

## Lesson 10: HyperLogLog in production: HLL++, sparse mode and merging

Google's data systems estimate distinct counts over huge data sets every day. The HLL++ paper (Stefan Heule, Marc Nunkesser and Alexander Hall, 2013) reports a memory problem. Historically, some PowerDrill queries could not be computed, because they exceeded available memory. The paper keeps the HyperLogLog idea and engineers three changes.

1. **64-bit hash**: cardinalities beyond $10^9$ need no large-range correction. A register grows by one bit to 6, so the dense sketch is $6 \cdot 2^p$ bits.
2. **Empirical bias correction**: for small cardinalities, the raw estimate is biased upward. The authors measured the bias at each precision by simulation and store it in tables. For estimates below $5m$, they subtract the bias by nearest-neighbor interpolation. Below a per-precision threshold, they use linear counting.
3. **Sparse representation**: while few registers are nonzero, store only (index, $\rho$) pairs. Switch to the dense array when the list would exceed $6m$ bits.

The sparse mode is also more precise. The sparse mode computes pairs at a higher precision, $p' = 25$. Each pair packs the 25-bit index, a 6-bit $\rho$ and a flag bit into one 32-bit integer. The pairs sit in a sorted, difference-encoded list. So small sets get much more accurate counts in little memory. When the sketch turns dense, the sketch converts each pair down to precision $p$.

Redis follows a similar path. Its `hyperloglog.c` uses $p = 14$: 16,384 registers of 6 bits, which take 12,288 bytes when dense. Redis uses a 64-bit MurmurHash64A and documents a standard error of 0.81% ($1.04/\sqrt{16384}$). Small sketches use a run-length sparse encoding until they exceed `hll_sparse_max_bytes`. The current source estimates from a histogram of register values with Otmar Ertl's estimator (arXiv 1702.01284), not with the original corrections.

**Animation: Redis HyperLogLog: average bytes used, sparse versus dense**
1. From the table in Redis's hyperloglog.c (100 samples per cardinality): 267 bytes at 100 items, 1,882 at 1,000, 3,480 at 2,000. The dense form is always 12,288 bytes.

**Merging** is the property that makes HyperLogLog the default distinct counter in databases. The register-wise maximum of two sketches is exactly the sketch you would get if you streamed both inputs into one. The reason: each register is a maximum over the items routed to it. So the merged sketch estimates $|A \cup B|$ with the usual error, and it counts items present in both sets once.

So sketches are composable. Keep one per shard, per hour or per day, store them, and merge any combination later. BigQuery exposes these operations as `HLL_COUNT.INIT`, `HLL_COUNT.MERGE` and `HLL_COUNT.EXTRACT`, with precision from 10 to 24 (default 15). Trino's `approx_distinct` documents a default standard error of 2.3%. A second argument adjusts that error.

**Animation: Merging per-shard sketches into a global distinct count**
1. Each shard keeps a 12 KB sketch of its own users and ships it, not the user list, to an aggregator.
2. The aggregator takes the maximum of each register across the three sketches. A user seen by all three shards set the same register to the same value in each, so they count once.
3. The merged sketch answers distinct users across all shards with the same 0.81% standard error, and it can be stored and merged again with tomorrow's.

> **warn:** Never add daily distinct counts to get a weekly distinct count. A user active on five days would count five times in the sum. Merge the daily sketches and estimate once. Merging requires the same precision and the same hash function and seed on every side.

Intersections are where HyperLogLog gets dangerous. No register-wise operation gives $A \cap B$, so people use inclusion and exclusion: $|A \cap B| = |A| + |B| - |A \cup B|$. Every term carries an error proportional to its own size. The result is a small difference of large numbers.

We tested inclusion and exclusion with $p = 14$ sketches. $A$ and $B$ each hold 1 million users and share 10,000, so the union is 1,990,000. Here are five runs with different hash seeds:

**Animation: Inclusion-exclusion intersection estimates, true value 10,000**
1. Union estimates were within 0.7% in all five runs, but the intersection estimates were 10,515, 5,810, 14,400, 4,395 and 10,442: errors from -56% to +44%.

The arithmetic explains the spread. Each estimate's error is proportional to its own size: 0.81% of a union of about 2 million is about 16,000 users. The errors of $A$, $B$ and the union are correlated and partly cancel. But what remains is still of the same order as the 10,000 overlap that we want to measure. Inclusion and exclusion is usable only when the overlap is a large fraction of the union.

For small overlaps, keep exact sets for the smaller side. Or use a sketch built for set operations, such as the theta sketches in Apache DataSketches. Theta sketches support intersections and differences directly. But their error still grows as the overlap shrinks relative to the union.

**Quiz:** A product dashboard stores one HyperLogLog per day of active users. A manager wants weekly active users. What is correct?
A. Sum the seven daily estimates
B. Average the seven daily estimates and multiply by 7
C. Merge the seven sketches with a register-wise max and estimate once
D. Take the largest daily estimate

*Answer:* C. Merge the seven sketches with a register-wise max and estimate once. Users active on several days appear in several daily sketches. The register-wise max gives the sketch of the union, so each user counts once, with the normal standard error. A sum overcounts repeat users, and the largest day undercounts.

**Quiz:** Two HyperLogLogs with p = 14 estimate |A| = 5,000,000 and |B| = 4,000,000. Inclusion-exclusion with the merged sketch gives |A and B| = 30,000. How much should you trust that number?
A. Very much: it is within 0.81%
B. It is exact, because merging is exact
C. It is always an underestimate
D. Not much: the error on the 9-million-scale terms is tens of thousands, comparable to the result itself

*Answer:* D. Not much: the error on the 9-million-scale terms is tens of thousands, comparable to the result itself. Each estimate carries about 0.81% error relative to its own size. For sets in the millions, that is tens of thousands of users. The intersection is the small difference of these large noisy numbers, so its error is of the same order as 30,000. The lesson's experiment saw errors up to 56% in a milder case.

## Lesson 11: Count-Min sketch: the error guarantee and how to size it

The **Count-Min sketch** (Graham Cormode and Muthukrishnan, 2004) estimates how often each key occurs. It has $d$ rows of $w$ counters, with one hash per row. An update adds to one counter in each row. A query returns the **minimum** of the key's $d$ counters, because collisions only inflate counters. The course *Consistent hashing and hot-key mitigation* uses the sketch to find hot keys, but you do not need that course here.

This lesson answers two questions: how wrong can the minimum be, and how do you pick $w$ and $d$?

**Animation: A 3 x 8 Count-Min sketch after 40 events**
1. 40 events over 10 keys: a 12 times, b 8, c 6, d 4, e 3, f and g 2 each, h, i, j once. Each row uses its own hash, so the same key lands in different columns.
2. Query a (true 12): its counters read 24, 20 and 19 because b, d and e share them in different rows. The minimum, 19, overestimates by 7.
3. Query e (true 3): counters 5, 4 and 19. Row 3 is ruined by a and d, but the minimum, 4, is only 1 too high. One clean row is enough.
4. Query i (true 1): i and j hash to the same column in all three rows, so both read 2. Keys that collide in every row cannot be told apart.

Write $N$ for the total of all counts (here 40 events) and $a_x$ for key $x$'s true count. Cormode and Muthukrishnan prove two facts about the estimate $\hat a_x$, if the sketch has the dimensions below:

- The estimate is never below $a_x$.
- With probability at least $1 - \delta$, the estimate is at most $a_x + \varepsilon N$.

$$
a_x \le \hat a_x \le a_x + \varepsilon N \ \text{ with probability} \ge 1 - \delta, \qquad w = \left\lceil \frac{e}{\varepsilon} \right\rceil, \quad d = \left\lceil \ln \frac{1}{\delta} \right\rceil
$$
*The Count-Min point-query guarantee (Theorem 1 of the paper). Width controls the size of the error. Depth controls how often the error goes above that size.*

The proof is short. Fix one row. The extra amount in $x$'s counter is the total count of other keys that hash to the same column. Each other key lands there with probability $1/w = \varepsilon/e$. By linearity of expectation, the expected extra is at most $\varepsilon N/e$.

**Markov's inequality** says a nonnegative random variable exceeds $c$ times its mean with probability at most $1/c$. With $c = e$, the chance that this row's extra exceeds $\varepsilon N$ is at most $1/e$. The minimum fails only if *all* $d$ rows exceed $\varepsilon N$. Rows use independent hash functions, so the chance of that failure is at most $e^{-d} \le \delta$. The paper notes that the hash functions only need to be pairwise independent. The paper also notes that $e$ is the base that minimizes total space $w \cdot d$.

Check the bound on the example. $w = 8$ means $\varepsilon = e/8 \approx 0.34$, so the bound is $0.34 \times 40 \approx 13.6$. The bound holds with probability at least $1 - e^{-3}$, about 95%, per query. The worst observed error was 7, for key $a$. The bound is loose for most keys, and here it is true for all of them.

**Animation: Count-Min memory for common (epsilon, delta) choices, 4-byte counters**
1. (1%, 1%): 272 x 5 = 1,360 counters, 5.4 KB. (0.1%, 1%): 2,719 x 5 = 13,595 counters, 54.4 KB.
2. Cutting delta 10x adds only 2 rows (76.1 KB), but cutting epsilon 10x multiplies the width by 10 (543.7 KB). Error size is expensive; error probability is cheap.

> **warn:** The error is $\varepsilon N$, a fraction of the *whole stream*, not of the key's own count. With 10 million events and $\varepsilon = 0.001$, any estimate may be up to 10,000 too high. So a key reported at 3,000 may never have occurred. Redis's Count-Min docs say the same: ignore results below a threshold that the error rate sets, and often treat them as zero. The sketch is for heavy keys.

**Animation: Additive error bound versus sketch width**
1. The bound e N / w for a stream of 10 million events. Width 2,719 gives 10,000; width 27,183 gives 1,000.
2. The same widths on a stream of 100 million events: the bound grows tenfold. The sketch's absolute error grows with traffic, so size it for the busiest window.

Each update costs $d$ hashes and $d$ counter increments. Kirsch and Mitzenmacher's double hashing from lesson 2 applies here too.

You can also *decrement* counts. For example, Redis's `CMS.INCRBY` accepts negative increments. The guarantee above still holds as long as every true count stays nonnegative. If true counts can go negative, the minimum is no longer safe. The paper says a similar result holds for that general case, and it leaves the details to its full version.

**Quiz:** A sketch has w = 2,719 and d = 5 (epsilon about 0.001, delta about 0.01). After 1 million events, key x's estimate is 1,200. What can you conclude?
A. x occurred exactly 1,200 times
B. x occurred at least 1,200 times
C. Nothing, because the estimate could be off in either direction
D. x occurred at most 1,200 times, and with probability at least 99% at least about 200 times

*Answer:* D. x occurred at most 1,200 times, and with probability at least 99% at least about 200 times. Count-Min never underestimates, so the true count is at most 1,200. The guarantee bounds the overestimate: at most epsilon N = 0.001 x 1,000,000 = 1,000, with probability at least 1 - delta. So, with that probability, the true count is at least about 200.

**Quiz:** You want to halve the error bound of a Count-Min sketch on the same stream. What change does that take?
A. Double the depth d
B. Double the width w
C. Add one row
D. Use a 64-bit hash

*Answer:* B. Double the width w. The bound is epsilon N with epsilon = e/w, so doubling w halves the bound. Depth only changes the probability that the error goes above the bound. Each extra row multiplies that probability by about 1/e.

## Lesson 12: Better frequency estimates: conservative update, Count sketch, top-k

In the last lesson, key $a$'s three counters read 24, 20 and 19. Suppose $a$ occurs once more. Plain Count-Min adds 1 to all three: 25, 21, 20. But the estimate depends only on the minimum, and the true count is at most 19 + 1 = 20. Raising the other two counters above 20 only adds error for the keys that share them.

**Conservative update** raises the smallest counter by the increment. It raises each other counter only up to that new value. Cristian Estan and George Varghese (2002) described the method for counter-based traffic filters. No counter ever drops below a true count, so estimates still never underestimate. But the estimates grow much more slowly.

**Animation: One more occurrence of key a: plain versus conservative update**
1. Key a's three counters before the update: 24, 20, 19. Its estimate is 19.
2. Plain Count-Min adds 1 everywhere: 25, 21, 20. Keys sharing the first two counters see their estimates rise for no reason.
3. Conservative update: the minimum becomes 20, and the others are raised only to max(old, 20). Counters 24 and 20 stay unchanged; only the third moves.

Conservative update has a price: a conservative sketch is no longer **linear**. Plain Count-Min counters are sums over keys. So you can add two sketches with the same hashes counter by counter (to merge them), or subtract them (to compare two time windows). Conservative counters depend on update order. So the sum of two conservative sketches is not the sketch of the combined stream. Decrements also break: the increments that conservative update skipped are unknown, so a subtraction can push a counter below a true count.

The **Count sketch** (Moses Charikar, Kevin Chen and Martin Farach-Colton, 2002) takes another route. Each row has a second hash $s_j(x) \in \{+1, -1\}$, and an update adds $s_j(x)$ instead of 1. To estimate a count, multiply each counter by the key's sign and take the **median** over rows. Other keys in the same counter add with random signs, so on average their amounts cancel. As a result, each row's estimate is unbiased: on average, it equals the true count.

The paper takes the median and not the mean for a reason. Collisions with very frequent items still spoil some rows, and the median ignores a few spoiled rows. Count sketch errors go both ways. The sketch stays linear: you can add and subtract two sketches with the same hashes. Negative updates are fine too.

The Count sketch guarantee has a different shape. Its error is at most $\varepsilon$ times the square root of the sum of squared counts. Its width is on the order of $1/\varepsilon^2$. Count-Min's error is $\varepsilon N$, with width $e/\varepsilon$. Which bound is smaller depends on the spread of the counts.

$$
\hat a_x = \operatorname{median}_{j = 1..d} \; s_j(x) \cdot C\big[j, h_j(x)\big]
$$
*Count sketch estimate. The paper pairs the estimate with a heap of the current top-k candidates to find frequent items.*

```
import hashlib, random, statistics
from collections import Counter

def h64(s, seed):
    d = hashlib.blake2b(s.encode(), digest_size=8, salt=seed.to_bytes(16, "little"))
    return int.from_bytes(d.digest(), "little")

W, D, KEYS, N = 272, 4, 10_000, 100_000
rng = random.Random(0)
weights = [1 / (r + 1) ** 1.1 for r in range(KEYS)]           # Zipf-like skew
stream = [f"k{i}" for i in rng.choices(range(KEYS), weights, k=N)]
true = Counter(stream)
cols = {k: [h64(k, r) % W for r in range(D)] for k in true}
sign = {k: [1 if h64(k, 100 + r) & 1 else -1 for r in range(D)] for k in true}

cms = [[0] * W for _ in range(D)]
cu = [[0] * W for _ in range(D)]
cs = [[0] * W for _ in range(D)]
for k in stream:
    c, s = cols[k], sign[k]
    low = min(cu[r][c[r]] for r in range(D))
    for r in range(D):
        cms[r][c[r]] += 1
        cu[r][c[r]] = max(cu[r][c[r]], low + 1)   # conservative update
        cs[r][c[r]] += s[r]

def est(k):
    c, s = cols[k], sign[k]
    return (min(cms[r][c[r]] for r in range(D)),
            min(cu[r][c[r]] for r in range(D)),
            statistics.median(cs[r][c[r]] * s[r] for r in range(D)))

top = [k for k, _ in true.most_common(10)]
tail = [k for k, v in true.items() if v <= 5][:2000]
for name, keys in (("top 10", top), ("keys seen <= 5 times", tail)):
    errs = list(zip(*[[e - true[k] for e in est(k)] for k in keys]))
    print(name, " ".join(f"{lbl}: mean abs err {statistics.mean(map(abs, e)):.1f}"
                         for lbl, e in zip(("CMS", "CMS-CU", "CountSketch"), errs)))
print("bound e/W * N =", round(2.71828 / W * N))
```
*Output: top 10 CMS: mean abs err 97.7 CMS-CU: mean abs err 0.0 CountSketch: mean abs err 33.0 / keys seen <= 5 times CMS: mean abs err 92.8 CMS-CU: mean abs err 55.4 CountSketch: mean abs err 49.7 / bound e/W * N = 999*

**Animation: Mean absolute error, skewed stream (100,000 events, 272 x 4 counters)**
1. Top 10 keys (true counts 1,195 to 15,280): plain CMS is off by about 98, conservative update by 0, Count sketch by 33.
2. Rare keys (seen at most 5 times): every method is off by 50 to 93, far more than the keys' own counts. Errors are small relative to N, not relative to rare keys.

The run has 7,424 distinct keys, and the hottest key occurs 15,280 times. Plain Count-Min adds about the same collision mass (around 95) to every key, well under its bound of 999. Conservative update gives the heavy keys nearly exact counts. The reason: their own traffic dominates their counters, so other keys rarely need to raise the minimum.

Count sketch estimates have no bias, but their errors go both ways. On rare keys, the error of every method exceeds the true count. Frequency sketches find heavy hitters; they do not measure the tail.

A sketch alone cannot report the **heavy hitters**: the top-k keys, or all keys above a fraction of $N$. The sketch answers "how often is $x$?" but cannot list the keys. The Count sketch paper keeps a heap of the $k$ keys with the highest estimates, and updates the heap as items arrive. The same method works with Count-Min. The course *Consistent hashing and hot-key mitigation* covers Space-Saving, which keeps a ranked top list directly.

You may want "hot recently" and not "hot since boot". For that, reset or halve the counters periodically. The course *Buffer pools and page eviction: CLOCK, LRU-K, 2Q, ARC and S3-FIFO* shows TinyLFU doing exactly that inside a cache admission policy.

> **tip:** Which variant to use:
> 
> - **Plain Count-Min**: counts never go negative, and you need to merge or subtract sketches.
> - **Conservative update**: one sketch, increments only, and the best accuracy for heavy keys.
> - **Count sketch**: you need deletions or negative updates, or unbiased estimates, and you can accept two-sided error.

**Quiz:** Each of 20 servers keeps a conservative-update Count-Min sketch with identical hashes and dimensions. You add the 20 sketches counter by counter. What is wrong?
A. Nothing; adding sketches is always valid
B. Conservative counters depend on update order. The sum is not the sketch of the combined stream, and its error guarantee does not carry over
C. The sum would underestimate every key
D. You cannot add sketches that have identical hashes

*Answer:* B. Conservative counters depend on update order. The sum is not the sketch of the combined stream, and its error guarantee does not carry over. Plain Count-Min counters are sums over keys, so adding sketches equals sketching the combined stream. Conservative update skips increments based on the current minimum. That minimum depends on each server's history, so the per-server counters are not additive. Use plain Count-Min (or Count sketch) when you need to merge.

**Quiz:** A Count sketch returns -3 for a key that was never seen. Is the sketch broken?
A. No; Count sketch errors go both ways, so a small negative estimate for a rare or absent key is normal, and clamping it to 0 is reasonable
B. Yes; counts can never be negative
C. Yes; the median should have removed all collisions
D. No; negative values mean someone deleted the key

*Answer:* A. No; Count sketch errors go both ways, so a small negative estimate for a rare or absent key is normal, and clamping it to 0 is reasonable. Other keys in the same counters contribute with random signs. Their contributions cancel on average but not exactly. So a never-seen key can read slightly negative or positive. Unbiased estimates are the upside; two-sided error is the price.

## Lesson 13: Choosing and operating sketches in real systems

The right structure depends on the question you ask and the guarantees you need. The decision is usually quick if you ask four things in order:

1. What is the question?
2. Does the data change?
3. Which error can the application absorb?
4. Will you combine sketches from different places?

**Animation: Choosing a probabilistic structure**
1. First, the question: membership, distinct count or frequency. Each leads to a different family.
2. Membership: a fixed key set means a static filter (xor, binary fuse, ribbon). Keys that arrive over time need Bloom; deletes point to cuckoo (or counting Bloom).
3. Distinct counts: HyperLogLog, with sketches kept per shard or per time window and merged. Frequency: Count-Min with a heap for top-k, Count sketch when updates can be negative.

Then size the structure from the guarantee, not from a default.

- **Filters**: size from the largest $n$ the filter will hold and the false positive rate $p$. Bloom needs $1.44 \log_2(1/p)$ bits per key, cuckoo about $(\log_2(1/p) + 3)/0.955$, xor $1.23 \log_2(1/p)$.
- **HyperLogLog**: size from the standard error $\sigma$: $m = (1.04/\sigma)^2$ registers, rounded up to a power of two.
- **Count-Min**: size from $\varepsilon$ and $\delta$: $w = \lceil e/\varepsilon \rceil$, $d = \lceil \ln(1/\delta) \rceil$. Remember that the error is $\varepsilon N$ for the busiest window.

Write the chosen parameters next to the code, with the assumption about $n$ or $N$ that they rely on. When that assumption breaks, the sketch does not crash. It silently gets worse.

Here are the failure modes from this course, as a checklist:

1. **Overfilling** a fixed-size filter: monitor the fraction of set bits or the item count, and rebuild or stack (lessons 4 and 5).
2. **Mismatched parameters on merge**: different seeds, sizes, $k$ or precision silently produce garbage or false negatives (lesson 2).
3. **Too few hash bits**: 32-bit hashes collide at millions of keys (lesson 2).
4. **Adversarial inputs**: attackers who know the hash and seed can aim at counters or manufacture false positives. Use a secret seed when inputs are hostile (lesson 2).
5. **Deleting what was never inserted** in counting Bloom and cuckoo filters (lessons 5 and 6).
6. **Questions the sketch cannot answer well**: HyperLogLog intersections, Count-Min counts for rare keys (lessons 10 and 12).

> **warn:** A sketch that you serialize to disk or send over the network is a format. The hash function, seed, sizes and encoding version all have to match the reader. RocksDB's Bloom filter changed format (format_version 5) to fix accuracy problems. Readers use whatever format the writer used for each file. Version your sketches.

Where these structures already run, and where to read more:

- Per-file Bloom and Ribbon filters in LSM-tree storage engines: *B-trees vs LSM-trees and compaction*.
- Bloom filters inside Parquet files: *Columnar storage and vectorized execution*.
- Count-Min with periodic halving for cache admission (TinyLFU in Caffeine): *Buffer pools and page eviction: CLOCK, LRU-K, 2Q, ARC and S3-FIFO*.
- Learned Bloom filters that put a model in front of a filter: *Learned indexes: replacing B-tree search with a fitted model*.
- Newer distinct counters with HyperLogLog's mergeability and less memory: UltraLogLog (28% less space for the same information) and ExaLogLog (43% less at the same error), both by Otmar Ertl.
- Quantile sketches for latency percentiles: *Observability: metrics, traces, dashboards and SLOs*.
- Since Redis 8, Redis ships Bloom, cuckoo, Count-Min and HyperLogLog as built-in types. BigQuery and Trino expose HyperLogLog through SQL functions.

> **key:** Every sketch is a contract with three parts:
> 
> - a question it answers;
> - an error with a direction and a size;
> - assumptions (hash quality, capacity, matching parameters) under which the error bound holds.
> 
> Check all three before you trust a number.

**Quiz:** An API gateway must reject replayed request IDs within the last hour. To keep memory bounded, the gateway must remove IDs older than an hour. A rare wrongful rejection is acceptable. Which structure fits best?
A. One Bloom filter per 10 minutes; query all, drop the oldest
B. A HyperLogLog of request IDs
C. A Count-Min sketch of request IDs
D. A cuckoo filter, inserting each ID and deleting it after an hour

*Answer:* A. One Bloom filter per 10 minutes; query all, drop the oldest. Time slices keep memory bounded: each filter holds 10 minutes of IDs. Dropping the oldest filter drops all its IDs at once, up to 10 minutes late. A cuckoo filter can delete. But to delete each ID after an hour, you need a time-sorted list of every ID (or its fingerprint and bucket). That list costs about as much memory as the filter. HyperLogLog counts distinct IDs, Count-Min estimates frequencies, and neither answers "was this exact ID seen?"

**Quiz:** A storage engine writes immutable files of a few million keys each and keeps a filter per file in RAM. Filters already use 10% of memory, while CPU is mostly idle. Which change saves the most memory at the same false positive rate?
A. Switch to a counting Bloom filter
B. Switch to a static filter such as Ribbon or binary fuse, and build it when you write the file
C. Increase k in the Bloom filters
D. Switch to a scalable Bloom filter

*Answer:* B. Switch to a static filter such as Ribbon or binary fuse, and build it when you write the file. Each file's key set is final once the engine writes the file, which is exactly the case for static filters. RocksDB reports that its Ribbon filter matches the Bloom filter's 1% rate in about 7 bits per key instead of about 10. The cost is CPU time to build the filters, and this system can spare that CPU. Counting and scalable Bloom filters use more memory, not less.

**Quiz:** Each of 200 tenants has hourly HyperLogLogs of active users. A new service starts writing sketches with p = 12. The old sketches use p = 14, and both use the same seed. A query merges a month of sketches. What should happen?
A. Convert the p = 14 sketches down to p = 12 (or reject the mix) before merging, because registers must refer to the same buckets
B. Merge as usual; the register-wise max works across precisions
C. Sum the estimates instead of merging
D. Use inclusion-exclusion between old and new sketches

*Answer:* A. Convert the p = 14 sketches down to p = 12 (or reject the mix) before merging, because registers must refer to the same buckets. A register index means different hash prefixes at different precisions. So a naive register-wise max mixes unrelated buckets. Either convert to a common precision first, or refuse to merge. Lowering p works. The p = 12 index is the first 12 bits of the p = 14 index, and the 2 dropped bits fold into each rho. Summing overcounts users active in many hours.

## Sources

- [Broder and Mitzenmacher: Network Applications of Bloom Filters, A Survey](https://www.eecs.harvard.edu/~michaelm/postscripts/im2005b.pdf)
- [Kirsch and Mitzenmacher: Less Hashing, Same Performance, Building a Better Bloom Filter](https://www.eecs.harvard.edu/~michaelm/postscripts/rsa2008.pdf)
- [RocksDB wiki: RocksDB Bloom Filter (cache-local filters, format_version 5, Ribbon)](https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter)
- [Redis docs: Bloom filter (sizing formulas, scaling with EXPANSION)](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)
- [Fan, Andersen, Kaminsky, Mitzenmacher: Cuckoo Filter, Practically Better Than Bloom (CoNEXT 2014)](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf)
- [Redis docs: Cuckoo filter](https://redis.io/docs/latest/develop/data-types/probabilistic/cuckoo-filter/)
- [Graf and Lemire: Xor Filters, Faster and Smaller Than Bloom and Cuckoo Filters](https://arxiv.org/abs/1912.08258)
- [Graf and Lemire: Binary Fuse Filters, Fast and Smaller Than Xor Filters](https://arxiv.org/abs/2201.01174)
- [Dillinger and Walzer: Ribbon filter, practically smaller than Bloom and Xor](https://arxiv.org/abs/2103.02515)
- [Flajolet and Martin: Probabilistic Counting Algorithms for Data Base Applications (1985)](https://algo.inria.fr/flajolet/Publications/FlMa85.pdf)
- [Flajolet, Fusy, Gandouet, Meunier: HyperLogLog, the analysis of a near-optimal cardinality estimation algorithm](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf)
- [Heule, Nunkesser, Hall: HyperLogLog in Practice (HLL++)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/40671.pdf)
- [Ertl: New cardinality estimation algorithms for HyperLogLog sketches](https://arxiv.org/abs/1702.01284)
- [Redis source: hyperloglog.c](https://github.com/redis/redis/blob/unstable/src/hyperloglog.c)
- [Redis docs: HyperLogLog](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/)
- [BigQuery docs: HyperLogLog++ functions](https://cloud.google.com/bigquery/docs/reference/standard-sql/hll_functions)
- [Trino docs: aggregate functions (approx_distinct)](https://trino.io/docs/current/functions/aggregate.html)
- [Cormode and Muthukrishnan: An Improved Data Stream Summary, the Count-Min Sketch](https://dsf.berkeley.edu/cs286/papers/countmin-latin2004.pdf)
- [Redis docs: Count-min sketch](https://redis.io/docs/latest/develop/data-types/probabilistic/count-min-sketch/)
- [Charikar, Chen, Farach-Colton: Finding Frequent Items in Data Streams (Count sketch)](https://www.cs.princeton.edu/courses/archive/spring04/cos598B/bib/CharikarCF.pdf)
- [Estan and Varghese: New Directions in Traffic Measurement and Accounting (conservative update)](https://conferences.sigcomm.org/sigcomm/2002/papers/traffmeas.pdf)
- [Bender et al.: Don't Thrash, How to Cache Your Hash on Flash (quotient filter)](https://arxiv.org/abs/1208.0290)
- [Apache DataSketches: Theta sketches (set intersections and differences)](https://datasketches.apache.org/docs/Theta/ThetaSketches.html)
- [Ertl: UltraLogLog, a practical and more space-efficient alternative to HyperLogLog](https://arxiv.org/abs/2308.16862)
