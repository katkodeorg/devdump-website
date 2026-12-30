# Data compression: entropy, Huffman, LZ77, ANS, zstd, LZ4 and Brotli

Lossless compression from first principles: entropy limits, Huffman, arithmetic coding and ANS, LZ77 matching, and how DEFLATE, LZ4, zstd and Brotli work, with measured trade-offs and failure modes.

Storage, I/O and distributed · Core · 17 lessons · about 227 minutes · https://devdump.katkode.com/courses/data-compression

Why it matters: Storage, network and database costs depend on compression; choosing a codec and level needs a model of what each one does.

Prerequisites: [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Explain why no lossless compressor can shrink every input, and why entropy under a model bounds the average size
- Build a Huffman code, its canonical form and a table decoder, and say when whole-bit codes lose to arithmetic coding or ANS
- Run rANS encode and decode steps by hand and explain why ANS decoders read their input backwards
- Parse data into LZ77 tokens, including overlapping copies, and explain hash chains, lazy matching and optimal parsing
- Decode DEFLATE, LZ4 and zstd structures field by field and say what each format trades away
- Choose a codec, level and dictionary strategy from link speed, read and write patterns and message size
- Defend against compression bombs, CRIME and BREACH style leaks and silent corruption

## Lesson 1: Why text shrinks and random bytes never do

Take the 20-byte string `aaaaaaaaaaaaaaaaaaaa`. You could store it as "the letter a, 20 times", which takes a few bytes. That is all compression is: finding a shorter description of the data that a decompressor can expand back into exactly the original bytes.

**Lossless** compression returns every bit unchanged; it is what gzip, zstd, LZ4 and Brotli do, and what databases, file systems and network protocols need. **Lossy** compression (JPEG, MP3, video codecs) throws away detail people will not notice. This course is only about lossless compression.

A few words used throughout:

- **Compression ratio**: original size divided by compressed size. zstd's benchmark prints it as `x3.62`; a ratio of 3.62 means the output is 27.6% of the input.
- **Compression speed** and **decompression speed**: how many megabytes of *original* data per second each side processes, usually measured on one CPU core.
- **Codec**: a compressed format together with its encoder and decoder. **Level**: a knob on the encoder that trades speed for ratio. The decoder does not need to know the level.

Every lossless compressor has two parts. A **model** predicts the data: which bytes are likely next, or which strings have appeared before. A **coder** turns those predictions into bits, spending few bits on what the model expected and many on surprises.

Two families of models dominate. **Statistical** models assign probabilities to symbols and an **entropy coder** (Huffman, arithmetic coding, ANS) turns them into bits. **Dictionary** models, the LZ77 family, replace a repeated string with a pointer back to its earlier copy. Every general-purpose format taken apart in this course (DEFLATE, LZ4, Snappy, zstd, Brotli) is LZ77 for repeats plus, except LZ4 and Snappy, an entropy coder for what remains.

**Animation: The two halves of a modern compressor**
1. Input bytes go to a match finder (the model for repeats). It emits tokens: literal bytes it could not match, and (distance, length) pairs that copy earlier output.
2. An entropy coder then gives frequent tokens short bit strings and rare ones long bit strings. DEFLATE, zstd and Brotli all have this second stage; LZ4 and Snappy skip it to stay fast.
3. Decompression runs the stages backwards: decode the bits into tokens, then copy literals and back-references into the output. The decoder never searches for matches, which is why it is usually much faster than the encoder.

Can a clever enough compressor shrink *every* file? No, and the proof is just counting (the pigeonhole principle). There are $2^n$ different inputs of $n$ bits, but only $2^0 + 2^1 + \dots + 2^{n-1} = 2^n - 1$ bit strings shorter than $n$ bits. A lossless decompressor must map different compressed outputs back to different inputs, so at least one input cannot get shorter.

$$
\#\{\text{outputs of at most } n-k \text{ bits}\} = \sum_{j=0}^{n-k} 2^j = 2^{\,n-k+1}-1 \;<\; 2^{\,n-k+1}
$$
*So fewer than a fraction 2^(1-k) of all n-bit inputs can shrink by k bits or more. For k = 8 (one byte) that is under 1/128 of all possible inputs.*

**Predict:** RFC 1951 (the DEFLATE spec, 36,944 bytes of English text) compresses to 11,111 bytes with zlib at level 9. What happens to 36,944 random bytes from `os.urandom` at the same level?

*Answer:* They come out at 36,965 bytes: **21 bytes larger**. Random bytes contain no repeated strings and no skewed byte frequencies, so there is nothing to model. DEFLATE falls back to "stored" blocks that copy bytes verbatim, and the extra bytes are block headers plus the zlib header and checksum.

**Animation: zlib level 9 on text and on random bytes (36,944 bytes each)**
1. RFC 1951 as plain text: 36,944 bytes.
2. zlib level 9 shrinks the text to 11,111 bytes, a ratio of 3.32, because English repeats words and uses some letters far more than others.
3. 36,944 random bytes become 36,965 bytes: slightly bigger. The same codec, the same level, opposite results; the data decides.

Already-compressed data behaves like random data. Measured with the command-line tools on RFC 9110 (502,941 bytes of text): `gzip -9` gives 138,902 bytes; running `zstd -19` on that gzip file gives 138,921 bytes, and `xz -9` (xz uses LZMA2: LZ77 matching plus an adaptive range coder) gives 138,976. On 502,941 random bytes every codec grows the input slightly: gzip by 173 bytes, zstd by 25, LZ4 by 19 and Brotli by 8. JPEG photos, MP4 video, encrypted data and files that are already gzipped all fall in this class.

> **warn:** "Compress it twice" or "use a stronger level" does not help with incompressible data. Good formats cap the damage with a stored or raw block mode, so the loss is a few bytes, but no format can turn random bytes into fewer bytes on average.

> **key:** Compression works only by exploiting redundancy: some symbols are more likely than others, and some strings repeat. A model that predicts the data well plus a coder that spends bits according to those predictions is the whole game.

**Quiz:** Which of these compressors could actually exist?
A. One that shrinks every 1 KB file by at least one byte
B. One that shrinks most English text and grows every random file by a few bytes
C. One that halves the size of a zstd file by compressing it with zstd again
D. One that makes random files 10% smaller on average

*Answer:* B. One that shrinks most English text and grows every random file by a few bytes. Counting rules out shrinking every input: there are fewer short outputs than inputs. Text has redundancy to remove, random data has none, so a real compressor wins on the first and loses a few header bytes on the second. A zstd file already looks random to zstd, and no lossless method shrinks random data on average.

**Quiz:** zstd level 9 turns RFC 9110's 502,941 bytes into 125,735 bytes. What is the compression ratio?
A. 4.00
B. 0.25
C. 75.0
D. 1.33

*Answer:* A. 4.00. Ratio is original divided by compressed: 502,941 / 125,735 = 4.00. The output is 25% of the input, a space saving of 75%; 0.25 is the inverse ratio and 75 is the saving in percent.

## Lesson 2: Entropy: the floor on bits per symbol, and why context lowers it

Probability and statistics basics for machine learning (lesson "Entropy, cross-entropy and KL divergence") defined entropy as average surprise, $H(P) = -\sum_x P(x)\log P(x)$, and noted that in bits it is a lower bound on the average code length. Here that bound becomes the yardstick for every compressor.

Tiny example: the 11 letters `ABRACADABRA`. Counts are A 5, B 2, R 2, C 1, D 1. Stored as ASCII they take 88 bits. With five distinct letters a fixed-length code needs 3 bits each, 33 bits in total. Can we do better?

Treat each letter as drawn independently with these frequencies. A gets probability 5/11, so its surprise is $-\log_2(5/11) = 1.138$ bits; B and R carry 2.459 bits each and C and D 3.459 bits each. Weighting by frequency gives an entropy of 2.040 bits per letter, 22.44 bits for the whole string. No code that encodes letters one at a time under this model can average fewer bits, and lesson 4's Huffman code will need 23.

**Animation: Bits to store ABRACADABRA**
1. ASCII spends 8 bits on every letter: 88 bits.
2. Only 5 different letters occur, so a fixed 3-bit code suffices: 33 bits. This uses the alphabet size but ignores that A is common.
3. A variable-length code that gives A one bit and the rare letters three bits (built in lesson 4) needs 23 bits.
4. The entropy floor under this model: 11 x 2.040 = 22.44 bits. Lesson 4's code sits 0.56 bits above it.

$$
H = -\sum_{s} p_s \log_2 p_s \qquad \bar{L} = \sum_s p_s\,\ell_s \;\ge\; H
$$
*Entropy in bits per symbol, and the source coding theorem: the average codeword length (lengths l_s weighted by probabilities p_s) of any uniquely decodable symbol code is at least H. Shannon (1948) showed that coding long blocks of symbols gets arbitrarily close to H.*

Entropy belongs to a **model**, not to a file. The model above, called **order-0**, treats every symbol as independent. An **order-k** model predicts the next byte from the previous $k$ bytes: after `th`, the letter `e` is far more likely than after `q`. Its cost is the **conditional entropy**, the average surprise of a byte given its context, and it can only be lower than or equal to the order-0 entropy.

**Animation: RFC 1951 text: bits per byte under different models**
1. Raw text uses 8 bits per byte. An order-0 model (byte frequencies only) needs 4.335 bits per byte: only 92 distinct byte values occur, and spaces and e are common.
2. Conditioning on the previous 1 and 2 bytes drops the empirical entropy to 3.055 and 1.927 bits per byte: context predicts the next letter much better.
3. Order 4 claims 0.835 bits per byte, but this is fitted to the very file it measures and ignores the 8,209 context tables a decoder would need. See the warning below.
4. Real compressors on the same file: zlib level 9 at 2.41, xz at 2.23 and bzip2 at 2.20 bits per byte. They beat order-1 by learning contexts and repeats as they go.

```
import math, collections, zlib, lzma, bz2

def H(counts):
    n = sum(counts.values())
    return -sum(c / n * math.log2(c / n) for c in counts.values())

def conditional_entropy(t, k):          # average surprise of a byte given k previous bytes
    ctx = collections.defaultdict(collections.Counter)
    for i in range(k, len(t)):
        ctx[t[i - k:i]][t[i]] += 1
    n = len(t) - k
    return sum(sum(c.values()) / n * H(c) for c in ctx.values()), len(ctx)

t = open("rfc1951.txt", "rb").read()    # https://www.rfc-editor.org/rfc/rfc1951.txt
for k in range(5):
    h, contexts = conditional_entropy(t, k)
    print(f"order {k}: {h:.3f} bits/byte, {contexts} contexts")
print(f"zlib -9: {8 * len(zlib.compress(t, 9)) / len(t):.3f} bits/byte")
```
*Output: order 0: 4.335 bits/byte, 1 contexts; order 1: 3.055, 92; order 2: 1.927, 1167; order 3: 1.195, 4207; order 4: 0.835, 8209; zlib -9: 2.406 bits/byte.*

> **warn:** High-order empirical entropy of one file is not an achievable target. With 8,209 contexts fitted to 36,944 bytes, many contexts occur once or twice and look perfectly predictable. A real decoder must either receive that model (which costs bits) or learn it while decoding, starting with no knowledge. Both cost more than the formula shows.

That gives two ways to use a model. A **static** model is computed by the encoder and sent ahead of the data: DEFLATE sends a Huffman table at the start of every dynamic block. An **adaptive** model starts from a fixed guess and is updated after every symbol, identically in the encoder and the decoder, so nothing is sent. LZ77 is adaptive in a different way: the last few kilobytes of output *are* its model of which strings come next.

**Predict:** A 1,000,000-byte file holds bytes chosen uniformly at random from just 16 letters. What is the smallest size any compressor can reach on average?

*Answer:* Each byte carries $\log_2 16 = 4$ bits of information, so the floor is 4,000,000 bits = **500,000 bytes**. A plain order-0 code reaches it (every letter gets a 4-bit codeword). Nothing does better on average, because uniform random letters have no context or repeats to exploit.

> **key:** Entropy is the floor for a given model. Coding is nearly solved (the next lessons get within a fraction of a bit of the model's entropy); codecs differ mostly in their models: which repeats and contexts they can see, and how cheaply they describe them.

**Quiz:** Four symbols have probabilities 1/2, 1/4, 1/8 and 1/8. What is the entropy?
A. 2 bits, since there are 4 symbols
B. 1.5 bits
C. 1.75 bits
D. 0.25 bits

*Answer:* C. 1.75 bits. $H = \tfrac12 \cdot 1 + \tfrac14 \cdot 2 + 2 \cdot \tfrac18 \cdot 3 = 1.75$ bits. Two bits would be right only for four equally likely symbols; skew lowers the entropy.

**Quiz:** A script reports an order-4 entropy of 0.8 bits per byte for a log file, but zstd at level 19 only reaches 2.1. What is the most likely explanation?
A. zstd has a bug at high levels
B. zstd ignores byte frequencies
C. Entropy is measured in nats, so 0.8 is really 1.15 bits
D. The order-4 figure ignores the cost of describing thousands of contexts fitted to that same file

*Answer:* D. The order-4 figure ignores the cost of describing thousands of contexts fitted to that same file. Empirical order-4 entropy is fitted to the file being measured and leaves out the model's own size. Any real decoder must learn or receive that model, which costs bits. zstd does use byte frequencies (it Huffman-codes literals). A "bits per byte" figure from log base 2 is already in bits.

## Lesson 3: Prefix codes: variable-length codewords you can decode

To beat a fixed-length code, common symbols need short codewords and rare ones long codewords. That creates a new problem: where does one codeword end? Try the code A = `0`, B = `01`, C = `10`. The bits `010` could be `0|10` (AC) or `01|0` (BA). The code is ambiguous, so it is useless.

A **prefix code** (also called prefix-free) avoids this: no codeword is the beginning of another. A decoder reads bits until they spell a complete codeword, outputs that symbol and starts again, without ever looking ahead.

A prefix code is a binary tree. Each codeword is the path from the root to a leaf, with 0 meaning left and 1 meaning right, and symbols live only at leaves. Because no symbol sits on the path to another, no codeword can be a prefix of another. The code below gives ABRACADABRA the lengths that lesson 4's algorithm chooses, with codewords assigned in the order lesson 5 describes: A = `0`, B = `100`, C = `101`, D = `110`, R = `111`.

**Animation: Decoding the bits 100 0 with a code tree**
1. The code tree. Symbols sit at leaves only; the edge labels along the path from the root spell each codeword.
2. First bit 1: go right. We are at an inner node, so no symbol yet.
3. Next bit 0: go left to node 10. Still inside the tree.
4. Next bit 0: we reach leaf B. Output B and jump back to the root. The codeword ended exactly here; no lookahead was needed.
5. Next bit 0 from the root lands straight on leaf A. Output A. The 4 bits 1000 decoded to BA.

Which codeword lengths are possible? Think of the code space as the interval from 0 to 1. A codeword of length $\ell$ claims every bit string that starts with it, a share of $2^{-\ell}$. Prefix-free means the shares do not overlap, so they can add up to at most 1. This is the **Kraft inequality**, and it works in reverse too: any lengths that satisfy it can be turned into a prefix code. McMillan later proved that every uniquely decodable code, prefix-free or not, obeys it as well, so restricting ourselves to prefix codes costs nothing.

$$
\sum_{s} 2^{-\ell_s} \le 1 \qquad\qquad \ell_s^{\text{ideal}} = -\log_2 p_s
$$
*Left: the Kraft inequality for codeword lengths l_s. Right: the length that would make the average exactly equal to the entropy, usually not a whole number.*

Rounding the ideal length up, $\ell_s = \lceil -\log_2 p_s \rceil$, always satisfies Kraft and gives an average below $H + 1$; this is the **Shannon code**. For ABRACADABRA it gives A 2 bits, B and R 3, C and D 4: 30 bits in total. Its Kraft sum is $\tfrac14 + 2\cdot\tfrac18 + 2\cdot\tfrac1{16} = 0.625$, so 37.5% of the code space goes unused. Huffman's algorithm (next lesson) wastes none of it and needs 23 bits.

**Animation: Code space as 16 slots of 4-bit prefixes**
1. Every 4-bit string is one slot. A codeword of length l claims 2^(4 - l) slots: all the 4-bit strings that begin with it.
2. Shannon code: A = 00 (4 slots), B = 010, R = 011 (2 each), C = 1000, D = 1001 (1 each). Only 10 of 16 slots are used, so some codewords are longer than they need to be.
3. Huffman code: A = 0 (8 slots), B, C, D, R = 100, 101, 110, 111 (2 each). All 16 slots are used: the Kraft sum is exactly 1, and the message costs 23 bits instead of 30.

**Predict:** Could a prefix code for four symbols use lengths 1, 2, 2 and 3?

*Answer:* No. The Kraft sum is $\tfrac12 + \tfrac14 + \tfrac14 + \tfrac18 = 1.125 > 1$. After `0` and two 2-bit codewords such as `10` and `11`, every bit string already starts with a codeword, so there is no room for a fourth.

> **warn:** You cannot shorten every codeword at once. The Kraft budget forces a trade: making one symbol's codeword shorter makes some other codeword longer. Good codes spend the budget on the frequent symbols.

> **key:** Prefix codes decode left to right without lookahead, and their lengths must satisfy $\sum 2^{-\ell} \le 1$. The ideal length for a symbol of probability $p$ is $-\log_2 p$ bits; real codes must round to whole bits.

**Quiz:** Which set of codeword lengths for four symbols cannot belong to any prefix code?
A. 1, 2, 2, 2
B. 1, 2, 3, 3
C. 2, 2, 2, 2
D. 1, 3, 3, 3

*Answer:* A. 1, 2, 2, 2. Kraft sums: 1, 2, 2, 2 gives 1.25, over budget. 1, 2, 3, 3 and 2, 2, 2, 2 give exactly 1 (complete codes), and 1, 3, 3, 3 gives 0.875 (valid, with one unused 3-bit codeword).

**Quiz:** With the prefix code W = `0`, X = `10`, Y = `110`, Z = `111`, what do the bits `1101000` decode to?
A. ZXWW
B. YXWW
C. YWWX
D. XYWW

*Answer:* B. YXWW. Read greedily from the left: `110` is Y, `10` is X, `0` is W, `0` is W. Because the code is prefix-free there is never a choice to make.

## Lesson 4: Huffman coding: building the optimal prefix code

In 1952 David Huffman published a short procedure that builds the best possible prefix code for a known set of symbol frequencies ("A Method for the Construction of Minimum-Redundancy Codes"). The idea: the two rarest symbols should get the two longest codewords, differing only in their last bit. So merge them into one combined symbol whose weight is their sum, and repeat.

1. Put every symbol in a pool with its count as its weight.
2. Take out the two lowest-weight items and join them under a new parent whose weight is their sum. Put the parent back.
3. Repeat until one item remains: the root. Each symbol's codeword length is its depth in the tree.

**Animation: Building the Huffman tree for ABRACADABRA**
1. Start: five leaves weighted by their counts in ABRACADABRA.
2. The two lightest are C and D (1 each). Merge them into a node of weight 2.
3. Now three items weigh 2: B, R and CD. Any two may be merged; ties are broken arbitrarily. Here B and R merge into weight 4.
4. The lightest two are now CD (2) and BR (4): merge into weight 6.
5. Finally A (5) and BRCD (6) merge into the root. Depths give the lengths: A 1 bit, and B, R, C, D 3 bits each. Total 5 x 1 + 6 x 3 = 23 bits.

```
import heapq, collections

def huffman_lengths(freq):
    # heap items: (weight, tiebreak, {symbol: depth so far})
    heap = [(w, i, {s: 0}) for i, (s, w) in enumerate(sorted(freq.items()))]
    heapq.heapify(heap); n = len(heap)
    while len(heap) > 1:
        w1, _, a = heapq.heappop(heap)
        w2, _, b = heapq.heappop(heap)
        print(f"merge {''.join(sorted(a))}({w1}) + {''.join(sorted(b))}({w2}) = {w1 + w2}")
        merged = {s: d + 1 for s, d in {**a, **b}.items()}   # everything moves one level down
        heapq.heappush(heap, (w1 + w2, n, merged)); n += 1
    return heap[0][2]

freq = collections.Counter("ABRACADABRA")
lengths = huffman_lengths(freq)
print(dict(sorted(lengths.items())))
print(sum(freq[s] * lengths[s] for s in freq), "bits")
```
*Output: merge C(1) + D(1) = 2; merge B(2) + R(2) = 4; merge CD(2) + BR(4) = 6; merge A(5) + BCDR(6) = 11; then {'A': 1, 'B': 3, 'C': 3, 'D': 3, 'R': 3} and 23 bits.*

Ties change the tree but not the cost. Merging CD with B instead of B with R gives lengths A 1, R 2, B 3, C 4, D 4, which also totals 23 bits. Huffman proved that no prefix code does better for the given frequencies. Its average length $\bar L$ is always within one bit of the entropy; here it is $23/11 = 2.091$ bits per letter against an entropy of 2.040.

$$
H \;\le\; \bar{L}_{\text{Huffman}} \;<\; H + 1
$$
*Huffman's average codeword length per symbol lies in [H, H + 1). It equals H exactly when every probability is a power of 1/2.*

The "+1" hurts when one symbol dominates. A binary source with P(0) = 0.9 has entropy 0.469 bits per symbol, but Huffman must spend at least 1 whole bit on each symbol: more than twice the floor. The textbook fix is to code blocks of $k$ symbols as one super-symbol. That works, but the alphabet grows to $2^k$ entries (and to $256^k$ for bytes), so tables explode. Lessons 6 and 7 fix this properly with coders that spend fractional bits.

**Animation: Huffman on a source with P(0) = 0.9: bits per original symbol**
1. One symbol at a time: 1 bit each, against an entropy of 0.469.
2. Coding pairs (4 super-symbols) gets 0.645 bits per symbol; triples (8) get 0.533.
3. Blocks of 4 need a 16-entry table and reach 0.493. The gap closes slowly while the table doubles with every extra symbol.

The decoder must also learn the code. A **static** Huffman code is built from counts of a block and sent in front of it; DEFLATE and zstd send only the codeword lengths (lesson 5 shows why that is enough). On a 300-byte message the table can cost as much as it saves, which is one reason small messages compress badly (lesson 13).

**Predict:** Four symbols have probabilities 1/2, 1/4, 1/8 and 1/8. What average length does Huffman achieve, and how does it compare with the entropy?

*Answer:* Merging gives lengths 1, 2, 3, 3, so the average is $\tfrac12 + \tfrac24 + \tfrac38 + \tfrac38 = 1.75$ bits: **exactly the entropy**. Every probability is a power of 1/2, so each ideal length $-\log_2 p$ is already a whole number and nothing is lost to rounding.

> **warn:** "Huffman is optimal" has two conditions: each symbol gets a whole number of bits on its own, and the frequencies used to build the code are the true ones. Arithmetic coding and ANS beat it by dropping the first condition; a stale table from different data loses to it by breaking the second.

> **key:** Huffman repeatedly merges the two rarest items. The result is the best prefix code for those frequencies, within 1 bit per symbol of the entropy, and the gap is largest when one symbol is very likely.

**Quiz:** A binary source emits 0 with probability 0.99. How many bits per symbol does a Huffman code on single symbols use, and what is the entropy?
A. 0.08 bits; 0.08 bits
B. 1 bit; 0.08 bits
C. 0.5 bits; 0.08 bits
D. 1 bit; 1 bit

*Answer:* B. 1 bit; 0.08 bits. With two symbols each codeword is at least 1 bit, so Huffman spends 1 bit per symbol. The entropy is $-(0.99\log_2 0.99 + 0.01\log_2 0.01) = 0.081$ bits: Huffman is over 12 times worse here.

**Quiz:** Symbol counts are W 4, X 2, Y 1, Z 1. What codeword lengths does Huffman produce?
A. 2, 2, 2, 2
B. 1, 2, 4, 4
C. 1, 3, 3, 3
D. 1, 2, 3, 3

*Answer:* D. 1, 2, 3, 3. Merge Y and Z (1 + 1 = 2), then that node with X (2 + 2 = 4), then with W (4 + 4 = 8). Depths are W 1, X 2, Y 3, Z 3, for 4 + 4 + 3 + 3 = 14 bits, against 16 bits for a fixed 2-bit code.

## Lesson 5: Canonical Huffman codes and table-driven decoding

A Huffman tree raises two practical problems. The decoder needs the code, and sending a whole tree costs bits. And walking the tree one bit at a time means one unpredictable branch per bit, which is slow on modern CPUs. **Canonical codes** solve the first problem and **lookup tables** solve the second.

Notice that only the codeword *lengths* affect the compressed size. Which exact bit patterns the symbols get is a free choice, so formats fix that choice by a rule and send only the lengths.

DEFLATE's rule (RFC 1951, section 3.2.2): codes of the same length are consecutive binary numbers in symbol order, and shorter codes come before longer ones. Given only the lengths, encoder and decoder build identical codes. The RFC's own example uses the alphabet ABCDEFGH with lengths (3, 3, 3, 3, 3, 2, 4, 4).

**Animation: Building canonical codes from lengths (RFC 1951 algorithm)**
1. Step 1 counts how many codes have each length: one of length 2 (F), five of length 3, two of length 4.
2. Step 2, lengths 1 and 2: no shorter codes exist yet, so the first 2-bit code is 0 (binary 00).
3. Length 3: skip past the one 2-bit code and append a bit: (0 + 1) << 1 = 2, binary 010.
4. Length 4: skip past five 3-bit codes: (2 + 5) << 1 = 14, binary 1110.
5. Step 3 hands out consecutive values in symbol order: A = 010, B = 011 and so on up to E = 110; F = 00; G = 1110, H = 1111. This matches the table in RFC 1951.

So a DEFLATE block header carries a list of code lengths, one per symbol, and nothing else about the code. DEFLATE even compresses that list with run-length codes and a small Huffman code of its own (lesson 10). zstd describes its literal Huffman code by "weights" that convert to lengths, and limits codes to 11 bits (RFC 8878).

Fast decoding uses a table indexed by the next few bits. If the longest code has 4 bits, peek at the next 4 bits (padding with zeros at the end of input), look up the 16-entry table, and get the symbol and its true length; then consume only that many bits. A codeword of length $\ell$ fills $2^{4-\ell}$ entries, one for every possible continuation. Decoding costs one table lookup per symbol instead of one branch per bit.

**Animation: Decoding the bits 011 00 1110 with a 16-entry table**
1. The table for the code above, indexed by 4 peeked bits. F (00) fills entries 0 to 3; each 3-bit code fills 2 entries; G and H fill 1 each.
2. Peek 4 bits: 0110 = 6. Entry 6 says B, length 3. Output B and consume 3 bits.
3. Peek the next 4 bits: 0011 = 3. Entry 3 says F, length 2. Output F and consume only 2 bits; the trailing 11 belongs to the next codeword.
4. Peek 1110 = 14. Entry 14 says G, length 4. Output G. Three symbols cost three lookups.

DEFLATE allows codes up to 15 bits, and a $2^{15}$-entry table would be expensive to rebuild for every block. zlib's inflate therefore uses a first-level table covering fewer bits for the common short codes and small second-level tables for the rare long ones (zlib's `algorithm.txt`). Because codes are canonical, the table can be filled straight from the lengths.

**Predict:** A block contains 20 distinct symbols whose counts follow the Fibonacci numbers 1, 1, 2, 3, 5, 8, ... up to 6,765 (17,710 symbols in all). How long is the longest Huffman codeword?

*Answer:* **19 bits.** Each merge combines the newest node with the next count, so the tree is a chain and the two rarest symbols end up 19 levels deep. DEFLATE allows at most 15 bits, so encoders must shorten some codes and lengthen others to fit. zlib's `trees.c` detects this "bit length overflow" and moves symbols between levels until the lengths fit, giving up a little optimality.

> **warn:** A canonical code is not a different or worse code. It has exactly the same lengths as the Huffman code it came from, so the compressed size is identical; only the bit patterns are chosen by a rule so they need not be sent.

> **key:** Send lengths, not trees: canonical rules rebuild the codes. Decode with a table indexed by the next few bits, one lookup per symbol, with a second level for rare long codes.

**Quiz:** Symbols W, X, Y, Z (in that order) have code lengths 2, 1, 3, 3. What canonical codes does the RFC 1951 rule give?
A. W = 01, X = 1, Y = 000, Z = 001
B. W = 00, X = 1, Y = 010, Z = 011
C. W = 10, X = 0, Y = 110, Z = 111
D. W = 10, X = 0, Y = 111, Z = 110

*Answer:* C. W = 10, X = 0, Y = 110, Z = 111. The shortest code comes first: X = 0. The 2-bit codes start at (0 + 1) << 1 = 10, so W = 10. The 3-bit codes start at (2 + 1) << 1 = 6 = 110, giving Y = 110 and Z = 111 in symbol order. This is the example in RFC 1951 with the symbols renamed.

**Quiz:** A single-level decoding table covers a maximum code length of 9 bits. How many entries does the table have, and how many does one 3-bit codeword fill?
A. 512 entries; 64 of them
B. 512 entries; 3 of them
C. 9 entries; 1 of them
D. 256 entries; 32 of them

*Answer:* A. 512 entries; 64 of them. The table is indexed by 9 bits, so it has $2^9 = 512$ entries. A 3-bit codeword is followed by any of $2^6 = 64$ possible 6-bit continuations, and every one of those entries must map to it.

## Lesson 6: Arithmetic coding: fractional bits by narrowing an interval

Huffman rounds every symbol to a whole number of bits. **Arithmetic coding** removes the rounding by coding the whole message as a single number between 0 and 1.

Start with the interval [0, 1). For each symbol, split the current interval into pieces proportional to the symbol probabilities and keep the piece of the symbol that occurred. After the last symbol the interval's width equals the probability of the whole message. Any number inside it identifies the message, and writing down a number that pins an interval of width $w$ takes about $-\log_2 w$ bits: exactly the sum of the ideal fractional lengths.

$$
\text{low} \leftarrow \text{low} + w \cdot C(s), \qquad w \leftarrow w \cdot p(s), \qquad w_{\text{final}} = \prod_i p(s_i)
$$
*C(s) is the total probability of symbols ordered before s (the start of s's piece), p(s) its own probability. The final width is the message probability.*

Tiny example: two symbols with P(A) = 3/4 (the lower piece) and P(B) = 1/4, message `AABA`. The interval shrinks to [0, 0.75), then [0, 0.5625), then [0.421875, 0.5625) after B, then [0.421875, 0.527344). Its width is 27/256 = 0.105, which is $3.245$ bits of information.

**Animation: Coding AABA with P(A) = 3/4: the interval narrows**
1. Step 1: [0, 1) is split 3/4 to A, 1/4 to B. The first symbol is A, so keep [0, 0.75).
2. Step 2: split [0, 0.75) in the same proportions. A again: keep [0, 0.5625).
3. Step 3: the symbol is B, so keep the upper quarter, [0.421875, 0.5625). A less likely symbol shrinks the interval more, which costs more bits.
4. Step 4: A again, keeping [0.421875, 0.527344). Width 0.105 = (3/4)^3 x 1/4, the probability of AABA.
5. Binary 0.0111 = 0.4375, and every number starting 0.0111 lies below 0.5, inside the interval. So the 4 bits 0111 identify AABA, given that the decoder knows the length is 4.

Four bits is what a Huffman code needs here too (1 bit per symbol, since there are only two). The gain shows on longer messages: arithmetic coding's output stays within about 2 bits of the information content of the *whole message* (MacKay, chapter 6), so the overhead is per message rather than per symbol.

**Animation: 75% A, 25% B: Huffman bits against information content**
1. 20 symbols: Huffman spends 20 bits; the information content is 16.2 bits, so arithmetic coding needs about 18.
2. 100 symbols: 100 bits against 81.1. The 2-bit overhead of arithmetic coding no longer matters.
3. 1,000 symbols: 1,000 bits against 811.3, a 19% saving that Huffman can only approach by coding large blocks of symbols together.

```
from fractions import Fraction as F
import math
P = {"A": F(3, 4), "B": F(1, 4)}          # probabilities
C = {"A": F(0), "B": F(3, 4)}             # start of each symbol's piece
low, width = F(0), F(1)
for s in "AABA":
    low, width = low + width * C[s], width * P[s]
    print(s, f"[{float(low):.6f}, {float(low + width):.6f})")
print(f"-log2(width) = {-math.log2(width):.3f} bits")
```
*Output: A [0.000000, 0.750000), A [0.000000, 0.562500), B [0.421875, 0.562500), A [0.421875, 0.527344), then -log2(width) = 3.245 bits. Exact fractions sidestep precision; real coders use integers.*

Real coders cannot use exact fractions. Witten, Neal and Cleary's 1987 paper "Arithmetic Coding for Data Compression" gave the classic integer version: keep `low` and `high` as fixed-width integers, and whenever their top bits agree, those bits can never change again, so output them and shift (**renormalization**). A special case handles intervals that straddle the midpoint without yet sharing a top bit. **Range coders** are the same idea emitting whole bytes.

The paper also stresses arithmetic coding's main strength: it cleanly separates the model from the coder. The model can supply any probability for every symbol, changing after each one (an adaptive model), and the coder just narrows the interval. The costs are a multiply or divide per symbol, a serial chain of dependent arithmetic, and a decoder that must search for which piece contains its value. That made it noticeably slower than table-driven Huffman decoding, which is the gap ANS closes next.

**Predict:** A context model predicts the next byte with probability 0.999, and it is right. How many bits does an arithmetic coder spend on that byte, and how many would a Huffman code need at minimum?

*Answer:* About $-\log_2 0.999 = 0.0014$ bits with arithmetic coding. Huffman must spend at least **1 whole bit** on any symbol, roughly 700 times more. Highly predictable data, such as long runs or bits a strong model is sure about, is where fractional bits matter most.

> **warn:** Arithmetic coding does not beat the entropy; it reaches the information content *under its model*. A poor model still compresses poorly. It also needs a way to stop: the decoder must know the message length or decode a dedicated end symbol.

> **key:** Each symbol shrinks an interval by its probability; the final width is the message probability, so the output is about $-\log_2 P(\text{message})$ bits plus a small constant. Fractional bits per symbol, any adaptive model, but more arithmetic per symbol than Huffman.

**Quiz:** With P(A) = 3/4 as the lower piece and P(B) = 1/4 as the upper piece, what is the interval after coding `BA`?
A. [0.75, 0.9375)
B. [0, 0.1875)
C. [0.5625, 0.75)
D. [0.75, 1)

*Answer:* A. [0.75, 0.9375). B keeps the upper quarter, [0.75, 1), width 0.25. A then keeps the lower three quarters of that: [0.75, 0.75 + 0.25 x 0.75) = [0.75, 0.9375). [0.75, 1) is the interval after B alone.

**Quiz:** For which source does replacing Huffman with arithmetic coding save the most?
A. Four equally likely symbols
B. Symbols with probabilities 1/2, 1/4, 1/8, 1/8
C. A two-symbol source with probabilities 0.98 and 0.02
D. 256 equally likely byte values

*Answer:* C. A two-symbol source with probabilities 0.98 and 0.02. The skewed binary source has entropy 0.141 bits, but Huffman must spend 1 bit per symbol. For uniform or power-of-1/2 probabilities, Huffman's whole-bit lengths are already ideal, so arithmetic coding gains nothing.

## Lesson 7: ANS: arithmetic-coding ratios with one integer of state

Asymmetric numeral systems (ANS), introduced by Jarek Duda (arXiv, 2009 and 2013), reach arithmetic coding's ratios with a much simpler state: one natural number $x$ instead of an interval's two ends. The 2013 paper's title states the goal: "entropy coding combining speed of Huffman coding with compression rate of arithmetic coding".

Warm-up with ordinary binary. Appending a bit $b$ to a number gives $x' = 2x + b$, and $x$ grows by exactly 1 bit. That is ideal when both symbols have probability 1/2. ANS makes the growth depend on the symbol: appending a symbol of probability $p$ should multiply $x$ by about $1/p$, adding $\log_2(1/p)$ bits, which is its ideal code length.

**rANS** (range ANS) does this with integer frequencies. Pick a total $M$ and give each symbol $s$ a frequency $f_s$ (its probability is $f_s/M$) and a block of $f_s$ consecutive **slots** starting at $c_s$ among the residues $0$ to $M-1$. Every integer $x$ "belongs" to the symbol whose slots contain $x \bmod M$. Encoding $s$ moves to the $\lfloor x/f_s \rfloor$-th group of $M$ integers and picks a slot of $s$ there, so $x$ grows by a factor of about $M/f_s$.

$$
C(s, x) = \left\lfloor \frac{x}{f_s} \right\rfloor M + c_s + (x \bmod f_s) \qquad D(x):\; s \text{ with } c_s \le x \bmod M < c_s + f_s,\;\; x \leftarrow f_s \left\lfloor \frac{x}{M} \right\rfloor + (x \bmod M) - c_s
$$
*The rANS encode step C and its exact inverse D. The decoder reads the symbol straight from x mod M, then undoes the step.*

**Animation: rANS on AABAAAAB with M = 4, f(A) = 3, f(B) = 1**
1. Frequencies are quantized to a total M = 4: A gets slots 0, 1, 2 (probability 3/4) and B gets slot 3 (1/4). The state starts at x = 1.
2. Symbols are pushed in reverse, so the last B goes first: x = (1 // 1) x 4 + 3 + 0 = 7. B is unlikely, so x roughly quadruples (+2 bits).
3. Next A: x = (7 // 3) x 4 + 0 + 1 = 9. A likely symbol grows x only by about 4/3 (+0.415 bits).
4. Three more A's take x to 12, 16, 21; then B jumps to 87; the last two A's give 116 and 154.
5. Decoding starts from x = 154: 154 mod 4 = 2 is an A slot, so the first symbol is A and x becomes 3 x 38 + 2 - 0 = 116. Symbols come out in the original order.
6. Each decode step exactly undoes one encode step: 116, 87, 21, 16, 12, 9, 7, 1. The message is AABAAAAB again.

The final state 154 needs 8 bits. The message's information content under this model is $6 \times \log_2\tfrac43 + 2 \times \log_2 4 = 6.49$ bits; the extra 1.5 bits come from the starting state and from rounding the final state to whole bits. That cost is paid once per stream, not per symbol, just as with arithmetic coding.

ANS is **last in, first out**: the decoder pops symbols in the reverse order the encoder pushed them. Encoders therefore process their input backwards (or buffer it) so the decoder can run forwards.

**Animation: Cost of each symbol when P(A) = 3/4 and P(B) = 1/4**
1. Huffman must give each of the two symbols a whole bit, whatever their probabilities.
2. ANS spends about log2(4/3) = 0.415 bits on A and log2(4) = 2 bits on B. Averaged with the true frequencies that is 0.811 bits per symbol, the entropy, against Huffman's 1.

With unbounded integers that would be the whole story. Real coders keep $x$ in a fixed range $[L, bL)$, for example 32-bit state with $b = 2^8$ or $2^{16}$. Before encoding a symbol, the encoder writes the low digits of $x$ to the output until the next step cannot overflow; after decoding a symbol, the decoder reads digits back in whenever $x$ drops below $L$. Fabian Giesen's "rANS notes" prove that both sides then make exactly mirrored choices. Because the decoder consumes output in reverse, zstd's FSE bitstreams are written forwards and read from the end backwards (RFC 8878, section 4.1).

**tANS** (table ANS) goes further: with a small $M$, every possible state's decoding step is precomputed into a table entry holding (symbol, number of bits to read, baseline). Decoding one symbol is then one table lookup, reading a few bits and an add, about the cost of table-driven Huffman, but with fractional bits per symbol. Yann Collet's **FSE** (Finite State Entropy) is a tANS implementation; zstd uses it for its literal-length, match-length and offset codes and to compress its Huffman headers. Duda's 2013 abstract cites about 50% faster decoding than Huffman for a 256-symbol alphabet in that implementation.

**Predict:** You encode the symbols X, Y, Z (in that order) with rANS and hand the final state to a decoder. In what order do the symbols come out?

*Answer:* **Z, Y, X.** The state is a stack: the last symbol pushed is the first popped. That is why rANS encoders walk the input from the end, as `reversed(msg)` does in the code above, and why FSE streams are read backwards.

> **warn:** ANS does not compress better than arithmetic coding; both approach the model's information content. Its advantages are speed and simplicity. Its frequencies are rounded to $f_s/M$, so a small $M$ costs a little ratio, and it is awkward for models that change probabilities after every symbol, where arithmetic coding still fits more naturally.

> **key:** ANS stores the whole coded past in one integer: coding a symbol of probability $p$ multiplies the state by about $1/p$. It is a stack (decode runs backwards), and its table form, tANS/FSE, decodes at Huffman-like speed with fractional bits.

**Quiz:** With M = 4, f(A) = 3, c(A) = 0, f(B) = 1, c(B) = 3, the state is x = 7. What is the state after encoding A?
A. 10
B. 28
C. 9
D. 7

*Answer:* C. 9. $C(A, 7) = \lfloor 7/3 \rfloor \cdot 4 + 0 + (7 \bmod 3) = 2 \cdot 4 + 1 = 9$. Encoding a likely symbol grows the state only slightly (by about 4/3); encoding B instead would give 7 x 4 + 3 = 31, and 28 forgets B's slot start c(B) = 3.

**Quiz:** Why are zstd's FSE bitstreams read from the end towards the beginning?
A. To let decoders detect truncated files early
B. ANS decoding pops symbols in the reverse of the order they were encoded, so the decoder must consume the encoder's output backwards
C. Little-endian CPUs read memory backwards faster
D. So the Huffman literals and the sequences can share one bitstream

*Answer:* B. ANS decoding pops symbols in the reverse of the order they were encoded, so the decoder must consume the encoder's output backwards. ANS is last in, first out. The encoder writes as it pushes symbols, and the decoder must undo the last push first, so it reads the bits in reverse. RFC 8878 notes the bit order itself is not reversed; the bits are simply read in the opposite order to how they were written.

## Lesson 8: LZ77: replacing repeats with back-references

Look at `TOBEORNOTTOBEORTOBEORNOT`. After the first nine letters, almost everything is a repeat. Instead of spelling `TOBEOR` again, say "go back 9 characters and copy 6". That pair, a **distance** (how far back) and a **length** (how many bytes to copy), is a **back-reference**, and the scheme is LZ77, published by Ziv and Lempel in 1977. gzip, zip, PNG, zstd, LZ4 and Brotli all build on it.

The compressor emits a stream of **tokens**: literal bytes it could not match, and (distance, length) copies. The decompressor keeps the most recent output, the **window**, and executes the tokens.

**Animation: LZ77 tokens for TOBEORNOTTOBEORTOBEORNOT**
1. The first nine letters have no earlier copy, so they are emitted as 9 literals.
2. At position 9, TOBEOR matches position 0, 9 back. Token: distance 9, length 6.
3. At position 15, TOBEORNOT matches the start, 15 back. Token: distance 15, length 9.
4. 24 characters became 11 tokens: 9 literals and 2 copies. Whether that saves space depends on how compactly each token is written, which later lessons handle.

```
def lz77(data, window=4096, min_match=3):
    i, out = 0, []
    while i < len(data):
        best_len, best_dist = 0, 0
        for j in range(max(0, i - window), i):        # brute force: try every start
            n = 0
            while i + n < len(data) and data[j + n] == data[i + n]:
                n += 1                                 # may run past i: overlap is fine
            if n > best_len:
                best_len, best_dist = n, i - j
        if best_len >= min_match:
            out.append((best_dist, best_len)); i += best_len
        else:
            out.append(data[i]); i += 1
    return out

def unlz77(tokens):
    out = []
    for t in tokens:
        if isinstance(t, tuple):
            dist, length = t
            for _ in range(length):
                out.append(out[-dist])                 # byte by byte, so overlap works
        else:
            out.append(t)
    return "".join(out)

text = "TOBEORNOTTOBEORTOBEORNOT"
tokens = lz77(text)
print(tokens, unlz77(tokens) == text)
print(lz77("abcabcabcabcx"))
```
*Output: ['T', 'O', 'B', 'E', 'O', 'R', 'N', 'O', 'T', (9, 6), (15, 9)] True, then ['a', 'b', 'c', (3, 9), 'x'].*

The second output shows a copy whose length (9) is larger than its distance (3). That is legal and useful. The decoder copies one byte at a time, so bytes it has just written become the source for the next ones. RFC 1951 gives the rule with an example: if the last two bytes are X and Y, a copy with length 5 and distance 2 appends X, Y, X, Y, X. A copy with distance 1 repeats the last byte, so LZ77 includes run-length encoding for free.

**Animation: An overlapping copy: distance 3, length 9**
1. Output so far: abc. The next token says: go back 3, copy 9 bytes.
2. Copying byte by byte, positions 3 to 5 take a, b, c from positions 0 to 2.
3. Positions 6 to 8 copy from 3 to 5, bytes written a moment ago by this same token.
4. Positions 9 to 11 finish the 9-byte copy, then the literal x ends the string. One token produced 9 bytes from a 3-byte source.

Three parameters shape every LZ77 format:

- **Window size**: how far back a copy may reach. DEFLATE allows 32 KiB, LZ4 64 KB, Brotli up to 16 MiB minus 16 bytes, and zstd frames can declare far larger windows. A bigger window finds more repeats but costs memory on both sides and more bits per distance.
- **Minimum match length**: shorter matches are not worth a token. DEFLATE's is 3 bytes, LZ4's 4.
- **Maximum match length**: 258 in DEFLATE; LZ4 has no format limit.

LZ77 never builds a probability model, yet for stationary ergodic sources (roughly, sources whose statistics do not change over time, so one long sample shows them all) it provably approaches the entropy rate as the input grows; MacKay's textbook notes that this "universal" behaviour can take impractically long to appear. It works well in practice because real files repeat short sequences: words, markup, field names, code. A sibling family, LZW (Welch, 1984), used by Unix `compress`, builds an explicit table of phrases instead of pointing into a window.

The tokens are not compact by themselves: literals are still 8-bit values and distances are large numbers. DEFLATE, zstd and Brotli therefore entropy-code the token stream; LZ4 and Snappy pack tokens into whole bytes and stop there.

**Predict:** The output so far is `ab`. The next token is a copy with distance 1 and length 4. What is the output afterwards?

*Answer:* `abbbbb`. Distance 1 points at the last byte, `b`. Each copied byte becomes the new last byte, so the copy repeats `b` four times: run-length encoding as a special case of an overlapping copy.

> **warn:** Implementing the copy with `memcpy` (or any bulk copy that assumes the source and destination do not overlap) breaks overlapping copies; `memmove` is wrong too, because it preserves the old bytes instead of repeating the new ones. Decoders copy byte by byte or use carefully widened copies that keep the repeating pattern.

> **key:** LZ77 replaces a repeated string with (distance, length) pointing into recent output. Copies may overlap their own output, which gives run-length encoding for free. The window size bounds which repeats can be found.

**Quiz:** Decode the tokens `x`, `y`, then a copy with distance 2 and length 5.
A. xyxy
B. xyyyyyy
C. xyxyxyx
D. xyxyxyxy

*Answer:* C. xyxyxyx. The copy starts 2 back, at `x`, and copies 5 bytes one at a time: x, y, x, y, x. With the two literals that gives `xyxyxyx`, 7 bytes.

**Quiz:** A 1 GB log file repeats the same 10 KB block of configuration text once every 1 MB, and is otherwise varied. Which change helps LZ77 most with those repeats?
A. A larger minimum match length
B. A window of at least about 1 MB, so the earlier copy is still reachable
C. A higher maximum match length with the 32 KiB window kept
D. Running the compressor twice

*Answer:* B. A window of at least about 1 MB, so the earlier copy is still reachable. With a 32 KiB window the previous copy, 1 MB back, is invisible, so each block is compressed from scratch. A window over 1 MB (for example zstd's long-distance mode, whose default window is 128 MB) turns each repeat into a few long matches.

## Lesson 9: Finding matches fast: hash chains, lazy and optimal parsing

Lesson 8's brute-force search tries every earlier position: with a 32 KiB window that is up to 32,768 comparisons per input byte. Real encoders index the window instead. zlib's design notes (`algorithm.txt`) and source (`deflate.c`) describe its method: hash the next 3 bytes (the minimum match), keep `head[hash]`, the most recent position with that hash, and `prev[pos]`, the previous position with the same hash. Following `prev` from `head` walks a **hash chain** of candidates, newest first.

Newest first matters: closer matches have smaller distances, which get shorter codes in DEFLATE. Chains are never cleaned up; candidates that fall out of the window are simply ignored, and the walk stops after a level-dependent number of steps.

**Animation: Walking a hash chain for the 3 bytes abc**
1. The encoder is at position 12 and hashes its next 3 bytes, abc. head[hash(abc)] points to the newest earlier abc, at position 8.
2. Candidate 8: compare forward. abc matches, then Z against the end of input: a 3-byte match, distance 4.
3. prev[8] = 4: the next-older abc. Same length, farther away, so the closer one is kept.
4. prev[4] = 0, then the chain ends. zlib level 1 checks at most 4 candidates per position and level 9 up to 4,096: that one number explains much of the speed difference between levels.

zlib's `configuration_table` in `deflate.c` sets four numbers per level. **max_chain**: how many candidates to examine. **nice_length**: stop searching once a match this long is found. **max_lazy**: for the lazy levels, only look for a better match at the next byte if the current one is shorter than this. **good_length**: if the previous match is already this long, cut the chain search to a quarter. Level 1 uses chain 4 and nice 8 with greedy parsing; level 6 (the default) uses lazy 16, nice 128, chain 128; level 9 uses lazy 258, nice 258, chain 4,096.

**Greedy parsing** takes the longest match at the current position. That can be short-sighted: a short match now may block a much longer one starting one byte later. **Lazy matching** (zlib levels 4 to 9) checks the next position before committing; if the match there is longer, it emits the current byte as a literal and takes the later match. Here is real zlib output on a string built to show it, decoded with a small DEFLATE tracer:

**Animation: zlib on Xabc_bcdefghi_abcdefghi: level 1 against level 9**
1. The first 14 bytes have no useful earlier copy and are emitted as literals by both levels.
2. Level 1 (greedy) sees abc at position 14, which matches abc at position 1, and takes that 3-byte match at distance 13.
3. Then it needs a second match, defghi (length 6, distance 10). Total: 2 copies, 150 bits.
4. Level 9 (lazy) notices that one byte later, bcdefghi matches position 5 for 8 bytes. It emits a as a literal and takes that one longer match: 144 bits.

The best parse minimizes *bits*, not tokens. **Optimal parsing** treats every position as a node in a graph, with an edge for each literal and each candidate match, weighted by its estimated cost in bits under the entropy coder, and finds the cheapest path through the input. zstd's strongest strategies (`btopt`, `btultra`, `btultra2`) find candidates with a binary tree of earlier positions and price them with the "price functions for optimal parser" in `zstd_opt.c`.

**Animation: zlib levels on RFC 9110 (Python zlib, one core): speed in MB/s**
1. Compression speed falls from 129 MB/s at level 1 to 12.5 MB/s at level 9 as chains get longer and lazy search kicks in. Ratio rises from 2.90 to 3.62.
2. Decompression stays between 0.9 and 1.1 GB/s at every level: the decoder only executes tokens and never searches, whatever effort the encoder spent.

zstd's levels pick a match-finding strategy and table sizes from `clevels.h`. For inputs over 256 KB: levels 1 and 2 use `fast`, 3 and 4 `dfast` (two hash tables), 5 `greedy`, 6 and 7 `lazy`, 8 to 12 `lazy2`, 13 to 15 `btlazy2`, 16 and 17 `btopt`, 18 `btultra` and 19 to 22 `btultra2`, with the window growing from 512 KB at level 1 to 8 MB at level 19. On RFC 9110 with zstd's built-in benchmark on one core of a laptop: level 1 compresses at 363 MB/s (ratio 3.27), level 3 at 276 MB/s (3.62), level 9 at 55 MB/s (4.00) and level 19 at 4.0 MB/s (4.38), while decompression stays between 1.0 and 1.25 GB/s.

**Predict:** zlib level 9 takes about twice as long as level 6 on RFC 9110. How much smaller is its output?

*Answer:* Level 6 gives 139,850 bytes and level 9 gives 138,890: **0.7% smaller** for about twice the time (24.4 against 12.5 MB/s). Most easy matches are already found at moderate effort; extra search buys little on typical data.

> **warn:** "The highest level is always worth it" is rarely true for data written once and read once. The top levels cost 10 to 100 times more CPU for a few percent. They pay off for data compressed once and decompressed many times, such as software packages or static web assets.

> **key:** Encoders find matches with hash chains (or binary trees), limited by a per-level search budget. Lazy and optimal parsing spend more encoder time to pick better tokens; the decoder's speed barely changes with the level.

**Quiz:** In zlib, what mainly makes level 9 slower than level 1?
A. Level 9 uses a larger window than level 1
B. Level 9 uses arithmetic coding
C. Level 9 walks hash chains up to 4,096 candidates long and does lazy matching; level 1 checks at most 4 and parses greedily
D. Level 9 compresses each block twice

*Answer:* C. Level 9 walks hash chains up to 4,096 candidates long and does lazy matching; level 1 checks at most 4 and parses greedily. All zlib levels use the same 32 KiB window and Huffman coding. The `configuration_table` gives level 1 a chain limit of 4 with greedy `deflate_fast`, and level 9 a limit of 4,096 with lazy `deflate_slow`.

**Quiz:** At position i the longest match has length 4. At position i + 1 the longest match has length 20. What does a lazy matcher emit?
A. The length-4 match, then search again at i + 4
B. A literal for byte i, then the length-20 match starting at i + 1
C. Both matches, overlapping by 3 bytes
D. A literal for every byte from i to i + 20

*Answer:* B. A literal for byte i, then the length-20 match starting at i + 1. Lazy matching compares the match at i with the one at i + 1. Since 20 > 4, byte i becomes a literal and the longer match is taken. Tokens cannot overlap in the input, so emitting both is impossible.

## Lesson 10: DEFLATE: LZ77 plus Huffman, bit by bit

DEFLATE, the format inside gzip, zip, PNG and HTTP's `gzip` encoding, is lessons 4, 5, 8 and 9 put together (Huffman coding and LZ77; it uses neither arithmetic coding nor ANS). Phil Katz designed it, and RFC 1951 (Peter Deutsch, 1996) specifies it. An LZ77 stage with a 32 KiB window and match lengths 3 to 258 produces tokens, and two Huffman codes per block turn them into bits: one for literals and lengths, one for distances.

The first code covers a **merged alphabet** of 286 symbols: 0 to 255 are literal bytes, 256 means end of block, and 257 to 285 stand for match lengths. Merging them lets one Huffman code decide, symbol by symbol, whether a literal or a match comes next.

Lengths and distances use **buckets with extra bits**. Small, common values get a symbol each; larger values share a symbol and append a few raw bits to say which value in the bucket. From RFC 1951's tables:

- Length 8 is symbol 262 with no extra bits. Length 20 is symbol 269, which covers 19 to 22, plus 2 extra bits holding 1.
- Distance 3 is distance code 2 with no extra bits. Distance 1000 is code 19, covering 769 to 1024, plus 8 extra bits holding 231.

The Huffman code adapts to which buckets are common; the extra bits stay raw because values inside a bucket are roughly equally likely.

Each block starts with 3 header bits: BFINAL (is this the last block?) and a 2-bit BTYPE.

- **00, stored**: skip to a byte boundary, then LEN and its one's complement NLEN, then up to 65,535 raw bytes. This is the fallback for incompressible data.
- **01, fixed Huffman**: a code defined in the RFC, so no table is sent. Literals 0 to 143 take 8 bits, 144 to 255 take 9, symbols 256 to 279 take 7, 280 to 287 take 8, and distances use 5-bit codes.
- **10, dynamic Huffman**: the block sends its own codes as canonical code lengths (lesson 5).

The encoder may choose a different type for each block and ends a block when fresh codes would pay off.

```
import zlib
c = zlib.compressobj(9, zlib.DEFLATED, -15)   # negative window bits: raw DEFLATE, no wrapper
raw = c.compress(b"abcabcabcabcx") + c.flush()
print(raw.hex(" "), len(raw), "bytes")
```
*Output: 4b 4c 4a 4e 84 a1 0a 00 8 bytes. A 40-line fixed-Huffman decoder written from RFC 1951 then reads the bits below.*

**Animation: Decoding zlib's 8 bytes for abcabcabcabcx (fixed Huffman block)**
1. Header: BFINAL = 1 (last block), BTYPE = 01 (fixed Huffman), 3 bits. No code table follows, because the fixed code is defined by the RFC.
2. Four literals a, b, c, a. Bytes 0 to 143 have 8-bit fixed codes: 32 bits.
3. A copy: length symbol 262 (length 8, 7-bit code, no extra bits), then distance code 2 (distance 3, 5 bits).
4. Literal x (8 bits) and the end-of-block symbol 256 (7 bits). Total 3 + 32 + 12 + 8 + 7 = 62 bits, padded to 8 bytes.

Why `a` as a literal and then length 8, instead of the ideal copy of length 9 at distance 3 right after `abc`? A zlib quirk: the end of every hash chain is marked by position 0, so zlib never matches against the string at window index 0 (the comment in `deflate.c` says "we prevent matches with the string of window index 0"). The 4th byte has no other candidate, so it becomes a literal. Real encoders are full of such small engineering choices; the format allows the better parse, and other encoders may find it.

A **dynamic** block describes its two codes compactly. The header holds HLIT (number of literal/length codes minus 257), HDIST (distance codes minus 1) and HCLEN, then 3-bit lengths for a 19-symbol **code-length code**. That code then encodes the 286 + 30 code lengths, where symbol 16 repeats the previous length 3 to 6 times, 17 writes 3 to 10 zeros and 18 writes 11 to 138 zeros. Many byte values never occur in a block, so long zero runs are common. On tiny inputs even this header costs more than it saves, which is why zlib chose the fixed code above.

Raw DEFLATE is usually wrapped. **zlib** (RFC 1950) adds a 2-byte header, whose CINFO field gives the window size (7 means 32 KiB), and an Adler-32 checksum. **gzip** (RFC 1952) adds a 10-byte header starting with the bytes 1f 8b and a method byte of 8 for DEFLATE, plus a trailer with a CRC-32 and the input size modulo $2^{32}$. In HTTP, `Content-Encoding: gzip` means the gzip format and `deflate` means the zlib format; RFC 9110 notes that some non-conformant implementations send raw DEFLATE under the `deflate` name.

**Predict:** If zlib had stored `abcabcabcabcx` in a stored block (BTYPE 00) instead, how big would the raw DEFLATE data be?

*Answer:* **18 bytes**: the 3 header bits padded to one byte, 2 bytes of LEN, 2 bytes of NLEN, then the 13 raw bytes. The fixed-Huffman block took 8 bytes. Encoders compare the cost of stored, fixed and dynamic blocks and keep the smallest.

> **warn:** "gzip" and "DEFLATE" are not interchangeable byte streams. Feeding a gzip file to a raw-DEFLATE or zlib decoder fails on the header, and the reverse fails the same way. In zlib's API the `windowBits` argument selects the wrapper: 8 to 15 for zlib, negative values for raw DEFLATE, and 16 added for gzip.

> **key:** DEFLATE = LZ77 tokens + two canonical Huffman codes per block, with lengths and distances split into a Huffman-coded bucket and raw extra bits. Blocks are stored, fixed or dynamic; zlib and gzip are thin wrappers that add a header and a checksum.

**Quiz:** How does DEFLATE encode a match length of 20?
A. Symbol 269 followed by 2 extra bits with value 1
B. Symbol 20 from the literal range
C. Symbol 277 followed by 4 extra bits
D. Three repeat codes of length 6 plus a literal

*Answer:* A. Symbol 269 followed by 2 extra bits with value 1. Symbol 269 covers lengths 19 to 22 and has 2 extra bits; 20 is the second value in the bucket, so the extra bits hold 1. Symbols 0 to 255 are literal bytes, never lengths, and 277 covers 67 to 82.

**Quiz:** Which statement about the gzip and zlib wrappers is correct?
A. zlib uses Huffman coding and gzip uses arithmetic coding
B. Both wrap the same DEFLATE data; gzip adds a 10-byte header and a CRC-32 plus size trailer, zlib a 2-byte header and an Adler-32
C. gzip allows a 64 KiB window while zlib allows only 32 KiB
D. HTTP's deflate encoding is defined as raw DEFLATE with no wrapper

*Answer:* B. Both wrap the same DEFLATE data; gzip adds a 10-byte header and a CRC-32 plus size trailer, zlib a 2-byte header and an Adler-32. Both carry identical DEFLATE streams with the same 32 KiB window; only the header and checksum differ. RFC 9110 defines HTTP's `deflate` as the zlib format, while noting that some servers wrongly send raw DEFLATE.

## Lesson 11: LZ4 and Snappy: byte-aligned formats built for speed

Some systems care more about CPU time than bytes: a database compressing pages on every write, a cache holding compressed values in RAM, a file system compressing blocks on the fly, an RPC layer on a fast network. For them even DEFLATE's Huffman decoding is too slow. **LZ4** (by Yann Collet) and **Snappy** (from Google) keep only the LZ77 half. Both specs say it in nearly the same words: an LZ77-type compressor with a fixed, byte-oriented encoding and no entropy coding back end.

Byte-oriented means every field starts on a byte boundary. The decoder never extracts individual bits or looks up Huffman tables; it reads whole bytes and copies memory.

An LZ4 block (from the LZ4 Block Format spec) is a series of **sequences**. Each sequence is:

1. A **token** byte. Its high 4 bits give the number of literals; its low 4 bits give the match length minus 4 (the minimum match). The value 15 in either field means "read more length bytes": each following byte is added, and a byte of 255 means another byte follows.
2. The literal bytes themselves.
3. A 2-byte little-endian **offset**, 1 to 65,535 (so the window is 64 KB).
4. Any extra match-length bytes.

The last sequence holds only literals. The spec also requires the last 5 bytes of a block to be literals and the last match to start at least 12 bytes before the end, rules that let decoders copy in wide chunks without checking bounds on every byte.

```
import subprocess, struct
data = b"abcabcabcabcabcabcabcabc, hello!"
frame = subprocess.run(["lz4", "-9", "-c", "--no-frame-crc"], input=data,
                       capture_output=True).stdout
flg = frame[4]; i = 7 + (8 if flg & 0x08 else 0)     # magic, FLG, BD, [size], HC
size = struct.unpack("<I", frame[i:i + 4])[0]
block = frame[i + 4:i + 4 + (size & 0x7fffffff)]
print(block.hex(" "), len(block), "bytes")
out, p = bytearray(), 0
while True:
    token = block[p]; p += 1
    lit = token >> 4
    if lit == 15:
        while True:
            b = block[p]; p += 1; lit += b
            if b != 255: break
    out += block[p:p + lit]; p += lit
    if p == len(block): break                          # last sequence: literals only
    off = block[p] | block[p + 1] << 8; p += 2
    ml = (token & 15) + 4
    if token & 15 == 15:
        while True:
            b = block[p]; p += 1; ml += b
            if b != 255: break
    for _ in range(ml): out.append(out[-off])
print(bytes(out) == data)
```
*Output: 3f 61 62 63 03 00 02 80 2c 20 68 65 6c 6c 6f 21 16 bytes, then True. The 32-byte input became a 16-byte block holding two sequences.*

**Animation: Reading the 16-byte LZ4 block**
1. Token 0x3f: high nibble 3 means 3 literals; low nibble 15 means the match length is at least 4 + 15 = 19 and extra bytes follow.
2. The 3 literal bytes: 61 62 63, that is abc.
3. Offset 03 00, little-endian: 3. Then the extra length byte 02: match length 19 + 2 = 21. Copy 21 bytes from 3 back, an overlapping copy that writes abc seven more times, eight in all with the literals.
4. Token 0x80: 8 literals and no match. ', hello!' fills the rest, and the block ends after its literals, as the format requires.

Why it is fast: the decoder loop is "read token, copy literals, read offset, copy match", with no bit reading and no tables, and implementations copy 8 or 16 bytes at a time. The default encoder uses a single hash table lookup per position and no chains; `LZ4_compress_fast` takes an acceleration factor that gives up ratio for speed, each step adding roughly 3% speed according to `lz4.h`. **LZ4 HC** is a slower encoder for the *same* format that searches harder.

Measured on RFC 9110 with each tool's built-in benchmark on one laptop core: LZ4 compresses at 545 MB/s and decompresses at 3.4 GB/s with ratio 2.26; LZ4 HC level 9 compresses at 29 MB/s with ratio 3.12 and still decompresses at 3.4 GB/s. zstd level 1 on the same file: 363 MB/s, 1.1 GB/s, ratio 3.27.

**Animation: RFC 9110 on one laptop core: speed against ratio**
1. Decompression speed in MB/s. LZ4 decodes about three times faster than zstd level 1, and LZ4 HC output decodes just as fast as plain LZ4.
2. Ratio times 1,000 on the same scale: LZ4 2.26, LZ4 HC 3.12, zstd level 1 3.27. zstd's entropy stage buys a better ratio at lower speed.

**Snappy** is similar in spirit. A stream starts with the uncompressed length as a varint (7 bits per byte, high bit set if more bytes follow). Each element starts with a tag byte whose low 2 bits choose: literal, copy with a 1-byte offset (length 4 to 11, offset up to 2,047), copy with a 2-byte offset or copy with a 4-byte offset. The reference compressor works in 64 KiB blocks. On the Silesia corpus (a standard benchmark set of real files: text, executables, databases, images), the zstd README's table, measured with the in-memory benchmark lzbench, lists Snappy at 520 MB/s compression, 1,500 MB/s decompression and ratio 2.089, against LZ4's 675 MB/s, 3,850 MB/s and 2.101 (on a different machine from the measurements above).

A raw LZ4 block carries no sizes or checksums; the caller stores them, as databases already do for pages. The **LZ4 frame format** wraps blocks for files and streams: the magic bytes 04 22 4D 18, a descriptor with flags and a maximum block size (64 KB, 256 KB, 1 MB or 4 MB), the blocks, an end mark and optional xxHash-32 checksums. The `lz4` command writes frames, which is why the code above skips a header to reach the block.

**Predict:** What is the best compression ratio LZ4 can reach, for example on 100 MiB of zero bytes?

*Answer:* About **250 to 1**, as the spec says. A long match needs one extra length byte per 255 bytes copied, so the output can never fall below about 1/255 of the input. Measured: 104,857,600 zero bytes became 411,590 bytes with `lz4 -9`, a ratio of 255. zstd -19, which entropy-codes its lengths, turned the same input into 3,239 bytes (without its optional checksum).

> **warn:** Incompressible data still costs a little: the LZ4 spec notes that a non-compressible block grows by about 0.4%, because literal runs need a length byte every 255 bytes. And a high LZ4 level does not change decoder cost; picking LZ4 HC for data written once and read once mostly wastes encoder CPU.

> **key:** LZ4 and Snappy are LZ77 with byte-aligned tokens and no entropy coding. They give up ratio (about 2.1 to 2.3 on text) for decoders running at several GB/s per core and very cheap encoders.

**Quiz:** An LZ4 token byte is 0x52. What does it say?
A. 2 literals, then a match of length 5
B. 5 literals, then a match of length 2
C. 5 literals, then a match of length 6
D. 82 literals and no match

*Answer:* C. 5 literals, then a match of length 6. The high nibble (5) is the literal count and the low nibble (2) is the match length minus the minimum of 4, so the match copies 6 bytes. A match length of 2 is impossible in LZ4.

**Quiz:** An in-memory cache stores 4 KB values, compresses each on write and decompresses on every read, and the service is CPU-bound. Which choice fits best?
A. Brotli at quality 11, for the best ratio
B. zstd at level 19
C. LZ4 at the default level
D. gzip at level 9

*Answer:* C. LZ4 at the default level. Reads dominate and CPU is the bottleneck, so decode speed and cheap encoding matter most. LZ4 decodes several times faster than the others and its default encoder is fast. Brotli 11 and zstd 19 spend a great deal of encoder CPU on every write.

## Lesson 12: Zstandard: sequences, FSE, repeat offsets and levels

Zstandard (zstd) was created by Yann Collet at Facebook and its format is specified in RFC 8878 (2021). It combines what earlier lessons built: LZ77 matching with large windows, Huffman coding for literal bytes, FSE (tANS) for everything else, a memory of recent offsets, and an optional trained dictionary. One format covers levels from very fast negative levels (`--fast`) up to 22, while decompression speed stays roughly constant.

Tiny picture first: zstd splits each block's LZ77 output into two streams. All literal bytes go, concatenated, into a **literals section**. Each match becomes a **sequence**: (literal length, offset, match length), meaning "copy the next *literal length* bytes from the literals section, then copy *match length* bytes from *offset* back".

**Animation: Inside a zstd frame**
1. A frame starts with the magic number 0xFD2FB528 and a header: window size, optional content size, optional dictionary ID, and whether a checksum follows.
2. Then come blocks of at most 128 KB of content each. A block is raw (stored), RLE (one byte repeated) or compressed. Blocks may reference data from earlier blocks in the same frame.
3. A compressed block holds a literals section, Huffman-coded in 1 or 4 streams with codes of at most 11 bits, and a sequences section.
4. In the sequences section, each of the three numbers becomes a code plus extra bits. The three code streams are FSE-coded and their bits interleaved in one backward-read bitstream.
5. An optional 4-byte checksum (the low 32 bits of XXH64 of the decompressed data) ends the frame. Frames are independent: concatenated frames decompress to the concatenated contents.

Why split literals from sequences? Literal bytes follow byte statistics, so a Huffman code over 256 symbols suits them, and splitting them into 4 streams lets a decoder work on four independent bitstreams at once, keeping a modern CPU's execution units busy (the idea studied in Giesen's "Interleaved entropy coders"). Lengths and offsets are numbers with skewed distributions over a few dozen codes, where FSE's fractional bits pay off. Each of the three FSE tables can be predefined, a single repeated symbol (RLE), reused from the previous block, or sent fresh.

Offsets are coded as an **offset code** $n$ plus $n$ extra bits: $\text{Offset\_Value} = 2^n + \text{extra}$. Values above 3 mean a real distance, $\text{Offset} = \text{Offset\_Value} - 3$. Values 1 to 3 are **repeat codes**: they refer to the three most recently used offsets, which start as 1, 4 and 8. Data with fixed-size records or table columns tends to reuse the same distance over and over, and a repeat code costs far fewer bits than spelling a large distance again. One exception: when a sequence has literal length 0, the codes shift by one (1 means the second slot, 2 the third, and 3 means the first slot minus one byte), because repeating the previous offset right after the previous match would just have extended that match.

**Animation: Repeat offsets, following the example table in RFC 8878**
1. Start of a frame: the three repeat slots hold 1, 4 and 8.
2. Offset_Value 1114 (literal length 11) is above 3, so it is a real offset: 1114 - 3 = 1111. It is pushed in front and 8 drops out.
3. Offset_Value 1 with literal length 22 means 'reuse repeat offset 1', distance 1111 again, coded in a couple of bits. Order is unchanged.
4. Offset_Value 2225 is real: 2222 is pushed in front.
5. Later the slots hold 3333, 1111, 2222. Offset_Value 2 (literal length 22) selects slot 2, distance 1111, which moves to the front.
6. Offset_Value 3 (literal length 33) selects slot 3, distance 2222, which rotates to the front: 2222, 1111, 3333. The slots always list offsets from most to least recently used.

The frame header's **window size** tells the decoder how much history to keep. RFC 8878 recommends that decoders support windows up to 8 MB and that encoders not exceed it by default, while allowing far more. The reference library's streaming decoder refuses windows above $2^{27}$ bytes (128 MB) unless told otherwise (`ZSTD_d_windowLogMax`). **Long-distance matching** (`--long`) adds a second match finder for repeats far back and raises the default window to 128 MB. Multithreaded compression (`-T`) splits the input into jobs; `zstd.h` notes its output differs from single-threaded output, though any decoder reads both.

```
$ zstd -3 rfc9110.txt -o r.zst
$ zstd -lv r.zst
# Zstandard Frames: 1
DictID: 0
Window Size: 491 KiB (502941 B)
Compressed Size: 136 KiB (139060 B)
Decompressed Size: 491 KiB (502941 B)
Ratio: 3.6167
Check: XXH64 32076e15
```
*Real output, zstd v1.5.7. The input is smaller than level 3's window, so the frame simply declares the content size as its window, and the default checksum is on.*

**Animation: zstd levels on RFC 9110, one laptop core (zstd -b)**
1. Compression speed falls about 90 times from level 1 (363 MB/s) to level 19 (4.0 MB/s) as the strategy moves from fast hashing to optimal parsing.
2. Decompression speed: 1,104, 1,011, 1,125 and 1,251 MB/s. Higher levels produce fewer, longer sequences, so decoding does not slow down. Ratios: 3.27, 3.62, 4.00, 4.38.

**Predict:** A colleague compressed a 20 GB database dump with `zstd --long=31 -19`. Decompressing it on another machine with plain `zstd -d` fails. Why, and what fixes it?

*Answer:* The frame declares a window of up to $2^{31}$ bytes (2 GiB), above the decoder's default limit of $2^{27}$, so the reference decoder refuses it rather than allocate that much memory. Decompress with `zstd -d --long=31` (or raise the limit with `--memory`), on a machine that can afford the memory.

> **warn:** Level numbers are not comparable across codecs: zstd level 9, zlib level 9 and Brotli quality 9 are unrelated settings. Compare codecs by measured ratio and speed on your own data.

> **key:** zstd = LZ77 with large windows + Huffman-coded literals (4 streams) + FSE-coded (literal length, offset, match length) sequences + three repeat offsets. Levels change only the encoder's search; the decoder's work, and speed, stay about the same.

**Quiz:** In a zstd sequence with literal length 7, what does Offset_Value 1 mean?
A. Copy from 1 byte back
B. Copy from 4 bytes back, the second starting value
C. Use the most recently used offset (repeat offset 1)
D. End of the block

*Answer:* C. Use the most recently used offset (repeat offset 1). Offset values 1 to 3 are repeat codes. With a non-zero literal length, 1 selects Repeated_Offset1, the most recent offset. A real distance d is sent as Offset_Value d + 3, so 1 byte back would be Offset_Value 4.

**Quiz:** A sequence has offset code 5 and its 5 extra bits hold 7. What distance does it copy from?
A. 36
B. 39
C. 12
D. 35

*Answer:* A. 36. $\text{Offset\_Value} = 2^5 + 7 = 39$. That is above 3, so it is a real offset: $39 - 3 = 36$ bytes back.

## Lesson 13: Small messages and trained dictionaries

Compressors learn from the past, and a small message has no past. Take one JSON user record of about 330 bytes, like `{"login": "eli74608", "id": 78691696, "url": "https://api.example.com/users/eli74608", ...}`. LZ77 finds only the repeats inside those 330 bytes, the entropy coder must describe its code tables, and the format adds a header. Each record on its own barely shrinks, even though thousands of records share the same field names and URL patterns.

The experiment below uses 2,000 synthetic records of this shape: 1,500 for training and 500 for testing, averaging 329 bytes each.

**Animation: Average compressed size of one 329-byte JSON record**
1. Each record compressed on its own: gzip -9 gives 207 bytes and zstd -19 gives 200. Most of the redundancy is between records, where a lone record cannot see it.
2. Brotli quality 11 gives 172 bytes: its built-in dictionary of common words and web strings (lesson 14) gives it a small head start.
3. zstd -19 with a 4 KB dictionary trained on the 1,500 training records: 63.6 bytes per record, about 3 times smaller than without it.
4. For comparison, all 500 test records compressed together as one stream: 31.9 bytes each. Batching works best, when the application can wait to collect a batch.

A **dictionary** is a shared past. Encoder and decoder both preload the same bytes before the message, so back-references can point into them. zlib has had this for decades: the FDICT flag in RFC 1950 and `deflateSetDictionary`. zstd's dictionary format (RFC 8878, section 5) adds more than content: it starts with the magic number 0xEC30A437 and a Dictionary_ID, carries pre-built Huffman and FSE tables so even the first literals are coded well, and supplies starting repeat offsets. The frame header names the Dictionary_ID so a decoder can check it has the right one.

**Animation: A dictionary acts as history placed in front of the message**
1. Without a dictionary, the first bytes of a message have nothing to match, so they become literals.
2. With a dictionary, the decoder starts with its content already in the window. Field names and URL prefixes in the message match strings in the dictionary.
3. Only what is unique to this record, such as the login and the numbers, stays literal. The dictionary's entropy tables also code those literals well from the first byte.

```
$ zstd --train rec/train/*.json --maxdict=4096 -o dict4k
$ zstd -19 -D dict4k rec/test/1500.json -o 1500.zst
$ zstd -d -D dict4k 1500.zst -o 1500.json.out
# totals over the 500 test records, each compressed alone (a shell loop over the files):
raw 164386 gzip9 103313 zstd19 100098 zstd19+dict 31781 brotli11 85981
```
*Training, compressing and decompressing with a dictionary. The last line is real output; the same dictionary must be passed to the decompressor.*

Training picks byte strings that occur in many samples. The zstd home page states the main limits: training only works when samples are correlated, a dictionary works best for one type of data ("there is no universal dictionary"), and the gains matter mostly for the first few KB, after which the message's own history takes over. In practice a dictionary is a versioned artifact: store its ID with the data, keep old dictionaries for as long as data compressed with them exists, and retrain when the data's shape changes.

HTTP now standardizes this for the web. **Compression Dictionary Transport** (RFC 9842, 2025) lets a server mark a response with `Use-As-Dictionary`; on a later request the browser sends `Available-Dictionary` with the stored dictionary's hash and advertises `dcb` and `dcz` in `Accept-Encoding`. The server can then send, for example, a new version of a JavaScript bundle compressed with the old version as the dictionary (`Content-Encoding: dcb` for Brotli or `dcz` for zstd), so only the changes cost bytes.

**Predict:** A logging agent sends each 200-byte log line in its own compressed message. What two changes would cut the bytes on the wire the most?

*Answer:* **Batch** lines (for example a few hundred per message, as Kafka producers batch records) so the compressor sees many similar lines at once, or, when latency forbids batching, use a **trained dictionary** built from sample log lines. In the measurement above, batching beat the dictionary (31.9 against 63.6 bytes per record), and both beat compressing records alone (200 bytes) by far.

> **warn:** Dictionaries widen the attack surface. RFC 8878 warns that third-party dictionaries may cause resource-exhaustion problems in decoders, and RFC 9110 warns that letting secrets and attacker-controlled content share one compression context enables BREACH-style attacks (lesson 16), and RFC 9842 only allows a transported dictionary for same-origin or CORS-readable responses. A dictionary trained on samples containing secrets also embeds those secrets in a file you will distribute.

> **key:** Small messages compress badly because they have no history. Fix it by batching messages or by sharing history in advance: a trained dictionary, identified by an ID and distributed alongside the decoder.

**Quiz:** Why does a single 300-byte JSON record compress poorly with zstd, even at level 19?
A. zstd cannot compress JSON
B. There is little repetition inside one record, and frame headers and code tables are a large share of a small output
C. Level 19 is too slow to finish on small inputs
D. zstd's 128 KB block size wastes space on small inputs

*Answer:* B. There is little repetition inside one record, and frame headers and code tables are a large share of a small output. LZ77 can only match against earlier bytes of the same message, and a short record repeats little within itself; fixed costs such as headers and table descriptions do not shrink with the input. Blocks are at most 128 KB, not padded to that size.

**Quiz:** A service compresses each 400-byte API response with a zstd dictionary. After a release adds new fields, the ratio slowly gets worse. What is the right response?
A. Raise the compression level until the ratio recovers
B. Switch to LZ4
C. Delete the old dictionary and replace it in place under the same ID
D. Train a new dictionary from current responses, give it a new ID, and keep the old one for data compressed with it

*Answer:* D. Train a new dictionary from current responses, give it a new ID, and keep the old one for data compressed with it. The dictionary was trained on the old shape of the data, so new fields find no matches. Retraining fixes that, but frames record which dictionary they need, so the old one must stay available; reusing an ID would make old frames decode with the wrong dictionary.

## Lesson 14: Brotli: a static dictionary and context modeling

Brotli was designed at Google by Jyrki Alakuijala and Zoltan Szabadka and specified in RFC 7932 (2016). It is the `br` HTTP content encoding and part of the WOFF 2.0 web font format. Like DEFLATE it is LZ77 plus Huffman ("prefix codes" in the RFC), but it adds a sliding window of up to 16 MiB minus 16 bytes, a **built-in static dictionary**, **context modeling** for literals, and several code tables per block that it can switch between.

Tiny example: a 330-byte HTML snippet (a form with a title, a stylesheet link and a submit button). gzip -9 makes it 239 bytes and zstd -19 242 bytes. Brotli quality 11 makes it **101 bytes**.

**Animation: A 330-byte HTML snippet, compressed alone**
1. gzip -9 (239 bytes) and zstd -19 (242 bytes) have nothing to match in such a short input, so they save little.
2. Brotli -q 11 needs 101 bytes: words like DOCTYPE, stylesheet, container and placeholder can be references into its static dictionary instead of literals.

The **static dictionary** is 122,784 bytes of words and phrases, listed in Appendix A of RFC 7932, and every decoder has it built in. A copy whose distance points further back than the window (or than the output produced so far) is not an error: it selects a dictionary word, of length 4 to 24. Each word can also be emitted in any of **121 transforms**, such as uppercasing the first letter or the whole word, dropping up to 9 letters from either end, or adding a prefix or suffix like a space, " the " or ", ", so one stored word covers many spellings.

```
import re
rfc = open("rfc7932.txt").read()            # https://www.rfc-editor.org/rfc/rfc7932.txt
start = rfc.index("Appendix A.  Static Dictionary Data")
hex_lines = re.findall(r"^\s+([0-9a-f]{64})\s*$", rfc[start:start + 3000], re.M)
print(bytes.fromhex("".join(hex_lines))[:128])
```
*Output: b'timedownlifeleftbackcodedatashowonlysitecityopenjustlikefreeworktextyearoverbodyloveformbookplaylivelinehelphomesidemorewordlong'. The dictionary starts with the 4-letter words, packed without separators.*

**Context modeling** applies lesson 2's observation that the previous bytes predict the next one. For each literal, Brotli computes a **context ID** from the last two output bytes p1 and p2, using one of four context modes chosen per block type: LSB6 (the low 6 bits of p1), MSB6 (the high 6 bits of p1), UTF8 (a function of p1 and p2 tuned for text) and Signed (tuned for signed integers). That gives 64 possible contexts. A **context map** then assigns each (block type, context ID) pair to one of the meta-block's literal prefix codes, so literals after a letter, after a space and after punctuation can each use their own code.

**Animation: How Brotli picks the prefix code for the next literal**
1. The last two output bytes, p2 and p1, are the context. Here the text so far ends in th, and the next literal is e.
2. The block type's context mode turns them into a context ID from 0 to 63. In LSB6 mode it is just p1 AND 0x3f; 'h' (0x68) gives 40.
3. The context map sends (block type, context 40) to one of a small number of prefix codes, here code 3, built from literals that followed similar contexts.
4. Code 3 gives e a short codeword, because e is common after h. A full order-1 model (one code per previous byte) cut RFC 1951's literal cost from 4.3 to 3.1 bits per byte in lesson 2.

Two more refinements. **Block types**: a meta-block can hold several literal codes, several insert-and-copy codes and several distance codes, and switch between them as the data changes character, for example between markup and prose. **Distance shortcuts**: distance codes 0 to 3 mean the last, second-to-last, third-to-last and fourth-to-last distances, and further codes mean small adjustments such as "last distance minus 1", similar in spirit to zstd's repeat offsets.

Brotli's quality ranges from 0 to 11. On RFC 9110 (502,941 bytes): quality 5 gives 129,713 bytes, quality 9 gives 121,237 and quality 11 gives 108,502, smaller than zstd -19's 114,934. Speed is the cost: timed as whole processes on one laptop over two runs, quality 5 took under 0.1 s, zstd -19 about 0.4 s and quality 11 about 1.4 to 1.6 s. Quality 11 suits static assets compressed once at build time and served many times; dynamic responses are usually compressed at lower qualities. The CLI's `--large_window` option produces large-window Brotli, an extension outside RFC 7932 that standard decoders reject.

**Predict:** Would Brotli's static dictionary help much on a 50 MB binary database file?

*Answer:* Hardly. The dictionary holds natural-language words and web strings, which a binary file rarely contains, and across 50 MB the file's own history provides far more matches than a 122,784-byte dictionary could. Brotli's edge is largest on small web text: HTML, CSS, JavaScript and JSON, compressed one response at a time.

> **warn:** A higher Brotli quality never makes decoding meaningfully harder, but it can make encoding dramatically slower, well over 10 times between quality 5 and 11 in the timing above. Compressing every dynamic response at quality 11 can make the server's CPU, not the network, the bottleneck.

> **key:** Brotli = DEFLATE-style LZ77 and prefix codes, plus a 122,784-byte built-in dictionary with 121 transforms per word, literal codes chosen by a context from the last two bytes, and switchable block types. It shines on small web text.

**Quiz:** A Brotli decoder reads a copy whose distance is larger than both the window and the number of bytes decoded so far. What does it do?
A. Rejects the stream as corrupt
B. Treats the copy as a reference to a word in the static dictionary, possibly transformed
C. Copies zeros
D. Wraps around to the start of the window

*Answer:* B. Treats the copy as a reference to a word in the static dictionary, possibly transformed. RFC 7932, section 8: such a distance selects a static dictionary word of length 4 to 24, and the excess distance also encodes which of the 121 transforms to apply. Only transform IDs above 120 or invalid lengths make the stream invalid.

**Quiz:** In LSB6 context mode, what is the context ID when the previous byte p1 is 'e' (0x65)?
A. 37
B. 25
C. 101
D. 6

*Answer:* A. 37. LSB6 keeps the six least significant bits of p1: 0x65 AND 0x3f = 0x25 = 37. The value 101 is the full byte; keeping 6 bits gives 64 possible contexts.

## Lesson 15: Choosing a codec and level: ratio, speed and where time goes

Three situations, three different right answers. Nightly database backups go to cloud storage over a slow link and are rarely read. A website serves the same JavaScript bundle a million times a day. Two services exchange small RPC messages over a 25 Gbit/s network. Which codec fits each depends on a few questions: how fast is the link or disk, how often is the data read compared with written, how big is each message, and how much CPU can be spent?

Start with what each codec achieves on the same input. All numbers below are measured with the command-line tools on RFC 9110 (502,941 bytes of English text).

**Animation: Compression ratio on RFC 9110**
1. Speed-first: LZ4 at 2.26, and the long-standing default gzip -6 at 3.60. zstd's default level 3 matches gzip's ratio at several times its speed (lesson 9).
2. Middle ground: Brotli quality 5 at 3.88. Then strong settings: zstd -19 at 4.38, xz -6 (LZMA2) at 4.50, Brotli 11 at 4.64.
3. bzip2 -9 wins on this text at 4.88. It uses the Burrows-Wheeler block-sorting transform and Huffman coding, not LZ77, and does well when a character's context predicts it, as in English text.

Ratio is only half the picture. Here is a simple model of sending $S$ bytes over a link of bandwidth $B$: compress at speed $c$, send $S/r$ bytes at ratio $r$, decompress at speed $d$. If the stages run one after another, each megabyte costs the time below. Real pipelines overlap the stages, so the total moves towards the slowest single stage, but the model shows where time goes.

$$
t_{\text{per MB}} = \frac{1}{c} + \frac{1}{r\,B} + \frac{1}{d} \qquad \text{versus} \qquad \frac{1}{B} \text{ uncompressed}
$$
*Speeds c, d and bandwidth B in MB/s give seconds per MB. Compression pays off only when the transfer time it saves exceeds the CPU time it costs.*

**Animation: Time to move 1 MB, serial model (ms, log scales)**
1. On a 10 MB/s link (80 Mbit/s), transfer dominates: zstd -1 needs 37 ms per MB against 100 ms uncompressed, and even zlib -1 halves the time.
2. Around 100 MB/s, zstd -1 (6.1 ms) and LZ4 (6.5 ms) still beat sending raw bytes (10 ms), but zlib -1 (15.7 ms) is already slower than not compressing.
3. Above about 250 MB/s for zstd -1 and 300 MB/s for LZ4, compressing in series adds latency. On fast networks compression is chosen to save money or capacity, not time, unless it is overlapped with transfer.

The curves use the speeds and ratios the zstd project publishes for the Silesia corpus (lzbench on a Core i7-9700K): zstd -1 at 510 MB/s compression, 1,550 MB/s decompression, ratio 2.896; zlib -1 at 105 and 390 MB/s, ratio 2.743; LZ4 at 675 and 3,850 MB/s, ratio 2.101. Your machine and data will differ, as this course's own laptop measurements did, so measure before deciding.

Rules of thumb that follow from the model and the earlier lessons:

- **Compressed once, read many times** (static web assets, packages, published datasets): spend encoder time. Brotli 11 or zstd 19 cost seconds once and save bytes on every download, and their decoders stay fast.
- **Written once, rarely read** (backups, cold logs): ratio and compression throughput both matter; mid-to-high zstd levels with several threads, or xz when size dominates.
- **Hot paths** (RPC, caches, database pages, file system blocks): LZ4, Snappy, or zstd at level 1 or a negative level.
- **Small messages**: batch them or use a trained dictionary (lesson 13).

Codecs appear inside many systems covered by other courses. Columnar storage and vectorized execution explains why Parquet applies lightweight encodings (dictionary, delta, bit-packing) before a general-purpose codec such as Snappy or zstd. File system internals shows ZFS's `compression=lz4`. Real-time multiplayer networking measures per-connection memory for WebSocket permessage-deflate. QUIC and HTTP/3 covers QPACK header compression, which, like HTTP/2's HPACK, codes header strings with a fixed Huffman code (RFC 7541, Appendix B). Streaming sensor pipelines covers Gorilla's delta-of-delta and XOR encoding for time series. On the web, the browser lists what it accepts (`Accept-Encoding: gzip, br, zstd`) and the server picks one; `zstd` and `br` are registered by RFC 8878 and RFC 7932.

**Predict:** A service sends 1 MB responses over a 10 Gbit/s (1,250 MB/s) internal network and compresses each with zlib level 6, which runs at about 25 MB/s per core. What limits throughput, and what would you change?

*Answer:* **The compressor.** At 25 MB/s per core it takes about 40 ms to compress 1 MB, while sending even the uncompressed megabyte takes 0.8 ms. Switch to LZ4 or zstd at level 1 or a negative level, or turn compression off on this link if network capacity is not the constraint.

> **warn:** Do not choose a codec from someone else's benchmark table alone. Ratios depend heavily on the data (text, JSON, logs, binaries, already-compressed media), and speeds on the CPU and compiler. A one-hour benchmark on a representative sample of your own data beats any table, including the ones in this course.

> **key:** Pick the codec from the workload: where the bytes go, how often they are read, how big each message is, and how much CPU you can spare. Fast links favour fast codecs; read-many data justifies slow encoders; small messages need batching or dictionaries.

**Quiz:** In the serial model with the same published speeds, which option moves 1 MB fastest over a 1,000 MB/s link?
A. zstd -1
B. Sending it uncompressed
C. zlib -1
D. LZ4

*Answer:* B. Sending it uncompressed. At 1,000 MB/s the raw megabyte takes only 1 ms to send. zstd -1 needs about 3.0 ms in total (2.0 ms of that is compression), LZ4 about 2.2 ms and zlib -1 about 12.5 ms. On a link this fast, compressing in series only adds time.

**Quiz:** A team publishes a 2 GB dataset that thousands of users will download. Which choice best fits?
A. LZ4, because it decompresses fastest
B. No compression, to save CPU
C. gzip -1, for compatibility
D. A strong setting such as zstd -19 (or xz): slow once to compress, smaller for every download, still fast to decompress

*Answer:* D. A strong setting such as zstd -19 (or xz): slow once to compress, smaller for every download, still fast to decompress. The file is compressed once and downloaded many times, so encoder time is paid once while bandwidth and storage savings repeat with every download. zstd's decompression speed barely depends on the level, so users do not pay for the higher setting.

## Lesson 16: Compression bombs, CRIME and BREACH, and corrupted streams

Compression changes the relationship between how big data looks and how big it is. That causes three classes of trouble: inputs that expand enormously (**bombs**), compressed sizes that leak secrets (**side channels**), and small corruptions that damage a lot of output (**error propagation**).

Start with the bomb. 100 MiB of zero bytes (104,857,600 bytes) compresses with gzip -9 to 101,941 bytes, with LZ4 -9 to 411,590, with zstd -19 to 3,239 (without its optional checksum) and with Brotli 11 to just 93 bytes.

**Animation: 100 MiB of zeros, compressed (bytes)**
1. gzip -9: 101,941 bytes, a ratio of 1,029. DEFLATE needs a few bits per 258-byte match, which caps its ratio near 1,000.
2. LZ4 -9: 411,590 bytes, a ratio of 255, the limit set by one length byte per 255 bytes copied.
3. zstd -19: 3,239 bytes (ratio 32,373) and Brotli 11: 93 bytes (over 1,000,000 to 1). A small upload can demand enormous memory or disk if the receiver decompresses it without limits.

Defences: decompress in a streaming fashion with a hard cap on output, never preallocate from a size field the sender controls, and cap the window or memory a frame may request. RFC 8878 requires zstd decoders to control memory and specifically warns about a Frame_Content_Size smaller than the real output used to trigger overflows; the reference streaming decoder rejects windows above 128 MB by default. Nested archives (a zip of zips) need a limit on depth and on total output too.

```
import zlib

def safe_inflate(blob, limit=10 * 2**20, chunk=64 * 1024):
    d = zlib.decompressobj(16 + 15)            # gzip wrapper
    out, data = bytearray(), blob
    while not d.eof:
        piece = d.decompress(data, chunk)     # produce at most `chunk` bytes per call
        if not piece and not d.unconsumed_tail:
            raise ValueError("truncated input")
        out += piece
        if len(out) > limit:
            raise ValueError(f"output exceeds {limit} bytes; refusing")
        data = d.unconsumed_tail
    return bytes(out)

c = zlib.compressobj(9, zlib.DEFLATED, 16 + 15)
bomb = c.compress(bytes(100 * 2**20)) + c.flush()  # 100 MiB of zeros, gzip format
print(len(bomb), "compressed bytes")
print(safe_inflate(zlib.compress(b"hello " * 3, wbits=31)))
try:
    safe_inflate(bomb)
except ValueError as e:
    print(e)
```
*Output: 101941 compressed bytes; b'hello hello hello '; output exceeds 10485760 bytes; refusing. The cap stops the bomb after about 10 MiB instead of 100 MiB.*

Now the side channel. Compression makes output shorter when the input repeats itself. If an attacker can put their own text into a response that also contains a secret, and can see the encrypted response's length, they can guess the secret one character at a time: a guess that matches the secret becomes a back-reference and makes the output shorter. **CRIME** (Duong and Rizzo, 2012) used this against TLS-level compression to steal cookies; **BREACH** (Gluck, Harris and Prado, 2013) applied it to ordinary HTTP response compression. RFC 7457 summarizes both, and RFC 8878 states the rule: never compress a secret together with data supplied by a third party.

```
import zlib
SECRET = "csrf_token=k9QzX2"
def response_size(reflected):        # the page echoes the attacker's search term next to a secret
    body = f"<p>Results for {reflected}</p><input name=csrf value='{SECRET}'>"
    return len(zlib.compress(body.encode(), 9))

alphabet = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
known = "csrf_token="
for _ in range(3):
    sizes = {c: response_size(known + c) for c in alphabet}
    best = min(sizes, key=sizes.get)
    print(f"after '{known}': '{best}' gives {sizes[best]} bytes, others up to {max(sizes.values())}")
    known += best
```
*Output: after 'csrf_token=': 'k' gives 70 bytes, others up to 71; after 'csrf_token=k': '9' gives 70; after 'csrf_token=k9': 'Q' gives 70. Encryption hides the bytes but not the length.*

**Animation: Compressed response size for six guesses of the next secret character**
1. Guessing after csrf_token=: only k makes the response 70 bytes; every other guess gives 71, because k extends the match against the real token.
2. Next character: after csrf_token=k, the guess 9 is the one that shrinks the output.
3. Then Q. One byte of length difference per guess is enough here; real attacks add tricks to get past Huffman coding and padding noise, and at most 62 guesses per character recover the token one character at a time.

Mitigations, from the BREACH authors and RFC 9110 section 17.6: do not compress responses that mix secrets with attacker-controlled input, or keep them in separate compression contexts; mask or randomize secrets such as CSRF tokens on every response so there is nothing stable to guess. Disabling TLS-level compression stopped CRIME, but BREACH needs application-level fixes. RFC 9110 points to HPACK, HTTP/2's header compression, as an example of a scheme designed so that it is not considered exploitable in its limited use.

Finally, corruption. A compressed stream is a chain of dependencies: Huffman codes define where the next symbol starts, and back-references copy earlier output. Flipping one random bit in a zlib-compressed copy of RFC 9110, ten separate times, and decoding the raw DEFLATE data while ignoring its checksum: every run decoded without any error, with between 2 and 491 bytes wrong when the flip hit a literal or extra bits, and 37,224 to 342,202 bytes wrong when it shifted the bit alignment so that everything after it was garbage. Only the checksum catches this: zlib's Adler-32, gzip's CRC-32, zstd's optional XXH64-based checksum (on by default in the CLI) and the LZ4 frame's xxHash-32.

The same dependency chain rules out random access: RFC 8878 and RFC 7932 both state that their formats do not attempt to allow it. Systems that need to seek compress data in independent chunks (database pages, Parquet pages, separate zstd frames), which costs ratio. Measured with zlib level 6 on RFC 9110: 4 KiB chunks give a ratio of 2.57, 64 KiB chunks 3.41, 256 KiB chunks 3.57, and the whole file 3.60.

**Predict:** One byte in the middle of a gzip file was corrupted on disk. What will `gzip -d` most likely report, and how much of the output is affected?

*Answer:* gzip detects it at the end through the CRC-32 (or earlier if the damaged bits form an invalid code) and reports the file as corrupt. The damage itself can be tiny or can garble everything after the flip, depending on whether it broke the bit alignment, and any later back-reference into damaged output spreads the error further. Independent chunks, as in zip archives or framed formats, limit the damage to one chunk.

> **warn:** Decompressors parse untrusted input, so they are attack surface. RFC 8878 asks implementers to fuzz-test decoders for out-of-bounds reads and writes. Use maintained libraries, keep them updated, and run decompression of untrusted data with memory and output limits.

> **key:** Cap decompressed output and memory, never compress secrets together with attacker-controlled data, and rely on checksums because corrupted streams often decode silently. Independent chunks buy random access and damage containment at some cost in ratio.

**Quiz:** Which condition is NOT required for a BREACH attack on a web page?
A. The server compresses HTTP responses
B. TLS-level compression is enabled
C. The response reflects attacker-controlled input
D. The response body contains a secret the attacker wants

*Answer:* B. TLS-level compression is enabled. BREACH works through ordinary HTTP response compression, so disabling TLS compression (the fix for CRIME) does not stop it. It needs compressed responses that reflect attacker input next to a secret, plus the ability to observe response lengths.

**Quiz:** A service accepts gzip uploads and calls a library function that decompresses the whole body into memory. What is the most important fix?
A. Switch the accepted format from gzip to zstd
B. Reject uploads larger than 10 MB compressed
C. Decompress in a stream with a hard limit on total output size
D. Verify the CRC-32 before decompressing

*Answer:* C. Decompress in a stream with a hard limit on total output size. A 100 KB gzip upload can expand to 100 MB, and zstd or Brotli inputs to far more, so limiting the compressed size alone does not bound memory. The CRC-32 covers the decompressed data, so checking it requires decompressing first. Stream with an output cap.

## Lesson 17: Lab: build an LZ77 plus Huffman compressor and compare with zlib

Time to assemble the pieces into a working compressor of about 80 lines of Python, run it on RFC 1951 (download it from https://www.rfc-editor.org/rfc/rfc1951.txt as `rfc1951.txt`) and compare it with zlib. The plan:

1. An LZ77 parser with hash chains, as in lesson 9, with a 32 KiB window and matches of 3 to 258 bytes, plus a decoder to prove the round trip.
2. A size estimate: map tokens to DEFLATE's length and distance buckets (lesson 10), build Huffman codes (lesson 4) and add up codeword lengths plus extra bits.
3. Lazy matching, to see what one extra lookahead buys.

```
import collections, heapq, zlib, time

def parse(data, window=32768, max_chain=64):
    head, prev, out, i = {}, {}, [], 0          # hash chains keyed by 3-byte strings
    def insert(p):
        key = data[p:p + 3]; prev[p] = head.get(key); head[key] = p
    while i < len(data):
        best_len, best_dist, cand, steps = 0, 0, head.get(data[i:i + 3]), 0
        while cand is not None and i - cand <= window and steps < max_chain:
            n = 0
            while n < 258 and i + n < len(data) and data[cand + n] == data[i + n]:
                n += 1
            if n > best_len: best_len, best_dist = n, i - cand
            cand, steps = prev[cand], steps + 1
        if best_len >= 3:
            out.append((best_len, best_dist))
            for p in range(i, i + best_len): insert(p)
            i += best_len
        else:
            out.append(data[i]); insert(i); i += 1
    return out

def unparse(tokens):
    out = bytearray()
    for t in tokens:
        if isinstance(t, tuple):
            n, d = t
            for _ in range(n): out.append(out[-d])
        else: out.append(t)
    return bytes(out)
```
*Step 1: hash-chain LZ77. head maps each 3-byte string to its newest position; prev links each position to the previous one with the same 3 bytes. Python's dictionary stands in for a hash table.*

```
def code_and_extra(v, bases):                    # DEFLATE-style bucket: (code, extra bits)
    c = max(k for k, b in enumerate(bases) if b <= v)
    return c, (bases[c + 1] - bases[c] - 1).bit_length() if c + 1 < len(bases) else 0

LEN = [3,4,5,6,7,8,9,10,11,13,15,17,19,23,27,31,35,43,51,59,67,83,99,115,131,163,195,227,258]
DIST = [1,2,3,4,5,7,9,13,17,25,33,49,65,97,129,193,257,385,513,769,1025,1537,2049,
        3073,4097,6145,8193,12289,16385,24577,32769]

def huffman_lengths(freq):
    heap = [(w, i, [s]) for i, (s, w) in enumerate(freq.items())]
    heapq.heapify(heap); depth = collections.Counter(); n = len(heap)
    while len(heap) > 1:
        w1, _, a = heapq.heappop(heap); w2, _, b = heapq.heappop(heap)
        for s in a + b: depth[s] += 1
        heapq.heappush(heap, (w1 + w2, n, a + b)); n += 1
    return depth

def size_bits(tokens):
    lit, dist, extra = collections.Counter(), collections.Counter(), 0
    for t in tokens:
        if isinstance(t, tuple):
            lc, le = code_and_extra(t[0], LEN); dc, de = code_and_extra(t[1], DIST)
            lit[257 + lc] += 1; dist[dc] += 1; extra += le + de
        else: lit[t] += 1
    lit[256] += 1                                # end-of-block symbol
    L, D = huffman_lengths(lit), huffman_lengths(dist)
    return sum(lit[s] * L[s] for s in lit) + sum(dist[s] * D[s] for s in dist) + extra
```
*Step 2: DEFLATE-style buckets and a Huffman size estimate. Each match costs a length symbol, a distance symbol and their extra bits; the end-of-block symbol is counted once.*

```
data = open("rfc1951.txt", "rb").read()
t = time.perf_counter(); tokens = parse(data); dt = time.perf_counter() - t
assert unparse(tokens) == data
matches = sum(isinstance(x, tuple) for x in tokens)
print(f"{len(data)} bytes -> {len(tokens)} tokens ({matches} matches) in {dt:.2f} s")
print(f"LZ77 + Huffman estimate: {size_bits(tokens) // 8} bytes (code tables not counted)")
print(f"zlib level 6:            {len(zlib.compress(data, 6))} bytes")
```
*Step 3: run it. Output: 36944 bytes -> 6443 tokens (4362 matches) in a fraction of a second; LZ77 + Huffman estimate: 11407 bytes (code tables not counted); zlib level 6: 11138 bytes.*

The greedy parser lands within 2.4% of zlib level 6, but the comparison flatters it: the estimate leaves out the code tables, block headers and the zlib wrapper, and allows Huffman codes longer than DEFLATE's 15-bit limit. Searching harder barely helps: raising `max_chain` from 64 to 4,096 takes several times as long and only reaches 11,376 bytes. The window matters much more: 1 KiB gives 14,153 bytes, 4 KiB gives 12,150 and 32 KiB gives 11,407.

```
def parse_lazy(data, window=32768, max_chain=64):
    head, prev, out, i = {}, {}, [], 0
    def insert(p):
        key = data[p:p + 3]; prev[p] = head.get(key); head[key] = p
    def longest(i):
        best_len, best_dist, cand, steps = 0, 0, head.get(data[i:i + 3]), 0
        while cand is not None and i - cand <= window and steps < max_chain:
            n = 0
            while n < 258 and i + n < len(data) and data[cand + n] == data[i + n]: n += 1
            if n > best_len: best_len, best_dist = n, i - cand
            cand, steps = prev[cand], steps + 1
        return best_len, best_dist
    while i < len(data):
        n, d = longest(i)
        if n >= 3:
            insert(i)
            n2, _ = longest(i + 1) if i + 1 < len(data) else (0, 0)
            if n2 > n:                     # a longer match starts one byte later
                out.append(data[i]); i += 1; continue
            out.append((n, d))
            for p in range(i + 1, i + n): insert(p)
            i += n
        else:
            out.append(data[i]); insert(i); i += 1
    return out

tokens = parse_lazy(data)
assert unparse(tokens) == data
print(len(tokens), "tokens,", size_bits(tokens) // 8, "bytes")
```
*Step 4: one-step lazy matching. Output: 6626 tokens, 11093 bytes: more tokens, since some matches become a literal plus a longer match, but 2.8% fewer bits than greedy.*

**Animation: Estimated size of RFC 1951 (36,944 bytes) under each variant**
1. Greedy hash-chain LZ77 with a 32 KiB window and Huffman coding: 11,407 bytes, against zlib level 6's 11,138 (which includes all headers and tables).
2. A 1 KiB window loses many repeats: 14,153 bytes. Checking 4,096 candidates per position instead of 64 gains almost nothing: 11,376.
3. Lazy matching is the cheap win: 11,093 bytes, below zlib's number, though ours still omits table and header costs.

**Predict:** zstd -19 compresses the same file to 10,585 bytes and Brotli 11 to 9,034. Name three techniques from this course that our lab compressor lacks and that could explain the gap.

*Answer:* Any three of: **optimal parsing** priced in bits (zstd's `btultra2`), **repeat offsets** (zstd) or the last-four-distances shortcut (Brotli), **fractional-bit entropy coding** of lengths and offsets (FSE), **context modeling** of literals and Brotli's **static dictionary** of English words, which suits an English RFC. The window is not the reason: almost every repeat in the 37 KB file is within 32 KiB of its earlier copy.

Exercises to go further:

- Write real bits: assign canonical codes from the Huffman lengths (lesson 5), pack them with a bit writer, then write a decoder that reads them back and checks the round trip.
- Enforce a 15-bit maximum code length and measure what it costs.
- Try a minimum match of 4 bytes, and a hash of 4 bytes, and see how ratio and speed move.
- Split the input into blocks with separate Huffman tables and see whether per-block statistics pay for their headers.

> **key:** A complete LZ77 plus Huffman compressor fits in about 80 lines and gets close to zlib. Most remaining gains come from better parsing, cheaper repeat distances and better literal models, not from more brute-force search.

**Quiz:** Our estimate (11,093 bytes with lazy matching) is slightly below zlib's 11,138. Why does that not mean our compressor beats zlib?
A. zlib uses arithmetic coding, which is measured differently
B. Our estimate omits code tables, block headers and the wrapper, and ignores the 15-bit code length limit
C. zlib uses a smaller window
D. Python integers make our tokens smaller

*Answer:* B. Our estimate omits code tables, block headers and the wrapper, and ignores the 15-bit code length limit. zlib's size is a real, decodable file including headers, Huffman table descriptions and the Adler-32 checksum, all under DEFLATE's limits. Our number counts only codeword bits and extra bits. Both use a 32 KiB window and Huffman coding.

**Quiz:** In the lab, which change helped compression most for the least extra work?
A. Raising max_chain from 64 to 4,096
B. Shrinking the window to 4 KiB
C. Lazy matching with one byte of lookahead
D. Raising the maximum match length beyond 258

*Answer:* C. Lazy matching with one byte of lookahead. Lazy matching cut the estimate from 11,407 to 11,093 bytes with one extra search per match. A 64 times longer chain search gained only 31 bytes, and a smaller window made things worse (12,150 bytes at 4 KiB).

## Sources

- [Shannon, A Mathematical Theory of Communication (1948)](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf)
- [MacKay, Information Theory, Inference, and Learning Algorithms (chapters 5 and 6)](https://www.inference.org.uk/itprnn/book.pdf)
- [Huffman, A Method for the Construction of Minimum-Redundancy Codes (1952)](https://compression.ru/download/articles/huff/huffman_1952_minimum-redundancy-codes.pdf)
- [Witten, Neal and Cleary, Arithmetic Coding for Data Compression (CACM 1987)](https://web.stanford.edu/class/ee398a/handouts/papers/WittenACM87ArithmCoding.pdf)
- [Duda, Asymmetric numeral systems: entropy coding combining speed of Huffman coding with compression rate of arithmetic coding (arXiv 1311.2540)](https://arxiv.org/abs/1311.2540)
- [Giesen, rANS notes](https://fgiesen.wordpress.com/2014/02/02/rans-notes/)
- [Giesen, Interleaved entropy coders (arXiv 1402.3392)](https://arxiv.org/abs/1402.3392)
- [Collet, Finite State Entropy: a new breed of entropy coder](https://fastcompression.blogspot.com/2013/12/finite-state-entropy-new-breed-of.html)
- [RFC 1951: DEFLATE Compressed Data Format Specification 1.3](https://www.rfc-editor.org/rfc/rfc1951.html)
- [RFC 1950: ZLIB Compressed Data Format Specification 3.3](https://www.rfc-editor.org/rfc/rfc1950.html)
- [RFC 1952: GZIP file format specification 4.3](https://www.rfc-editor.org/rfc/rfc1952.html)
- [zlib: algorithm.txt (deflate and inflate design)](https://github.com/madler/zlib/blob/develop/doc/algorithm.txt)
- [zlib source: deflate.c (configuration_table)](https://github.com/madler/zlib/blob/develop/deflate.c)
- [LZ4 Block Format Description](https://github.com/lz4/lz4/blob/dev/doc/lz4_Block_format.md)
- [LZ4 Frame Format Description](https://github.com/lz4/lz4/blob/dev/doc/lz4_Frame_format.md)
- [Snappy compressed format description](https://github.com/google/snappy/blob/main/format_description.txt)
- [RFC 8878: Zstandard Compression and the application/zstd Media Type](https://www.rfc-editor.org/rfc/rfc8878.html)
- [Zstandard home page (benchmarks, dictionary training)](https://meta.github.io/zstd/)
- [zstd source: clevels.h (level parameters)](https://github.com/meta/zstd/blob/dev/lib/compress/clevels.h)
- [RFC 7932: Brotli Compressed Data Format](https://www.rfc-editor.org/rfc/rfc7932.html)
- [RFC 9842: Compression Dictionary Transport](https://www.rfc-editor.org/rfc/rfc9842.html)
- [RFC 9110: HTTP Semantics (content codings; shared-dictionary attacks)](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 7457: Summarizing Known Attacks on TLS (CRIME, BREACH)](https://www.rfc-editor.org/rfc/rfc7457.html)
- [BREACH attack: how it works and mitigations](https://breachattack.com/)
