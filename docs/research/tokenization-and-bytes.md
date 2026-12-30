# Tokenization and the move to byte-level models

Almost every LLM still reads text through a fixed vocabulary learned by a 1990s compression trick. Byte-level models with learned patches are finally matching it, and the tokenizer may end up inside the network.

## Why a frozen vocabulary sits in front of every model

A language model does not see characters. A **tokenizer** first splits text into pieces from a fixed vocabulary (for GPT-2, 50,257 entries) and the model only ever sees the integer IDs. Tokenization exists because raw bytes make sequences several times longer, and attention cost grows with sequence length; grouping frequent byte runs into one token is cheap compression.

The costs are real and well documented. The same sentence translated into different languages can take very different numbers of tokens: Petrov et al. (2023) measured differences of up to 15x, which means some languages pay more per API call, get less context and wait longer. Tokens that exist in the vocabulary but barely appear in training data, the "glitch tokens" made famous by `SolidGoldMagikarp`, can trigger bizarre behaviour; Land and Bartolo (2024) built automatic detectors and found such tokens across many models. And because the model never sees letters, character-level tasks such as spelling and counting become oddly hard.

The tokenizer is also trained separately, before the model, and then frozen. Whatever segmentation choices it made are permanent.

## BPE, WordPiece and the byte-level compromise

**Byte pair encoding** (BPE) began as a data compression algorithm. Sennrich, Haddow and Birch (2015) repurposed it for neural machine translation: start from characters, repeatedly merge the most frequent adjacent pair into a new symbol, and stop at a target vocabulary size. Rare words become sequences of subword units, so the model has an open vocabulary. They report gains of 1.1 and 1.3 BLEU over a dictionary back-off on English-German and English-Russian.

Google's neural translation system (Wu et al., 2016) used a similar *wordpiece* model. Kudo (2018) proposed a **unigram language model** tokenizer that keeps a probabilistic vocabulary and can sample different segmentations of the same text as regularization. **SentencePiece** (Kudo and Richardson, 2018) packaged BPE and unigram into a language-independent library that treats whitespace as an ordinary symbol, which is why it became standard for multilingual models.

GPT-2 (Radford et al., 2019) made the choice most modern LLMs inherit: **byte-level BPE**. Unicode has over 130,000 code points, so a character-level base vocabulary is huge; running BPE over UTF-8 bytes needs only 256 base symbols and can encode any string. The GPT-2 paper also notes a failure mode of greedy merging (spending vocabulary on `dog.`, `dog!` and `dog?`) and fixes it by forbidding merges across character categories, with an exception for spaces. That pre-tokenization rule, splitting on spaces and punctuation before merging, is still in most tokenizers.

## Dropping the tokenizer: bytes, then patches

Token-free models came first from encoders. **CANINE** (Clark et al., Google, 2021) read characters and downsampled them inside the network. **ByT5** (Xue et al., 2021) showed a nearly unmodified T5 can run on raw bytes, competitive with token models and much more robust to typos and noise, but paying in sequence length and FLOPs.

For decoders the length problem is worse, so the next step was hierarchy. **MegaByte** (Yu et al., Meta, 2023) cut the byte stream into fixed-size patches: a large global model runs once per patch and a small local model predicts the bytes inside it. **MambaByte** (Wang et al., 2024) instead used a Mamba state space model, whose memory does not grow with sequence length. **SpaceByte** (Slagle, 2024) noticed that fixed patches ignore word structure and inserted the large blocks only after space-like bytes, roughly matching tokenized models at equal compute.

The **Byte Latent Transformer** (BLT, Pagnoni et al., Meta, 2024) made patching *dynamic*. A small byte model estimates the entropy of the next byte; a new patch starts where the next byte is hard to predict, so predictable stretches become long cheap patches and surprising ones get more compute. BLT reported the first FLOP-controlled scaling study of byte models up to 8B parameters and 4T training bytes, matching Llama 3 training-FLOP-controlled performance while offering up to 50 percent fewer inference FLOPs. The BLT paper reports that SpaceByte-style space patching improved on MegaByte but stayed well behind Llama 3; architectural changes (hash n-gram embeddings, cross-attention) and dynamic patching together closed the gap.

## Predicting further ahead: multi-token prediction

A related question is the unit of *prediction*, not just of input. Gloeckle et al. (Meta, 2024) trained models to predict the next n tokens with n output heads on a shared trunk. The authors report that their 13B model solves 12 percent more HumanEval and 17 percent more MBPP problems than a next-token baseline, and that 4-token models decode up to 3x faster by using the extra heads for self-speculation.

DeepSeek-V3 (December 2024) adopted a multi-token prediction (MTP) objective, citing Gloeckle et al. as inspiration but predicting the extra tokens sequentially so each depth keeps the full causal chain. It is used to densify the training signal and can be reused as a draft for speculative decoding.

Both ideas push against the same constraint: one fixed-size token per step is an arbitrary granularity. Hierarchical byte models let the model choose bigger units where text is easy; MTP lets it commit to more than one unit per step.

## Where it is now: learned chunking and retrofitting

Three directions dominate the last 18 months.

**Better tokens, same pipeline.** SuperBPE (Liu et al., 2025) lets BPE learn "superwords" that cross whitespace after a first subword stage. At a fixed 200k vocabulary it encodes text with up to 33 percent fewer tokens; an 8B model trained with it improved by 4.0 points on average over 30 tasks and needed 27 percent less inference compute, per the authors.

**Learned segmentation inside the model.** Meta's AU-Net (Videau et al., 2025) pools bytes into words, word pairs and longer spans in an autoregressive U-Net. H-Net (Hwang, Wang and Gu, 2025) learns content-dependent chunk boundaries end to end; the authors report a one-stage byte H-Net beats a BPE Transformer at matched compute, and a two-stage one matches a Transformer twice its size, with larger gains on Chinese, code and DNA. Scratchpad Patching (Zheng et al., 2026) targets the main cost of large patches, "patch lag", and reports near byte-level quality at 16 bytes per patch with a 16x smaller patch KV cache.

**Retrofitting instead of retraining.** Ai2's Bolmo (December 2025) converts Olmo 3 7B into a byte-level model: train new byte encoder, boundary predictor and decoder around the frozen transformer, then fine-tune everything, about 49B tokens in total. Ai2 reports it stays close to Olmo 3 overall and gains nearly 20 points on character-level tasks. Aleph Alpha (March 2026) did the same at larger scale, converting Llama 3.1 8B and 70B into hierarchical byte-level models that pool bytes into word embeddings. A late 2026 study (Wang et al.) even argues plain byte Transformers, with the right training tricks, scale better than subword ones and learn their own segmentation positions.

## What production still does

Despite the progress, widely deployed LLMs still use subword vocabularies, typically byte-level BPE in the GPT-2 tradition, because the whole stack (pretraining data pipelines, KV cache sizing, pricing per token, speculative decoding) assumes them. Byte models change throughput characteristics: Ai2 reports Bolmo at roughly 125 bytes per second versus 150 for the subword model at the same compression.

The likely path is incremental. Retrofitting existing checkpoints avoids paying for a new pretraining run, and learned chunking can be introduced as a layer rather than a rewrite. Tokenizer-free results are still mostly at the 1B to 8B scale; the largest byte-level models so far are Aleph Alpha's 2026 conversions of Llama 3.1 8B and 70B. No frontier-scale model has been pretrained on bytes from scratch, so claims that bytes beat tokens at that scale remain unproven.
