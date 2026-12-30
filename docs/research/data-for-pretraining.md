# Data: mixing, curation, synthetic data and model collapse

The web is huge but mostly unusable, and the good part is running out. How labs learned to filter it, weight it, rewrite it with other models, and when training on model output actually hurts.

## Most of the web is not training data

A pretraining corpus starts as a raw web crawl, usually Common Crawl: billions of pages of menus, spam, duplicated boilerplate and machine-generated text, with some genuinely useful writing mixed in. Training on all of it wastes compute on junk; training only on the clean part throws away most of the tokens.

The scale of that trade-off is stark. Meta researchers note that state-of-the-art filtering pipelines often remove up to 99% of the initial scrape ([REWIRE, 2025](https://arxiv.org/abs/2506.04689)). NVIDIA's Nemotron-CC team pointed out that the best open filtered sets (FineWeb-Edu and DCLM) discard about 90% of the data, which is a problem when a single model like Llama 3.1 is trained for 15 trillion tokens ([Nemotron-CC](https://arxiv.org/abs/2412.02595)).

Data choices move results as much as architecture tweaks. The DCLM authors report that a 7B model trained on their filtered set came close to Llama 3 8B on MMLU (64% versus 66%) while using about 6.6x less compute ([DCLM](https://arxiv.org/abs/2406.11794)).

So this research direction asks three questions. **What to keep** (filtering and deduplication), **how much of each kind** (data mixing), and **how to make more** when good text runs out (synthetic data). A fourth question shadows the third: does training on model-written text slowly degrade models, the effect called **model collapse**?

## Cleaning the crawl: heuristics, dedup, then learned filters

Early corpora were cleaned with rules. Google's T5 paper built **C4** from Common Crawl with heuristic filters ([Raffel et al., 2019](https://arxiv.org/abs/1910.10683)). Facebook's **CCNet** (Wenzek et al., 2019) added a learned signal: deduplicate, identify language with fastText, then keep documents that a language model trained on Wikipedia finds likely. The idea of scoring web text by its resemblance to a trusted reference corpus runs through everything that followed.

EleutherAI's **The Pile** (2020) went the other way, stitching 22 curated sources (papers, code, books) into 825 GiB. Then Lee et al. at Google (2021) showed that **deduplication** matters on its own: C4 contained one 61-word sentence repeated over 60,000 times, and deduplicated training made models emit memorized text ten times less often while needing fewer steps.

Falcon's **RefinedWeb** (Penedo et al., 2023) challenged the belief that curated sources are required: strict exact and fuzzy dedup (explicitly inspired by Lee et al.) plus filtering of web data alone beat models trained on The Pile, and still yielded five trillion tokens.

The next step replaced hand rules with **model-based quality classifiers**. Hugging Face's **FineWeb** (2024) documented every ablation behind a 15T-token set from 96 crawl snapshots, and its FineWeb-Edu subset (1.3T tokens) kept pages a classifier judged educational, which sharply lifted knowledge benchmarks like MMLU. The **DCLM** benchmark (Li et al., 2024) turned curation into a controlled competition over a 240T-token pool and concluded that model-based filtering is the key ingredient. Nemotron-CC (late 2024) then pushed back on over-filtering: an ensemble of classifiers plus rephrasing gave a 6.3T-token set that matched DCLM on MMLU with four times more unique real tokens, which suits long training runs.

## Choosing the mix without training the big model

Once data is split into domains (web, code, books, papers), someone has to pick proportions. Trying mixtures at full scale is unaffordable, so the lineage here is about **predicting a good mixture from small runs**.

**DoReMi** (Xie et al., Stanford and Google, 2023) trains a small 280M proxy model with group distributionally robust optimization, which upweights domains where the proxy lags a reference model. The resulting weights, used for an 8B model on The Pile, improved average few-shot accuracy by 6.5 points and reached baseline accuracy with 2.6x fewer steps.

**Data mixing laws** (Ye et al., 2024) fit functional forms that predict loss from mixture proportions, then nest them with ordinary scaling laws so small runs forecast large ones. They report a mixture for a 1B model on RedPajama that matched the default mixture trained 48% longer.

**RegMix** (Liu et al., Sea AI Lab, 2024) simplified this to regression: train 512 tiny 1M-parameter models on random mixtures, fit a regressor, pick the predicted best. It matched or beat DoReMi with about 10% of the compute, and found that generic web text correlated with downstream performance more than "high quality" sources like Wikipedia.

The catch is that a web crawl has no natural domains. **WebOrganizer** (Wettig et al., 2025) built topic and format taxonomies, distilled an LLM's labels into small classifiers, and adapted RegMix to choose domain mixtures. Domain mixing turned out to complement quality filtering rather than replace it. NVIDIA's **CLIMB** (2025) automates the same loop by clustering embeddings and searching mixtures with proxy models.

## Synthetic data, and the fear of eating your own output

When filtered human text runs short, the obvious move is to have a model write more. Microsoft's **phi-1** (Gunasekar et al., 2023) trained a 1.3B code model on 6B tokens of textbook-quality web data plus 1B tokens of textbooks and exercises generated by GPT-3.5, and reported 50.6% pass@1 on HumanEval. The lesson was that clean, didactic data can stand in for scale, but generation with a frontier model is costly and its contents are opaque.

**WRAP** (Maini et al., Apple and CMU, 2024) addressed both problems explicitly: instead of inventing content, a small open model (1.8B or 7B) *rephrases* existing web pages in styles such as Wikipedia prose or question and answer. On noisy C4 this sped pretraining up about 3x. Rephrasing keeps the facts grounded in real documents while improving form, and it became the dominant recipe; Nemotron-CC adopted WRAP's Wikipedia-style prompt for its low-quality pages.

The worry came from the other direction. Shumailov et al. (2023, later in *Nature* 2024) showed that training each generation of a model on the previous generation's output makes the tails of the distribution disappear, an irreversible degradation they named **model collapse**. Gerstgrasser et al. (2024) then showed this depends on a quietly pessimistic assumption: that synthetic data *replaces* real data. If generations of synthetic data *accumulate* alongside the original real data, collapse did not occur in their language model experiments, and in a linear model the error stays bounded no matter how many iterations run.

## Where it is now: rewriting the web at trillion-token scale

The 2025 to 2026 work treats synthetic data as a core part of the corpus rather than a supplement, and treats collapse as a condition to manage.

**Recycling instead of discarding.** Meta's REWIRE (2025) rewrites documents that filters would have thrown away. Mixing these rewrites with high-quality raw text gave gains of 1.0, 1.3 and 2.5 points across 22 tasks at 1B, 3B and 7B, beat having 2x more web data, and about 82% of the mixed-in text came from otherwise discarded pages. DatologyAI's **BeyondWeb** (2025) scaled rephrasing to trillions of tokens and reports up to 7.7x faster training than open web data, with the honest conclusion that no single trick explains the gains.

**Fully open pipelines.** Ai2's Olmo 3 (December 2025) released the whole data flow: a 9T-token cleaned pool, a roughly 6T-token training mix, trillion-scale global dedup, science PDFs converted to text with olmOCR, and new methods for token-constrained mixing and quality-aware upsampling. FineWeb2 extended the FineWeb pipeline to over 1,000 languages.

**Data-bound scaling.** As compute grows faster than text, the question becomes how to squeeze more from a fixed corpus. Kim, Kotha and colleagues (2026) report that rephrasing plateaus near 1.48x data efficiency at 32 rephrases per document, while stitching rephrases of one document into a single long "megadoc" reaches 1.80x. SynPro (Yu and Xiong, 2026) trains its rephrasers with RL and reports 3.4 to 5.2x the effective tokens of plain repetition, at small scale (up to 2B parameters).

**Collapse, recalibrated.** A 2026 statistical analysis (Bakshi and Chakraborty) shows that keeping some fresh real data can avoid collapse and even recover the target distribution, and an ICML 2026 position paper (Schaeffer et al.) counts eight distinct definitions of model collapse and argues several prominent scenarios rest on unrealistic assumptions.
