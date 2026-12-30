# Hash table internals: hashing, open addressing, Robin Hood, Swiss

How hash tables really work: hash quality and reduction, chaining, linear probing and its clusters, deletion, Robin Hood hashing, Swiss table metadata probing, growth, and hash flooding, with a measured lab.

Performance · Core · 13 lessons · about 150 minutes · https://devdump.katkode.com/courses/hash-table-internals

Why it matters: The most used data structure in production code; load factor, probing and hash quality decide its speed and its worst case.

Prerequisites: [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md)

## What you will learn

- Explain why a weak hash plus a power-of-two mask piles keys into a few slots, and pick a fix
- Compute expected probes for linear probing from the load factor and explain primary clustering
- Delete from an open-addressed table correctly with tombstones or backward shift
- Trace Robin Hood insertion, early-exit lookup and backward-shift deletion on a small table
- Explain how Swiss tables use control bytes, 7-bit tags and SIMD to filter 16 slots per probe
- Estimate the amortized and worst-case cost of growth, and choose incremental schemes when needed
- Recognize hash flooding and defend with keyed hashes, bounded buckets and input limits

## Lesson 1: From a key to a slot: what a hash table actually does

Say a server keeps a session record for every logged-in user, keyed by username. Kept in a plain list, finding one user means comparing against every entry: a million users, up to a million comparisons. A sorted array cuts that to about 20 comparisons with binary search, but every insert has to shift entries to keep the order.

A **hash table** turns the key itself into an array position. A **hash function** computes an integer from the key's bytes (the **hash**), the table reduces that integer to a **slot** index in an array, and the lookup goes straight to that slot. If the key is in that slot, one comparison finds it, and even with collisions the average stays a small, constant number of comparisons, whether the table holds ten keys or ten million.

Here is the smallest real example. The table has 8 slots. The hash is FNV-1a, 64-bit (lesson 2 shows how it works: mix in each byte, multiply by a fixed prime), and the slot is the hash modulo 8. We computed the five hashes with a script:

- `cat`: hash ends in `...a327`, slot 7
- `dog`: slot 1
- `emu`: slot 6
- `fox`: slot 6
- `gnu`: slot 7

Five keys, eight slots, and already two keys want slot 6 and two want slot 7.

**Animation: Five words hashed into an 8-slot table**
1. An empty table of 8 slots. Each key's slot is FNV-1a(key) mod 8, computed by a script.
2. cat hashes to slot 7 and dog to slot 1. Each insert cost one hash and one array write.
3. emu hashes to slot 6, which is free.
4. fox also hashes to slot 6. Two different keys, one slot: a collision. Where fox goes is the subject of this course: a list hanging off the slot (lesson 3) or another slot of the same array (lesson 4).
5. gnu hashes to slot 7, where cat already sits: a second collision. With 5 keys in 8 slots, collisions are the normal case, not bad luck.

**Predict:** Throw 5 keys at 8 slots with a perfectly random hash. Guess the chance that no two keys share a slot.

*Answer:* Only about **20.5%**. The first key has 8 free choices out of 8, the second 7 of 8, then 6, 5 and 4 of 8: $\frac{8 \cdot 7 \cdot 6 \cdot 5 \cdot 4}{8^5} = \frac{6720}{32768} = 0.205$. So in about 79.5% of random cases at least two keys collide. This is the birthday paradox: collisions appear long before the table is full.

The **load factor** $\alpha = n/m$ is the number of stored keys $n$ divided by the number of slots $m$. The example has $\alpha = 5/8$. The birthday calculation generalizes to any table:

$$
P(\text{no collision}) = \prod_{i=0}^{n-1}\left(1 - \frac{i}{m}\right) \approx e^{-n(n-1)/(2m)}
$$
*Each new key must miss the i slots already taken. The exponential form comes from 1 - x being close to exp(-x) for small x.*

**Animation: Chance of at least one collision as keys arrive**
1. With 1,024 slots, 38 keys already give a 50% chance of a collision (exactly 0.501). The table is under 4% full.
2. Quadruple the slots to 4,096 and the 50% point only roughly doubles, because collisions grow with the number of key pairs, about n squared over 2.
3. With 64 slots a collision is nearly certain after 20 keys. No table size avoids collisions; designs differ in how cheaply they handle them.

So every hash table needs a collision strategy, and its speed comes from three costs:

1. **Computing the hash.** Hashing a long string key reads every byte of it.
2. **Probes**, the slots or list entries examined per operation. This depends on the load factor and on the collision strategy.
3. **Cache misses.** The *Cache hierarchy (L1/L2/L3) and cache lines* course showed that a load that misses every cache can cost hundreds of cycles. Two probes in the same cache line cost about one miss; two probes far apart can cost two.

The worst case is every key landing in one slot. Then each operation scans all colliding keys and the table behaves like a list (lesson 12 shows attackers doing this on purpose).

> **key:** A hash table is fast on average only under two conditions: the hash spreads keys evenly over the slots, and the load factor stays bounded because the table grows. Break either one and lookups degrade toward a linear scan.

> **warn:** "O(1)" hides constants. A lookup that misses the cache can cost more than dozens of comparisons on data already in cache, and hashing a 1 KB key reads 1 KB. Fast tables are designed around memory traffic, not just comparison counts.

**Quiz:** A table has 1,024 slots and 100 keys with a perfectly random hash. Roughly what is the chance that at least two keys share a slot?
A. About 10%, because 100 / 1,024 is about 0.1
B. About 50%
C. About 99%
D. 0%, because there are far more slots than keys

*Answer:* C. About 99%. The product over i of (1 - i/1024) for 100 keys is 0.0067, so the chance of at least one collision is 0.993. The number of pairs, 100 x 99 / 2 = 4,950, is what matters, not the 10% fill.

## Lesson 2: What makes a hash good: mixing bits and reducing to a slot

A table does two separate things with a key. The **hash function** maps the key to a fixed-size integer, usually 64 bits. The **reduction** maps that integer to a slot in $[0, m)$. Both steps can go wrong.

There is also a hard rule: equal keys must have equal hashes. cppreference states it for `std::unordered_map`: if two keys are equivalent, the hash function must return the same value for both. A key type that compares names case-insensitively but hashes the raw bytes breaks this, and the table will look for `Alice` in a different slot from where it stored `alice`.

**Reduction.** The obvious reduction is `hash mod m`. Most fast tables instead make $m$ a power of two and compute `hash & (m - 1)`, a single AND that keeps the low bits (Java's `HashMap` and Rust's hashbrown both do this). The catch is that only those low bits matter.

That is a problem for weak hashes. In libstdc++ (GCC's C++ library), `std::hash` for integers returns the integer itself, and CPython's own comments show `hash(i)` for small ints is just `i`. Take the keys 0, 16, 32, ..., 112, for example sizes or aligned addresses. Their low 3 bits are all zero, so in an 8-slot table every key lands in slot 0. CPython's source gives a larger version: the keys `i << 16` for 20,000 values of i all map to the same index in a table of size $2^{15}$.

**Animation: Eight multiples of 16 reduced to 8 slots, three ways**
1. Eight keys that are multiples of 16, as sizes, offsets or aligned pointers often are. All slot numbers below were computed by a script.
2. Identity hash plus a power-of-two mask: every key has low bits 000, so all eight land in slot 0. One slot holds 8 keys and 7 slots are empty.
3. Fibonacci hashing (multiply by 0x61C8864680B583EB, keep the top 3 bits) spreads them over 7 slots, with one collision.
4. A full mixer (MurmurHash3's fmix64, then the mask) puts the eight keys in eight different slots here. With random-looking hashes that is luck; on average you get the birthday rate of lesson 1.

Libraries fix the low-bits problem in five ways:

- **Prime bucket counts.** libstdc++'s default rehash policy picks "(usually) the smallest prime that keeps the load factor small enough". A prime modulus depends on all bits of the hash, at the cost of a division.
- **Cheap spreading.** Java's `HashMap.hash()` returns `h ^ (h >>> 16)`. Its comment explains: with power-of-two masking, "sets of hashes that vary only in bits above the current mask will always collide", so it XORs high bits into low ones.
- **Multiplicative (Fibonacci) hashing.** The Linux kernel's `hash_64` computes `val * GOLDEN_RATIO_64 >> (64 - bits)` with the constant `0x61C8864680B583EB`, derived from the golden ratio (Knuth vol. 3, section 6.4). Multiplication moves information only upward, so the kernel keeps the top bits.
- **A full mixing function** such as fmix64 or a keyed hash (lesson 12).
- **Multiply-high reduction.** The current Abseil source picks the probe start as the high 64 bits of the hash times the slot count: one multiply, any table size. It reads high bits, so the hash must still be well mixed.

```
M = (1 << 64) - 1
def fnv1a(data):                  # FNV-1a, 64-bit
    h = 0xcbf29ce484222325
    for byte in data:
        h ^= byte
        h = (h * 0x100000001b3) & M
    return h
def fmix64(k):                    # MurmurHash3 finalizer
    k ^= k >> 33; k = (k * 0xff51afd7ed558ccd) & M
    k ^= k >> 33; k = (k * 0xc4ceb9fe1a85ec53) & M
    return k ^ (k >> 33)
def fib(k, bits):                 # Linux hash_64: multiply, keep top bits
    return ((k * 0x61C8864680B583EB) & M) >> (64 - bits)
keys = [16 * i for i in range(8)]
print("identity & 7:", [k & 7 for k in keys])
print("fib, 3 bits: ", [fib(k, 3) for k in keys])
print("fmix64 & 7:  ", [fmix64(k) & 7 for k in keys])
print("fnv1a(b'cat') % 8 =", fnv1a(b"cat") % 8)

# Output:
# identity & 7: [0, 0, 0, 0, 0, 0, 0, 0]
# fib, 3 bits:  [0, 0, 1, 2, 3, 4, 5, 6]
# fmix64 & 7:   [0, 4, 5, 3, 6, 7, 1, 2]
# fnv1a(b'cat') % 8 = 7
```
*The three hashes from the figure, with constants from RFC 9923 (FNV), MurmurHash3.cpp and Linux include/linux/hash.h. The output is from running this file.*

The property that separates these functions is **avalanche**: flip one input bit and each output bit should flip with probability 1/2, so about 32 of 64 bits change. We measured it over 20,000 random 64-bit inputs, flipping one random bit each time:

- identity: 1.0 bit changes (only the flipped one)
- multiply by the golden-ratio constant: 16.0 bits
- FNV-1a over the 8 bytes: 25.6 bits
- fmix64: 32.0 bits

Multiplication carries changes only toward higher bits. Flipping input bit 63 changed only output bit 63, and flipping any bit in the top half of the input never changed the low 3 bits of the product (0 of 20,000 trials), while fmix64 changed them 87.3% of the time, close to the ideal 7/8.

**Animation: Output bits flipped by one input bit flip (ideal 32)**
1. Average output bits changed per single-bit input flip, measured over 20,000 random inputs. Only fmix64 reaches the ideal of 32 out of 64.

> **warn:** A weak hash plus a power-of-two mask is the classic trap: tests with random keys look fine, then real keys with patterns (aligned addresses, IDs that step by 1,000) pile into a few slots. Abseil's Swiss table notes say it is important to use a hash that distributes entropy across the entire bit space, an avalanche effect.

> **key:** A good table hash spreads every input bit into the bits the table actually uses. Either use a well-mixed hash, or reduce with something that reads all the bits (a prime modulus, or the top bits of a multiply), never raw low bits of a weak hash.

**Quiz:** A table uses multiplicative hashing but, by mistake, takes the LOW 3 bits of key x 0x61C8864680B583EB as the slot. The keys are all multiples of 8. What happens?
A. Every key lands in slot 0
B. Keys spread evenly, because the constant is odd and well chosen
C. Keys land only in even slots
D. It works, but only for keys below 2^32

*Answer:* A. Every key lands in slot 0. The low 3 bits of a product depend only on the low 3 bits of the factors. A multiple of 8 has low bits 000, so the product does too: every key gets slot 0. That is why multiplicative hashing keeps the top bits.

**Quiz:** A key class compares email addresses case-insensitively in its equality method but hashes the exact bytes. What goes wrong?
A. Nothing; the table always compares keys with equality anyway
B. Inserts fail with an exception
C. Only iteration order changes
D. A lookup for Bob@x.com usually misses the entry stored as bob@x.com, because it searches a different slot

*Answer:* D. A lookup for Bob@x.com usually misses the entry stored as bob@x.com, because it searches a different slot. The table only compares keys in the slots the hash points to. Equal keys with different hashes usually point to different slots, so the stored entry is never compared. Equal keys must produce equal hashes.

## Lesson 3: Separate chaining: every slot holds a list

The oldest answer to collisions is to let a slot hold more than one key. The Go team's history of hash tables traces this to an internal IBM memo by Hans Peter Luhn in 1953, which put items into buckets and used a linked list when a bucket was full. Today this is **separate chaining**: each slot, now called a **bucket**, holds a pointer to a linked list of nodes, and each node stores a key, its value and a pointer to the next node.

Insert hashes the key, then puts a new node at the head of that bucket's list. Lookup hashes the key and walks the list, comparing keys until a match or the end.

**Animation: Lesson 1's five words in a chained table**
1. Inserting cat, dog, emu, fox, gnu in that order, each new node going to the head of its list. fox went in after emu, so it is first in slot 6's list; gnu is first in slot 7's.
2. Lookup cat: hash to slot 7, load the bucket pointer, then the first node, gnu. Keys differ, so follow next.
3. Load the next node: cat matches. Three dependent loads (bucket, gnu, cat), and each node can sit anywhere in the heap, so each can be a separate cache miss.
4. Lookup owl hashes to slot 5, whose bucket is empty: absent after reading one pointer and comparing no keys.

With a uniform hash, a bucket holds on average $\alpha = n/m$ keys, so an unsuccessful lookup compares about $\alpha$ keys. A successful lookup finds its key after about $1 + \alpha/2$ nodes: on average about $\alpha$ other keys share its bucket and roughly half of them sit in front of it. The lab in lesson 13 measures 1.25, 1.37 and 1.45 nodes at $\alpha$ = 0.5, 0.75 and 0.9, matching this. Chaining has no full state: $\alpha$ can exceed 1 and lookups just get slower in proportion.

Bucket sizes follow a **Poisson distribution**: the chance that a bucket holds exactly $k$ keys is $e^{-\alpha}\alpha^k/k!$. Java's `HashMap` source prints this table for $\alpha$ = 0.5: 60.7% of bins empty, 30.3% with one node, 7.6% with two, and a bin of 8 has probability 0.00000006.

**Animation: Share of buckets holding k keys (Poisson)**
1. Load factor 0.5, the value Java's HashMap comment uses: most buckets are empty or hold one key.
2. Load factor 0.75, Java's default maximum: 47.2% empty, 35.4% one key, 13.3% two.
3. Load factor 1.0, the default maximum of std::unordered_map: 36.8% of buckets are empty while 6.1% hold three keys. Memory for empty buckets is paid either way.

Two widely used chained tables:

- **C++ `std::unordered_map`.** Its constructors set `max_load_factor()` to 1.0, and the container adds buckets when the load factor would exceed it. cppreference notes that references and pointers to keys or values are only invalidated by erasing that element, even when a rehash invalidates iterators. That promise basically requires each element to live in its own node that never moves.
- **Java `HashMap`.** Default capacity 16, default load factor 0.75, power-of-two table sizes. Adding to a bin that already has 8 nodes (`TREEIFY_THRESHOLD`) turns it into a red-black tree if the table has at least 64 bins; smaller tables resize instead. A tree bin that a resize splits down to 6 nodes or fewer becomes a list again.

Chaining's weakness is memory traffic, not probe counts. Every node is a separate heap allocation holding a key, a value, a next pointer and allocator overhead, plus an 8-byte bucket pointer per slot. Walking a chain is pointer chasing: the address of the next node is unknown until the current node arrives, so the CPU cannot overlap those loads. This is the dependent-load pattern measured in the *Cache hierarchy* course's pointer-chasing lab. Open addressing (next lesson) removes the pointers and keeps colliding keys in neighboring slots.

> **key:** Chaining is simple, tolerates high load factors, and gives elements stable addresses. It pays with one allocation per element and one dependent, possibly cache-missing load per node visited.

> **warn:** A chained table is not "full" at load factor 1. Its cost grows smoothly with the average chain length, which is why `std::unordered_map` can default to a maximum of 1.0 while open-addressed tables usually stop well below that.

**Quiz:** A chained table with a good hash runs at load factor 1.0. About what fraction of its buckets are empty?
A. 0%: with 1 key per bucket on average, every bucket is used
B. About 37%
C. About 50%
D. About 63%

*Answer:* B. About 37%. Bucket sizes follow Poisson(1), so P(0) = exp(-1) = 0.368. About as many buckets are empty as hold exactly one key, and the rest hold two or more.

**Quiz:** Why can't a standard library simply switch std::unordered_map to a flat open-addressed array to make it faster?
A. The C++ standard forbids hashing in arrays
B. Open addressing cannot store string keys
C. The standard promises that references to elements stay valid across rehashing, and a flat array moves elements when it grows
D. Flat arrays cannot support erase

*Answer:* C. The standard promises that references to elements stay valid across rehashing, and a flat array moves elements when it grows. Programs may hold pointers to values across inserts. Rehashing a flat array relocates every element, breaking those pointers. That is why Abseil offers both flat_hash_map and node_hash_map: the node version keeps pointer stability.

## Lesson 4: Linear probing: one flat array, walk to the next free slot

**Open addressing** stores every entry in the slot array itself. When a key's slot is taken, the table tries other slots in a fixed order, the **probe sequence**, until it finds the key or an empty slot. The Go blog credits Amdahl, McGraw and Samuel with first using it on the IBM 701 in 1954, and Wesley Peterson with publishing it in 1957.

The simplest probe sequence is **linear probing**: try the key's **home slot** $h$, then $h+1$, $h+2$ and so on, wrapping at the end. A lookup stops with success at the key, or with failure at the first empty slot, because an insert of that key would have stopped there too.

The worked example uses a 16-slot table and small integer keys, with home slot `fmix64(key) & 15` (computed by a script): 6 goes home to 3, 11 to 4, 4 to 5, 2 to 7, 5 to 5 and 17 to 6. We insert them in that order. The same table returns in lessons 5, 7 and 8.

**Animation: Linear probing in a 16-slot table**
1. Empty table. Homes: 6 to 3, 11 to 4, 4 to 5, 2 to 7, 5 to 5, 17 to 6.
2. 6, 11 and 4 find their homes 3, 4 and 5 empty: one probe each.
3. 2 goes home to slot 7. Slot 6 stays empty for now.
4. 5 has home 5, taken by 4. Probe slot 6: empty, so 5 lands one slot from home. Two probes.
5. 17 has home 6, now taken by 5, and slot 7 holds 2. It lands in slot 8 after three probes. It never collided with a key whose home is 6: it was pushed along by keys from 5 and 7.
6. Lookup 17 repeats the path: slot 6 (5, no), slot 7 (2, no), slot 8 (match). The six keys need 1+1+1+2+1+3 = 9 probes to find, 1.5 per key.
7. Lookup 9, which is absent, with home 5: it must probe 5, 6, 7, 8 and reach empty slot 9 before it can say no. Five probes, more than any successful lookup here.
8. Slots 3 to 8 form one run, a cluster. A new key with home 3 to 9 lands in slot 9, and one with home 2 joins at the left end: 8 of 16 homes make the run longer. Big clusters catch more keys.

That last scene is **primary clustering**: keys with different homes merge into one run, and a run of length $L$ grows on the next insert with probability about $(L+2)/m$ (keys hashing into it, onto the free slot after it, or onto the free slot before it). Long runs get longer, and every key behind them pays.

Knuth's analysis of linear probing, as stated in Sedgewick and Wayne's *Algorithms* (Proposition M), gives the average probes with a uniform hash at load factor $\alpha$:

$$
\text{hit} \approx \frac{1}{2}\left(1 + \frac{1}{1-\alpha}\right) \qquad \text{miss or insert} \approx \frac{1}{2}\left(1 + \frac{1}{(1-\alpha)^2}\right)
$$
*At 0.5: 1.5 and 2.5 probes. At 0.75: 2.5 and 8.5. At 0.9: 5.5 and 50.5. At 0.99: 50.5 and 5,000.5.*

**Animation: Expected probes for linear probing as the table fills**
1. Successful lookups stay cheap until about 0.8. A 65,536-slot simulation with random homes measured 1.50, 2.57 and 5.78 hit probes at 0.5, 0.75 and 0.9, close to the formula.
2. Misses and inserts cost about half of 1 plus 1/(1 - alpha) squared: 8.5 probes at 0.75, 50.5 at 0.9. The same simulation measured 2.53, 8.80 and 51.9. Misses are why linear-probing tables keep the load factor moderate.

Why use linear probing at all, then? Because its probes are neighbors in memory. With 16-byte slots, a 64-byte cache line holds 4 slots and a 128-byte line (Apple's M-series processors use 128-byte lines) holds 8, so the second and third probes are often in a line already loaded, and the hardware prefetcher handles sequential runs well. A chained table's second node is a fresh pointer to chase. Lesson 13 measures both.

> **warn:** Never run a linear-probing table near full. At load factor 0.99 the formula predicts about 5,000 probes per unsuccessful search. Every open-addressed table has a maximum load factor and grows before reaching it (lesson 11).

> **key:** Linear probing makes the common case fast, with neighboring probes in the same cache line, and the bad case bad: clusters merge, and misses cost about 1/(1 - alpha) squared over 2 probes.

**Quiz:** In the final table of the figure (slots 3 to 8 full, slot 9 empty), you insert a key whose home is 8. Where does it go, and what happens to the cluster?
A. Slot 8, replacing 17
B. Slot 0, after wrapping around
C. Slot 2, the closest empty slot before 8
D. Slot 9; the cluster grows to slots 3 to 9

*Answer:* D. Slot 9; the cluster grows to slots 3 to 9. Linear probing only moves forward: slot 8 is full, slot 9 is empty, so the key goes to 9 and the run becomes 3 to 9, seven slots long.

**Quiz:** Why does the miss cost of linear probing grow much faster with load factor than the hit cost?
A. A miss must run to the end of the cluster to reach an empty slot, while a hit stops partway on average
B. Misses hash the key twice
C. Misses always wrap around the whole table
D. Hits are cached by the CPU and misses are not

*Answer:* A. A miss must run to the end of the cluster to reach an empty slot, while a hit stops partway on average. A miss proves absence only at an empty slot, so it walks the rest of its cluster, and long clusters are where probes tend to start. A hit stops at its key, which on average lies partway along.

## Lesson 5: Deleting without breaking lookups: tombstones and backward shift

Deleting from a chained table just unlinks a node. In an open-addressed table, the obvious move, emptying the slot, silently breaks the table. A lookup stops at the first empty slot, so emptying a slot in the middle of a cluster cuts the path to every key that probed past it.

The figure uses lesson 4's final table: slots 3 to 8 hold 6, 11, 4, 5, 2 and 17, and key 5 sits in slot 6 because its home, slot 5, was taken by 4.

**Animation: Deleting key 4 from the linear-probing table**
1. Lesson 4's table. Key 5 (home 5) lives in slot 6, and key 17 (home 6) in slot 8.
2. Naive delete of 4: just empty slot 5.
3. Now look up 5. Its home, slot 5, is empty, so the lookup reports 5 as absent, although 5 sits one slot away. The table is corrupt.
4. Fix 1, a tombstone: mark slot 5 DEL instead of empty. A tombstone means "something was here, keep probing".
5. Lookup 5 passes the tombstone in slot 5 and finds 5 in slot 6. Two probes, correct.
6. Insert 12 (home 5). It must first prove 12 is absent by probing to the empty slot 9, then it may reuse the first tombstone it passed, slot 5.
7. Fix 2, backward shift, starting again from the original table. Delete 4 by emptying slot 5, then re-insert every key after it until the next empty slot. First 5 (home 5) moves back to slot 5.
8. Re-insert 2 (home 7): slot 7 is free after removing it, so it stays. Then re-insert 17 (home 6): slot 6 is now empty, so 17 moves two slots closer to home.
9. Slot 9 was already empty, so the work stops. No tombstone remains, and every key is at most as far from home as before: 5 and 17 got closer.

**Tombstones** are what most production tables use. CPython's dict calls them dummy entries (`DKIX_DUMMY`), and its source explains why they can never simply become unused again: the probe sequence would have no way to know they were once active. Abseil and Rust's hashbrown use a DELETED control byte (lesson 9).

Tombstones have a cost. They count as occupied for probing, so a table that sees constant inserts and deletes at a steady size slowly fills with them, and unsuccessful lookups, which must reach a truly empty slot, get longer. Tables therefore count tombstones toward the load and rebuild when live entries plus tombstones get too high. Abseil's erase also has a shortcut: if every 16-byte window of control bytes that covers the erased slot also holds an empty slot, no probe could ever have passed this slot while it was full, so it marks the slot empty instead of deleted.

**Backward shift** removes the need for tombstones in linear probing. The version in Sedgewick and Wayne's `LinearProbingHashST.delete` empties the slot, then removes and re-inserts every key in the rest of the cluster, stopping at the first empty slot:

```
// delete key and associated value
keys[i] = null;
vals[i] = null;

// rehash all keys in same cluster
i = (i + 1) % m;
while (keys[i] != null) {
    Key   keyToRehash = keys[i];
    Value valToRehash = vals[i];
    keys[i] = null;
    vals[i] = null;
    n--;
    put(keyToRehash, valToRehash);
    i = (i + 1) % m;
}
```
*From LinearProbingHashST.java (Sedgewick and Wayne, Algorithms, 4th edition). Keys past the next empty slot never probed through the deleted slot, so they need no change.*

> **key:** In open addressing, an empty slot means "stop searching". Deleting must not create one in the middle of a cluster: either leave a tombstone that lookups skip, or shift the rest of the cluster back so the gap closes.

> **warn:** Tombstones make delete cheap and lookups gradually slower. A workload that inserts and deletes all day at a constant size can end up with long unsuccessful searches unless the table rebuilds when tombstones pile up.

**Quiz:** A cache built on an open-addressed table with tombstones holds a steady 50,000 entries, but it inserts and deletes thousands per second. After a day, lookups of missing keys are several times slower, though the entry count never changed. What is the most likely cause?
A. The hash function degraded over time
B. Tombstones have filled most formerly empty slots, so unsuccessful searches run much longer before reaching an empty slot
C. The CPU cache was flushed
D. Deleted keys are still returned by lookups

*Answer:* B. Tombstones have filled most formerly empty slots, so unsuccessful searches run much longer before reaching an empty slot. Unsuccessful searches end only at a truly empty slot. Each delete turns a full slot into a tombstone, and inserts reuse only some of them, so empty slots disappear. Counting tombstones toward the load and rebuilding fixes it.

**Quiz:** During backward-shift deletion, why is it safe to stop at the first empty slot after the deleted one?
A. Because the table is sorted
B. Because empty slots are rare
C. Because a key beyond that empty slot reached its position without probing through the deleted slot, so removing the deleted key cannot affect its lookup
D. It is not safe; the whole table must be rehashed

*Answer:* C. Because a key beyond that empty slot reached its position without probing through the deleted slot, so removing the deleted key cannot affect its lookup. Linear probing never passes an empty slot, so every key stored past that empty slot has its home after it, and its probe path never crossed the deleted slot. Removing the deleted key cannot change how it is found, so the shift can stop there.

## Lesson 6: Beyond the next slot: quadratic probing, double hashing and CPython

Linear probing clusters because two keys that collide once then walk the same path. Other probe sequences jump instead, so keys from different homes stop sharing paths.

**Quadratic probing** visits offsets that grow with the step number $i$. A popular choice in power-of-two tables is the triangular numbers $i(i+1)/2$: offsets 0, 1, 3, 6, 10, ... Rust's hashbrown uses them for groups of slots, and its source states that, because the table size is a power of two, this visits every group exactly once. Plain squares $i^2$ do not: modulo 8 they only ever reach offsets 0, 1 and 4.

**Animation: Probe order in an 8-slot table, starting at slot 0**
1. Each row lists the slots visited at steps 0 to 7 (the column index is the step). Linear probing walks in order.
2. Triangular offsets 0, 1, 3, 6, 10, 15, 21, 28, taken mod 8, hit all 8 slots once each, in a scattered order.
3. Plain squares mod 8 only reach slots 0, 1 and 4. If those three are full, an insert loops forever even though 5 slots are free.
4. CPython's base recurrence j = 5j + 1 mod 8 also visits all 8 slots: 0, 1, 6, 7, 4, 5, 2, 3, the exact order printed in CPython's dictobject.c comments.

Quadratic probing still has **secondary clustering**: two keys with the same home follow the same sequence. **Double hashing** removes that by deriving the step size from a second hash of the key, so keys that share a home soon go separate ways (in a power-of-two table the step must be odd to reach every slot). The price is locality: every probe after the first is a jump to an unrelated cache line, while linear probing's next slot is usually in the line already loaded.

CPython's dict mixes both ideas, and its source explains why at length. Python's integer hashes are very regular (`hash(i)` is `i` for small ints), and taking the low bits is fast and collision-free for runs of consecutive ints. When collisions do happen, the probe uses:

```
perturb >>= 5;   // PERTURB_SHIFT
i = mask & (i*5 + perturb + 1);
```

`perturb` starts as the full hash, so on each step a few more high bits of the hash enter the index. Keys 16 and 48 both start at slot 0 of an 8-slot dict. Key 16's next slot is 1 (16 >> 5 is 0), while key 48's is 2 (48 >> 5 is 1). Once `perturb` reaches 0 the recurrence is plain $5j+1$, which visits every slot, so the probe always finds the empty slot the dict keeps. The comments say 5 was the best shift in Tim Peters' experiments, with 4 and 6 not significantly worse.

**Animation: CPython's compact dict: a small index table plus ordered entries**
1. A new dict with 8 index slots (-1 means unused) and room for 5 entries: USABLE_FRACTION(8) = 2 x 8 / 3, rounded down.
2. d[16] = ...: hash 16, slot 16 & 7 = 0. The entry (hash, key, value) is appended at entries[0], and indices[0] stores 0.
3. d[3] = ...: slot 3 is unused, so indices[3] = 1 points at the second entry.
4. d[48] = ...: slot 0 is taken. perturb = 48 >> 5 = 1, so the next slot is (0 x 5 + 1 + 1) & 7 = 2. indices[2] = 2.
5. Iterating walks dk_entries in order, 16, 3, 48, which is insertion order. The probing happens only in the one-byte index table.

That layout is the **compact dict**. `dk_indices` is the real hash table, holding small integers: int8 entries while the table has at most 128 slots, int16 up to $2^{15}$, then int32 and int64. `dk_entries` holds the entries in insertion order, sized to the usable two thirds: 24-byte (hash, key, value) entries in general, or, since Python 3.11, 16-byte (key, value) entries when every key is a str, because a str caches its own hash. Python's docs guarantee insertion order for dicts since 3.7.

The saving is computed from those sizes, for 24-byte entries such as the int keys above. With 8 slots, a classic table of 24-byte entries takes 192 bytes; the compact form takes 8 + 5 x 24 = 128. At 1,024 slots it is 24,576 bytes versus 1,024 x 2 + 682 x 24 = 18,416.

> **key:** A probe sequence trades clustering against locality. Linear probing keeps probes in one cache line but clusters; triangular, double-hash and CPython-style sequences spread keys out but jump around memory. In power-of-two tables, the sequence must provably reach every slot.

**Quiz:** A table of 16 slots probes home + $i^2$ (mod 16). Why is this a bug waiting to happen?
A. $i^2$ mod 16 reaches only a few offsets (0, 1, 4 and 9), so an insert can loop forever while free slots exist elsewhere
B. Squares are slow to compute
C. It visits slots in a different order on each run
D. It only works for prime keys

*Answer:* A. $i^2$ mod 16 reaches only a few offsets (0, 1, 4 and 9), so an insert can loop forever while free slots exist elsewhere. Modulo 16 the squares are 0, 1, 4, 9, 0, 9, 4, 1 and repeat. If the four reachable slots are full the insert never finds space. Triangular numbers i(i+1)/2 fix this for power-of-two sizes.

**Quiz:** In an 8-slot CPython dict, keys 16 and 48 both start at slot 0. What makes their second probes differ?
A. Python re-hashes the key with a second function
B. 48 is inserted into a separate table
C. Their entries are stored in different orders
D. The perturb value: 16 >> 5 is 0 but 48 >> 5 is 1, so 48's next index is one higher

*Answer:* D. The perturb value: 16 >> 5 is 0 but 48 >> 5 is 1, so 48's next index is one higher. The next index is (i x 5 + perturb + 1) & mask with perturb shifted right by 5. Key 16 goes to slot 1 and key 48 to slot 2. High hash bits that the mask ignored now separate the two keys.

## Lesson 7: Robin Hood hashing: the key farthest from home gets the slot

Look again at lesson 4's table. Key 17 ended up 2 slots from home, while 2 sat in its home slot right in 17's way. Nothing forced that unfairness; it is just the order the keys arrived in.

Call a key's distance from its home slot its **displacement**, or **probe sequence length** (PSL). Pedro Celis's 1986 thesis at the University of Waterloo, *Robin Hood Hashing*, introduced a simple change to the insert: while probing, if the key you are inserting is farther from its home than the key already in the slot, swap them, and keep inserting the evicted key. Taking slots from keys that are "rich" (close to home) to give to keys that are "poor" (far from home) gives the method its name. Celis's abstract says it dramatically reduces the variance of the number of probes per search.

**Animation: Lesson 4's six keys inserted Robin Hood style**
1. Same keys and order as lesson 4: 6, 11, 4 and 2 find their homes 3, 4, 5 and 7 empty. Every displacement is 0.
2. Insert 5 (home 5). Slot 5 holds 4 at displacement 0, and 5 is also at 0 there: no swap. Slot 6 is empty, so 5 lands at displacement 1.
3. Insert 17 (home 6). Slot 6 holds 5 at displacement 1, more than 17's 0: keep going. Slot 7 holds 2 at displacement 0, but 17 is already at 1. 2 is richer, so 17 takes slot 7.
4. Now 2 is the key being inserted, carrying its displacement of 0. It moves to slot 8, displacement 1, which is empty: done.
5. Compare: plain linear probing left displacements 0, 0, 0, 1, 0, 2 (17 two slots away). Robin Hood gives 0, 0, 0, 1, 1, 1. Same total of 3, so the same mean, but the worst case dropped from 2 to 1.

Notice the slots now hold keys in order of their home slot along the run: 6 (home 3), 11 (4), 4 (5), 5 (5), 17 (6), 2 (7). Robin Hood keeps every cluster sorted by home, and that ordering is what the next lesson exploits for fast misses.

In the small example the total displacement did not change, and the same holds at scale: in linear probing the total displacement does not depend on which key wins each slot, so the mean cannot change. We inserted the same random homes into a 65,536-slot table both ways (computed by a script):

- load 0.5: mean 1.50 probes per hit for both; displacement variance 1.62 vs 0.67; maximum 26 vs 10
- load 0.75: mean 2.57 for both; variance 26.9 vs 4.9; maximum 235 vs 29
- load 0.9: mean 5.78 for both; variance 381 vs 31; maximum 727 vs 48

**Animation: Displacement of stored keys at load 0.9 (65,536 slots)**
1. Plain linear probing: 55.2% of keys sit at home, but 3.4% are 32 or more slots away, the worst 727. Lookups for those keys are very slow.
2. Robin Hood, same keys: only 16.4% at home, but just 0.5% are 32 or more away and the maximum is 48. The mean is identical; the long tail is gone.

Low variance is what lets Robin Hood tables run fuller. Rust's standard `HashMap` before version 1.36 was documented as "a hash map implemented with linear probing and Robin Hood bucket stealing". Its source comment says the swap rule "massively lowers variance in probe distance, and allows us to get very high load factors with good performance", and its capacity formula allowed a maximum load of 10/11, about 90.9%. It also resized early, as protection against attacks, when an insert saw a displacement of 128 or more in a table at least half full.

> **key:** Robin Hood hashing does not reduce the average probe count of linear probing; it evens it out. The keys farthest from home get priority, so the worst case and the variance shrink dramatically, and clusters stay sorted by home slot.

**Predict:** Robin Hood moves existing keys during inserts. What extra cost does that add that plain linear probing does not have?

*Answer:* **Writes.** Each swap rewrites a slot, so an insert can move several existing entries one slot each, which is costly when entries are large. It also needs each resident's displacement at every step. Rust's old implementation stored a separate array of hashes next to the entries so it could check displacements without rehashing keys.

**Quiz:** The Robin Hood table above holds slot 6 = 5 (displacement 1), slot 7 = 17 (1), slot 8 = 2 (1), slot 9 empty. You insert key 20 with home 6. Where do the keys end up?
A. 20 in slot 9; nothing else moves
B. 20 in slot 8 at displacement 2, and 2 moves to slot 9 at displacement 2
C. 20 in slot 6, pushing 5, 17 and 2 one slot right
D. 20 in slot 7, and 17 moves to slot 9

*Answer:* B. 20 in slot 8 at displacement 2, and 2 moves to slot 9 at displacement 2. At slot 6, 20 is at 0 and 5 at 1: continue. At slot 7, both are at 1: no swap (ties stay). At slot 8, 20 is at 2 and 2 is at 1, so 20 takes slot 8 and 2 moves on to empty slot 9, now at displacement 2.

## Lesson 8: Robin Hood lookups stop early, and deletes shift back

Because a Robin Hood cluster is sorted by home slot, a lookup can give up early. Suppose you are looking for key $x$ and have probed $d$ slots past its home. If the key in the current slot has displacement less than $d$, then $x$ cannot be further along: if $x$ were in the table, the insert would have swapped it into this slot, since $x$ would have been the poorer key.

So a miss no longer has to run to the end of the cluster. Celis's abstract reports that, in a nearly full table, unsuccessful searches need only $O(\ln n)$ probes. It also reports a search algorithm, built on the low variance, that needs fewer than 2.6 probes on average for successful searches even when the table is nearly full. Celis analyzed random probing, not linear probing, so the linear Robin Hood tables in this course need more (lesson 13 measures 5.5 at load 0.9).

**Animation: Looking up the absent key 9 (home 5) in the Robin Hood table**
1. Table from lesson 7: slots 3 to 8 hold 6, 11, 4, 5, 17, 2 with displacements 0, 0, 0, 1, 1, 1. Key 9's home is 5.
2. Slot 5 holds 4 at displacement 0. Not 9, and 0 is not less than d = 0, so keep probing.
3. Slot 6 holds 5 at displacement 1. Not 9, and 1 is not less than d = 1. Keep probing.
4. Slot 7 holds 17 at displacement 1, but we are 2 past home. If 9 were stored, it would have taken this slot from 17. Absent after 3 probes; lesson 4's plain table needed 5.

The lab in lesson 13 measures the effect over 4,000,000 lookups of absent keys in a 4,194,304-slot table. Linear probing averaged 2.50, 8.48 and 50.83 probes at load 0.5, 0.75 and 0.9; Robin Hood with early exit averaged 1.75, 2.87 and 5.97.

The early exit needs each resident's displacement during the probe. Implementations store it (the lab keeps a 32-bit distance in each slot), or store the full hash so the home slot can be recomputed cheaply. Rust's old `HashMap` kept an array of 8-byte hashes, and its comments reason about how many of those hashes fit in a 64-byte cache line.

**Deletion without tombstones.** Robin Hood tables usually use backward shift. Remove the key, then look at the next slot: while it holds a key with displacement above 0, move that key back one slot (its displacement drops by 1) and continue; stop at an empty slot or a key already at home. Rust 1.35's `pop_internal` is essentially this loop: `while gap.full().displacement() != 0 { gap = gap.shift() }`. Shifting keeps clusters sorted by home, so early exit stays correct.

**Animation: Backward-shift delete of key 4 from the Robin Hood table**
1. The Robin Hood table from lesson 7. We delete 4 from slot 5.
2. Remove 4, leaving a gap at slot 5.
3. Slot 6 holds 5 at displacement 1, above 0, so it shifts back into slot 5, its home. Displacement 0.
4. 17 (displacement 1) shifts into slot 6, its home, then 2 (displacement 1) into slot 7, its home.
5. Slot 9 is empty, so the shift stops. Every key is back home, no tombstone was written, and the cluster is still sorted by home.

> **warn:** Early exit is only correct if the cluster ordering is maintained. A Robin Hood table that deletes with plain tombstones, or that inserts some keys without the swap rule, can end a lookup too early and report a stored key as missing.

> **key:** Robin Hood's ordered clusters give two extra wins: misses stop as soon as they meet a richer key, and deletes shift the cluster back instead of leaving tombstones. Both need the displacement of each resident, so it is stored or cheaply recomputed.

**Quiz:** A Robin Hood lookup for key x is 3 slots past x's home. The current slot holds a different key whose displacement is 1. What should the lookup do?
A. Keep probing; x might be further along
B. Swap x into this slot
C. Stop: x is not in the table
D. Restart the search from x's home

*Answer:* C. Stop: x is not in the table. If x were stored, the insert would have reached this slot with x at displacement 3 and found a resident at 1. x would have taken the slot. Since it did not, x is absent.

**Quiz:** During a backward-shift delete, the slot after the gap holds a key with displacement 0. What happens?
A. It moves back into the gap anyway
B. The table must be rehashed
C. A tombstone is written into the gap
D. The shift stops: that key is at its home and must not move before it

*Answer:* D. The shift stops: that key is at its home and must not move before it. A key at displacement 0 is in its home slot; moving it back would put it before its home, where lookups never look. The gap simply becomes an empty slot, as in Rust 1.35's loop that shifts only while displacement is not 0.

## Lesson 9: Swiss tables: one byte of metadata per slot

Linear probing is cache friendly but compares a full key at every probe. Robin Hood bounds the probes but moves entries around. In 2017 Google presented a different design by Sam Benzaquen, Alkis Evlogimenos, Matt Kulukundis and Roman Perepelitsa, nicknamed **Swiss tables**, open-sourced in the Abseil C++ library in 2018 as `absl::flat_hash_map` and friends. Rust's standard `HashMap` switched to the hashbrown crate, a port of the design, in Rust 1.36, and Go 1.24 rebuilt the built-in `map` on it.

The idea: keep, next to the slot array, a separate array of **control bytes**, one per slot, that says whether the slot is empty, deleted, or full, and for a full slot stores 7 bits of the key's hash. Most probes then read only control bytes and never compare a key.

Each 64-bit hash is split in two. **H1**, most of the bits, picks where the probe starts, exactly like a home slot. **H2**, 7 other bits, is stored in the control byte. Abseil's design notes describe H1 as 57 bits and H2 as the remaining 7. Which 7 differs between implementations: hashbrown takes the top 7 bits of the hash, while the Go blog and the current Abseil source take the low 7. What matters is that H1 and H2 come from different bits, so the tag tells you something the position does not.

hashbrown's control byte encoding:

- `0b1111_1111` (255): EMPTY
- `0b1000_0000` (128): DELETED, a tombstone
- `0b0xxx_xxxx`: FULL, with the 7-bit tag in the low bits

The top bit alone separates full slots (0) from special ones (1).

**Animation: A 16-slot Swiss table: slots plus control bytes**
1. Simplified model of hashbrown with one 16-slot group: hash = fmix64(key), home = hash & 15, tag = top 7 bits. All control bytes start EMPTY (E = 255).
2. Insert 101, 102, 103, 104 and 105. Each lands in its home slot, and its control byte becomes its 7-bit tag: 101 has tag 36, 104 has tag 122.
3. 106 and 107 both have home 5, which is taken, so they take the first empty slots after it, 8 and 9. Same rule as linear probing, but checked on the control bytes.
4. 108, 109 and 110 go home to 3, 15 and 13. Ten of 16 slots are full. The 16 control bytes are the tags 3, 105, 36, 122, 98, 9, 64, 53, 55, 117 plus six E's.
5. The control row is 16 bytes, one SSE2 register (SSE2 is the baseline 128-bit SIMD instruction set of x86-64). One load plus one compare tests every slot's tag at once (next lesson). The keys are touched only where a tag matches.

Why a separate array? Abseil's source says storing control bytes apart "has beneficial cache effects, since more logical slots will fit into a cache line": a 64-byte line holds the metadata of 64 slots, whatever the size of a key and value.

A tag match is not proof, only a hint. A full slot holding a different key has the same 7-bit tag with probability 1/128. Abseil's source works out the consequence: if $k$ wrong keys lie on a probe path, about $k/128$ of them need a real key comparison, and its comment reports that $k$ stays under 32 even at high load. So a lookup makes well under one false key comparison on average: at most $32/128 = 1/4$, and the comment states less than 1/8 per find.

Cheap probes allow fuller tables. hashbrown keeps 1/8 of the slots empty in tables of more than 8 slots (a maximum load factor of 7/8), and the current Abseil source allows about 88% in large tables. The Go blog notes that the better probing let both Abseil and Go raise the maximum load factor over their previous maps, lowering memory use.

The overhead is one control byte per slot, plus a few cloned bytes at the end so a 16-byte load starting near the end of the array still reads valid control bytes; Abseil's layout lists them as `clones[kWidth - 1]`.

> **key:** A Swiss table probes metadata, not keys. One byte per slot says empty, deleted or full, plus 7 hash bits, so a single 16-byte load filters 16 slots, and a real key comparison happens only for the rare tag match.

> **warn:** The tag is not the key. Two different keys share a 7-bit tag 1 time in 128, so every tag match must still be confirmed with a full key comparison before the lookup reports a hit.

**Quiz:** A lookup for an absent key scans a group in which 14 slots are full with other keys. With a uniform hash, how many full key comparisons does it make on average?
A. About 0.11
B. 14
C. About 7
D. Exactly 0

*Answer:* A. About 0.11. Each of the 14 wrong tags equals the query's 7-bit tag with probability 1/128, so the expected number of candidates is 14/128 = 0.11. The other slots are rejected by the control-byte compare alone.

**Quiz:** Why does a Swiss table lookup stop at an EMPTY control byte but continue past a DELETED one?
A. DELETED slots may still hold the key
B. An EMPTY slot means no insert ever probed past this point, while a DELETED slot may sit in the middle of some other key's probe path
C. EMPTY bytes are faster to compare
D. DELETED bytes are cleared on the next lookup

*Answer:* B. An EMPTY slot means no insert ever probed past this point, while a DELETED slot may sit in the middle of some other key's probe path. Same reasoning as lesson 5: an empty slot proves the key would have been placed here or earlier. A tombstone was once full, so keys inserted while it was full may sit beyond it.

## Lesson 10: Probing 16 slots at once: SIMD match, bitmasks and group probing

Abseil's design notes list the lookup in five steps:

1. Use H1 to find the start of the probe.
2. Use H2 to build a mask.
3. Use SIMD instructions and the mask to get the candidate matches.
4. Compare the key of each candidate.
5. If none match, probe on to the next group of candidates. A deleted slot does not stop probing; an empty one does.

Steps 2 and 3 are three SSE2 instructions. If **SIMD** compares and `movemask` are new to you, the *SIMD: AVX2, AVX-512, Arm Neon and SVE from the lanes up* course covers them; here is the code from the design notes:

```
Mask Match(h2_t hash) const {
  auto match = _mm_set1_epi8(hash);
  return Mask(_mm_movemask_epi8(_mm_cmpeq_epi8(match, metadata)));
}
```
*From Abseil's Swiss Tables design notes. set1 copies the 7-bit tag into all 16 byte lanes, cmpeq compares lane by lane, and movemask packs one bit per lane into a 16-bit integer.*

The 16-bit result has bit $j$ set where control byte $j$ equals the tag. The table walks the set bits from lowest to highest (count trailing zeros, then clear that bit) and compares only those slots' keys. A second compare against EMPTY gives a mask of empty slots: if it is nonzero and no key matched, the key is absent, because an insert would have used one of those empty slots.

**Animation: One 16-byte compare against lesson 9's control bytes**
1. The control bytes of lesson 9's table. Look up 104: its tag is 122, so set1 fills all 16 lanes with 122.
2. cmpeq plus movemask gives the mask 0b100000: only lane 5 matches. One key comparison, at slot 5, finds 104. The other 9 keys were never read.
3. Look up 208, which is absent. Its tag is also 122 (computed), so lane 5 matches again: a false positive. Comparing 104 with 208 fails.
4. The empty mask for this group is nonzero (slots 0, 1, 10, 11, 12, 14), so 208 is absent: one wasted key comparison, no further probing.
5. Look up 113, absent, tag 4. No lane holds 4, so the mask is 0, and the group has empties: absent after zero key comparisons, without touching the slot array at all.

Without 16-byte SIMD, the same test runs on an 8-byte integer, a trick called SWAR (SIMD within a register). hashbrown's portable version XORs the group with the tag repeated in every byte, so matching bytes become 0, then uses a classic bit hack to set the top bit of each zero byte. Its comments note this can report a false positive when a byte differs from the tag only in its lowest bit and a true match sits just below it; that is harmless because candidates get a full key comparison anyway. Go's maps use 8-slot groups with 64-bit control words in the same way.

```
M = (1 << 64) - 1
def repeat(b): return int.from_bytes(bytes([b]) * 8, "little")
def match_tag(group, tag):              # hashbrown's portable 8-byte match
    word = int.from_bytes(bytes(group), "little")
    cmp = word ^ repeat(tag)
    bits = ((cmp - repeat(0x01)) & M) & ~cmp & repeat(0x80)
    return [i for i in range(8) if bits >> (8 * i + 7) & 1]
def match_empty(group):                 # EMPTY = 0xFF, DELETED = 0x80
    word = int.from_bytes(bytes(group), "little")
    bits = word & (word << 1) & repeat(0x80)
    return [i for i in range(8) if bits >> (8 * i + 7) & 1]
ctrl = [0xFF, 0xFF, 3, 105, 36, 122, 98, 9]   # slots 0-7 of the example
print("match 122:", match_tag(ctrl, 122))
print("match 4:  ", match_tag(ctrl, 4))
print("empty:    ", match_empty(ctrl))
print("fp case:  ", match_tag([122, 123, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF], 122))

# Output:
# match 122: [5]
# match 4:   []
# empty:     [0, 1]
# fp case:   [0, 1]
```
*The formulas from hashbrown's generic group code, run in Python on the first 8 control bytes of the example. The last line shows the documented false positive: 123 differs from 122 only in bit 0 and sits right after a true match.*

When a group has no match and no empty slot, the probe moves to another group. hashbrown uses **triangular probing over groups**: the stride grows by one group width each step (`stride += Group::WIDTH; pos = (pos + stride) & bucket_mask`), the group version of lesson 6's i(i+1)/2 sequence, so it visits every group exactly once in a power-of-two table. The current Abseil source uses a variant of triangular probing. hashbrown loads each group starting at the probe position itself, not at an aligned boundary.

Insertion reuses the machinery. After a lookup confirms the key is absent, the insert picks the first EMPTY or DELETED slot on the probe path, writes the entry, and stores the tag in that slot's control byte (and in its cloned copy, if it is one of the first bytes).

> **key:** The Swiss table probe is: broadcast the tag, compare 16 control bytes at once, compare keys only at set bits, stop if the group has an empty slot. Most lookups touch one group of metadata and at most one key.

**Quiz:** A lookup's tag compare on one group returns the mask 0b0000_0000_0010_0100. What does the table do next?
A. Compares the keys in all 16 slots
B. Reports a hit at slot 2 without comparing keys
C. Compares the keys in slots 2 and 5 of the group, lowest first
D. Moves to the next group, because more than one bit is set

*Answer:* C. Compares the keys in slots 2 and 5 of the group, lowest first. Bits 2 and 5 are set, so slots 2 and 5 hold keys whose tags match. Each needs a full key comparison; any match ends the lookup. Only if neither matches does the empty mask decide between stopping and probing on.

## Lesson 11: Growing the table: doubling, amortized cost and latency spikes

Every table in this course stays fast only because its load factor is capped. When an insert would pass the cap, the table allocates a larger array, usually twice as large, and moves every entry into it. Moving means re-placing: each entry's slot depends on the table size, so it gets a new home from its hash (stored or recomputed).

Take a table modeled on hashbrown's rule: power-of-two sizes, a maximum load of 7/8, starting at 16 slots. Inserting 1,000,000 keys triggers 17 resizes. A script counted the moves: 1,834,994 in total, 1.83 per insert, and the final table has 2,097,152 slots at load 0.48.

$$
\text{moves} \le n\left(1 + \tfrac{1}{2} + \tfrac{1}{4} + \cdots\right) < 2n
$$
*Each resize moves everything present, and each earlier resize moved half as much, so the total is a geometric series. The amortized cost per insert is constant.*

**Animation: Load factor while inserting into a doubling table**
1. With a 7/8 cap the load climbs to 0.875, the table doubles, and the load halves. On average about two thirds of the table is in use, and 1/8 to 9/16 of the slots are always empty.
2. A 0.5 cap (common for plain linear probing) keeps probes short but runs between 25% and 50% full: twice the memory for the same keys.

Amortized cost hides the single expensive insert. The insert that triggers the last resize in the model moves 917,504 entries before it returns, and for a moment both the old and new arrays are allocated, so peak memory is about 1.5 times the new table. For a batch job that is fine. For a latency-sensitive server it is a visible pause.

Two standard remedies:

- **Reserve up front.** If you know the final size, `reserve(n)` (C++, Rust) or a sized constructor allocates once and no resizes happen during the inserts.
- **Grow incrementally.** Spread the moving over many later operations.

**Animation: All-at-once versus incremental rehashing (schematic)**
1. Schematic, not measured: one insert triggers a full resize and blocks while every entry moves. Requests queued behind it all wait.
2. Incremental: the same work is cut into small pieces, each attached to a normal operation, so no single request waits for the whole move.

**Redis** does this in its `dict`. During a resize it keeps two tables: `ht_table[0]` (old) and `ht_table[1]` (new), plus `rehashidx`, the next old bucket to move. Each lookup, insert and delete moves one bucket's chain, a background step moves more for a bounded time, new inserts go to the new table, and lookups check both. When the old table is empty it is freed and the new one takes its place. Redis also avoids resizing while a child process is saving a snapshot, because moving memory defeats copy-on-write, unless the table gets badly overfull (the source's `dict_force_resize_ratio` is 4).

**Go 1.24** maps split the key space instead. Each map is one or more independent Swiss tables of at most 1,024 slots, selected by the upper bits of the hash, a form of extendible hashing. A table that fills splits on its own, so a single insert copies at most 896 entries (7/8 of 1,024 slots), never the whole map.

> **warn:** Growth invalidates positions. Abseil's raw_hash_set documents that all iterators and pointers are invalidated after a new element is inserted. Holding a pointer into a flat hash map across an insert is a use-after-free waiting to happen; node-based tables like std::unordered_map keep element references valid.

> **key:** Doubling makes inserts cost O(1) amortized, about 2 moves per insert at most, but concentrates the work in rare, huge pauses. Pre-size when you know n; use incremental schemes (Redis's two tables, Go's 1,024-slot tables) when tail latency matters.

**Quiz:** A service builds a map of exactly 1,000,000 entries at startup and then only reads it. What is the best way to avoid growth cost?
A. Call reserve (or the sized constructor) for 1,000,000 entries before inserting
B. Use a smaller maximum load factor
C. Switch to incremental rehashing
D. Insert the keys in sorted order

*Answer:* A. Call reserve (or the sized constructor) for 1,000,000 entries before inserting. With the final size known, one allocation of the right size means zero resizes and zero moves during the build. Incremental rehashing helps when the final size is unknown and latency matters; it does not remove the total work.

**Quiz:** During a Redis incremental resize, a lookup for key k arrives. Where must it look?
A. Only in the new table
B. Only in the old table
C. Nowhere; lookups are blocked until the resize finishes
D. In the old table and, if not found, in the new table, because k may or may not have been moved yet

*Answer:* D. In the old table and, if not found, in the new table, because k may or may not have been moved yet. Buckets before rehashidx have moved to the new table and the rest have not, and new inserts go to the new table. Until the old table is empty, a lookup may have to check both tables.

## Lesson 12: Hash flooding: when an attacker chooses your keys

Every analysis so far assumed the keys behave like random numbers to the hash. An attacker who knows your hash function can break that on purpose: compute many keys that all land in the same slot, and send them. Each insert then compares against every colliding key already stored, so $n$ inserts cost $n(n-1)/2$ comparisons. For 100,000 keys that is 4,999,950,000 comparisons instead of about 100,000.

Scott Crosby and Dan Wallach demonstrated this in 2003 (*Denial of Service via Algorithmic Complexity Attacks*, USENIX Security) against two versions of Perl, the Squid web proxy and the Bro intrusion detection system (now called Zeek). With less bandwidth than a dial-up modem, after six minutes of chosen packets their Bro server was dropping as much as 71% of its traffic.

**Animation: Total comparisons to insert n keys**
1. Random keys cost a few comparisons each, so the total grows like n.
2. Fully colliding keys cost n(n-1)/2: about 50 million at 10,000 keys and 5 billion at 100,000. One HTTP request with many parameters can hold a CPU for a long time.
3. For Comparable keys such as String, Java's tree bins cap the damage at about log2 n comparisons per insert, roughly n log2 n in total: 1.7 million at 100,000 keys.

The attack went mainstream in December 2011. Alexander Klink and Julian Wälde reported predictable collisions in Java, JRuby, PHP, Python, Rubinius and Ruby, and advisory oCERT-2011-003 described the typical exploit: web frameworks store POST parameters in a hash table, and with no limit on the number of parameters, a crafted request could drive a server to 100% CPU for up to several hours. Ruby 1.9 was not affected because it already randomized its hash function.

**Animation: A hash-flooding request, before and after a keyed hash**
1. The attacker precomputes 100,000 parameter names with the same hash under the server's known, unkeyed function and sends one POST.
2. The framework inserts every parameter into a hash table. Each insert compares against all earlier colliding keys.
3. With a keyed hash and a secret per-process seed, the attacker cannot predict collisions. The same request spreads over the buckets and costs about 100,000 cheap inserts.

Defenses, from most to least fundamental:

- **A keyed hash with a secret seed.** Jean-Philippe Aumasson and Daniel J. Bernstein designed SipHash (2012) for this, a fast pseudorandom function on short inputs aimed at "hash-table lookups protected against hash-flooding denial-of-service attacks". Python adopted SipHash-2-4 for str and bytes in 3.4 (PEP 456) and switched to SipHash-1-3 in 3.11. Rust's standard `HashMap` defaults to randomly seeded SipHash 1-3.
- **Bounded worst cases.** Java's tree bins (lesson 3) turn a flooded bin into a balanced tree, which bounds the cost at O(log n) when the keys are orderable (String is). Rust's old Robin Hood map resized early on suspiciously long displacements.
- **Input limits.** The 2011 advisory blamed the lack of limits on the number of POST parameters. Capping parameter counts and request sizes bounds the work any one request can cause.

> **warn:** Randomizing a weak hash is not enough. PEP 456 explains that Python's earlier fix, FNV with a random seed, was not cryptographic, so its secret could be worked out by a remote attacker, and Aumasson and Bernstein had shown how to recover the seed. The same PEP reports that MurmurHash3, though it has a seed, was shown not to resist collision attacks.

Keyed hashes cost speed. Rust's docs say SipHash is very competitive for medium-sized keys, but other algorithms beat it for small keys such as integers and for long strings, and those usually do not protect against HashDoS. So the rule is about trust: keys from the network, files or users go through a keyed hash; integer IDs your own code generates can use a fast unkeyed one.

The theory behind seeded hashing is **universal hashing** (Carter and Wegman, 1979): pick the hash function at random from a family in which any two distinct keys collide with probability at most $1/m$. Then for *every* input, not just random-looking ones, a stored key shares its bucket with fewer than $\alpha$ other keys on average, because the average is over the random choice of function, which the attacker never sees. A secret-seeded SipHash aims at the same guarantee with a pseudorandom function instead of a provable family.

> **key:** A hash table's average case is a promise about inputs. If attackers choose the keys, use a keyed hash with a secret seed (such as SipHash), and also cap input sizes and the worst case per bucket.

**Quiz:** A server receives 10,000 attacker-chosen keys that all hash to the same bucket of a chained table. About how many key comparisons do the inserts cost in total?
A. About 10,000
B. About 50,000,000
C. About 133,000
D. About 100,000,000

*Answer:* B. About 50,000,000. The i-th insert compares against the i - 1 keys already in the bucket, so the total is 10,000 x 9,999 / 2 = 49,995,000. About 133,000 would be the n log2 n of a tree bin.

**Quiz:** A team's fix for hash flooding is to double the table size whenever a chain gets long. Why does that not help against a real attack?
A. Doubling is too slow
B. Doubling uses too much memory, but would work otherwise
C. Keys with identical full hash values land in the same slot at every table size, so resizing never separates them
D. Attackers cannot send more than one request

*Answer:* C. Keys with identical full hash values land in the same slot at every table size, so resizing never separates them. Attack keys are usually full-hash collisions. Every table size picks a slot from the same hash bits, so they stay together while memory grows. Only a hash the attacker cannot predict separates them.

## Lesson 13: Lab: race linear probing, Robin Hood and chaining, then choose

Time to measure. The lab program, written in C, builds three tables over the same random 64-bit keys, hashed with fmix64:

- **linear**: open addressing with linear probing, 16-byte slots (key, 32-bit value, 32-bit distance)
- **robin**: the same slots with Robin Hood insertion and the early-exit lookup of lesson 8
- **chain**: separate chaining, one `malloc`ed 24-byte node per key

Each table has 4,194,304 ($2^{22}$) slots or buckets, so the open-addressed arrays are 64 MiB, far larger than the caches. At load 0.5, 0.75 and 0.9 it times 4,000,000 random lookups of stored keys (hits) and 4,000,000 of keys never inserted (misses), counting probes. For chaining, probes count list nodes visited.

```
static uint64_t lp_get(uint64_t k) {
  uint32_t i = fmix64(k) & MASK;
  for (;;) { probes++;
    if (lp[i].key == k) return lp[i].val;
    if (!lp[i].key) return 0;
    i = (i + 1) & MASK; }
}
static void rh_put(uint64_t k) {
  uint32_t i = fmix64(k) & MASK, d = 0;
  for (;;) {
    if (!rh[i].key) { rh[i].key = k; rh[i].val = (uint32_t)k; rh[i].dist = d; return; }
    if (rh[i].dist < d) {            // the resident is richer: swap and carry it on
      Slot t = rh[i]; rh[i].key = k; rh[i].val = (uint32_t)k; rh[i].dist = d;
      k = t.key; d = t.dist; }
    i = (i + 1) & MASK; d++;
  }
}
static uint64_t rh_get(uint64_t k) {
  uint32_t i = fmix64(k) & MASK, d = 0;
  for (;;) { probes++;
    if (rh[i].key == k) return rh[i].val;
    if (!rh[i].key || rh[i].dist < d) return 0;   // early exit
    i = (i + 1) & MASK; d++; }
}
```
*The core of ht.c. Key 0 marks an empty slot; stored keys are odd and miss keys even, so misses never match. Built with clang 21 at -O2 and run single-threaded.*

**Predict:** Before the numbers: at load 0.9, which table do you expect to answer misses fastest, and which hits?

*Answer:* Misses: **chaining**, then Robin Hood, with linear probing far behind. A chained miss reads one bucket pointer and on average 0.9 nodes; Robin Hood stops after about 6 probes; linear probing runs about 51. Hits: chaining and linear probing beat Robin Hood here, which surprised us; the text below looks at why.

```
table 4194304 slots, 4000000 lookups per row
alpha  table  hit_probes  hit_ns  miss_probes  miss_ns
0.50   linear       1.50    13.9         2.50     51.4
0.50   robin        1.50    15.6         1.75     26.9
0.50   chain        1.25    19.7         0.50     19.2
0.75   linear       2.49    26.3         8.48    122.5
0.75   robin        2.49    44.7         2.87     61.8
0.75   chain        1.37    23.5         0.75     26.7
0.90   linear       5.50    46.6        50.83    181.7
0.90   robin        5.53   111.0         5.97    120.6
0.90   chain        1.45    27.3         0.90     30.2
```
*Real output of one run on an Arm laptop processor with 128-byte cache lines, while other jobs kept the machine busy (load average about 11). A repeat run was up to about 50% slower in absolute terms but kept the same ordering in every row.*

**Animation: Nanoseconds per lookup from the run above**
1. Load 0.5: everything is fast, but a linear-probing miss already costs 51 ns against 27 for Robin Hood and 19 for chaining.
2. Load 0.75: linear misses take 8.5 probes and 122 ns. Robin Hood halves that. Chaining stays near 25 ns.
3. Load 0.9: linear misses take 51 probes and 182 ns. Robin Hood misses are about a third faster, but its hits are slowest, 111 ns, with the same mean probes as linear's 47 ns hits.

**Probe counts match the theory.** Linear probing: 1.50/2.50, 2.49/8.48 and 5.50/50.83 against Knuth's 1.5/2.5, 2.5/8.5 and 5.5/50.5. Chaining: hits at $1 + \alpha/2$ and misses at $\alpha$. Robin Hood's mean hit probes match linear probing's (5.53 against 5.50 at 0.9, a sampling difference), as lesson 7 predicted.

**Robin Hood's slow hits** are the surprise: same mean probes, more than twice the time at 0.9. Our simulation suggests a reason. At load 0.9, about 70% of linear-probing hits finish inside the first 64-byte cache line, against 37% for Robin Hood (78% against 54% with 128-byte lines). Linear probing puts most keys at home and a few very far away, and those long runs are sequential, which the prefetcher handles. Robin Hood puts many keys a few slots out, so more lookups need a second line. We did not measure cache misses with counters, so treat this as a likely explanation, not a proven one. The early-exit check, an extra compare and branch at every probe, may also add time.

**Chaining did well** here for two reasons specific to this setup: nodes were allocated in one burst by a fresh allocator, and the load stayed at or below 0.9, so chains are short. It also uses more memory: an 8-byte bucket pointer per slot plus a 24-byte node and allocator overhead per key, against 16 bytes per slot for the open-addressed tables. Real programs that allocate nodes over time scatter them across the heap.

Treat these numbers as one machine, one key type and one access pattern. The *Microbenchmarking pitfalls: when the number lies* course covers why a different key distribution, value size or warm-up can reorder the results.

**Choosing a table in practice:**

- **Default:** a Swiss table, such as `absl::flat_hash_map`, Rust's `HashMap` or Go's `map`. Metadata probing gives fast hits and misses at high load. This rests on the published Abseil, hashbrown and Go results, not on this lab, and a hit still reads two cache lines: one of control bytes and one of slots.
- **Need stable element addresses:** a node-based table, `std::unordered_map` or `absl::node_hash_map`.
- **Keys from untrusted input:** a keyed hash with a secret seed, such as SipHash (lesson 12).
- **Mostly misses, at high load, without SIMD metadata:** Robin Hood with early exit, or a lower load factor.
- **Huge tables behind latency targets:** pre-size, or grow incrementally as Redis and Go do (lesson 11).
- **Always:** a hash that mixes well into the bits the table uses (lesson 2).

> **key:** Measure probes and time, at the load factors you will really run. Mean probe counts predict a lot, but cache lines touched, the share of lookups that miss, element size and allocation pattern decide which table wins.

**Quiz:** A rate limiter keeps a counter per IP address in a hash table. Most lookups are for IP addresses not yet in the table, the table runs about 85% full to save memory, and the keys come straight from network packets. Which choice fits best?
A. Plain linear probing with an identity hash on the IP address, for speed
B. A chained table with max load factor 4 and an unkeyed hash
C. A sorted array with binary search
D. A Swiss table or Robin Hood table with a keyed, seeded hash

*Answer:* D. A Swiss table or Robin Hood table with a keyed, seeded hash. Misses at high load rule out plain linear probing (about 23 probes per miss at 0.85 by Knuth's formula). Swiss metadata or Robin Hood early exit keeps misses short, and attacker-controlled keys require a keyed, seeded hash.

## Sources

- [Abseil: Swiss Tables Design Notes](https://abseil.io/about/design/swisstables)
- [Abseil source: raw_hash_set.h](https://github.com/abseil/abseil-cpp/blob/master/absl/container/internal/raw_hash_set.h)
- [hashbrown: Rust port of Swiss tables (source)](https://github.com/rust-lang/hashbrown)
- [Go blog: Faster Go maps with Swiss Tables (Pratt, 2025)](https://go.dev/blog/swisstable)
- [Rust 1.36.0 release announcement (hashbrown HashMap)](https://blog.rust-lang.org/2019/07/04/Rust-1.36.0/)
- [Rust 1.35 std HashMap source (Robin Hood)](https://github.com/rust-lang/rust/blob/1.35.0/src/libstd/collections/hash/map.rs)
- [Celis: Robin Hood Hashing (PhD thesis, Waterloo, 1986)](https://cs.uwaterloo.ca/research/tr/1986/CS-86-14.pdf)
- [CPython source: Objects/dictobject.c](https://github.com/python/cpython/blob/main/Objects/dictobject.c)
- [Python docs: dict (insertion order guarantee)](https://docs.python.org/3/library/stdtypes.html)
- [PEP 456: Secure and interchangeable hash algorithm](https://peps.python.org/pep-0456/)
- [What's New in Python 3.11 (siphash13)](https://docs.python.org/3/whatsnew/3.11.html)
- [OpenJDK source: java/util/HashMap.java](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/HashMap.java)
- [cppreference: std::unordered_map](https://en.cppreference.com/w/cpp/container/unordered_map)
- [libstdc++ source: hashtable_policy.h (prime rehash policy)](https://github.com/gcc-mirror/gcc/blob/master/libstdc++-v3/include/bits/hashtable_policy.h)
- [libstdc++ source: functional_hash.h (std::hash)](https://github.com/gcc-mirror/gcc/blob/master/libstdc++-v3/include/bits/functional_hash.h)
- [Linux source: include/linux/hash.h](https://github.com/torvalds/linux/blob/master/include/linux/hash.h)
- [SMHasher: MurmurHash3.cpp (fmix64)](https://github.com/aappleby/smhasher/blob/master/src/MurmurHash3.cpp)
- [RFC 9923: The FNV Non-Cryptographic Hash Algorithm (2026)](https://www.rfc-editor.org/rfc/rfc9923)
- [Sedgewick and Wayne: Algorithms 3.4, Hash Tables](https://algs4.cs.princeton.edu/34hash/)
- [Crosby and Wallach: Denial of Service via Algorithmic Complexity Attacks (2003)](https://www.usenix.org/legacy/events/sec03/tech/full_papers/crosby/crosby.pdf)
- [oCERT-2011-003: multiple implementations hash collision DoS](https://ocert.org/advisories/ocert-2011-003.html)
- [Aumasson and Bernstein: SipHash, a fast short-input PRF](https://cr.yp.to/siphash/siphash-20120918.pdf)
- [Redis source: dict.c (incremental rehashing)](https://github.com/redis/redis/blob/unstable/src/dict.c)
- [Carter and Wegman: Universal Classes of Hash Functions (JCSS, 1979)](https://www.cs.princeton.edu/courses/archive/fall09/cos521/Handouts/universalclasses.pdf)
