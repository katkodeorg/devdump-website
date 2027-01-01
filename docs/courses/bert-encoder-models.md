# BERT and encoder-only models: masked pretraining to ModernBERT

How BERT reads text in both directions: masked LM, next sentence prediction and fine-tuning. Then RoBERTa, ALBERT, ELECTRA, DeBERTa, ModernBERT, multilingual and domain encoders, and when an encoder beats an LLM.

LLMs and training · Core · 18 lessons · about 215 minutes · https://devdump.katkode.com/courses/bert-encoder-models

Why it matters: BERT made pretrain-then-fine-tune the default in NLP; encoders still power classification, NER, retrieval embeddings and rerankers, and knowing masked pretraining, [CLS] pooling and fine-tuning explains why they beat decoders on some tasks and not others.

Prerequisites: [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md), [Tokenization with Byte Pair Encoding (BPE)](https://devdump.katkode.com/courses/study-tokenization-bpe.md)

## What you will learn

- Explain why a bidirectional encoder cannot train on next-word prediction and how masking fixes it
- Apply BERT's 15% and 80-10-10 masking rule by hand and compute the masked LM loss
- Build BERT's input with [CLS], [SEP], segment and position embeddings, and count its 110M parameters
- Choose the right fine-tuning head for classification, sentence pairs, token tagging and span extraction
- Compare RoBERTa, ALBERT, DistilBERT, ELECTRA, DeBERTa and ModernBERT, and choose multilingual or domain-adapted encoders
- Explain why raw BERT vectors fail at cosine similarity and how Sentence-BERT fixes it
- Diagnose failed fine-tuning runs and choose a learning rate, step count and truncation
- Estimate the compute and latency of an encoder against a decoder LLM for a task

## Lesson 1: Reading in both directions: what encoder-only means

Here are three sentences with one hidden word. We gave them to BERT, the model this course is about, and it filled the gap:

- "she went to the ___ to withdraw cash." BERT says **bank** with probability 0.919.
- "she went to the ___ to swim." BERT says **pool** (0.262), then lake (0.218).
- "she went to the ___ to borrow a book." BERT says **library** (0.606).

The four words before the gap are the same in all three sentences. Only the words *after* the gap differ, and they decide the answer.

**Predict:** A left-to-right language model reads "she went to the" and must guess the next word. It cannot see later words. What can it do for these three sentences?

*Answer:* It gives the **same** guess for all three sentences, because its input is the same in all three. We ran BERT on "she went to the ___." with nothing after the gap: it guesses door (0.312), bathroom, kitchen, window. A model that reads only to the left is in that position for every word it predicts. The words that disambiguate "bank", "pool" and "library" come later.

A **language model** gives a probability to each possible next piece of text. GPT models predict each next token from the tokens on its left only. You saw how in *Attention and the Transformer*. A **causal mask** sets the attention score of every later position to minus infinity before the softmax. So token 4 can attend to tokens 1 to 4 and never to token 5.

A **bidirectional** model lets every token attend to every other token, left and right. The figure shows the two masks for our sentence.

**Animation: Which tokens each position may attend to**
1. Causal mask (decoder): row = the token that attends, column = the token it reads. 1 means allowed. The [MASK] row sees only she, went, to, the and itself.
2. Full mask (encoder): every row is all 1s. The [MASK] row now also reads 'to swim', the words that make 'pool' likely.
3. The cells that differ are the upper triangle: 21 of the 49 pairs. An encoder uses them; a decoder must not, or it could read the word it is asked to predict.

The 2017 Transformer had two stacks. The **encoder** reads the input with the full mask and outputs one vector per input token. The **decoder** generates output tokens with a causal mask, and it reads the encoder's vectors through cross-attention. Later models kept one half or both:

- **Encoder-decoder** (the 2017 translation model, T5): the encoder reads the input, the decoder writes the output.
- **Decoder-only** (GPT and most chat LLMs): one causal stack that reads and writes in one sequence.
- **Encoder-only** (BERT and the models in this course): one stack with the full mask. It outputs a **contextual vector** for each token: a vector that depends on the whole sentence. It does not generate text.

**Animation: Three ways to use the Transformer**
1. Encoder-only: text goes in, one contextual vector per token comes out. A small task layer on top turns those vectors into a label, a tag per token or a span.
2. Decoder-only: the causal stack predicts the next token, appends it and runs again. This loop generates text.
3. Encoder-decoder: the encoder reads the source once; the decoder generates and reads the encoder's vectors through cross-attention.

BERT appeared in October 2018 (Devlin, Chang, Lee and Toutanova, Google). Two earlier models set the scene, and BERT's paper compares itself with both.

**ELMo** (Peters et al., 2018) trained two separate LSTM language models: one reads left to right, one reads right to left. An LSTM is a recurrent network that reads one token at a time. Each token's ELMo vector joins the two directions. The final model has 2 biLSTM layers with 4,096 units and 512-dimensional projections. ELMo is **feature-based**: you freeze it and feed its vectors as extra inputs into your own task model.

**GPT** (Radford et al., 2018, OpenAI) is a 12-layer decoder-only Transformer with 768-dimensional states and 12 heads. OpenAI trained it on BooksCorpus with 512-token sequences. GPT is **fine-tuned**: you add a small output layer and train all the weights on your labeled task data.

BERT keeps GPT's fine-tuning approach but removes the causal mask. The paper argues that ELMo is only "shallow" bidirectional: each direction is computed alone, and they meet only at the end. In BERT, every token sees both sides in every layer. The authors made BERT-Base the same size as GPT on purpose, so that they could compare the two. The name says it: **B**idirectional **E**ncoder **R**epresentations from **T**ransformers.

The catch is training. Next-token prediction needs a causal mask. The next lesson shows why a bidirectional model needs a different training task.

> **key:** Encoder-only means one Transformer stack with no causal mask. Every token attends to both sides in every layer, and the output is one contextual vector per token. Encoders read and label text; they do not generate it.

> **warn:** "Bidirectional" in ELMo and in BERT are not the same thing. ELMo runs two one-direction models and joins their outputs. BERT's single model mixes left and right context inside every layer.

**Quiz:** You need a model that writes a reply to an email. Which family fits without extra machinery?
A. Decoder-only, because its causal loop generates one token after another
B. Encoder-only, because it sees the whole email at once
C. Encoder-only, because its full mask lets it write both ways at once
D. Any family, because all three generate text the same way

*Answer:* A. Decoder-only, because its causal loop generates one token after another. Generation needs the predict-append-repeat loop of a causal decoder (alone or after an encoder). An encoder outputs one vector per input token and has no loop to produce new tokens. Seeing the whole email helps understanding, but it does not write the reply.

**Quiz:** A model computes each token's vector by joining a left-to-right LSTM and a separately trained right-to-left LSTM. How does the BERT paper describe this model?
A. Deeply bidirectional, like BERT
B. Unidirectional, like GPT
C. Shallowly bidirectional: each direction is computed without the other
D. Encoder-decoder

*Answer:* C. Shallowly bidirectional: each direction is computed without the other. This is ELMo's design. Each LSTM sees one side only, and the two meet only in the final joined vector. BERT's point is that its layers condition on both sides at every depth, which the paper calls deeply bidirectional.

## Lesson 2: Why a bidirectional model cannot predict the next word

Take the 3-token sentence "the cat sat". We want the model to predict the middle word, cat, from its context. A left-to-right model predicts cat from "the" only. That is a fair test, because "the" does not contain "cat".

Now remove the causal mask so the model can use both sides. If the input still contains "cat", the task is trivial: the model copies the input token to the output. It learns nothing about language.

**Predict:** Suppose we keep "cat" in the input but forbid position 2 from attending to itself in every layer. Does that stop the copying in a 2-layer model?

*Answer:* No. In layer 1, position 1 ("the") and position 3 ("sat") attend to position 2 and pick up "cat". In layer 2, position 2 attends to positions 1 and 3 and gets "cat" back from them. The BERT paper says bidirectional conditioning "would allow each word to indirectly 'see itself'". With more layers there are even more paths.

**Animation: How 'cat' leaks back to its own position in 2 layers**
1. Three tokens, two layers. Each box is one position's vector after that layer. We want the output at position 2 (top middle) to predict 'cat'.
2. Layer 1: 'the' and 'sat' attend to 'cat' (dashed paths). Their layer-1 vectors now contain information about the word 'cat'.
3. Layer 2: position 2 attends to positions 1 and 3. 'cat' comes back by two paths, even with self-attention blocked. The prediction is a copy.
4. The fix: replace 'cat' in the input with a [MASK] token. Every path now carries [MASK], and the model must infer 'cat' from 'the' and 'sat'.

The fix is to remove the answer from the input. BERT replaces some input tokens with a special `[MASK]` token and trains the model to predict the original tokens at those positions. The paper calls this a **masked language model** (MLM). It is also called a **Cloze task**, after a 1953 reading test (Taylor) in which people fill in deleted words.

An MLM differs from a **denoising autoencoder**, a network trained to rebuild its whole clean input from a corrupted copy. BERT predicts only the masked positions. It does not rebuild the rest.

Masking has a price. A left-to-right model gets a training signal at every position: each token is the target for the prefix before it. BERT gets a signal only at the masked positions, 15% of them (the next lessons give the exact rule). Per batch, it learns from about one seventh as many targets.

The BERT paper measured this. In its Appendix C.1, the MLM model converges "slightly slower" than a left-to-right model of the same size. But its fine-tuned accuracy on MNLI, an entailment task, is higher almost from the start of pretraining. Lesson 11 shows ELECTRA, a model built to recover the wasted 85%.

How much does bidirectionality buy? The BERT paper trained the same BERT-Base model two ways on the same data: with MLM, and as a left-to-right (LTR) model like GPT. The figure shows dev-set scores after fine-tuning. **SQuAD** is a reading test: find the answer span in a Wikipedia paragraph. **MRPC** asks if two sentences are paraphrases. Both models here have no next sentence prediction task (lesson 6).

**Animation: Same model, same data: masked LM vs left-to-right (BERT Table 5)**
1. SQuAD 1.1 dev F1. The left-to-right model scores 77.8 against 87.9. Its vector for an answer token has seen no words to its right.
2. The authors added a new BiLSTM on top of the LTR model during fine-tuning. SQuAD rises to 84.9 but stays below the MLM model.
3. MRPC dev accuracy: 86.5 (MLM), 77.5 (LTR), 75.7 (LTR + BiLSTM). The BiLSTM did not help on the GLUE tasks (a standard set of sentence tasks, lesson 9).

> **key:** A bidirectional model cannot train on next-word prediction: the target word would leak back to its own position through the other tokens. Masking removes the word from the input, so the model must infer it from both sides.

> **warn:** Masking is not free. Only the masked positions produce a loss, so an MLM learns from far fewer targets per batch than a left-to-right model.

**Quiz:** Why can a bidirectional Transformer not train by predicting each token while that token is still in the input?
A. Its attention would be too slow without a causal mask
B. Bidirectional models cannot compute a softmax over the vocabulary
C. The position embeddings would repeat
D. The token reaches its own output through other positions, so the model learns to copy

*Answer:* D. The token reaches its own output through other positions, so the model learns to copy. In layer 1 the other positions read the token; in layer 2 its own position reads them back. Copying then solves the task, and no language knowledge is needed. Speed and the softmax are not the problem: BERT uses the same attention and output layer as other Transformers.

**Quiz:** BERT-Base trained as a left-to-right model lost 10.1 F1 on SQuAD but only 1.8 accuracy points on MNLI. What best explains the larger SQuAD drop?
A. Span extraction needs each token's vector to know the words to its right
B. SQuAD has fewer training examples than MNLI
C. MNLI ignores word order, so reading direction cannot matter for it
D. The left-to-right model was smaller

*Answer:* A. Span extraction needs each token's vector to know the words to its right. SQuAD labels individual tokens as the answer start and end, so each token vector must reflect its full context. The paper says a left-to-right model's token-level hidden states "have no right-side context". The models had the same size, and MNLI is a sentence-level task that suffers less.

## Lesson 3: BERT's input: [CLS], [SEP], segments and positions

BERT must accept one sentence (for sentiment) or two (for "does sentence B follow from sentence A?"). It uses one input format for both. Here is a real pair through the `bert-base-uncased` tokenizer:

- Sentence A: "my dog is cute"
- Sentence B: "he likes sledding"

The tokenizer outputs 12 tokens: `[CLS] my dog is cute [SEP] he likes sl ##edd ##ing [SEP]`.

You met the tokenizer in *Tokenization with Byte Pair Encoding (BPE)*. BERT uses **WordPiece**: a subword vocabulary chosen by a likelihood score, and applied by greedy longest match from the left. A piece that continues a word starts with `##`. So "sledding" is not in the vocabulary and becomes `sl ##edd ##ing`. The paper says "a 30,000 token vocabulary"; the released `bert-base-uncased` vocabulary file has 30,522 entries. **Uncased** means the text is lowercased and accents are stripped before tokenization.

Three special tokens hold the format together:

- `[CLS]` (classification) is always the first token. Its final-layer vector, called $C$ in the paper, is the summary that a classifier reads.
- `[SEP]` (separator) ends sentence A, and it ends sentence B if there is one.
- `[MASK]` replaces the tokens hidden during pretraining (lesson 4). `[PAD]` fills short sequences in a batch.

In the paper a "sentence" means any span of text, often several real sentences. A "sequence" is the full packed input.

**Animation: One input, four rows of numbers**
1. The 12 tokens after WordPiece. [CLS] opens the sequence, and [SEP] closes each of the two segments.
2. Token ids: the row numbers in the 30,522-row embedding table. [CLS] is 101, [SEP] is 102. (We do not show the [MASK] id, 103, because no token is masked here.)
3. Segment ids (token_type_ids in code): A = 0 for [CLS] through the first [SEP], B = 1 after it. They select one of 2 segment vectors.
4. Position ids 0 to 11. Each one selects a row of a learned position table with 512 rows. The word pieces sl, ##edd, ##ing get positions 8, 9, 10.

Each of the three ids picks a learned 768-number vector (in BERT-Base). BERT **adds** the three vectors. Then it applies layer normalization and dropout, and the sum enters layer 1. In the paper's words, the input representation is "constructed by summing the corresponding token, segment, and position embeddings".

$$
E_i = E^{\text{tok}}[\,t_i\,] + E^{\text{seg}}[\,s_i\,] + E^{\text{pos}}[\,i\,]
$$
*For position i: t_i is the token id, s_i the segment id (0 or 1), and i the position id. Each E is a learned table with 768 columns in BERT-Base.*

The position table is **learned**, one row per position. This differs from the fixed sinusoids of the 2017 paper that the attention course showed. The table has 512 rows, so 512 tokens is a hard limit for BERT. There is no row 513 to look up.

The three tables are a real share of the model. We counted them in the loaded model:

```
from transformers import AutoModel
m = AutoModel.from_pretrained("bert-base-uncased")
e = m.embeddings
print(e.word_embeddings.weight.shape)        # torch.Size([30522, 768])
print(e.position_embeddings.weight.shape)    # torch.Size([512, 768])
print(e.token_type_embeddings.weight.shape)  # torch.Size([2, 768])
print(sum(p.numel() for p in e.parameters()))  # 23837184
print(sum(p.numel() for p in m.parameters()))  # 109482240
```
*Shapes and counts printed by our run (as comments). The embedding block also holds one LayerNorm with 2 x 768 numbers.*

Check the count by hand: $(30{,}522 + 512 + 2) \times 768 = 23{,}835{,}648$, plus $2 \times 768 = 1{,}536$ for the LayerNorm, gives 23,837,184. That is 21.8% of the 109,482,240 parameters in BERT-Base. Lesson 7 counts the rest.

The tokenizer builds all of this for you. Pass two strings and it inserts `[CLS]` and `[SEP]` and makes the segment ids:

```
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("bert-base-uncased")
enc = tok("my dog is cute", "he likes sledding")
print(tok.convert_ids_to_tokens(enc["input_ids"]))
# ['[CLS]', 'my', 'dog', 'is', 'cute', '[SEP]', 'he', 'likes', 'sl', '##edd', '##ing', '[SEP]']
print(enc["token_type_ids"])
# [0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1]
```
*Real output of our run. The position ids are not returned: the model makes them as 0, 1, 2, and so on.*

> **tip:** The BERT paper's figure tokenizes "playing" as `play ##ing`. In the released bert-base-uncased vocabulary, "playing" is one token (id 2652). Figures in papers can use a different vocabulary from the released files, so check with the real tokenizer.

> **warn:** The 512-token limit is a property of the trained position table. Change max_length in the tokenizer to 1,024 and the model has no position vectors for tokens 513 and later. Lesson 16 covers truncation, and lesson 12 shows how ModernBERT reaches 8,192 tokens.

> **key:** BERT input = [CLS] sentence A [SEP] (sentence B [SEP]). Each token's input vector is the sum of a token, a segment and a learned position embedding. The final [CLS] vector is the summary that classifiers read.

**Quiz:** A question has 9 word pieces and its passage has 40. How many tokens does the packed BERT input have, and how many get segment id 1?
A. 49 tokens, 40 with segment 1
B. 51 tokens, 40 with segment 1
C. 52 tokens, 41 with segment 1
D. 52 tokens, 40 with segment 1

*Answer:* C. 52 tokens, 41 with segment 1. Add [CLS] and two [SEP] tokens: 9 + 40 + 3 = 52. Segment A covers [CLS], the 9 question pieces and the first [SEP]. Segment B covers the 40 passage pieces and the final [SEP], so 41 tokens get id 1. A common slip is to forget that the last [SEP] belongs to segment B.

**Quiz:** What happens to the segment and position embeddings of two identical tokens, one at position 3 in sentence A and one at position 9 in sentence B?
A. They get the same input vector because the token id is the same
B. Only the segment term differs; BERT has no position embeddings
C. Only the position term differs; segment ids are ignored
D. They get different input vectors: the position and segment terms differ

*Answer:* D. They get different input vectors: the position and segment terms differ. The input vector is the sum of three embeddings. The token term is the same, but position 3 and position 9 pick different rows of the position table, and segments A and B pick different segment vectors. This is how BERT knows word order and which sentence a token is in.

## Lesson 4: Masked language modeling: the 15% and 80-10-10 rule by hand

BERT's masking rule has two steps. The paper states it for one training sequence:

1. Choose 15% of the WordPiece token positions at random. These are the **prediction targets**.
2. For each chosen position, replace the token with `[MASK]` 80% of the time, with a **random** token 10% of the time, and leave it **unchanged** 10% of the time.

The model then predicts the original token at every chosen position, with a cross-entropy loss. The unchosen 85% of positions have no loss. `[CLS]` and `[SEP]` are never chosen.

We run the rule by hand on a 20-token sequence. The sentence is "the quick brown fox jumps over the lazy dog while the farmer sleeps under an old oak tree". It is 18 word pieces plus `[CLS]` and `[SEP]`.

Google's original data script (`create_pretraining_data.py`) does not flip a 15% coin per token. It computes a count, `round(len(tokens) * 0.15)`, with a cap of `max_predictions_per_seq` (20 in its README example). Here that is `round(20 x 0.15) = 3` targets. We ran the same logic in Python and picked a seed whose draw shows all three cases; the figure shows that draw.

**Animation: One draw of the masking rule on 20 tokens**
1. The original sequence. [CLS] and [SEP] can never be chosen. That leaves 18 candidates, and the script will pick 3 of them.
2. Step 1: the script shuffles the candidates and keeps the first 3: quick (2), lazy (8) and farmer (12). These are the prediction targets.
3. Step 2, one roll per target: quick rolls the 80% case and becomes [MASK]. lazy rolls the 10% random case and becomes 'clutch'. farmer rolls the 10% keep case.
4. The labels row: the model must output quick, lazy and farmer at positions 2, 8 and 12. The other 17 positions are ignored by the loss (the dash).
5. Look at the input the model sees: 'farmer' is unchanged, yet it is a target. 'clutch' looks like a normal word. The model cannot tell which visible words are wrong.

Over many sequences the three cases average out. Of all tokens, 15% are targets: $0.15 \times 0.8 = 12\%$ become `[MASK]`, $0.15 \times 0.1 = 1.5\%$ become a random token, and 1.5% stay unchanged but still count as targets. We checked with 20,000 simulated 128-token sequences:

```
# Google script logic: exactly round(128 * 0.15) = 19 targets per sequence
fractions of all tokens: mask 0.1187, random 0.0149, same 0.0149, selected 0.1484

# Hugging Face DataCollatorForLanguageModeling: a 15% coin per token
targets per sequence over 126 candidates: mean 18.88, std 3.96, min 5, max 35
fractions: mask 0.1200, random 0.0150, same 0.0148
```
*Output of our simulation script. 19/128 = 14.84%, so the Google logic selects slightly under 15%.*

The two implementations agree on average but not per sequence. Google's script gives every 128-token sequence exactly 19 targets. The Hugging Face collator, used by most modern training code, draws each token with probability 0.15. So the count varies: in our simulation, one sequence had 5 targets and another had 35. Both follow the paper's rule.

**Predict:** The model sees an ordinary-looking word (not [MASK]) in the input. What is the probability that this position is a target it will be graded on?

*Answer:* Of all positions, 85% are not targets and show their real word. Of the 15% targets, 20% (random plus unchanged) also show a normal-looking word. So the probability is $\frac{0.15 \times 0.2}{0.85 + 0.15 \times 0.2} = \frac{0.03}{0.88} \approx 3.4\%$. It is small, but never zero. This is the point of the rule: the model must keep a useful vector for **every** token, because any visible word might be graded.

Why not use `[MASK]` 100% of the time? The paper names a mismatch. `[MASK]` appears in pretraining but never in fine-tuning, where inputs are clean text. The appendix explains the design: the encoder "does not know which words it will be asked to predict or which have been replaced by random words". So it keeps "a distributional contextual representation of every input token". Random replacement touches only 1.5% of tokens, which the authors judged too few to harm language understanding.

The paper tested other mixes (Table 8). The figure shows dev scores for the same BERT-Base recipe. **NER** (named entity recognition) tags names of people, places and organizations. "Feature-based" means BERT is frozen and a small model reads its vectors. Each label reads MASK-SAME-RANDOM: 80-0-20 means 80% `[MASK]`, 0% unchanged and 20% random.

**Animation: Masking mixes tested in the BERT paper (Table 8, dev sets)**
1. MNLI accuracy after fine-tuning barely moves: 83.6 to 84.4 for all six mixes. The paper calls fine-tuning "surprisingly robust" to the strategy.
2. NER with BERT frozen: 100% [MASK] drops to 94.0 against 94.9 for 80-10-10. A frozen model cannot adapt to inputs without [MASK].
3. The last two rows never use [MASK]; random-only (0-0-100) is worse than 80-10-10 on both tests. BERT kept 80-10-10.

Later work questioned both numbers. Wettig et al. (2022, *Should You Mask 15% in Masked Language Modeling?*) found that 40% masking beats 15% for BERT-Large-size models on GLUE and SQuAD. In their experiments, 80-10-10 did not beat all-`[MASK]` on most tasks. ModernBERT (lesson 12) masks 30%.

One more refinement came from Google in May 2019: **whole word masking**. The original script picks word pieces independently, so it can hide `##am` in `phil ##am ##mon` and leave the rest visible. The rest gives the answer away. With whole word masking, all pieces of a word are masked together, and the total rate stays 15%. The README reports that BERT-Large (uncased) improved from 91.0 to 92.8 SQuAD 1.1 F1 and from 86.05 to 87.07 MNLI accuracy.

```
# from google-research/bert create_pretraining_data.py (shortened)
num_to_predict = min(max_predictions_per_seq,
                     max(1, int(round(len(tokens) * masked_lm_prob))))
for index in shuffled_candidate_indexes[:num_to_predict]:
    if rng.random() < 0.8:
        masked_token = "[MASK]"                          # 80%
    elif rng.random() < 0.5:
        masked_token = tokens[index]                     # 10%: keep
    else:
        masked_token = vocab_words[rng.randint(0, len(vocab_words) - 1)]  # 10%
    output_tokens[index] = masked_token
    masked_lms.append((index, tokens[index]))            # label = original
```
*The random branch samples from the whole vocabulary. In our runs it once produced '[unused397]', a reserved slot in BERT's vocabulary.*

**Span masking.** Whole word masking hides every piece of one word. SpanBERT ([Joshi et al., 2019](https://arxiv.org/abs/1907.10529)) hides runs of whole words. It keeps the 15% budget and the 80-10-10 rule. But it applies the rule to a whole span at once: all tokens of a span become `[MASK]`, or all become random tokens.

To choose a span, SpanBERT draws a length $\ell$ in words from a **geometric distribution**, $P(\ell) = p(1-p)^{\ell-1}$, with $p = 0.2$. It clips $\ell$ at 10 words and starts the span at a random word. It repeats these draws until it has chosen 15% of the tokens. Short spans are the most likely, and the mean length is 3.8 words.

**Animation: SpanBERT span lengths: geometric, p = 0.2, clipped at 10 words**
1. Probability of each span length in words, computed from the formula and renormalized after the clip at 10. One word is the most likely length, at 22.4%.
2. Yet most masked spans are longer than one word: lengths 2 to 10 hold 77.6% of the spans. The mean is 3.8 words, as the paper reports.

**The span boundary objective (SBO).** SpanBERT adds a second loss. A 2-layer feed-forward network must also predict each token inside a masked span from three inputs only. Two are the output vectors of the tokens on either side of the span. The third is a position embedding for the token's place in the span.

The goal is to store a summary of the span at its boundaries, where span-extraction heads look (lesson 8). SpanBERT also drops NSP and trains on single sequences.

SpanBERT used BERT-Large's size and BERT's data. It scored 94.6 F1 on SQuAD 1.1 and 88.7 on SQuAD 2.0, against 91.3 and 83.3 for Google's BERT-Large. Part of that gain comes from better training: the authors' own BERT without NSP already reached 93.3 and 86.6. In their controlled tests, random spans beat whole word masking on SQuAD 2.0 dev (85.4 against 84.3 F1). SBO added 2.7 F1 on coreference resolution.

**T5-style span corruption.** T5 ([Raffel et al., 2019](https://arxiv.org/abs/1910.10683)) is an encoder-decoder, so its pretraining target can be different text. It also corrupts 15% of the tokens, in spans with an average length of 3. Each corrupted span becomes a single **sentinel** token, a special id that is unique within the example. The decoder then writes only the dropped spans, each after its sentinel. The paper's example: the input `Thank you <X> me to your party <Y> week.` has the target `<X> for inviting <Y> last <Z>`.

So the input gets shorter, because a whole span shrinks to one token, and the input does not show how many tokens each span had. An encoder-only model cannot train this way. It outputs exactly one prediction per input position, so it needs one `[MASK]` per hidden token. Lesson 11 shows ELECTRA, another change to what the encoder predicts.

> **key:** 15% of positions become targets. Of those, 80% show [MASK], 10% a random token and 10% the real token. The loss uses only the targets, and the model predicts the original token at each one.

> **warn:** "15% masked" is not "15% replaced by [MASK]". Only 12% of tokens show [MASK]; another 3% are targets that look like normal words.

**Quiz:** A BERT training sequence has 512 tokens. About how many positions show a random replacement token?
A. About 77
B. About 51
C. About 8
D. About 15

*Answer:* C. About 8. Targets are 15% of 512, about 76.8. Random replacement is 10% of targets, so about 7.7, or 1.5% of all tokens. 77 is the number of targets, not of random tokens. 51 confuses 10% of all tokens with 10% of targets.

**Quiz:** Which masking mix hurt the frozen (feature-based) NER result most in the BERT paper?
A. 80-10-10
B. 100% [MASK]
C. 80% [MASK], 20% random
D. 0% [MASK], 100% random

*Answer:* B. 100% [MASK]. 100% [MASK] scored 94.0 against 94.9 for 80-10-10. A frozen model that always saw [MASK] at target positions gives weaker vectors for the clean words of real text, and it cannot adapt because its weights do not change. Fine-tuning hid most of these differences.

## Lesson 5: Run a real masked language model and read its loss

Now we run the real thing. `bert-base-uncased` is Google's released BERT-Base checkpoint with its masked language model head. We give it "the man went to the [MASK] to buy milk." and read the probabilities at the `[MASK]` position. Everything below is real output from our CPU run.

```
import torch
from transformers import AutoTokenizer, AutoModelForMaskedLM
tok = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModelForMaskedLM.from_pretrained("bert-base-uncased").eval()

enc = tok("the man went to the [MASK] to buy milk.", return_tensors="pt")
with torch.no_grad():
    logits = model(**enc).logits[0]          # shape (12, 30522)
pos = (enc["input_ids"][0] == tok.mask_token_id).nonzero().item()   # 6
probs = logits[pos].softmax(-1)
top = probs.topk(5)
print([(tok.convert_ids_to_tokens(int(i)), round(float(p), 3))
       for p, i in zip(top.values, top.indices)])
# [('store', 0.4), ('market', 0.106), ('kitchen', 0.068), ('fridge', 0.033), ('shop', 0.03)]
```
*The model outputs 30,522 scores (logits) at each of the 12 positions. We read only the masked position.*

**Animation: BERT-Base's top guesses at the [MASK] position (real run)**
1. "the man went to the [MASK] to buy milk." 'store' gets 0.400. The five guesses together cover 0.636; the other 30,517 tokens share the rest.

**Animation: Same left context, different right context (real runs)**
1. "she went to the [MASK] to withdraw cash." 'bank' gets 0.919. The words after the gap decide the answer.
2. "she went to the [MASK] to swim." The probability spreads over pool (0.262), lake (0.218), river (0.149) and water (0.053). Several answers fit.
3. "she went to the [MASK] to borrow a book." library 0.606, bookstore 0.181, store 0.043, bathroom 0.040.

How does a vector become 30,522 probabilities? The **MLM head** sits on top of layer 12. It applies a dense 768-by-768 layer, the GELU activation and a LayerNorm. Then it multiplies by the **token embedding table** from lesson 3, the same 30,522-by-768 matrix, and adds one bias per vocabulary entry. Reusing the input table as the output layer is called **weight tying** (`tie_word_embeddings: true` in the model config). So the head adds only $768^2 + 768 + 2 \times 768 + 30{,}522 = 622{,}650$ new weights.

The pretraining loss is the average **cross-entropy** over the target positions: minus the natural log of the probability that the model gave to the true token. We masked "store" in "the man went to the store to buy milk." and passed the true label to the model. Labels are -100 at every other position, and PyTorch's cross-entropy skips -100.

```
import math
enc_clean = tok("the man went to the store to buy milk.", return_tensors="pt")
ids = enc_clean["input_ids"].clone()        # '[CLS] the man went to the store ...'
labels = torch.full_like(ids, -100)        # -100 = ignored by the loss
labels[0, 6] = ids[0, 6]                   # target: the id of 'store'
ids[0, 6] = tok.mask_token_id              # input: [MASK]
out = model(input_ids=ids, attention_mask=enc_clean["attention_mask"], labels=labels)
print(out.loss)          # 0.9154
print(-math.log(0.4004)) # 0.9154: the loss is -ln p(store)
```
*Real values from our run. With one target, the loss is exactly minus the log-probability of 'store'.*

$$
\mathcal{L}_{\text{MLM}} = -\frac{1}{|M|}\sum_{i \in M} \ln p_\theta\!\left(x_i \mid \tilde{x}\right)
$$
*M is the set of target positions, x_i the original token at position i, and x-tilde the corrupted input. BERT averages over targets in the batch.*

A loss of 0.9154 means the model gave the true token probability $e^{-0.9154} = 0.40$. The BERT paper reports held-out MLM **perplexity**, which is $e$ raised to the average loss. For BERT-Base it is 3.99. On average the model is as unsure as a uniform choice among about 4 tokens, at positions where the word was hidden.

The predictions are WordPieces, not words. We masked "she sat on the river [MASK] and watched the water." The top guess was `##bank` (0.691), ahead of `bank` (0.217). `##bank` continues the previous word, so "river ##bank" spells "riverbank". The model predicts one piece per `[MASK]`. To predict a word of three pieces you need three `[MASK]` tokens, and the model predicts each piece independently of the others.

**Predict:** We ask BERT-Base for "paris is the capital of [MASK]." Before you look: roughly what probability does it give its top answer?

*Answer:* Our run gave 'france' 0.951, then algeria 0.012 and morocco 0.003. A fact with one clear answer gets a peaked distribution. "to swim" above gets a flat one, because many places fit. An MLM's probabilities say how many fillers the context allows, and pretraining on Wikipedia also stores facts.

> **key:** The MLM head turns each final vector into 30,522 probabilities, reusing the input embedding table as its output layer. The loss is the mean of minus log-probability of the true token, computed only at target positions (label -100 elsewhere).

> **warn:** An MLM is not a text generator. It fills the given masks independently, in one forward pass. Filling several masks does not guarantee that the pieces agree with each other.

**Quiz:** At one target position the model gives the true token probability 0.95. What is the loss at that position?
A. 0.95
B. 0.05
C. About 0.051
D. About 2.996

*Answer:* C. About 0.051. The loss is minus the natural log of the probability: -ln 0.95 = 0.0513. 0.05 is 1 minus the probability, which is not cross-entropy. 2.996 is -ln 0.05, the loss if the model had given the true token only 5%.

**Quiz:** Why does the MLM head add only about 0.6 million weights, when its output has 30,522 scores per position?
A. Its output layer reuses the 30,522 x 768 token embedding table (weight tying)
B. It predicts only 15% of the vocabulary
C. It uses a 128-dimensional bottleneck
D. The scores are computed by the tokenizer, not the model

*Answer:* A. Its output layer reuses the 30,522 x 768 token embedding table (weight tying). The large matrix, 30,522 x 768 = 23.4 million numbers, is shared with the input embedding table. The head adds only a 768 x 768 dense layer, a LayerNorm and a 30,522-entry bias. A 128-dimensional bottleneck is ALBERT's idea (lesson 10), not BERT's head.

## Lesson 6: Next sentence prediction and the pretraining run

Many tasks ask about two texts at once. Does this passage answer the question? Does sentence B follow from sentence A? A masked LM does not train this directly, so BERT adds a second pretraining task: **next sentence prediction** (NSP). The paper's two examples:

- `[CLS] the man went to [MASK] store [SEP] he bought a gallon [MASK] milk [SEP]`, label **IsNext**.
- `[CLS] the man [MASK] to the store [SEP] penguin [MASK] are flight ##less birds [SEP]`, label **NotNext**.

To build each example, the data script takes a span A from the corpus. Half the time, span B is the text that follows A in the corpus (IsNext). The other half, B is a random span from the corpus (NotNext). The two spans together are at most 512 tokens. The final `[CLS]` vector $C$ feeds a 2-way classifier, and the NSP loss is its cross-entropy. The script also applies the masking rule of lesson 4 to the same input, so each example trains both tasks.

The total loss is the mean MLM loss plus the mean NSP loss. The final model reaches 97% to 98% accuracy on NSP.

**Animation: One pretraining example trains two heads**
1. The input: sentence A and sentence B (real next or random), packed with [CLS] and [SEP]. 15% of the word pieces are targets.
2. The encoder outputs one vector per token. The vectors at target positions go to the MLM head, which predicts the original tokens.
3. The [CLS] vector C goes to the NSP head: 2 classes, IsNext or NotNext.
4. Both losses are added and one backward pass updates all weights. After pretraining, both heads are usually thrown away; fine-tuning adds a new head.

The paper's ablation found NSP "very beneficial" to question answering and entailment. Without it, BERT-Base lost 3.5 points on QNLI, a task that asks if a sentence answers a question (88.4 to 84.9), 0.5 on MNLI-m and 0.6 F1 on SQuAD, on dev sets. Lesson 10 shows that RoBERTa retested this and reached the opposite conclusion. The footnote is worth remembering too: "The vector C is not a meaningful sentence representation without fine-tuning, since it was trained with NSP." Lesson 15 returns to it.

**The data.** BooksCorpus (800 million words) plus English Wikipedia (2,500 million words). From Wikipedia the authors kept only text passages, without lists, tables and headers. The paper stresses a **document-level** corpus: NSP and long sequences need contiguous text, so a corpus of shuffled single sentences would not work.

**The recipe.** The paper gives these settings:

- Batch: 256 sequences of up to 512 tokens, which the paper counts as 128,000 tokens.
- 1,000,000 steps, "approximately 40 epochs over the 3.3 billion word corpus".
- Adam, learning rate 1e-4, $\beta_1 = 0.9$, $\beta_2 = 0.999$, L2 weight decay 0.01.
- Learning rate warmup over the first 10,000 steps, then linear decay.
- Dropout 0.1 on all layers, and the GELU activation "following OpenAI GPT".

Attention cost grows with the square of sequence length, so long sequences are "disproportionately expensive". BERT therefore trained at length 128 for 90% of the steps, then at 512 for the last 10%. The paper says the last phase is there "to learn the positional embeddings". Position rows 128 to 511 get no training in the first phase.

**Animation: BERT's 1,000,000 pretraining steps**
1. The learning rate warms up over the first 10,000 steps, then falls linearly to zero at step 1,000,000.
2. Steps 0 to 900,000 use 128-token sequences. Each step is cheap, and position rows 128 to 511 stay untrained.
3. Steps 900,000 to 1,000,000 use 512-token sequences. The model learns the upper position rows and long-range attention.
4. Hardware: BERT-Base ran on 16 TPU chips, BERT-Large on 64. Each run took 4 days (paper, Appendix A.2).

Check the arithmetic. 128,000 tokens per batch times 1,000,000 steps is 128 billion tokens. Divided by 3.3 billion words, that is about 39 passes, the paper's "approximately 40 epochs". That figure counts every step at 512 tokens.

With 90% of the steps at 128 tokens and the same 256 sequences per step, the model would process $0.9 \times 10^6 \times 256 \times 128 + 0.1 \times 10^6 \times 256 \times 512 \approx 42.6$ billion token positions. The paper does not say whether the batch grew in the short phase, so treat 42.6 billion as a lower bound. For scale, ELECTRA's authors estimate BERT-Base's pretraining at $6.4 \times 10^{19}$ floating point operations.

**Predict:** In BERT's schedule, 90% of the steps use 128-token sequences and 10% use 512-token sequences, with 256 sequences per step. What share of all attention score entries, which grow with the square of the length, comes from the last 10% of the steps?

*Answer:* About **64%**. One 512-token sequence has $512^2 = 262{,}144$ score entries per head, 16 times the 16,384 of a 128-token sequence. So the share is $\frac{0.1 \times 262{,}144}{0.9 \times 16{,}384 + 0.1 \times 262{,}144} = 0.64$.

The same last phase holds only about 31% of all token positions (13.1 of 42.6 billion). Long sequences cost far more than their share of tokens, which is why the paper saved them for the end.

One detail of the data script matters for lesson 10. Google's script applies the masks **once**, when it writes the training files. Its `dupe_factor` option writes each document several times with different masks. The RoBERTa authors describe BERT's setup as data "duplicated 10 times", so each sequence saw the same mask 4 times over the 40 epochs. They call this **static masking**.

> **key:** BERT pretrains on two losses at once: masked LM on 15% of the word pieces and next sentence prediction from [CLS]. It used 3.3 billion words, 1 million steps of 256 sequences, and length 128 for 90% of the steps, then 512.

> **warn:** The position embeddings for positions 128 to 511 trained only in the last 10% of the steps. Treat long-input behaviour as less trained than short-input behaviour.

**Quiz:** In NSP, how are NotNext examples made?
A. Sentence B is sentence A with its word order shuffled
B. Sentence B is the real next span with its two halves swapped
C. Sentence B is sentence A with 15% of its tokens masked
D. Sentence B is a random span from the corpus

*Answer:* D. Sentence B is a random span from the corpus. 50% of the time B is a random span from the corpus. Often it comes from a different document and topic, which makes NotNext easy to spot by topic alone. Swapping the order of two consecutive spans is ALBERT's sentence-order task (lesson 10), not NSP.

**Quiz:** Why did BERT train at length 128 for most of its steps?
A. Attention cost grows with the square of the length, so short sequences make most steps much cheaper
B. Its WordPiece vocabulary cannot encode longer texts
C. NSP only works on short sentences
D. The position table had only 128 rows until the last phase

*Answer:* A. Attention cost grows with the square of the length, so short sequences make most steps much cheaper. The paper says longer sequences are disproportionately expensive because attention is quadratic in length. The table always had 512 rows; rows 128 to 511 stay untrained until the final 10% of the steps at length 512.

## Lesson 7: BERT-Base and BERT-Large: counting 110M and 340M parameters

The paper names its sizes with three numbers: $L$ layers, hidden size $H$ and $A$ attention heads. The feed-forward layer inside each block is $4H$ wide.

- **BERT-Base**: L = 12, H = 768, A = 12, "Total Parameters=110M".
- **BERT-Large**: L = 24, H = 1024, A = 16, "Total Parameters=340M".

Both sizes use heads of $H/A = 64$ numbers. We now rebuild the 110M from these numbers, one block at a time, and check it against the loaded model.

One encoder layer has four parts:

1. **Attention**: four $H \times H$ matrices for queries, keys, values and the output projection, each with a bias: $4(H^2 + H)$.
2. **Feed-forward**: $H \to 4H \to H$, two matrices and two biases: $H \cdot 4H + 4H + 4H \cdot H + H = 8H^2 + 5H$.
3. **Two LayerNorms**, each with a scale and a shift of $H$ numbers: $4H$.

The total per layer is $12H^2 + 13H$. The $12H^2$ term dominates: attention holds one third of it and the feed-forward layer two thirds.

$$
P_{\text{layer}} = 12H^2 + 13H \qquad H = 768:\ 12 \times 589{,}824 + 9{,}984 = 7{,}087{,}872
$$
*Parameters in one BERT encoder layer. For BERT-Large (H = 1024) the same formula gives 12,596,224.*

Two more pieces complete the model. The **embeddings** from lesson 3 hold 23,837,184 numbers for Base. The **pooler** is a dense $H \times H$ layer with tanh, applied to the final `[CLS]` vector. It was trained by NSP and is what `pooler_output` returns in Hugging Face: $H^2 + H = 590{,}592$ for Base.

**Animation: Where the parameters are (computed, millions)**
1. BERT-Base: 23.84M embeddings, 85.05M in 12 layers, 0.59M pooler. Total 109,482,240, which matches the loaded model exactly. The paper rounds it to 110M.
2. BERT-Large: 31.78M embeddings, 302.31M in 24 layers, 1.05M pooler. Total 335,141,888. The BERT paper says 340M; the ALBERT paper lists 334M.
3. The embedding share falls as models grow: 21.8% of Base, 9.5% of Large. The vocabulary stays 30,522 while the layers grow with H squared.

```
def bert_params(L, H, V=30522, P=512, T=2):
    emb = (V + P + T) * H + 2 * H               # token, position, segment + LayerNorm
    layer = 4 * (H*H + H) + (8*H*H + 5*H) + 4*H  # attention + FFN + 2 LayerNorms
    pooler = H*H + H
    return emb + L * layer + pooler

print(bert_params(12, 768))    # 109482240  (model reports 109,482,240)
print(bert_params(24, 1024))   # 335141888
```
*Our counting script. The Base result equals the parameter count of the loaded bert-base-uncased model.*

**Predict:** Multilingual BERT (mBERT, lesson 13) keeps L = 12 and H = 768 but has a 119,547-entry vocabulary. Use the counting function above. About how many parameters does it have, and what share sits in the embeddings?

*Answer:* The embeddings hold $(119{,}547 + 512 + 2) \times 768 + 2 \times 768 = 92{,}208{,}384$ parameters. The 12 layers and the pooler do not change: 85,645,056. So the total is **177,853,440**, and the embeddings are 51.8% of it, against 21.8% in BERT-Base.

A bigger vocabulary adds memory but almost no compute per token, because a lookup reads only one row of the table.

Parameters set memory. Compute is a separate question. One forward pass costs about **2 floating point operations (FLOPs) per non-embedding parameter per token**, plus an attention term that grows with length. This is the estimate $C_{\text{forward}} \approx 2N$ from Kaplan et al. (2020). An embedding lookup is a table read, not a matrix multiply, so it adds almost nothing. For BERT-Base, $N \approx 85$M gives about 0.17 GFLOP per token; for Large, about 0.60 GFLOP.

Did the extra size pay off? The paper trained six sizes with the same recipe and fine-tuned each 5 times. It reports the average dev accuracy. LM perplexity is the masked LM perplexity on held-out data (lower is better).

**Animation: Bigger BERT, better fine-tuned accuracy (BERT Table 6, dev sets)**
1. MNLI-m accuracy rises at every step, from 77.9 (3 layers) to 86.6 (24 layers, BERT-Large).
2. MRPC has only about 3,600 training examples, and it still gains: 79.8 to 87.8. The paper calls this the first convincing sign that size helps even very small tasks.
3. Held-out masked LM perplexity falls from 5.84 to 3.23. Better pretraining loss went with better fine-tuned accuracy here.

One caveat from the same paper: for BERT-Large, fine-tuning "was sometimes unstable on small datasets". The authors ran several random restarts and kept the best on the dev set. Lesson 16 explains what later work found about that instability.

> **key:** One BERT layer holds 12H^2 + 13H parameters. BERT-Base = 23.8M embeddings + 12 x 7.09M layers + 0.59M pooler = 109.5M. Forward compute is about 2 FLOPs per non-embedding parameter per token.

> **warn:** "110M" and "340M" are rounded. The exact counts depend on vocabulary size and on whether you include the pooler and the MLM head, so papers disagree by a few million (Large: 335M computed, 340M in BERT, 334M in ALBERT).

**Quiz:** A BERT-style model has H = 512 and 8 layers, with the same 30,522-token vocabulary and 512 positions. About how many parameters are in its 8 encoder layers?
A. About 3.1 million
B. About 50.3 million
C. About 15.9 million
D. About 25.2 million

*Answer:* D. About 25.2 million. Per layer: 12 x 512^2 + 13 x 512 = 3,145,728 + 6,656 = 3,152,384. Eight layers give 25,219,072, about 25.2 million. 3.1 million is one layer only. 15.9 million is close to the embedding table, (30,522 + 512 + 2) x 512.

**Quiz:** BERT-Large has about 3 times the parameters of BERT-Base. Roughly how does its forward compute per token compare?
A. About the same, because the vocabulary is the same
B. About 1.3 times, because only the hidden size grows
C. About 3.6 times, because compute follows non-embedding parameters (302M against 85M)
D. About 9 times, because compute grows with H squared times L squared

*Answer:* C. About 3.6 times, because compute follows non-embedding parameters (302M against 85M). Forward FLOPs are about 2 per non-embedding parameter. Large has 302.3M layer parameters against 85.1M for Base, a ratio of 3.55. The total-parameter ratio (3.06) understates it, because the embedding table grows slowly and costs almost nothing to use.

## Lesson 8: Fine-tuning recipes: classification, pairs, tagging and spans

**Fine-tuning** means: start from the pretrained weights, add a small output layer for your task, and train *all* the weights on labeled examples. The MLM and NSP heads are dropped. The paper stresses how little is new: for a 3-class task such as MNLI, the only new parameters are a $3 \times 768$ matrix and 3 biases, 2,307 numbers on top of 110 million.

BERT covers most language-understanding tasks with four input-output patterns (the paper's Figure 4).

**Animation: Four fine-tuning patterns on one encoder**
1. Sentence-pair classification (MNLI, QQP, QNLI): pack [CLS] A [SEP] B [SEP]. A new layer W reads C, the final [CLS] vector: softmax(C W^T) over K labels.
2. Single-sentence classification (SST-2 sentiment, CoLA grammar): the same head, with only sentence A. The paper calls this a degenerate text-with-empty pair.
3. Token tagging (NER): one shared classifier reads every token vector T_i and outputs a tag such as B-PER or O. For split words, the paper uses the first word piece.
4. Span extraction (SQuAD): [CLS] question [SEP] passage [SEP]. Two new vectors S and E score each passage token as the answer start or end.

Token tagging has one wrinkle: labels belong to words, but BERT sees word pieces. The BERT paper's NER setup feeds "the representation of the first sub-token" to the tag classifier. *Named entity recognition: tagging spans in text* covers tag schemes, label alignment to word pieces and entity-level F1, so we do not repeat it here.

Span extraction needs the most explanation. SQuAD gives a question and a Wikipedia paragraph, and the answer is a span of the paragraph. Fine-tuning adds only two vectors, a start vector $S$ and an end vector $E$, each with $H$ numbers. The probability that passage token $i$ starts the answer is a softmax over the passage of $S \cdot T_i$. The end works the same with $E$.

$$
P^{\text{start}}_i = \frac{e^{S\cdot T_i}}{\sum_j e^{S\cdot T_j}} \qquad \text{score}(i, j) = S\cdot T_i + E\cdot T_j,\ \ j \ge i
$$
*The predicted answer is the span (i, j) with the highest score among spans that do not end before they start. Training maximizes the log-likelihood of the correct start plus that of the correct end.*

We work a toy example. The passage is 7 tokens: "the tower opened in 1889 to guests". The question asks when the tower opened. We made up the dot products $S \cdot T_i$ and $E \cdot T_j$ that a trained model might output, then computed the rest with a script.

**Animation: Scoring answer spans (toy scores, computed softmax)**
1. Start scores S . T_i for each passage token. '1889' has the highest, 2.6.
2. Softmax over the passage gives start probabilities. '1889' gets 0.687.
3. End probabilities from E . T_j: '1889' gets 0.441, but 'guests' gets 0.327. The end is less certain than the start.
4. Best span: start 1889 (2.6) plus end 1889 (2.2) = 4.8. Next is '1889 to guests' at 2.6 + 1.9 = 4.5. The model answers '1889'.

The training loss for this example, with the gold answer "1889", is $-\ln 0.687 - \ln 0.441 = 1.194$. Here the best start and the best end are the same token. When the best end comes before the best start, the $j \ge i$ rule removes that pair, and the quiz below tests it.

SQuAD 2.0 adds questions with no answer in the passage. BERT treats "no answer" as a span that starts and ends at `[CLS]`, with score $s_{\text{null}} = S \cdot C + E \cdot C$. It predicts a real span only if the best span beats $s_{\text{null}} + \tau$. The threshold $\tau$ is tuned on the dev set to maximize F1.

**Predict:** In our toy example, suppose the [CLS] scores are S . C = 1.5 and E . C = 1.2, and the tuned threshold is tau = 2.5. What does the SQuAD 2.0 model answer?

*Answer:* $s_{\text{null}} = 1.5 + 1.2 = 2.7$. The best span scores 4.8, and $4.8 > 2.7 + 2.5 = 5.2$ is **false**. So the model answers "no answer", although "1889" is the right span. With $\tau = 2.0$ it would answer "1889". The threshold trades missed answers against invented ones. That is why it is tuned on dev data, not set to 0.

**Passages longer than the input.** Many SQuAD passages do not fit in one input with their question. Google's `run_squad.py` uses `max_seq_length=384` and cuts the passage into overlapping **windows**. The script packs each window as `[CLS] question [SEP] passage piece [SEP]`, so a window holds 384 minus the question length minus 3 passage tokens.

The model scores each window on its own. A candidate start token that appears in two windows counts only in the window where it has the most context on its shorter side. The answer is the best span over all windows. During training, a window that does not contain the gold answer gets `[CLS]` as its start and end label. We ran both window rules on a 1,265-token passage, the opening of the BERT paper:

```
passage: 1265 tokens, question: 6 tokens, max_seq_length 384
passage tokens per window: 384 - 6 - 3 = 375
run_squad.py, doc_stride=128 (step):  8 windows, starts [0, 128, 256, 384, 512, 640, 768, 896]
tokenizer, stride=128 (overlap):     5 windows, starts [0, 247, 494, 741, 988]
```
*Output of our windowing script (bert-base-uncased tokenizer). Both settings say 128, but they mean different things.*

> **warn:** `doc_stride=128` in Google's script is the step between window starts, so neighbouring windows here share 247 tokens. `stride=128` in a Hugging Face tokenizer is the overlap itself ([docs](https://huggingface.co/docs/transformers/main_classes/tokenizer)), so windows share 128 tokens. Check which meaning your code uses before you copy a setting.

Multiple choice (the SWAG task) uses a fifth pattern. Each of the 4 candidate endings is packed with the context into its own sequence. One new vector scores each `[CLS]` output, and a softmax over the 4 scores picks the ending.

**Hyperparameters.** For fine-tuning, the paper keeps dropout at 0.1 and searches a small grid:

- batch size 16 or 32
- learning rate (Adam) 5e-5, 3e-5 or 2e-5
- 2, 3 or 4 epochs

Large datasets (100,000+ labeled examples) were "far less sensitive" to these choices than small ones. For GLUE they used batch 32 and 3 epochs, and picked the best learning rate on the dev set. SQuAD 1.1 used 3 epochs at 5e-5 with batch 32.

**Cost.** Pretraining took 4 days on 16 to 64 TPU chips. Every fine-tuning result in the paper can be replicated "in at most 1 hour on a single Cloud TPU, or a few hours on a GPU". The SQuAD model trains in about 30 minutes on one Cloud TPU to 91.0 dev F1. This split is the idea that changed the field: one expensive pretraining run, then many cheap fine-tuning runs.

> **key:** Classification reads the [CLS] vector with one new K x H layer. Tagging reads every token vector. Span extraction learns a start vector and an end vector and picks the best span with end >= start. All pretrained weights train together with the new head.

> **warn:** The new head starts from random weights while the encoder starts pretrained. A large learning rate in the first steps can damage the pretrained weights before the head has learned anything. Use warmup and the small learning rates above; lesson 16 shows what goes wrong otherwise.

**Quiz:** You fine-tune BERT-Base to sort support tickets into 12 categories. How many new parameters does the paper's recipe add?
A. 12
B. 768
C. 9,228
D. About 110 million

*Answer:* C. 9,228. The head is a 12 x 768 matrix plus 12 biases: 9,216 + 12 = 9,228. All 110 million pretrained weights also train, but they are not new. 768 would be a single score vector, the multiple-choice head.

**Quiz:** Start scores over a passage are (0.1, 2.0, 0.5) and end scores are (1.8, 0.2, 1.0). Which span does BERT's rule pick?
A. Start 2, end 1
B. Start 2, end 3
C. Start 1, end 1
D. Start 2, end 2

*Answer:* B. Start 2, end 3. Only spans with end >= start count. Start 2 (2.0) with end 3 (1.0) scores 3.0, the best valid pair; start 1 with end 1 scores 1.9. Start 2 with end 1 would score 3.8, but it ends before it starts, so the rule excludes it.

## Lesson 9: Lab: fine-tune a small BERT, then read BERT's reported results

We now run lesson 8's sentence-pair recipe end to end on a laptop CPU with 2 threads. BERT-Base would take hours there, so we use **BERT-Mini**: 4 layers, hidden size 256 and 4 heads, with 11.2M parameters including the new classifier. It is one of 24 small BERT models that Google released with the paper *Well-Read Students Learn Better* (Turc et al., 2019). They are pretrained with the same masked LM objective, at smaller sizes.

The task is **QQP** (Quora Question Pairs) from GLUE: are two questions asking the same thing? Only QQP's validation split (40,430 pairs) was on our disk. So we shuffled it once, held out 2,000 pairs as our test set and trained on subsets of the rest (300, 4,000 or 20,000 pairs). 63.25% of our test pairs are "not duplicate", so a model that always says "not duplicate" scores 63.25%. That is the **majority baseline**.

```
tok = AutoTokenizer.from_pretrained(MODEL)          # BERT-Mini
enc = tok(list(df.question1), list(df.question2), truncation=True,
          max_length=64, padding="max_length", return_tensors="pt")
model = AutoModelForSequenceClassification.from_pretrained(MODEL, num_labels=2)
opt = torch.optim.AdamW(model.parameters(), lr=5e-5, weight_decay=0.01)
steps = epochs * ceil(n_train / 32)
sched = get_linear_schedule_with_warmup(opt, int(0.1 * steps), steps)
for epoch in range(epochs):
    for idx in shuffled_batches(n_train, 32):
        out = model(input_ids=enc["input_ids"][idx],
                    attention_mask=enc["attention_mask"][idx],
                    token_type_ids=enc["token_type_ids"][idx],
                    labels=y[idx])                  # cross-entropy on [CLS]
        out.loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        opt.step(); sched.step(); opt.zero_grad()
```
*The core of our training script. AutoModelForSequenceClassification adds the K x H head on the pooled [CLS] vector. Warmup is 10% of the steps, then linear decay, as in BERT.*

Each question pair becomes `[CLS] q1 [SEP] q2 [SEP]` with segment ids 0 and 1, exactly as in lesson 3. We cut pairs to 64 tokens to keep the CPU run short. One run on 4,000 pairs for 3 epochs (375 steps) took under a minute.

**Animation: BERT-Mini on QQP: accuracy by training set size (our runs, seed 0)**
1. The majority baseline: 63.25%. Any model must beat this to have learned something.
2. 300 pairs, 3 epochs (30 steps): 63.25%. The model predicts 'not duplicate' for every pair, the same as the baseline.
3. 4,000 pairs, 3 epochs: 71.9% accuracy, duplicate-class F1 0.686. 20,000 pairs: 78.5%, F1 0.742. More labeled data keeps helping.

The 300-pair run is worth a closer look. With 300 pairs and batch 32, 3 epochs is only 30 optimizer steps, and 10% of them are warmup. The model never left its starting guess. Lesson 16 reruns this with 5 seeds and with more steps. It also shows what a larger learning rate does.

For scale: BERT-Base reached 71.2 F1 and BERT-Large 72.1 F1 on the official QQP test set, against 70.3 for GPT. These numbers are not comparable with ours. We use a tiny model, a different split, accuracy and 64-token inputs.

**Predict:** Our test set is 63.25% 'not duplicate'. A model that always answers 'duplicate' gets what accuracy, and what F1 on the duplicate class?

*Answer:* Accuracy is **36.75%**, the share of duplicates. The model finds every duplicate, so recall on the duplicate class is 1.0, and precision is 0.3675. F1 is $\frac{2 \times 0.3675 \times 1}{0.3675 + 1} = 0.537$.

So a constant answer already reaches a duplicate-class F1 of 0.537. Our 4,000-pair run's 0.686 is a smaller step above trivial than it looks. Compute a trivial baseline for every metric you report, not only for accuracy.

**What BERT reported.** GLUE (General Language Understanding Evaluation) bundles sentence and sentence-pair tasks. Labels for its test sets are hidden, and a server scores submissions. The BERT paper made one submission each for Base and Large, single model and single task.

**Animation: GLUE test results in the BERT paper (Table 1)**
1. MNLI-matched accuracy (392,000 training pairs): GPT 82.1, BERT-Base 84.6, BERT-Large 86.7.
2. CoLA (8,500 examples, grammatical or not; Matthews correlation): 45.4, 52.1, 60.5. Small tasks tend to show the largest leads: 15.1 points here.
3. RTE (2,500 pairs): 56.0, 66.4, 70.1. BERT-Large gains 14.1 points over GPT on the smallest task in the table.
4. Average over 8 tasks (WNLI excluded): 75.1, 79.6, 82.1. On the official leaderboard score, BERT-Large got 80.5 against 72.8 for GPT.

**SQuAD.** On SQuAD 1.1, one BERT-Large scored 90.9 dev F1. The paper's best test entry scored 93.2 F1, against 91.2 for humans. That entry combined an **ensemble** of 7 models with extra fine-tuning data from the TriviaQA dataset. On SQuAD 2.0, with unanswerable questions, a single BERT-Large scored 83.1 test F1, 5.1 above the previous best system. On CoNLL-2003 NER, fine-tuned BERT-Large scored 92.8 test F1.

> **warn:** Read result tables with care. Dev and test numbers differ. Ensembles beat single models, and extra training data (TriviaQA here) changes the comparison. BERT-Large's GLUE results also used several random restarts, with the best run chosen on the dev set.

> **key:** The fine-tuning loop is ordinary supervised training: packed pair in, cross-entropy on the [CLS] head, AdamW, warmup and linear decay, a few epochs. Always compare with the majority baseline, and know if a reported number is dev or test, single or ensemble.

**Quiz:** Your fine-tuned model scores 63.25% accuracy on our QQP test set. What is the most likely explanation?
A. The model predicts the majority class for every pair
B. The model learned the task moderately well
C. The test set is too small to measure
D. The tokenizer dropped the second question

*Answer:* A. The model predicts the majority class for every pair. 63.25% is exactly the share of 'not duplicate' pairs in our test set. A constant prediction reaches it with no learning at all, which is what our 300-pair, 30-step run did. Always compare against this baseline before you believe an accuracy.

**Quiz:** A paper reports 93.2 F1 on SQuAD 1.1 test for BERT. You fine-tune one BERT-Large yourself on SQuAD only. What should you expect on dev?
A. About 93.2
B. About 91, the paper's single-model dev F1 without TriviaQA
C. About 85, because dev is harder than test
D. About 88.5, BERT-Base's dev F1

*Answer:* B. About 91, the paper's single-model dev F1 without TriviaQA. 93.2 is a test-set score from a 7-model ensemble with TriviaQA pre-fine-tuning. The paper reports 90.9 dev F1 for a single BERT-Large trained only on SQuAD. 88.5 is the single BERT-Base dev F1.

## Lesson 10: RoBERTa, ALBERT and DistilBERT: train longer, share weights, distill

BERT's recipe has many knobs, and the paper tested only some of them. In 2019 three groups changed different knobs and kept the encoder. RoBERTa changed the training. ALBERT changed how the parameters are stored. DistilBERT made a smaller copy. Start with a puzzle from the RoBERTa paper.

**Predict:** Facebook AI retrained BERT-Large's exact architecture and objective (masked LM) on the same BooksCorpus plus Wikipedia data, for 100,000 steps with much bigger batches. BERT-Large scored 81.8 F1 on SQuAD 2.0 dev. Guess the retrained model's score.

*Answer:* **87.3**, a gain of 5.5 F1 with the same architecture (RoBERTa, Table 4). This run already uses all four training changes listed below. MNLI went from 86.6 to 89.0. The RoBERTa paper's conclusion: "BERT was significantly undertrained". The paper says its results "raise questions about the source of recently reported improvements".

**RoBERTa** (Liu et al., 2019, "A Robustly Optimized BERT Pretraining Approach") is a replication study. It kept the BERT architecture and changed four things:

1. **Dynamic masking.** It draws a new mask every time a sequence enters the model, in place of BERT's masks fixed in the data files (lesson 6). For BERT-Base, dynamic masking was "comparable or slightly better": SQuAD 2.0 F1 78.7 against 78.3 for static.
2. **No NSP.** Inputs are packed with full sentences up to 512 tokens. With sequences from one document (DOC-SENTENCES), MNLI-m reached 84.7 against 84.0 with the original NSP format.
3. **Bigger batches.** With the same compute and epochs, 2,000 sequences per batch gave held-out perplexity 3.68 against 3.99 for BERT's 256. RoBERTa then trained with 8,000.
4. **Byte-level BPE.** A 50,000-unit vocabulary like GPT-2's. It adds about 15M parameters to Base and 20M to Large.

Then came data and time. RoBERTa added news, web and story text to reach 160 GB, ten times BERT's 16 GB, and trained longer. Each row in the figure keeps the changes of the rows above it. The first RoBERTa run used 1,024 V100 GPUs for about one day.

**Animation: RoBERTa: same architecture, more data and steps (Table 4, dev sets)**
1. SQuAD 2.0 F1. BERT-Large: 81.8. RoBERTa on the same data for 100K steps with 8K batches: 87.3.
2. Ten times the data (160 GB): 87.7. Then 300K steps: 88.7, and 500K steps: 89.4. The paper notes the longest run still showed no overfitting.
3. MNLI-m accuracy follows the same path: 86.6, 89.0, 89.3, 90.0, 90.2.

> **warn:** RoBERTa contradicts BERT's NSP ablation. BERT found that removing NSP hurt; RoBERTa found it matched or helped. RoBERTa's suggested explanation: BERT may have removed only the NSP loss while keeping the two-segment input format. The format, not the loss, seems to be what mattered.

**ALBERT** (Lan et al., 2019, "A Lite BERT") attacks the parameter count with two changes.

**Factorized embeddings.** In BERT the embedding width equals $H$, so the token table is $V \times H$. ALBERT maps each token to a small $E$-dimensional vector, then projects it up to $H$ with one shared $E \times H$ matrix. With $V = 30{,}000$, $H = 768$ and $E = 128$:

$$
V \times H = 23{,}040{,}000 \quad\longrightarrow\quad V \times E + E \times H = 3{,}840{,}000 + 98{,}304 = 3{,}938{,}304
$$
*The token table shrinks by a factor of 5.9 at H = 768. At ALBERT-xxlarge's H = 4096 it shrinks from 122,880,000 to 4,364,288.*

The paper's argument: a token embedding is context-independent, and the hidden states are context-dependent, so the hidden states need more width than the token table.

**Cross-layer parameter sharing.** All layers use the *same* weights. The model still runs 12 or 24 layers, but it stores one. With both changes, our count for ALBERT-base is 11.7 million parameters; the paper lists 12M, against 108M for its BERT-base.

**Sentence-order prediction (SOP).** ALBERT replaces NSP. A positive example is two consecutive segments, as in NSP. A negative is the *same two segments in swapped order*. The paper argues NSP is too easy: a random segment usually has a different topic, so the model can predict from topic alone.

**Animation: NSP learns topic, SOP learns order (ALBERT Table 5, ALBERT-base)**
1. Accuracy on the NSP task: a model trained with NSP gets 90.5; a model trained with SOP still gets 78.9 on it.
2. Accuracy on the SOP task: the NSP-trained model gets 52.0, no better than the 53.3 of the model with no sentence task. It learned topic, not order. The SOP model gets 86.5.
3. Average downstream score: none 79.0, NSP 79.2, SOP 80.1. SOP helped, especially SQuAD 2.0 and RACE reading comprehension.

Sharing weights cuts storage, not compute. Each token still passes through every layer, and the layer matrices are as big as before. The ALBERT paper's own table shows this. ALBERT-large (18M parameters) trains with 1.7 times the data throughput of BERT-large, because of less communication and fewer computations. ALBERT-xxlarge (235M parameters, H = 4096) is the most accurate model in the table, with an average of 88.7 against 85.2, but it trains at **0.3 times** BERT-large's throughput.

**DistilBERT** (Sanh et al., 2019, Hugging Face) goes the other way: keep the architecture, use fewer layers, and train the small model to imitate BERT. The student has 6 layers instead of 12 and keeps the 768 width. It is trained during pretraining with a triple loss: masked LM, matching the teacher's soft output probabilities, and a cosine loss that aligns hidden states. The paper reports 40% fewer parameters (66M), 60% faster inference and 97% of BERT-Base's language understanding on GLUE. *Knowledge distillation: teaching a small model with a big one* covers soft targets, temperature and the DistilBERT recipe in its lesson 9.

> **key:** RoBERTa: same model, better training (dynamic masks, no NSP, big batches, 10x data, more steps). ALBERT: fewer stored parameters (factorized embeddings, one shared layer, SOP), but no compute saving. DistilBERT: half the layers, trained to imitate BERT, so it is both smaller and faster.

**Quiz:** Your phone app needs lower latency than BERT-Base. Which change reduces compute per token?
A. ALBERT's cross-layer sharing with 12 layers and H = 768
B. ALBERT's factorized embeddings
C. DistilBERT's 6-layer student
D. RoBERTa's dynamic masking

*Answer:* C. DistilBERT's 6-layer student. Compute per token follows the layers a token passes through and their size. DistilBERT halves the layers, so it halves most of the compute. Sharing weights keeps 12 full layers of computation, and factorized embeddings shrink a table lookup that costs almost nothing. Dynamic masking changes only pretraining.

**Quiz:** Why does a model trained only with NSP score near chance on SOP?
A. SOP needs a longer context than NSP allows
B. SOP uses a different tokenizer
C. NSP trains the pooler, and SOP trains the token vectors
D. NSP negatives usually differ in topic, so the model learns topic; swapped segments share one topic

*Answer:* D. NSP negatives usually differ in topic, so the model learns topic; swapped segments share one topic. In NSP the negative B comes from a random place in the corpus, so a topic change is enough to spot it. In SOP both segments come from the same place and only the order differs. A model that learned topic cannot tell the two orders apart, so it scores 52.0%.

## Lesson 11: ELECTRA and DeBERTa: detect replaced tokens, disentangle positions

BERT learns from 15% of the positions in each sequence; the other 85% produce no loss (lessons 2 and 4). ELECTRA's authors asked a simple question: can every position give a training signal? Their answer replaces "predict the hidden word" with "spot the fake word".

**ELECTRA** (Clark, Luong, Le and Manning, 2020) trains two networks together:

1. A small **generator**, an ordinary masked LM. It masks 15% of the tokens (25% for ELECTRA-Large) and fills each masked position with a token **sampled** from its own predictions.
2. A **discriminator**, the model we keep. It reads the corrupted sequence and labels every token as *original* or *replaced*. The paper calls this **replaced token detection** (RTD).

If the generator samples the correct token by chance, that token counts as original. The authors found this "moderately" improved results. After pretraining, the generator is thrown away and the discriminator is fine-tuned like BERT.

**Animation: Replaced token detection on the paper's Figure 2 example**
1. The original sentence: 'the chef cooked the meal'.
2. The generator's input: two positions are masked, 'the' (position 0) and 'cooked' (position 2).
3. The generator samples a filler for each mask. It writes 'the' back at position 0 (correct by chance) and 'ate' at position 2.
4. The discriminator labels all 5 tokens. Only 'ate' is replaced. Position 0 counts as original, because the sampled token equals the real one.
5. The loss covers all 5 positions, not only the 2 masked ones. The discriminator never sees [MASK], so pretraining and fine-tuning inputs match.

**Predict:** A 128-token sequence has 19 masked positions (15%). How many positions give a training loss to the model you keep, in BERT and in ELECTRA?

*Answer:* BERT: **19** positions, the masked ones. ELECTRA's discriminator: all **128** positions, about 6.7 times as many. ELECTRA's generator also trains on the 19 masked positions, but you discard the generator after pretraining. The stepping-stone models below measure how much of ELECTRA's gain comes from this loss over every position.

$$
\min_{\theta_G, \theta_D} \sum_{x} \mathcal{L}_{\text{MLM}}(x, \theta_G) + \lambda\, \mathcal{L}_{\text{Disc}}(x, \theta_D), \qquad \lambda = 50
$$
*The generator trains by maximum likelihood as a masked LM. The discriminator's loss is a binary cross-entropy summed over all n positions. The discriminator loss does not flow back into the generator, because sampling is not differentiable.*

This looks like a GAN (generative adversarial network), where a generator learns to fool a discriminator. It is not one: ELECTRA's generator trains by maximum likelihood, not to fool anyone. The authors tried an adversarial generator trained with reinforcement learning, and it did worse. Generator size matters: the best results came with generators "1/4-1/2 the size of the discriminator". A generator that is too strong makes the task too hard.

Where does the gain come from? The authors built stepping stones between BERT and ELECTRA, all at the same Base size:

- **ELECTRA 15%**: the discriminator loss covers only the masked 15%.
- **Replace MLM**: BERT, but masked positions get generator samples, not `[MASK]`. This tests the mismatch alone.
- **All-Tokens MLM**: generator samples in the input, and the model predicts the identity of *every* token.

**Animation: Where ELECTRA's gain comes from (GLUE score, ELECTRA Table 5)**
1. BERT 82.2. Replace MLM 82.4: removing the [MASK] mismatch alone gives only 0.2 points.
2. ELECTRA 15% also gives 82.4. Detecting fakes on only the masked positions is no better than BERT.
3. All-Tokens MLM 84.3 and full ELECTRA 85.0. The big step comes from a loss over all input tokens.

The gains are largest for small models. ELECTRA-Small has 14M parameters and trained for 4 days on one V100 GPU. It scored 79.9 on GLUE dev, against 75.1 for a BERT-Small trained the same way. GPT scored 78.8 after 25 days on 8 GPUs, about 30 times ELECTRA-Small's compute. At Large size, ELECTRA matched RoBERTa and XLNet "while using less than 1/4 of their compute".

**DeBERTa** (He, Liu, Gao and Chen, 2020, Microsoft) changes the attention itself. In BERT, a token's input is one vector: content plus position, added together (lesson 3). DeBERTa keeps two vectors per token. A **content** vector $H_i$ says what the token is. A **relative position** embedding says how far apart two tokens are. This is called **disentangled attention**.

The attention score from token $i$ to token $j$ becomes a sum of three terms, each with its own projections:

$$
\tilde{A}_{i,j} = \underbrace{Q^c_i \cdot K^c_j}_{\text{content to content}} + \underbrace{Q^c_i \cdot K^r_{\delta(i,j)}}_{\text{content to position}} + \underbrace{K^c_j \cdot Q^r_{\delta(j,i)}}_{\text{position to content}}, \qquad \text{softmax}\!\left(\frac{\tilde{A}}{\sqrt{3d}}\right)
$$
*Q^c, K^c come from the content vectors; Q^r, K^r come from a shared table of relative-position embeddings. The paper drops the position-to-position term. The scale is sqrt(3d) because three terms are summed.*

The relative distance $\delta(i, j)$ is clipped to a maximum $k$. Distances of $k$ or more share one embedding, and distances of $-k$ or less share another. So the position table has $2k$ rows. DeBERTa uses $k = 512$ in pretraining. The figure uses $k = 4$ so that it fits.

**Animation: Relative distance buckets delta(i, j) with k = 4**
1. Top row: the offset i - j. Bottom row: the table row that the offset uses, i - j + k. Offsets -3 to 2 each get their own row. Offset 3 already lands on the last row, 7.
2. Offsets of -4 or less all map to row 0; offsets of 4 or more all map to row 7 = 2k - 1. Far tokens are told only 'far left' or 'far right'.

Relative positions lose one thing: absolute position. The paper's example is "a new store opened beside the new mall" with "store" and "mall" masked. The local contexts look alike, but "store" is the subject. DeBERTa's **enhanced mask decoder** adds absolute position embeddings only at the end, right before the layer that predicts masked tokens.

Results: DeBERTa-Large, trained on half of RoBERTa-Large's data, scored higher on MNLI (91.1 against 90.2), SQuAD 2.0 (90.7 against 89.4) and RACE (86.8 against 83.2). A 48-layer, 1.5-billion-parameter DeBERTa beat the human baseline on the SuperGLUE benchmark, 89.9 against 89.8.

**DeBERTaV3** (He, Gao and Chen, 2021) combined the two ideas of this lesson: DeBERTa's architecture with ELECTRA's replaced token detection. It also found that sharing one embedding table between generator and discriminator creates a "tug-of-war", because the two losses pull the embeddings in different directions. Its fix is **gradient-disentangled embedding sharing**. DeBERTaV3-Large scored 91.37 average on GLUE, 1.91 points above ELECTRA.

> **key:** ELECTRA: a small generator fills masked slots; the kept model labels every token original or replaced, so all positions give a loss. DeBERTa: separate content and relative-position vectors, with three attention terms, plus absolute positions right before the MLM output.

> **warn:** ELECTRA's discriminator has no MLM head, so it cannot fill in [MASK] tokens as released. You fine-tune it for a task, like BERT.

**Quiz:** ELECTRA's generator samples the true word at a masked position. What label does the discriminator get there?
A. Original, because the token equals the real one
B. Replaced, because the position was masked
C. No label: masked positions are skipped
D. Half original, half replaced

*Answer:* A. Original, because the token equals the real one. The label says whether the token differs from the original text, not whether the position was masked. The paper counts a correct sample as real and found this moderately improved results. Masked positions are not skipped: the loss covers every position.

**Quiz:** DeBERTa uses k = 512. What table row does offset i - j = 700 use, and what about 3?
A. 700 uses row 1,212; 3 uses row 515
B. 700 uses row 1,023; 3 uses row 515
C. 700 uses row 511; 3 uses row 3
D. 700 is an error, because offsets over 512 are not allowed

*Answer:* B. 700 uses row 1,023; 3 uses row 515. Offsets of k or more clip to 2k - 1 = 1,023. An offset of 3 uses 3 + k = 515. The table has 2k = 1,024 rows, numbered 0 to 1,023, so row 1,212 does not exist. Long offsets are allowed; they share one far-right row.

## Lesson 12: ModernBERT: RoPE, 8,192 tokens, alternating attention and unpadding

By 2024 many retrieval and classification systems still ran on BERT or close copies of it. The ModernBERT paper (Warner et al., December 2024, Answer.AI, LightOn and others) lists the problems: "sequence lengths limited to 512 tokens", old model design and vocabularies, and training data without code or recent events. ModernBERT keeps the encoder-only, masked-LM idea and replaces most of the parts.

**Changes to the layers.** Each one comes from decoder LLM practice:

- **RoPE** (rotary position embedding) replaces the learned position table. You met RoPE in *Attention and the Transformer*: it rotates queries and keys, so scores depend on relative offset. There is no 512-row table to run out of.
- **Pre-normalization**: LayerNorm before each sub-layer, which helps training stability. An extra LayerNorm follows the embeddings.
- **GeGLU** in the feed-forward layer: a gated variant of BERT's GELU layer.
- **No bias terms** in the linear layers except the final decoder, and no biases in LayerNorms.

**Alternating attention.** Full attention costs grow with the square of the length, and ModernBERT reads up to 8,192 tokens. So most layers use **local** attention: each token attends only to a 128-token sliding window around it, 64 tokens on each side. Every third layer uses **global** attention over the whole sequence.

In the Hugging Face implementation, layer $i$ is global when $i$ is a multiple of 3. ModernBERT-base has 22 layers, so layers 0, 3, 6, 9, 12, 15, 18 and 21 are global: 8 global and 14 local.

**Animation: Global vs local attention (simplified: window of 2 on each side)**
1. A global layer: every token attends to all 10 tokens. The cost is n squared score entries per head.
2. A local layer: each token attends to at most 2 neighbours on each side (ModernBERT: 64). The cost grows linearly with n.
3. Information still crosses the whole sequence: a local layer mixes neighbours, and the next global layer (every third layer) connects all tokens.

We counted attention score entries per head for ModernBERT-base's layout, against 22 global layers. A local row has at most 129 entries (64 left, the token itself and 64 right):

```
n      all-global (22 layers)   ModernBERT (8 global + 14 local)   ratio
512         5.77e6                   3.02e6                        0.524
1024        2.31e7                   1.02e7                        0.444
2048        9.23e7                   3.73e7                        0.404
8192        1.48e9                   5.52e8                        0.374
```
*Output of our counting script. It counts every local row at the full 129 entries, so the ModernBERT column is a slight upper bound. As n grows, the ratio approaches 8/22 = 0.364: the local layers become almost free next to the global ones.*

**Unpadding.** Batches are rectangles, so short inputs are padded with `[PAD]` tokens. The model computes every padded position and then ignores it. ModernBERT removes the padding before the embedding layer. It joins all sequences of a batch into one long sequence and uses the variable-length kernels of FlashAttention (a fast GPU attention kernel that does not store the full score matrix), so no token attends across the boundary between two inputs.

**Predict:** A batch holds 8 inputs of 37, 512, 80, 121, 45, 260, 64 and 98 tokens, padded to the longest. What fraction of the computed positions is padding?

*Answer:* The real tokens add up to 1,217. The padded batch is $8 \times 512 = 4{,}096$ positions. So $1 - 1217/4096 = 70.3\%$ of the positions are padding. The ModernBERT paper measured this effect on an RTX 4090 GPU. BERT-base processed 180.4 thousand tokens per second on fixed-length 512-token inputs, but only 90.2 thousand on variable-length inputs. ModernBERT-base processed 148.1 and 147.3 thousand: with unpadding, variable lengths cost it almost nothing.

**Training.** The settings in the paper:

- 2 trillion tokens of mostly English web text, code and scientific papers. BERT used 3.3 billion words.
- A modified OLMo BPE tokenizer with 50,368 entries, a multiple of 64 for GPU efficiency. It keeps BERT's `[CLS]` and `[SEP]` templating.
- Masked LM at a **30%** masking rate, following Wettig et al. (lesson 4). There is no NSP, which gave "noticeable overhead for no performance improvement".
- 1.7 trillion tokens at length 1,024. Then the global layers' RoPE theta rose from 10,000 to 160,000, and training continued for 300 billion tokens at 8,192.

Sizes: ModernBERT-base has 22 layers, hidden size 768 and 149M parameters. ModernBERT-large has 28 layers, hidden size 1,024 and 395M parameters. The designers aimed to be "as Deep & Narrow as possible" without slowing inference.

**No segment embeddings.** BERT adds a segment vector to every token (lesson 3). RoBERTa and ModernBERT do not use this signal.

The released `roberta-base` config sets `type_vocab_size` to 1: one segment row, added to every token, so it cannot tell sentence A from sentence B. The [Hugging Face RoBERTa docs](https://huggingface.co/docs/transformers/model_doc/roberta) say it has no `token_type_ids` and tell you to separate segments with the separator token. ModernBERT has no segment table at all. Its embedding layer holds only the token table and a LayerNorm.

In both models, only the separator tokens and the positions show where the second text starts:

```
bert-base-uncased: [CLS] my dog is cute [SEP] he likes playing [SEP]
  inputs: input_ids, token_type_ids, attention_mask
  token_type_ids: [0, 0, 0, 0, 0, 0, 1, 1, 1, 1]
  segment table: (2, 768)
roberta-base: <s> my Ġdog Ġis Ġcute </s> </s> he Ġlikes Ġplaying </s>
  inputs: input_ids, attention_mask
  segment table: (1, 768)
ModernBERT-base: [CLS] my Ġdog Ġis Ġcute [SEP] he Ġlikes Ġplaying [SEP]
  inputs: input_ids, attention_mask
  segment table: none
```
*Output of our script: one sentence pair through each tokenizer, and the segment table counted from each model's config. In byte-level BPE, G-with-dot marks a leading space. RoBERTa joins two texts with two separator tokens.*

**Animation: ModernBERT against older base encoders (ModernBERT Table 1)**
1. GLUE (language understanding): BERT 84.7, RoBERTa 86.4, DeBERTaV3 88.1, ModernBERT 88.4. DeBERTaV3 is close behind.
2. BEIR retrieval, single vector, nDCG@10: 38.9, 37.7, 20.2, 41.6. DeBERTaV3 falls far behind on retrieval in this setup.
3. CodeSearchNet (code retrieval): 41.2, 44.3, 17.5, 56.4. The code in ModernBERT's training data shows here.

Each model in the retrieval rows was fine-tuned by the ModernBERT authors with one shared recipe (MS MARCO with mined hard negatives). So the numbers compare backbones under that recipe, not the best each model can do. The long-context rows (MLDR, a benchmark of long documents) are in the paper too. The text embedding course, *Text embeddings and semantic search*, explains nDCG and how retrieval models are trained.

Later encoders reuse this recipe. [mmBERT](https://arxiv.org/abs/2509.06888) (Marone et al., 2025) trains a ModernBERT-style encoder on text in more than 1,800 languages. Ettin (Weller et al., 2025) trains encoders from 17M to 1B parameters that beat ModernBERT at matching sizes.

> **key:** ModernBERT = BERT's masked-LM encoder with RoPE, pre-norm, GeGLU, no biases, 1 global attention layer in 3 (others a 128-token window), unpadding, a 50,368-entry BPE vocabulary, 30% masking, 2 trillion tokens and 8,192-token inputs.

> **warn:** A long context window does not mean long inputs are free. The global layers still cost n squared. At 8,192 tokens, ModernBERT does about 37% of the attention score work of an all-global model, not 1%.

**Quiz:** ModernBERT-base has 22 layers, and layer i is global when i is a multiple of 3. For very long inputs, about what share of ModernBERT's own attention score work do its global layers do?
A. About 36%, since 8 of 22 layers are global
B. Almost all of it, because global layers cost n squared and local layers cost about 129n
C. About 50%, since half the layers alternate
D. None: RoPE removes the quadratic term

*Answer:* B. Almost all of it, because global layers cost n squared and local layers cost about 129n. At n = 8,192, each global layer computes 8,192 squared = 67 million entries per head, and each local layer about 1.06 million. The 8 global layers do about 97% of the work. The 36% figure is the ratio of ModernBERT's total work to an all-global model, a different question. RoPE changes how positions enter the score, not how many scores exist.

**Quiz:** Why does unpadding help a BERT-style encoder more on variable-length inputs than on fixed 512-token inputs?
A. Fixed-length inputs have no [PAD] tokens to remove
B. Variable-length inputs use a smaller vocabulary
C. Unpadding changes the attention mask to causal
D. Fixed-length inputs cannot use RoPE

*Answer:* A. Fixed-length inputs have no [PAD] tokens to remove. With every input at 512 tokens there is nothing to remove. In the paper, ModernBERT-base runs at almost the same speed on fixed and variable inputs (148.1 and 147.3 thousand tokens per second). With mixed lengths, padding to the longest input wastes positions (70% in our 8-input example), and unpadding recovers them. The vocabulary and the mask type do not change.

## Lesson 13: Multilingual encoders: mBERT, XLM-R and cross-lingual transfer

You have 20,000 labeled support tickets in English, and new tickets now arrive in Hindi and Swahili too. An English BERT is a poor start. We ran the `bert-base-uncased` tokenizer on 500 Hindi sentences from the XNLI benchmark (more on it below). It produced 1,191 `[UNK]` (unknown) tokens, because Google built its vocabulary from English text.

This lesson covers encoders that read about 100 languages with one model. It also covers the result that made them popular: **zero-shot cross-lingual transfer**. You fine-tune on labeled data in one language, then use the model in another language with no labels at all.

**Multilingual BERT (mBERT).** Google released it in late 2018 with the BERT-Base shape: 12 layers and hidden size 768. It is a masked language model pretrained on Wikipedia text in 104 languages. Three design choices matter ([README](https://github.com/google-research/bert/blob/master/multilingual.md)):

- One **shared WordPiece vocabulary** for all languages. The released cased model has 119,547 entries.
- **No parallel data.** No sentence is ever paired with its translation.
- **No language marker.** The input does not say which language it is in, "so that zero-shot training can work".

Wikipedia sizes differ by orders of magnitude, so raw text would drown small languages. mBERT samples each language with **exponential smoothing** (below). In the README's example, English has 1,000 times as much raw text as Icelandic. After smoothing, mBERT samples English only about 100 times as often. The exact factor is $1000^{0.7} \approx 126$. The same weights shaped the vocabulary.

$$
q_i = \frac{p_i^{\,S}}{\sum_j p_j^{\,S}}, \qquad S = 0.7 \text{ in mBERT}, \quad \alpha = 0.3 \text{ in XLM-R}
$$
*p_i is language i's share of the raw text and q_i its sampling probability. S = 1 keeps the raw shares; smaller values move toward equal sampling. XLM and XLM-R call the exponent alpha.*

**Predict:** Pires et al. fine-tuned mBERT for part-of-speech tagging with Urdu labels only. Urdu uses the Arabic script. They then tested it on Hindi, which uses Devanagari, a script the fine-tuning data never showed. Guess the accuracy.

*Answer:* **91.1%**, against 97.1% for a model fine-tuned on Hindi itself ([Pires et al., 2019](https://arxiv.org/abs/1906.01502), Table 4). The two scripts share no word pieces, so the transfer cannot come from shared vocabulary alone.

But transfer is uneven. English labels gave 87.1% on Bulgarian and only 49.4% on Japanese. The authors point to word order: English and Bulgarian put subject, verb and object in the same order, and Japanese does not.

**Animation: Zero-shot POS tagging across scripts (mBERT, Pires et al. Table 4)**
1. Each label reads: fine-tuning language to test language. Hindi labels give 97.1% on Hindi. Urdu labels alone give 91.1% on Hindi, across two scripts with no shared word pieces.
2. English labels: 96.8% on English and 87.1% on Bulgarian. Bulgarian uses the Cyrillic script but the same subject-verb-object order as English.
3. English to Japanese: 49.4%. Japanese puts the verb last. mBERT maps words across languages better than it adapts to a different word order.

Two 2019 studies tested this transfer widely. [Wu and Dredze](https://arxiv.org/abs/1904.09077) ran mBERT zero-shot on 5 tasks in 39 languages. They found it competitive with the best earlier cross-lingual methods, although its training had no cross-lingual signal. They also found that freezing mBERT's bottom layers during fine-tuning usually helped.

Pires et al. compared mBERT with English BERT on NER. English BERT's transfer fell as the word-piece overlap between the two languages fell, and its F1 was near zero across scripts. By contrast, mBERT's score stayed flat over a wide range of overlap. So mBERT learns something deeper than shared spellings.

**XLM** ([Lample and Conneau, 2019](https://arxiv.org/abs/1901.07291)) asked what parallel data adds. It keeps masked LM on monolingual text and adds **translation language modeling** (TLM). TLM joins a sentence and its translation into one input and masks words in both halves. To fill a gap in the English half, the model can look at the French half. The positions restart at 0 for the second sentence, and a **language embedding** tells each token which language it is in. On XNLI, TLM raised the 15-language average from 71.5% (masked LM alone) to 75.1%.

**Animation: Translation language modeling: a toy pair in the style of XLM**
1. The clean pair: an English sentence and its French translation, joined into one input with [/s] separators.
2. TLM masks tokens in both halves (15% in real training). Here 'cat' in the English half and 'est' in the French half become [MASK]. The labels row holds the targets.
3. To predict 'cat', the model can attend to 'chat' in the French half. To predict 'est', it can use 'is'. This pushes the two languages toward shared representations.
4. The positions restart at 0 for the French half, and a language embedding (en or fr) is added to each token. XLM-R later drops the language embeddings.

**XLM-R** ([Conneau et al., 2019](https://arxiv.org/abs/1911.02116)), short for XLM-RoBERTa, went back to masked LM alone, with no parallel data, and scaled it up:

- **CC-100**: 2.5 TB of filtered CommonCrawl web text in 100 languages. For small languages this is far more text than Wikipedia.
- A **SentencePiece** unigram vocabulary with 250,000 entries, built directly on raw text with no language-specific pre-tokenizer.
- Language sampling with $\alpha = 0.3$, flatter than mBERT's 0.7, and no language embeddings.
- Two sizes: Base (12 layers, H = 768) and Large (24 layers, H = 1,024). The paper lists 270M and 550M parameters.

*Tokenization with Byte Pair Encoding (BPE)* covers SentencePiece and the unigram model in depth.

**Measuring transfer: XNLI.** [XNLI](https://arxiv.org/abs/1809.05053) extends the MultiNLI entailment task to 15 languages, with 7,500 human-annotated development and test pairs in each one. The training set is English. Papers report three setups:

- **Zero-shot** (cross-lingual transfer): fine-tune on English only, then test in each language.
- **Translate-test**: machine-translate each test sentence into English, then use an English model.
- **Translate-train**: machine-translate the English training set into each language and fine-tune on it. **Translate-train-all** fine-tunes one model on all the translated sets together.

**Animation: XNLI test accuracy by language (XLM-R paper, Table 1)**
1. The original mBERT, zero-shot: 82.1% on English but 50.4% on Swahili, a gap of 31.7 points. Small languages had little Wikipedia text.
2. XLM-R, zero-shot: 89.1% on English and 73.9% on Swahili. The 15-language average rises from 66.3% to 80.9%, with no labeled data outside English.
3. XLM-R, translate-train-all: 83.6% average. Translated training data helps most where zero-shot is weakest: Swahili gains 4.1 points, English none.

**The curse of multilinguality.** A model of fixed size shares its capacity among all its languages. Adding languages helps at first, because related languages lend each other data. Then each language's share gets too small. The XLM-R authors call this the **curse of multilinguality**. In their controlled runs, the XNLI average fell from 71.8% with 7 languages to 67.7% with 100.

A wider model helped a 30-language model catch up, but not a 100-language one. The authors blame **vocabulary dilution**: a fixed 150,000-entry vocabulary split among more languages. At a fixed total size, growing the vocabulary from 32,000 to 256,000 entries gained 2.8 points. The figure shows where that choice puts the parameters.

**Animation: Token table versus everything else, in millions (counted from configs)**
1. BERT-base: the token table is 23.4M of 109.5M parameters. mBERT has the same layers, but its 119,547-entry table holds 91.8M, 52% of the model.
2. XLM-R base: a 250,002-entry table of 192.0M, 69% of the 278.0M we count (the paper says 270M). The part that does the reading is the same 86.0M in all three models.
3. ModernBERT-base and mmBERT base share 110.3M of other parameters. mmBERT's 256,000-entry Gemma 2 vocabulary adds 196.6M, for 306.9M in total.

A shared vocabulary also decides how many tokens each language costs. **Fertility** is the average number of tokens per word. *Tokenization with Byte Pair Encoding (BPE)* defines it and related measures. XNLI's sentences are translations of each other, so they make a fair test. We tokenized the first 500 distinct premises of each language's XNLI validation set and counted tokens per sentence. Thai does not separate words with spaces, so tokens per sentence is the safer comparison.

**Animation: Tokens per sentence on 500 parallel XNLI premises (our run)**
1. English-only BERT: 22.7 tokens for English, 87.7 for the same sentences in Russian. Thai gets only 5.0 because whole Thai phrases become [UNK] (1,388 of them). Hindi has 1,191.
2. mBERT: 24.5 for English, 39.4 for Hindi and 57.4 for Thai. Its vocabulary covers the scripts, but small languages get shorter pieces and so more tokens.
3. XLM-R's 250,002-entry vocabulary: every language lands between 25.0 and 30.5 tokens per sentence, with no [UNK] at all. A 512-token input holds about the same text in each language.
4. mmBERT's Gemma 2 vocabulary (72.6% Latin-script entries by our count) is cheaper than XLM-R for English and French, and costlier for Hindi, Urdu and Thai.

**mmBERT** ([Marone et al., 2025](https://arxiv.org/abs/2509.06888)) is a recent answer to the same problem. It uses ModernBERT's architecture (lesson 12) with the Gemma 2 tokenizer and trains on 3 trillion tokens.

Its recipe fights the curse of multilinguality with a schedule. Training starts with 60 languages and grows to 110. It adds the rest of its 1,833 languages only in the final 100-billion-token decay phase. The sampling exponent falls from 0.7 to 0.5 to 0.3. The mask rate falls from 30% at the start to 5% in the decay phase. In the authors' XTREME evaluation, mmBERT base scored 77.1% on XNLI against 74.6% for XLM-R base.

**Which model to use.** For classification or retrieval across many languages, start from XLM-R or mmBERT rather than mBERT. The XLM-R paper measured large gains over mBERT, and the mmBERT authors report gains over XLM-R.

If you need only one high-resource language, a model trained for that language can be better. Google's README reports that multilingual BERT scored 81.4% on English XNLI, below the 84.2% of English-only BERT-Base on MultiNLI. For Chinese it reports 74.2% against 77.2% for the Chinese-only model. Evaluate every target language on its own, because an average can hide a weak one.

> **key:** mBERT and XLM-R are BERT-style encoders trained on about 100 languages with one shared vocabulary and no language marker. Fine-tuned on English alone, they work in other languages (zero-shot transfer), best in languages close to the training one. A fixed-size model shares its capacity among languages, so more languages can mean worse results per language.

> **warn:** Zero-shot transfer does not mean equal quality. Even XLM-R scored 15.2 points lower on Swahili than on English in XNLI. If a language matters, add training data in it, even machine-translated data. Translate-train-all raised Swahili by 4.1 points. Then measure that language on its own.

**Quiz:** A team trains an encoder of fixed size on 7 languages, then trains the same size on 100 languages. The average XNLI score drops. What is the best explanation?
A. The 93 new languages have no labeled XNLI training data
B. Masked LM cannot train on more than about 50 languages
C. The tokenizer stops working for the first 7 languages
D. Each language gets a smaller share of the fixed model and vocabulary

*Answer:* D. Each language gets a smaller share of the fixed model and vocabulary. This is the curse of multilinguality. In the XLM-R study the average fell from 71.8% to 67.7%. A wider model helped at 30 languages, but the 100-language model still lagged, partly because 100 languages had to share a fixed 150,000-entry vocabulary. XNLI's training labels are English-only for every model, so that is not the difference.

**Quiz:** You classify Hindi documents with a 512-token encoder. In our XNLI counts, Hindi costs 39.4 tokens per sentence with mBERT and 29.4 with XLM-R. About how much more Hindi text fits in one XLM-R input?
A. About 10% more
B. About 34% more
C. The same amount, because both limits are 512 tokens
D. About 3 times as much

*Answer:* B. About 34% more. mBERT fits about 512 / 39.4 = 13.0 sentences and XLM-R about 512 / 29.4 = 17.4, a ratio of 1.34. The limit is the same number of tokens, but XLM-R spends fewer tokens on the same Hindi text, so more of it fits.

## Lesson 14: Domain and task adaptation: BioBERT, SciBERT, DAPT, TAPT and casing

Give `bert-base-uncased` a sentence from a drug report and look at the word pieces. "rituximab", an antibody drug, becomes 5 pieces: `ri ##tu ##xi ##ma ##b`. "immunoglobulin" becomes 6. BERT's vocabulary and weights come from books and Wikipedia, so biomedical and scientific terms are rare for it.

This lesson covers the fixes: continue pretraining on text from your domain, build a new vocabulary, or both. It ends with a smaller choice that also changes the input: a cased or an uncased model.

```
# The patient received 5 mg of rituximab for immunoglobulin deficiency.
bert-base-uncased (20 tokens):
  the patient received 5 mg of ri ##tu ##xi ##ma ##b for im ##mun ##og ##lo ##bu ##lin deficiency .
biobert-v1.1 (21 tokens):
  The patient received 5 mg of r ##it ##ux ##ima ##b for im ##mu ##no ##g ##lo ##bul ##in deficiency .
scibert_scivocab_uncased (11 tokens):
  the patient received 5 mg of rituximab for immunoglobulin deficiency .
```
*Output of our tokenizer script. BioBERT keeps BERT-Base's cased vocabulary, so it splits the terms as much as BERT does. SciBERT's own vocabulary holds both terms as single tokens.*

There are two ways to adapt an encoder to a domain. Both end with ordinary fine-tuning (lesson 8).

1. **Continued pretraining.** Start from BERT's weights and keep training the same masked LM on in-domain text. The vocabulary stays the same, so all the weights carry over.
2. **Pretraining from scratch with a domain vocabulary.** Build a new WordPiece vocabulary from in-domain text and train all weights anew. Domain terms become single tokens, but you cannot reuse any of BERT's weights.

**BioBERT** ([Lee et al., 2019](https://arxiv.org/abs/1901.08746)) took path 1. It starts from BERT-Base (cased) and continues pretraining on PubMed abstracts (4.5 billion words) and PubMed Central full-text articles (13.5 billion words). The authors kept BERT's vocabulary on purpose, so that BioBERT stays compatible with BERT models. They found the cased vocabulary slightly better.

Pretraining ran for 23 days on eight V100 GPUs. Against the previous best biomedical systems, BioBERT gained 0.62 F1 on named entity recognition and 2.80 F1 on relation extraction. On question answering it gained 12.24 MRR (mean reciprocal rank).

**SciBERT** ([Beltagy, Lo and Cohan, 2019](https://arxiv.org/abs/1903.10676)) took path 2. It trains on the full text of 1.14 million papers from Semantic Scholar: 18% computer science and 82% biomedical, 3.17 billion tokens in all.

Its vocabulary, **SciVocab**, has about 30,000 entries like BERT's, built from this corpus with the SentencePiece library. The paper reports that the two vocabularies share only 42% of their tokens. We checked the released uncased files: 13,237 of SciVocab's 30,985 non-special entries, 42.7%, are also in `bert-base-uncased`.

Which part helped more, the corpus or the vocabulary? The authors also trained SciBERT with BERT's vocabulary, starting from BERT's weights. SciVocab added only 0.60 F1 on average over that model. They suspect that SciBERT "benefits most from the scientific corpus pretraining".

**Don't Stop Pretraining** ([Gururangan et al., 2020](https://arxiv.org/abs/2004.10964)) tested continued pretraining carefully. It starts from RoBERTa-base and covers 4 domains and 8 classification tasks. It compares two extra phases before fine-tuning:

- **DAPT** (domain-adaptive pretraining): continue masked LM on a large domain corpus, 2.11 to 8.10 billion tokens, for 12.5K steps, about one pass.
- **TAPT** (task-adaptive pretraining): continue masked LM on only the unlabeled text of the task's own training set. It runs 100 epochs with a new random mask each epoch.

**Animation: Three phases: general pretraining, then domain, then task**
1. Phase 1 is general pretraining. The study starts from RoBERTa-base, pretrained on 160 GB of general text.
2. DAPT continues masked LM on a large domain corpus, such as 7.55 billion tokens of biomedical papers. No labels are needed.
3. TAPT continues masked LM on the task's own unlabeled training text. This text is small, so TAPT is cheap.
4. Fine-tune on the labeled examples as usual. One DAPT model can serve many tasks in its domain; each task then adds only its own TAPT phase.

**Predict:** Before the figure: which task do you expect to gain more from DAPT, a news task or a task on computer science papers? RoBERTa's pretraining text already includes a lot of news.

*Answer:* The computer science task. DAPT gave ACL-ARC (citation intent in computer science papers) **12.4 F1** and AGNews, a news task, **0.0**.

The paper measured how much each domain's 10,000 most frequent words overlap with those of text like RoBERTa's: 54.1% for news, 34.5% for reviews, 27.3% for biomedical papers and 19.2% for computer science. The more distant the domain, the more DAPT can add. On news, RoBERTa's masked LM loss even rose after DAPT, from 1.08 to 1.16.

**Animation: Gain over RoBERTa-base (Don't Stop Pretraining, Table 5, test sets)**
1. DAPT gains are largest where the domain is far from RoBERTa's text: 12.4 F1 on ACL-ARC. On AGNews, a news task, the gain is 0.0.
2. TAPT uses far less text, yet it helps every task. It beats DAPT on 5 of the 8 tasks, including both review tasks and HyperPartisan.
3. DAPT then TAPT is best on 7 of the 8 tasks. On HyperPartisan, TAPT alone scored 0.4 higher. Each value averages 5 seeds.

**Cost and when it pays.** TAPT trained nearly 60 times faster than DAPT on the paper's RCT setup. DAPT needs a large domain corpus, but one DAPT model serves every task in its domain. The same paper gives two warnings. DAPT on an unrelated domain usually made results worse than plain RoBERTa. TAPT on one task's text hurt other tasks in the same domain.

A simple guide:

- A domain close to general web and news text: fine-tune only, and try TAPT.
- A distant domain with plenty of unlabeled text, such as biomedical, scientific or legal text: first look for an existing domain model. Otherwise run DAPT yourself, then TAPT.
- A new vocabulary: only if you pretrain from scratch anyway. SciBERT gained 0.60 F1 from it.

**Cased or uncased.** Google released BERT in two forms ([README](https://github.com/google-research/bert)). An uncased model lowercases the text before WordPiece tokenization, so "John Smith" becomes "john smith", and it also strips accent marks. A cased model keeps both. We ran both tokenizers on one sentence:

```
# Dr. Müller told Apple the résumé was fine, but the apple was not.
uncased: dr . muller told apple the resume was fine , but the apple was not .
cased:   Dr . Müller told Apple the r ##és ##um ##é was fine , but the apple was not .
uncased ids: Apple [6207], apple [6207], résumé [13746], resume [13746]
```
*Output of our tokenizer script (bert-base-uncased and bert-base-cased). The uncased model cannot tell the company from the fruit, or the noun from the verb.*

The README says the uncased model is "typically" better, unless case matters for your task, as in named entity recognition or part-of-speech tagging. In English, a capital letter often marks a name. In practice, the evidence points both ways. SciBERT's authors used cased models for NER, following BERT's authors, yet found uncased models slightly better in light tests, "even sometimes on NER". BioBERT's authors found the cased vocabulary slightly better.

Accents can change meaning in other languages, and Google recommends its cased multilingual model. When case might carry signal, try both models on your dev set.

> **key:** Continued masked LM on in-domain text (DAPT) helps most when the domain is far from the original training text. Masked LM on the task's own unlabeled text (TAPT) is cheap and usually helps. A new domain vocabulary adds little on top (SciBERT: 0.60 F1) and forces training from scratch.

> **warn:** Pair each checkpoint with the tokenizer saved next to it. A different vocabulary maps the same text to different ids, and the model silently reads the wrong rows of its embedding table. Lowercasing the input for a cased model also removes the case signal it learned to use.

**Quiz:** You classify clauses in legal contracts. You have 20 GB of unlabeled contracts, 3,000 labeled clauses and RoBERTa-base. Which plan fits the evidence in this lesson best?
A. Continue masked LM on the contracts (DAPT), then on the task's text (TAPT), then fine-tune
B. Fine-tune only, because extra pretraining never helps a strong model
C. Build a new legal vocabulary and keep RoBERTa's trained weights
D. Continue masked LM on news text, because more data always helps

*Answer:* A. Continue masked LM on the contracts (DAPT), then on the task's text (TAPT), then fine-tune. Legal text is far from RoBERTa's general text, and you have a large domain corpus. DAPT then TAPT was best on 7 of 8 tasks in the study. A new vocabulary does not match RoBERTa's trained embedding rows, so it forces training from scratch. DAPT on an unrelated domain usually made results worse than plain RoBERTa.

**Quiz:** You fine-tune an NER model on news, where 'Apple' the company and 'apple' the fruit both appear. With bert-base-uncased, what does the model receive for the two words?
A. Two different ids, because the tokenizer keeps case
B. [UNK] for the capitalized word
C. The same id, but a different segment embedding
D. The same token id, 6207, for both

*Answer:* D. The same token id, 6207, for both. The uncased tokenizer lowercases first, so both words become apple with id 6207. Context can still separate them, but the model never sees the capital letter. This is why the README suggests the cased model when case matters, as in NER. Segment embeddings mark sentence A or B, not case.

## Lesson 15: Sentence vectors: [CLS], mean pooling and why raw BERT fails

BERT outputs one vector per token. Search, clustering and duplicate detection want **one vector per text**, so that two texts can be compared with a cosine. There are two obvious ways to get it from BERT:

- **[CLS] pooling**: take the final vector of the `[CLS]` token.
- **Mean pooling**: average the final vectors of all real tokens. Use the attention mask so that `[PAD]` positions do not count.

*Text embeddings and semantic search* explains pooling and cosine in detail. Here we ask one question: does either one work on a BERT that was never trained for similarity?

**Predict:** We embed six sentences with raw bert-base-uncased and [CLS] pooling: two paraphrases about a guitar, plus sentences about stocks, penguins, a router and flour. Guess the average cosine between the unrelated pairs.

*Answer:* **0.769.** The lowest unrelated pair was still 0.700, and the highest 0.875. The guitar paraphrases scored 0.946. With mean pooling the unrelated average was 0.551 (paraphrases 0.893). Almost every pair looks similar, so a fixed threshold such as "cosine above 0.7 means related" is useless. The next figure compares a model trained for similarity.

**Animation: Cosine between sentence vectors (our run, 6 sentences)**
1. Raw BERT, [CLS] pooling. The guitar paraphrases score 0.95, but every unrelated pair is between 0.70 and 0.88 (router vs flour). The whole matrix is warm.
2. Raw BERT, mean pooling: paraphrases 0.89, unrelated pairs 0.49 to 0.63. Better separated, but unrelated texts still sit far above 0.
3. all-MiniLM-L6-v2, a small encoder fine-tuned for similarity with mean pooling: paraphrases 0.72, unrelated pairs between -0.12 and 0.12. Now cosine separates meaning.

The small experiment matches published measurements. The Sentence-BERT paper (Reimers and Gurevych, 2019) scored sentence vectors on seven **STS** benchmarks. STS (semantic textual similarity) gives sentence pairs a human similarity score, and the test is how well the ranking by cosine agrees with the human ranking (Spearman correlation, times 100).

**Animation: Average STS score over 7 benchmarks (Sentence-BERT, Table 1)**
1. BERT's [CLS] vector: 29.19. Averaged BERT token vectors: 54.81. Both score below averaged GloVe word vectors (61.32), a method from 2014.
2. SBERT-NLI-base: 74.89. Same BERT-Base weights to start, but fine-tuned so that cosine measures meaning.

Why does raw BERT fail? Its pretraining never asked for it. The MLM loss shapes token vectors to predict hidden words, and NSP trains `[CLS]` only to separate true next sentences from random ones. The BERT paper warns in a footnote that $C$ "is not a meaningful sentence representation without fine-tuning". Cosine also treats every dimension equally. Sentence-BERT notes that the same vectors do fine when a logistic regression can weight the dimensions, as in the SentEval transfer tests.

Ethayarajh (2019) measured the geometry directly. BERT's contextual vectors are **anisotropic**: they occupy "a narrow cone in the vector space", not all directions. When all vectors point roughly the same way, any two have a high cosine. That is what our figure shows.

**The Sentence-BERT fix.** Put the same BERT on each of the two sentences (a **siamese** setup: one encoder, shared weights), mean-pool each one into $u$ and $v$, and fine-tune. SBERT trained on natural language inference pairs: a softmax classifier read $(u, v, |u - v|)$ and predicted entailment, contradiction or neutral. After training, the classifier is dropped and cosine on $u$ and $v$ works.

The paper's pooling ablation scored each choice on the STS benchmark dev set. After NLI training, MEAN scored 80.78, CLS 79.80 and MAX 79.07. After training on STS benchmark data, MEAN scored 87.44, CLS 86.62 and MAX 69.92. Mean pooling became the default.

Modern embedding models train with **contrastive** losses on large sets of text pairs instead. *Text embeddings and semantic search* covers that training (in-batch negatives, hard negatives) in its lessons 3 to 5.

Sentence vectors make comparison cheap: encode each text once, then compare with dot products. Sentence-BERT gives the numbers. To find the most similar pair among 10,000 sentences, BERT as a pair classifier needs about 50 million forward passes, about 65 hours. SBERT embeddings need about 5 seconds.

The opposite design, a **cross-encoder**, feeds both texts into one BERT as `[CLS] a [SEP] b [SEP]`, the sentence-pair recipe of lesson 8. It is more accurate but needs one forward pass per pair. *Cross-encoder rerankers: scoring query and document together* covers when to use it.

> **key:** Raw BERT is not an embedding model. Its [CLS] and mean-pooled vectors crowd into a narrow cone, so unrelated texts get high cosines. Fine-tune for similarity (Sentence-BERT, contrastive training) before you use cosine, and prefer mean pooling unless the model card says otherwise.

> **warn:** Use the pooling a model was trained with. all-MiniLM-L6-v2 was trained with mean pooling. In our run its [CLS] vector gave unrelated pairs an average cosine of 0.506, almost as bad as raw BERT.

**Quiz:** You take bert-base-uncased, mean-pool it with no fine-tuning, and call two support tickets duplicates when cosine > 0.8. What will you most likely see?
A. Too few duplicates, because raw BERT cosines are near 0
B. Correct results, because mean pooling fixes anisotropy
C. Many false duplicates, because raw BERT cosines are high even for unrelated texts
D. An error, because BERT cannot pool

*Answer:* C. Many false duplicates, because raw BERT cosines are high even for unrelated texts. Raw BERT vectors sit in a narrow cone, so unrelated texts often score high cosines (0.49 to 0.63 with mean pooling in our small run). Any fixed threshold is unreliable. Mean pooling beats [CLS] here, but it does not fix the geometry; similarity fine-tuning does.

**Quiz:** Why does SBERT-style fine-tuning let cosine work, when BERT's pretraining did not?
A. It adds more layers to BERT
B. Its loss compares two pooled sentence vectors directly, so the vector geometry is trained for meaning
C. It switches BERT to a causal mask
D. It removes the position embeddings

*Answer:* B. Its loss compares two pooled sentence vectors directly, so the vector geometry is trained for meaning. The siamese loss is computed on the pooled vectors u and v, so training moves them until related sentences sit close together. MLM trains token vectors to predict hidden words, and NSP trains [CLS] to spot random next sentences. Neither one asks sentence vectors to be close in cosine.

## Lesson 16: Fine-tuning pitfalls: learning rate, seeds, forgetting, 512 tokens

Fine-tuning BERT usually works. When it fails, it tends to fail in four known ways:

- a learning rate that is wrong
- runs that succeed or fail by random seed
- inputs longer than 512 tokens
- pretrained knowledge lost for later tasks

We show each one with our BERT-Mini runs from lesson 9 and with published studies.

**1. The learning rate.** The BERT paper searched 5e-5, 3e-5 and 2e-5 for BERT-Base and BERT-Large. These are far below the pretraining rate of 1e-4. Sun et al. (2019, *How to Fine-Tune BERT for Text Classification*) fine-tuned BERT-Base on IMDb reviews at several rates. They found that "a lower learning rate, such as 2e-5, is necessary" to avoid **catastrophic forgetting**: the fine-tuning updates overwrite what pretraining learned. At an "aggressive" 4e-4, training failed to converge.

Small models can tolerate larger rates. We swept the rate for BERT-Mini on 4,000 QQP pairs (3 epochs, seed 0):

**Animation: BERT-Mini, 4,000 QQP pairs: test accuracy by learning rate (our runs)**
1. 2e-5: 69.9%, 5e-5: 71.9%, 1e-4: 74.4%. This 11M-parameter model learns faster with larger steps than BERT-Base's usual range.
2. 3e-4: 75.1%, the best of the sweep. 1e-3: 66.65%, with duplicate-class F1 falling to 0.560. Too large a rate damages the pretrained weights.

The lesson is not "use 3e-4". The best rate depends on the model size and the data, so sweep it on a dev set, as the BERT paper did. Our sweep used one seed per rate, so differences of a point or two can be noise. We also had no separate dev set, so we read the test set. In real work, choose the rate on a dev set.

A related trick is **layer-wise learning rate decay**: lower layers, which hold more general features, get smaller rates. Sun et al. set layer $k$'s rate to the rate of layer $k+1$ times a decay factor $\xi$, and found $\xi = 0.95$ with a top rate of 2e-5 worked well on IMDb.

**2. Unstable seeds.** The BERT paper noticed that BERT-Large fine-tuning "was sometimes unstable on small datasets". The authors ran several random restarts and kept the best dev result. A restart changes only the data order and the new head's random initialization.

Later studies call a run **failed** if its final accuracy is no better than the majority baseline. We reproduced the effect: BERT-Mini on only 300 QQP pairs at 5e-5, with 5 seeds.

**Animation: 300 training pairs, 5 seeds: 3 epochs vs 20 epochs (our runs)**
1. 3 epochs = 30 optimizer steps. Seeds 0, 1 and 3 end exactly at the majority baseline (63.25%): 3 of 5 runs failed. The best seed reached 65.9%.
2. Same 300 pairs and rate, 20 epochs = 200 steps: 67.1, 66.85, 67.5, 65.55, 68.25. No run failed. More steps, not more data, fixed it.

This matches the finding of Mosbach, Andriushchenko and Klakow (2021, *On the Stability of Fine-tuning BERT*). Two common explanations for instability were catastrophic forgetting and small datasets. The paper argues that both "fail to explain" it. In their experiment, training on 1,000 examples for 3 epochs gave many failed runs. Training for as many *iterations* as on the full dataset "almost completely" recovered the original variance. They trace failed runs to optimization trouble: vanishing gradients early in training.

Their simple recipe:

- Adam **with** bias correction. The original BERT optimizer, BERTAdam, left it out.
- Learning rate 2e-5, linear warmup for the first 10% of steps, then linear decay to 0.
- 20 epochs, training to almost zero training loss.

Zhang et al. (2021, *Revisiting Few-sample BERT Fine-tuning*) reached a similar list. They name three causes: the optimizer without bias correction, top layers that are not useful for the new task, and "a pre-determined, and small number of training iterations". With their fixes, several published methods for few-sample fine-tuning helped much less than first reported.

**3. Inputs longer than 512 tokens.** BERT's position table has 512 rows (lesson 3), and the model cannot read further. Three common options:

- **Truncate.** Keep part of the text. Sun et al. tested this on IMDb reviews. Keeping the first 128 and the last 382 tokens (head + tail) gave a 5.42% test error. Head-only gave 5.63% and tail-only 5.44%.
- **Split and combine.** Score overlapping chunks and combine the scores, for example with the maximum. *Cross-encoder rerankers* covers this as FirstP, MaxP and SumP.
- **Use a long-context encoder.** ModernBERT reads 8,192 tokens (lesson 12).

**Predict:** A 900-token review goes into bert-base-uncased with truncation=True and max_length=512, single-sentence input. How many of the review's word pieces does the model read, and from which part?

*Answer:* 510 word pieces, because `[CLS]` and `[SEP]` take 2 of the 512 positions. By default, truncation cuts from the right: the tokenizer keeps the **first** 510 and drops the last 390. If the verdict is at the end ("...overall, avoid it"), the model never sees it. Sun et al.'s head + tail split keeps both ends.

**4. Forgetting what you need later.** Fine-tuning moves all weights toward one task. A model fine-tuned on sentiment is no longer a good general masked LM or a good starting point for an unrelated task. Keep the pretrained checkpoint and fine-tune a fresh copy per task, which is the BERT paper's setup. If many tasks must share one model in memory, parameter-efficient methods train a small set of added weights and freeze the rest. *LoRA, QLoRA and parameter-efficient fine-tuning* covers them.

> **key:** Sweep the learning rate on a dev set, and use warmup with linear decay. Run several seeds and report the spread, not the best run. On small data, train for more steps, not fewer. Know your truncation: the default keeps the first 510 word pieces.

> **warn:** Picking the best of many seeds on the dev set, as the BERT paper did for BERT-Large, gives an optimistic dev number. Report the mean and spread across seeds, or hold out a separate test set.

**Quiz:** Your BERT fine-tune on 800 labeled examples gives the majority-class accuracy on 3 of 5 seeds. According to Mosbach et al., what should you try first?
A. Train for many more steps with Adam bias correction, warmup and a small learning rate
B. Label more data before anything else
C. Freeze all BERT layers and train only the head
D. Switch to a 4e-4 learning rate to escape faster

*Answer:* A. Train for many more steps with Adam bias correction, warmup and a small learning rate. Mosbach et al. found that the number of iterations, not dataset size, drives the failures, and recovered stability by training much longer with bias-corrected Adam at 2e-5. More data helps accuracy, but it is not the first fix for failed runs. 4e-4 is the rate that Sun et al. saw diverge.

**Quiz:** You classify 2,000-token contracts, and the deciding clause can be anywhere. Which approach is weakest?
A. Split into overlapping 512-token chunks and take the maximum score
B. Use a long-context encoder such as ModernBERT
C. Truncate to the first 510 word pieces
D. Split into chunks and train a small model to combine the chunk vectors

*Answer:* C. Truncate to the first 510 word pieces. Truncation keeps about a quarter of each contract and drops any clause after word piece 510. Chunking with score or vector aggregation reads the whole document, and an 8,192-token encoder reads it in one pass. Head-plus-tail helped on IMDb, where the opinion is often at the ends, but a clause can sit in the middle.

## Lesson 17: What BERT learns: attention heads and layer probes, read with care

BERT was never told what a noun, a subject or a name is. Yet fine-tuned BERT tags names and parses questions well. What do the pretrained layers hold? Researchers asked this in three ways: which layers give the best features, where attention goes, and what small **probes** can read from the vectors. A probe is a small classifier trained on frozen vectors to predict a linguistic label.

The BERT paper itself gives the first clue. It froze BERT-Base and fed vectors from different layers to a small BiLSTM tagger for CoNLL-2003 NER. Dev F1 by choice of features:

- Input embeddings only (no context): 91.0
- Last hidden layer: 94.9
- Second-to-last hidden layer: 95.6
- Weighted sum of all 12 layers: 95.5
- Concatenation of the last four layers: 96.1
- Full fine-tuning, for comparison: 96.4

Context adds 5 points over the embeddings alone. The best frozen features come from several upper layers together, and they come within 0.3 F1 of full fine-tuning.

**Predict:** Someone freezes BERT-Base, feeds its last four layers to a small tagger, gets 96.1 dev F1 on CoNLL-2003 NER, and says 'pretraining taught BERT NER'. Which number in the list above do you check first, and what does it show?

*Answer:* Check the input embeddings row: **91.0** F1 from BERT's context-free input embeddings, with the same BiLSTM tagger on top. Most of the score comes from word identity and the trained tagger. BERT's layers add 5.1 points (91.0 to 96.1), and full fine-tuning adds only 0.3 more. So the fair claim is narrower: the frozen layers add useful context for NER.

**Where does attention go?** Clark, Khandelwal, Levy and Manning (2019, *What Does BERT Look At?*) studied all 144 heads of BERT-Base. They found broad patterns: heads that attend to the next or previous token, heads that attend broadly, and a surprising amount of attention on `[SEP]`. We measured the share of attention that lands on `[SEP]`, `[CLS]` and punctuation in each layer of bert-base-uncased. We averaged over 4 sentences, all heads and all query tokens.

**Animation: Attention share on special tokens by layer (our run)**
1. Layers 1 to 4: [CLS] draws a large share, up to 0.45 in layer 2. Only in layer 1 do ordinary words get most of the attention (about 0.66).
2. Layers 5 to 10: [SEP] gets 0.51 to 0.61 of all attention, in a 1-segment input where [SEP] is only the last token. Clark et al. saw the same in layers 6 to 10.
3. Layers 11 and 12: periods and commas take about 0.37. Clark et al. also report that deep heads attend to periods and commas.

Clark et al. argue that attention to `[SEP]` often works as a **no-op**: a head attends there when its function does not apply to the current token. Their evidence: they measured the gradient of the masked LM loss with respect to each attention weight. From layer 5 on, the gradients for attention to `[SEP]` are very small, so attending more or less to `[SEP]` barely changes the outputs. High attention weight is not the same as high importance.

Some heads do track syntax. Clark et al. report a head they name 8-10 in which direct objects attend to their verbs. It picks the right verb for 86.8% of direct objects, against 40.0% for the best **fixed-offset baseline**, a rule such as "attend to the token 2 places to the left". They studied the cased BERT-Base. Our uncased model is a separate training run, so head numbers do not carry over. We looked at layer 8, head 10 (counting from 1) of the uncased model on one short sentence anyway:

**Animation: Layer 8, head 10 on 'the cat chased the mouse' (our run)**
1. Each row sums to 1: where that token looks. Most rows put most of their weight on [SEP], the no-op pattern.
2. The object 'mouse' puts its largest weight, 0.35, on its verb 'chased'. Its determiner 'the' puts 0.84 there.
3. But 'chased' is exactly 2 tokens before 'mouse'. A head that always looks 2 tokens back would give 'mouse' the same answer. One sentence cannot separate the two, which is why Clark et al. compare with offset baselines on real text.

**Layer probes.** Tenney, Das and Pavlick (2019, *BERT Rediscovers the Classical NLP Pipeline*) trained probes on mixes of BERT's layers for eight tasks. Their summary: the information for each task peaks in the expected order of a classic NLP pipeline, "POS tagging, parsing, NER, semantic roles, then coreference". POS tagging labels each word's part of speech, and coreference links mentions of the same entity. Syntax sits in a few layers, and semantic information is spread across the whole network.

Read these findings with the authors' own warnings. Tenney et al.: "the fact that a linguistic pattern is not observed by our probing classifier does not guarantee that it is not there, and the observation of a pattern does not tell us how it is used". A probe shows that information can be decoded, not that the model uses it.

Attention maps need similar care. The survey *A Primer in BERTology* (Rogers, Kovaleva and Rumshisky, 2020) notes that attention as explanation "is currently debated". It also notes that in a deep model with non-linear layers after attention, "the patterns in individual heads do not provide a full picture". Heads are also redundant: the survey cites work that reduced most of BERT's layers to a single head.

> **key:** BERT's middle and upper layers carry the most useful features: frozen upper layers came within 0.3 F1 of fine-tuning on NER. Many heads park attention on [SEP] as a no-op, and a few track syntax such as verb-object links. Probes show that information is present, not that it is used.

> **warn:** Do not read an attention map as an explanation of a prediction. High weight on a token can mean 'nothing to do here' ([SEP]), and later layers transform what attention gathered. Test claims with interventions, such as removing a head and measuring the effect.

**Quiz:** In layers 5 to 10 of our run, more than half of all attention goes to the single [SEP] token. What is the best reading?
A. [SEP] holds the most important information in the sentence
B. Many heads use [SEP] as a default target when their pattern does not apply
C. The model is broken and needs retraining
D. [SEP] attention is where BERT stores the NSP label

*Answer:* B. Many heads use [SEP] as a default target when their pattern does not apply. Clark et al. found that the loss gradient for attention to [SEP] is very small from layer 5 on, and that syntax heads send non-matching tokens to [SEP]. That suggests a no-op role, not importance. A fine-tuned BERT with this pattern still scores well, so it is not a sign of a broken model.

**Quiz:** A probe trained on layer 7 predicts part-of-speech tags with 97% accuracy. Which conclusion is justified?
A. Layer 7 makes its decisions using part of speech
B. Other layers contain no part-of-speech information
C. Fine-tuning will not change layer 7
D. Part-of-speech information can be decoded from layer 7's vectors

*Answer:* D. Part-of-speech information can be decoded from layer 7's vectors. A successful probe shows that the information is present in a decodable form. It does not show that the model uses it, which needs an intervention. A probe on one layer also says nothing about the other layers. Tenney et al. state both limits.

## Lesson 18: Encoder or decoder LLM? Cost, latency and task fit in numbers

You have 1,000,000 support tickets of about 200 tokens each, and you must tag each one with one of 12 categories. Two options:

- **A.** Fine-tune ModernBERT-base (149M parameters) on a few thousand labeled tickets, as in lesson 8.
- **B.** Prompt an 8-billion-parameter decoder LLM with a 300-token instruction, the ticket, and a request for a 3-token label.

Both can work. This lesson puts numbers on the difference, then lists the cases where each one wins.

We use the rule from lesson 7: one forward pass costs about 2 FLOPs per non-embedding parameter per token (Kaplan et al., 2020). At these lengths the attention term is small, so we leave it out.

- ModernBERT-base: $149\text{M} - 50{,}368 \times 768 \approx 110.3\text{M}$ non-embedding parameters. It reads 200 tokens per ticket.
- The 8B decoder reads $300 + 200$ prompt tokens and generates 3 tokens. We count 503 token positions at 8B parameters each. The embedding share of an 8B model is small, so we keep 8B.

```
enc_flops = 2 * 110.3e6 * 200 * 1_000_000          # 4.41e16
dec_flops = 2 * 8e9 * (300 + 200 + 3) * 1_000_000  # 8.05e18
print(dec_flops / enc_flops)                       # 182
# measured: ModernBERT-base, 148.1k tokens/s on one RTX 4090 (paper Table 2)
print(200 * 1_000_000 / 148.1e3 / 60)              # 22.5 minutes
```
*Output of our cost script. The 22.5 minutes uses the paper's measured throughput on 512-token inputs, so treat it as a rough estimate.*

**Predict:** Suppose option B serves its 300-token instruction from a prefix cache. Each ticket then costs only its 200 tokens plus 3 generated tokens at 8B parameters. About how many times the encoder's compute is that?

*Answer:* $\frac{2 \times 8 \times 10^9 \times 203}{2 \times 110.3 \times 10^6 \times 200} \approx 73.6$. The gap shrinks from 182 times to about **74 times**, but it does not close. The ratio of model sizes alone, 8B against 110.3M non-embedding parameters, is about 73.

A **prefix cache** keeps the key and value vectors of a shared prompt start ([vLLM docs](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html)). A later request with the same start skips that part of the prompt pass.

**Animation: Forward compute per token, by model size (2 FLOPs per parameter)**
1. GFLOP per token: BERT-base (85M non-embedding) 0.17, ModernBERT-base 0.22, BERT-large 0.60. Encoders sit below 1 GFLOP.
2. An 8B decoder: 16 GFLOP per token, and a 70B one: 140. The axis is logarithmic, and each grid line is 10 times the last.
3. Option B also reads 2.5 times as many tokens per ticket (503 against 200). Both factors multiply: about 182 times the compute in total.

**Latency** is a second, separate cost. An encoder produces its label in one forward pass. A decoder generates its output one token at a time, and each new token needs another pass. At batch size 1, each pass must read all the weights from GPU memory. A simple lower bound is the weight bytes divided by the memory bandwidth.

With an assumed 1,000 GB/s of bandwidth and 2-byte (bf16) weights, one decode step of the 8B model takes at least $16\text{ GB} / 1{,}000\text{ GB/s} = 16$ ms.

A 3-token label costs at least 48 ms after the prompt is read. ModernBERT-base's 0.3 GB of weights take 0.3 ms to read. A 200-token generated answer needs at least 3.2 s.

**Animation: Latency lower bound at batch 1: weight bytes divided by bandwidth**
1. The decoder line grows with every generated token: 16 ms per token for 8B at 1,000 GB/s. The encoder needs one pass for its label, so it stays flat.
2. A smaller 1B decoder cuts the slope to 2 ms per token, but it still grows with output length.
3. Faster memory (3,000 GB/s) lowers both lines, but the encoder's one pass still wins for a fixed label.

The plot is a simplified model. Real systems add the prompt pass, batching and kernel overheads. Batching many requests raises throughput, but it does not make one request's generated tokens come out in parallel. The ratio is the point: generation adds one sequential step per output token, and an encoder label needs none.

**A decoder does not have to generate its label.** Two common setups give the label in one forward pass. You can read the next-token scores at the last prompt position and compare only the first token of each label. Or you can fine-tune the decoder with a classification head. Hugging Face's [LlamaForSequenceClassification](https://huggingface.co/docs/transformers/model_doc/llama) does this: a linear layer scores the vector of the last non-padding token.

With either setup, the label needs no sequential decode steps, so the latency argument above no longer applies. The compute argument still holds. Every input token still passes through all 8B parameters, about 73 times the encoder's work per token.

**When an encoder is the better choice:**

- A fixed set of labels, and enough labeled data to fine-tune (hundreds to thousands of examples).
- High volume or tight latency: search, moderation, routing, spam filtering.
- Retrieval: embedding millions of passages, or reranking a shortlist. The ModernBERT paper notes that over half of the 100 most-downloaded models on Hugging Face were encoder-based retrieval models when it was written.
- Token-level output such as NER, where you need a label for every input token.
- Small devices, or CPUs: a 0.3 GB model fits where a 16 GB one does not.

A 2025 study backs the classification points. The [Ettin suite](https://arxiv.org/abs/2507.11412) (Weller et al.) trained encoders and decoders with one shared recipe. Its 400M encoder beat its 1B decoder on MNLI.

**Decoder LLMs as embedding models.** The retrieval point above needs one qualification. Since 2024, embedding models built from decoder LLMs have started to beat BERT-style models on broad embedding benchmarks. E5-mistral ([Wang et al., 2024](https://arxiv.org/abs/2401.00368)) fine-tunes Mistral-7B with a contrastive loss and uses the last-layer vector of an appended `[EOS]` token. NV-Embed ([Lee et al., 2024](https://arxiv.org/abs/2405.17428)) also starts from Mistral-7B. It removes the causal mask during contrastive training, and its v1 and v2 models each took first place on the MTEB benchmark in 2024.

These models often lead on accuracy, but every text passes through about 7 billion parameters. For embedding millions of passages at low cost, small encoders remain the usual choice. *Text embeddings and semantic search* covers how to train both kinds.

**When a decoder LLM is the better choice:**

- The output is text: summaries, answers, code, explanations.
- No labeled data, or labels that change each week. A prompt changes in minutes; a fine-tune needs new data. *Zero-shot classification: labels chosen at inference time* covers classifying without training data.
- Tasks that need multi-step reasoning or instructions in the input.

A common hybrid uses both: an LLM labels a few thousand examples, and a fine-tuned encoder serves the traffic. Check the LLM's labels before you train on them. *Knowledge distillation: teaching a small model with a big one* covers this teacher-student pattern.

> **key:** For a fixed label set at high volume, a fine-tuned encoder costs about 2 FLOPs per parameter per input token and one pass. A prompted decoder pays for a longer prompt, a model that is often 50 times larger, and one sequential pass per generated token. Pick the decoder when you need generated text, zero-shot labels or reasoning.

> **warn:** These are cost estimates, not accuracy claims. Measure both options on your own held-out data before you choose. A cheap model with poor accuracy is not cheap.

**Quiz:** A team must score 50 million product reviews per day as positive, neutral or negative. It has 20,000 labeled reviews. Which choice fits best?
A. Prompt a 70B decoder for each review
B. Fine-tune an encoder such as ModernBERT-base and serve it
C. Train a 70B decoder from scratch
D. Use a raw pretrained BERT's [CLS] vector with no training

*Answer:* B. Fine-tune an encoder such as ModernBERT-base and serve it. A fixed 3-way label, plenty of labeled data and high volume is the encoder's best case: about 0.2 GFLOP per token and one pass per review. A 70B decoder would cost hundreds of times more compute per review. A raw [CLS] vector with no training was never trained for sentiment (lesson 15).

**Quiz:** Using the lower bound in this lesson (bf16 weights, 2,000 GB/s, batch 1), what is the minimum time for a 7B decoder to generate 50 tokens after the prompt?
A. About 7 ms
B. About 35 ms
C. About 175 ms
D. About 350 ms

*Answer:* D. About 350 ms. Each step reads 7e9 x 2 bytes = 14 GB. At 2,000 GB/s that is 7 ms per token, and 50 tokens take at least 350 ms. 7 ms is one token only. 175 ms would assume 1-byte weights.

## Sources

- [Devlin et al. 2018, BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805)
- [google-research/bert: README, whole word masking and create_pretraining_data.py](https://github.com/google-research/bert)
- [Peters et al. 2018, Deep contextualized word representations (ELMo)](https://arxiv.org/abs/1802.05365)
- [Radford et al. 2018, Improving Language Understanding by Generative Pre-Training (GPT, PDF)](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)
- [Liu et al. 2019, RoBERTa: A Robustly Optimized BERT Pretraining Approach](https://arxiv.org/abs/1907.11692)
- [Lan et al. 2019, ALBERT: A Lite BERT for Self-supervised Learning of Language Representations](https://arxiv.org/abs/1909.11942)
- [Sanh et al. 2019, DistilBERT, a distilled version of BERT](https://arxiv.org/abs/1910.01108)
- [Clark et al. 2020, ELECTRA: Pre-training Text Encoders as Discriminators Rather Than Generators](https://arxiv.org/abs/2003.10555)
- [He et al. 2020, DeBERTa: Decoding-enhanced BERT with Disentangled Attention](https://arxiv.org/abs/2006.03654)
- [He, Gao and Chen 2021, DeBERTaV3: Improving DeBERTa using ELECTRA-Style Pre-Training with Gradient-Disentangled Embedding Sharing](https://arxiv.org/abs/2111.09543)
- [Warner et al. 2024, Smarter, Better, Faster, Longer: A Modern Bidirectional Encoder (ModernBERT)](https://arxiv.org/abs/2412.13663)
- [Wettig et al. 2022, Should You Mask 15% in Masked Language Modeling?](https://arxiv.org/abs/2202.08005)
- [Turc et al. 2019, Well-Read Students Learn Better: On the Importance of Pre-training Compact Models](https://arxiv.org/abs/1908.08962)
- [Reimers and Gurevych 2019, Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks](https://arxiv.org/abs/1908.10084)
- [Ethayarajh 2019, How Contextual are Contextualized Word Representations?](https://arxiv.org/abs/1909.00512)
- [Clark et al. 2019, What Does BERT Look At? An Analysis of BERT's Attention](https://arxiv.org/abs/1906.04341)
- [Tenney, Das and Pavlick 2019, BERT Rediscovers the Classical NLP Pipeline](https://arxiv.org/abs/1905.05950)
- [Rogers, Kovaleva and Rumshisky 2020, A Primer in BERTology: What we know about how BERT works](https://arxiv.org/abs/2002.12327)
- [Sun et al. 2019, How to Fine-Tune BERT for Text Classification?](https://arxiv.org/abs/1905.05583)
- [Mosbach, Andriushchenko and Klakow 2021 (ICLR), On the Stability of Fine-tuning BERT: Misconceptions, Explanations, and Strong Baselines](https://arxiv.org/abs/2006.04884)
- [Zhang et al. 2021 (ICLR), Revisiting Few-sample BERT Fine-tuning](https://arxiv.org/abs/2006.05987)
- [Kaplan et al. 2020, Scaling Laws for Neural Language Models (forward FLOPs of about 2N per token)](https://arxiv.org/abs/2001.08361)
- [Hugging Face Transformers: data collators (DataCollatorForLanguageModeling)](https://huggingface.co/docs/transformers/main_classes/data_collator)
- [Hugging Face Transformers: ModernBERT model documentation](https://huggingface.co/docs/transformers/model_doc/modernbert)
