# Latency and cost tradeoffs for LLM reranking

Model an LLM reranker's tokens, calls, prefill and decode time, then its bill and capacity under load; cut them with single-token outputs, caching, smaller lists, pivot partitioning, skipping and cascades.

Search and retrieval · Core · 8 lessons · about 100 minutes · https://devdump.katkode.com/courses/llm-rerank-cost

Why it matters: You need the LLM reranking setup before tuning its cost.

Prerequisites: [LLM as reranker: pointwise, pairwise and listwise prompting](https://devdump.katkode.com/courses/llm-reranker.md)

## What you will learn

- Compute calls, input tokens and output tokens per query for pointwise, listwise and pairwise LLM reranking
- Estimate rerank latency from prefill throughput and time per output token, and find the critical path
- Convert tokens into USD per 1,000 queries on an API and on a rented GPU, and explain how load raises latency
- Explain why single-token outputs like FIRST cut listwise latency more than shorter passages do
- Apply prefix caching, truncation, smaller candidate lists and early exit, and name the quality risk of each
- Shorten the listwise chain with pivot partitioning or tournaments, and gate the LLM stage per query
- Compare distilled and small LLM rerankers with a cross-encoder on compute and latency, and design a cascade

## Lesson 1: Anatomy of one rerank call: tokens in, tokens out, two phases

The prerequisite course showed how pointwise, pairwise and listwise LLM rerankers order a shortlist and how many calls each makes. This course is about the bill and the wait. A reranker sits on the query path, so every user query pays for it, and the reranker's p95 latency (the 95th percentile: the time that 95 of every 100 queries finish within) often sets the p95 latency of search.

Three quantities set both: how many calls a query needs, how many tokens each call reads, and how many tokens each call writes. We start with one call.

A rerank prompt has four parts: an instruction of $I$ tokens, the query of $q$ tokens, and $m$ passages of about $L$ tokens each (pointwise uses $m=1$, pairwise $m=2$, a listwise window $m=w$). The output is either one token (a yes or no label, a preference, a score) or a permutation of $m$ identifiers such as [3] > [1] > [2], which costs a few tokens per identifier.

$$
n_{\text{in}} = I + q + m\,L \qquad n_{\text{out}} = \begin{cases} 1 & \text{label or score} \\ t_{\text{id}}\, m & \text{permutation} \end{cases}
$$
*Tokens per call. t_id is the number of output tokens per identifier.*

Serving an LLM call has two phases ([DistServe, Zhong et al. 2024](https://arxiv.org/abs/2401.09670), a serving system that runs the two phases on separate GPUs). **Prefill** processes the whole prompt in one step and produces the first token; its duration is the *time to first token* (TTFT). **Decode** then generates one token per step; the average step is the *time per output token* (TPOT). DistServe notes that prefill of a non-trivial prompt tends to be compute-bound while decode is limited by GPU memory bandwidth, and that request latency is TTFT plus TPOT times the tokens generated after the first. Compute-bound means limited by how fast the GPU does arithmetic; memory-bandwidth-bound means limited by how fast it reads data, here the model's weights, from memory. Every step must read all the weights once: prefill shares that read across all prompt tokens at once, while decode pays it again for every single output token, which is why one decode step costs far more than one more prompt token.

$$
T_{\text{call}} \approx \frac{n_{\text{in}}}{P} + (n_{\text{out}} - 1)\,\text{TPOT}
$$
*Simplified model: P is prefill throughput in tokens per second. Ignores queueing, network time and fixed per-call overhead.*

> **tip:** **Stated assumptions used in every number of this course** (illustrative, not measured): $I=100$, $q=20$, $L=100$ tokens, $t_{\text{id}}=3$ output tokens per identifier (roughly an opening bracket, the number and a closing bracket), a 7B model on one GPU with prefill throughput $P=8{,}000$ tokens/s and TPOT $=15$ ms. Swap in numbers you measure on your own stack.

**Animation: One call of each kind, prefill versus decode**
1. Pointwise: 100 + 20 + 100 = 220 input tokens, prefill 220 / 8,000 s = 27.5 ms, and the one output token comes out of prefill. No decode steps.
2. Pairwise (PRP): two passages, 320 input tokens, prefill 40 ms, one output token. Still all prefill.
3. Listwise window of 20: 2,120 input tokens, prefill 265 ms. Then 60 output tokens for the permutation: 59 decode steps of 15 ms = 885 ms. Total 1,150 ms.
4. The surprise: in the listwise call, decode is 885 of 1,150 ms (77%) although it handles 60 tokens versus 2,120 read. Each output token is its own sequential step.

A sanity check against a real system: our window reads 2,120 tokens. RankGPT ([Sun et al. 2023](https://arxiv.org/abs/2304.09542), Table 11) reports about 19,960 tokens over 10 requests per query when gpt-3.5-turbo reranks the top 100, about 2,000 per request. The same paper measured average API latency of about 1.1 s per gpt-3.5-turbo call and 3.2 s per gpt-4 call, so about 11 s and 32 s per query for its sequential windows.

**Predict:** Window call at the assumptions above (1,150 ms). Which helps more: halving passage length to $L=50$, or making the output a single token?

*Answer:* Halving $L$: input drops to 1,120 tokens, prefill to 140 ms, and the call to 140 + 885 = 1,025 ms, an 11% cut. A single output token: the call is just prefill, 265 ms, a 77% cut. Shorter inputs save money on every token billed; for latency in a decode-heavy call, the output length matters more.

> **warn:** Misconception: "output is only 60 tokens, so it is negligible." For billing it is small. For latency it is not, because prefill reads thousands of tokens in parallel while decode produces tokens one step at a time.

**Quiz:** With the course assumptions, a prompt of 2,000 tokens produces 60 output tokens. Roughly how is the call time split?
A. About 250 ms prefill and 885 ms decode, so decode dominates
B. About 1,000 ms prefill and 135 ms decode, so prefill dominates
C. Equal, since every token costs the same time
D. Almost all decode, because prefill is processed token by token too

*Answer:* A. About 250 ms prefill and 885 ms decode, so decode dominates. Prefill: 2,000 / 8,000 s = 250 ms. Decode: 59 steps x 15 ms = 885 ms. Prefill processes the prompt in one parallel step; decode cannot.

**Quiz:** You switch a pointwise reranker from a yes/no label to a short explanation plus label (about 40 output tokens). What happens to each call?
A. Only cost rises; latency is unchanged because input dominates
B. Latency per call rises by about 39 decode steps (about 585 ms here), far more than the 27.5 ms prefill
C. Latency falls because the model is more certain
D. Nothing changes if the calls run in parallel

*Answer:* B. Latency per call rises by about 39 decode steps (about 585 ms here), far more than the 27.5 ms prefill. Each extra output token adds a TPOT step: 39 x 15 ms = 585 ms on top of a 27.5 ms prefill. Running calls in parallel does not shorten each call's own decode chain.

## Lesson 2: Calls and tokens per query for each method

Now multiply one call by the number of calls. With $k$ candidates: pointwise makes $k$ calls with one passage each. A listwise sliding window of size $w$ and step $s$ (RankGPT uses $w=20$, $s=10$) walks from the bottom of the list to the top. Pairwise Ranking Prompting (PRP, [Qin et al. 2023](https://arxiv.org/abs/2306.17563)) asks each comparison in both orders, $u(q,d_1,d_2)$ and $u(q,d_2,d_1)$, where $u$ is the prompt template filled with the query and the two passages in that order, to cancel position bias, so each comparison is 2 prompts.

$$
\begin{aligned} C_{\text{point}} &= k \\ C_{\text{list}} &= \left\lceil \tfrac{k-w}{s} \right\rceil + 1 \quad (k > w) \\ C_{\text{PRP-all}} &= k(k-1) \\ C_{\text{PRP-slide-}K} &= 2K(k-1) \end{aligned}
$$
*Calls per query: pointwise k; listwise one bottom window plus one per step s over the other k minus w positions, rounded up (a final window clamped to position 0); PRP all-pairs k(k-1); PRP-Sliding-K 2K(k-1), from K bubble passes in both orders. Multiply by n_in for input tokens.*

For $k=100$, $w=20$, $s=10$ the formula gives 9 windows, starting at positions 80, 70, ..., 0; the [released RankGPT code](https://github.com/sunnweiwei/RankGPT) runs exactly that loop, while the paper's cost table reports 10 requests per query. The ceiling is a convention: it assumes the last window is clamped to start at position 0. The reference code instead loops `while start_pos >= rank_start`, which is $\lfloor (k-w)/s \rfloor + 1$ windows and never reaches the top positions when $s$ does not divide $k-w$: for $k=95$ it runs 8 windows starting at 75, ..., 5, and positions 0 to 4 are never reranked, while the clamped version runs 9. The two agree whenever $s$ divides $k-w$, as at $k=100$. PRP-Sorting uses heapsort as the comparator loop; its comparison count depends on the input order, so we counted it by simulation: 1,009 to 1,053 comparisons over 20 random orders of 100 items, mean 1,032, which is about 2,064 prompts.

**Animation: Per query cost at k = 100 (course assumptions)**
1. Prompts per query: 100, 9, 1,980, about 2,064 and 9,900. Listwise makes the fewest calls by far.
2. Input tokens per query, in thousands: 22.0, 19.1, 633.6, 660.5 and 3,168. Pointwise and listwise read about the same; pairwise reads every passage dozens of times.
3. Output tokens per query: 100 for pointwise (one each), 540 for listwise (9 windows x 60), and one per PRP prompt: 1,980, 2,064, 9,900.

Why does listwise read about as much as pointwise despite 9 calls instead of 100? With $s = w/2$, each passage sits in about two windows, so input is roughly $2kL$ plus one instruction and query per window: $9 \times 2{,}120 = 19{,}080$ tokens. Pointwise reads $kL$ once but pays $I+q$ on every call: $100 \times 220 = 22{,}000$. The win of listwise is fewer calls (and fewer per-call overheads), not fewer passage tokens.

**Animation: Input tokens per query versus candidates k**
1. Defaults (L = 100, w = 20): at k = 100, pointwise 22.0k, listwise 19.1k, cross-encoder 12.0k tokens. The listwise curve is a staircase: one more window every s = 10 candidates.
2. L = 300: pointwise 42.0k and listwise 55.1k. With long passages the double reading in overlapping windows outweighs pointwise's per-call overhead.
3. w = 40, step 20: 4 windows instead of 9, but input only drops from 19.1k to 16.5k. Each passage is still read about twice.
4. Cross-encoder tokens grow like k(q+L) too, but each token passes through a 22.7M-parameter model instead of 7B. Token counts alone hide that; lesson 8 compares compute.

> **key:** Calls set the latency floor and the per-call overhead; tokens set the bill. Listwise minimizes calls, not tokens. PRP buys robustness to prompt order with 20 to 100 times more prompts than pointwise (220 to 1,100 times more than listwise) at k = 100.

**Quiz:** You change RankGPT's window from w=20, s=10 to w=40, s=20 at k=100, L=100. Why do input tokens fall only from 19,080 to 16,480 although calls fall from 9 to 4?
A. The larger window tokenizes more efficiently
B. Larger windows truncate passages
C. The output permutation is shorter
D. Passages are still read about twice, since s = w/2; only the per-window instruction and query overhead is saved

*Answer:* D. Passages are still read about twice, since s = w/2; only the per-window instruction and query overhead is saved. Input is about 2kL plus C(I+q), where C is the number of windows. Only the C(I+q) term shrinks with fewer windows: 9 x 120 versus 4 x 120. RankGPT's own appendix (Table 12) also found larger windows did not raise nDCG@10 on DL19.

**Quiz:** PRP all-pairs at k=100 issues how many prompts, counting both orders?
A. 4,950
B. 9,900
C. 10,000
D. 198

*Answer:* B. 9,900. k(k-1) = 100 x 99 = 9,900: every unordered pair (4,950) in both orders.

## Lesson 3: Latency: the dependency chain decides, not the call count

Total tokens decide cost. Latency is decided by the **critical path**: the longest chain of calls where each needs the previous call's output. Listwise windows form a chain, because each window reorders the list the next window reads. Pointwise calls and PRP all-pairs calls are independent; the PRP paper notes all-pair calls can run in parallel. PRP sliding is a bubble-sort pass and heapsort's comparisons depend on earlier results, so both are chains.

$$
T_{\text{query}} = \sum_{\text{calls on the critical path}} T_{\text{call}}
$$
*Independent calls overlap in time; dependent ones add up.*

Parallel calls are only free when there is idle hardware. On one self-hosted GPU, prefill is compute-bound, and DistServe observes that once the GPU is compute-bound, adding requests to a batch stretches the batch time proportionally. So 100 pointwise prompts batched on one GPU take about total tokens / $P$ = 22,000 / 8,000 = 2.75 s, not 27.5 ms. This assumes $P$ is already the compute-bound rate: if one 220-token prompt leaves the GPU partly idle, small batches run faster than the formula predicts, until the batch is large enough to saturate it. Spread over 4 GPUs they take about 0.69 s. On a hosted API, concurrency is capped by your rate limits rather than by your GPUs.

**Animation: Wall time per query at k = 100**
1. Listwise with generated permutations: 9 dependent windows of 1.15 s each, 10.35 s per query.
2. Pointwise on one GPU: 100 independent prompts, but one compute-bound GPU must still prefill 22,000 tokens: about 2.75 s.
3. Four GPUs split the pointwise prompts: about 0.69 s. More hardware shortens independent work. With one model copy per GPU it cannot shorten the listwise chain, which still needs 9 steps.
4. Baseline: a MiniLM-L6 cross-encoder scores 1,800 docs/s on a V100 per its model card, so 100 candidates take about 0.056 s.

**Animation: Latency per query versus candidates k**
1. Defaults: at k = 100, listwise 10.35 s, pointwise on one GPU 2.75 s, cross-encoder 0.056 s. Simplified: no queueing, no network time.
2. L = 300: listwise rises to 14.85 s and pointwise to 5.25 s. The cross-encoder line is held at the card's throughput; in reality longer passages slow it too.
3. w = 40: listwise falls only to 9.20 s. Fewer windows, but each window writes 120 output tokens, so the total decode steps barely change.
4. k = 200 roughly doubles everything: listwise 21.85 s (19 windows), pointwise 5.50 s, cross-encoder 0.11 s.

PRP chains are long. PRP-Sliding-10 at $k=100$ is 990 dependent comparisons; even with both orders of each pair in parallel at 40 ms each, that is about 39.6 s. Full heapsort is about 1,032 comparisons, about 41.3 s. All-pairs has no chain, so with enough hardware it can be fast, but it costs 3.17 million input tokens per query.

**Predict:** You get 10 GPUs instead of one. Which reranker's per-query latency improves the most: listwise sliding window or pointwise?

*Answer:* Pointwise: its 100 prompts are independent, so 22,000 prefill tokens split across 10 GPUs take about 0.28 s instead of 2.75 s. Listwise does not improve within one query: window 2 needs window 1's output, so 9 steps of 1.15 s remain. Extra GPUs raise listwise throughput (more queries at once), not its latency, as long as each GPU runs its own copy of the model. Splitting one copy across GPUs with tensor parallelism ([Megatron-LM](https://arxiv.org/abs/1909.08053)) makes each window faster, minus communication time, but the chain still has 9 links.

> **warn:** Parallelism is a latency lever, not a cost lever. Running 100 pointwise calls at once reads the same 22,000 tokens as running them one by one, and on a hosted API it uses up rate limits faster.

**Quiz:** A team measures 10 s per query for RankGPT-style listwise reranking of the top 100 on a self-hosted 7B model. They double GPU count, giving each GPU its own copy of the model. What do you expect for a single query in isolation?
A. About 5 s, since work is split in half
B. About 20 s, from coordination overhead
C. About the same 10 s, since the 9 windows are a dependent chain
D. About 1 s, since all windows now run at once

*Answer:* C. About the same 10 s, since the 9 windows are a dependent chain. Each window reads the list as reordered by the previous window, so the windows cannot overlap within one query. More GPUs help when many queries run concurrently.

**Quiz:** Which method has no dependent chain within one query?
A. PRP-Sliding-K
B. PRP with heapsort
C. Listwise sliding window
D. PRP all-pairs

*Answer:* D. PRP all-pairs. All-pairs enumerates every pair up front and aggregates win counts afterwards, so every call is independent. The price is k(k-1) prompts.

## Lesson 4: From tokens to dollars and capacity: API bills, GPUs and load

The first three lessons counted tokens and seconds for one query. A team approving a reranker asks two more questions: what does it cost per 1,000 queries, and does it still meet the latency budget at peak traffic? Tiny example: one listwise window reads 2,120 tokens and writes 60. On an API that bills per million tokens, its price is 2,120 times the input price plus 60 times the output price, divided by a million. On your own GPU, the price is the share of a GPU hour the window occupies.

Two designs appear here before their own lessons. FIRST (lesson 5) ranks a whole window from the logits of the first output token, so a window costs only its prefill. The cascade (lesson 8) lets a cross-encoder score all 100 candidates and sends only its top 20 to the LLM in one window; its bars below count only that LLM window.

$$
\text{USD per 1000 queries} = \frac{1000}{10^{6}}\left(N_{\text{in}}\,p_{\text{in}} + N_{\text{hit}}\,p_{\text{hit}} + N_{\text{out}}\,p_{\text{out}}\right)
$$
*N are tokens per query: uncached input, input read from the prompt cache, and output. p are prices in USD per million tokens. Cache writes, billed at a premium, are left out because a warm cache is rewritten rarely.*

Published prices, as listed on [Anthropic's pricing page](https://platform.claude.com/docs/en/about-claude/pricing) on 2026-11-29, per million tokens: Claude Haiku 5.5 costs USD 0.10 input and USD 0.50 output (prompts up to 100,000 tokens), with cache hits at USD 0.01; Claude Sonnet 5.5 costs USD 2 input and USD 10 output, with cache hits at USD 0.10. A 5-minute cache write costs 1.25 times the input price. Prices change often, so plug in the current ones. Our token counts come from the course model; a real tokenizer differs (the same page notes that Claude 4.7 and later models produce about 30% more tokens for the same text than earlier ones), so count real prompts with the provider's token counter.

**Animation: USD per 1,000 queries on a hosted API (course token counts)**
1. Sonnet 5.5 prices: 45.00, 43.56, 1,287 and 4.84 USD per 1,000 queries (the cascade's window generates its permutation, since a hosted chat API gives no logits for FIRST). PRP's 634K input tokens per query make it about 30 times the price of listwise.
2. Same queries at Haiku 5.5 prices: 2.25, 2.18, 64.35 and 0.24 USD. A 20 times cheaper model moves every bar by the same factor, so method choice and model choice multiply.
3. Share of the bill that is input, in percent: 98, 88, 98 and 88. Output costs 5 times input per token, but listwise reads 35 times more tokens than it writes.

So the bill is mostly input, while lesson 1 showed the wait is mostly output. That split is why the two are cut by different levers: shorter passages and fewer candidates lower the bill; fewer output tokens and shorter chains lower latency. Batch APIs halve the price (Anthropic lists 50% off both input and output) but return results asynchronously, so they suit offline reranking such as labelling distillation data, not the query path (the optional async-batching-caching course covers them; it is not a prerequisite).

**Predict:** A pointwise reranker on Sonnet 5.5 uses a 2,000-token instruction with few-shot examples, then the query and one passage (120 tokens), for 100 calls per query. What is the bill per 1,000 queries without caching, and with the 2,000-token prefix read from a warm cache?

*Answer:* Without caching: 100 x 2,120 = 212,000 input tokens x USD 2 per million, plus 100 output tokens x USD 10 per million, is USD 0.425 per query, USD 425 per 1,000. With a warm cache: 200,000 cached tokens x USD 0.10 plus 12,000 uncached x USD 2 plus the same output is USD 0.045 per query, USD 45 per 1,000, a 9.4 times cut. It works because the prefix is identical across calls and queries, and 2,000 tokens is above the 512-token minimum the caching docs list for this model. The 120-token prompt of the course model would never qualify.

**Self-hosting** turns the question into GPU hours. If one GPU is kept busy, cost per query is the hourly price times the GPU-seconds one query uses, divided by 3,600. Prefill is compute-bound, so batching does not shrink it: it costs total input tokens divided by $P$. Decode is memory-bandwidth-bound: each step reads the weights once whether it advances one sequence or many, so sequences that decode together share a step. [DistServe](https://arxiv.org/abs/2401.09670) notes that a single decoding job is heavily bandwidth-bound, so batching is key to keeping the GPU busy.

$$
\text{GPU-s per query} \approx \frac{N_{\text{in}}}{P} + \frac{N_{\text{steps}}\,\text{TPOT}}{B} \qquad \text{USD per query} = \frac{\text{USD per GPU hour} \times \text{GPU-s}}{3600}
$$
*B is how many sequences decode together. Simplified: assumes the GPU is always busy and TPOT stays flat as B grows; in practice TPOT rises slowly with batch size and memory for the KV cache caps B.*

Take USD 1.99 per GPU hour, the on-demand price [Lambda](https://lambda.com/pricing) listed for one A100 40GB on 2026-11-29 (P and TPOT stay the illustrative course numbers, not A100 measurements). Generated listwise, one query at a time: 10.35 GPU-s, 348 queries per hour, USD 5.72 per 1,000. With decode batched across 16 queries: 2.39 s of prefill plus 531 steps x 15 ms / 16 = 0.50 s of decode, 2.88 GPU-s in all, USD 1.59. FIRST: 2.39 s, USD 1.32. Pointwise 7B over 100: 2.75 s, USD 1.52. The cascade's one FIRST window: 0.265 s, USD 0.15, plus the cross-encoder.

**Animation: Self-hosted at USD 1.99 per GPU hour, GPU kept busy**
1. USD per 1,000 queries: 5.72, 1.59, 1.52, 1.32 and 0.15. Batching decode recovers most of the cost of generated permutations.
2. Queries per GPU hour: 348, 1,249, 1,309, 1,509 and 13,585. Sending only 20 candidates to the LLM is a 9 times capacity gain over any k = 100 design.

These are throughput numbers. Latency at that throughput is worse than at idle, because requests wait for each other. The simplest model is the M/M/1 queue ([summary](https://en.wikipedia.org/wiki/M/M/1_queue)): one server, random arrivals, random service times with mean $S$, and **utilization** $\rho$, the fraction of time the server is busy (arrival rate times $S$). Its mean response time is $S/(1-\rho)$, and response time is exponentially distributed, so every percentile grows by the same factor; the p95 is $\ln 20 \approx 3.0$ times the mean. A batching LLM server is not an M/M/1 queue, so treat this as the shape, not the numbers; the optional tail-latency-coordinated-omission course (not a prerequisite) covers queueing properly.

$$
T_{\text{mean}} = \frac{S}{1-\rho} \qquad T_{p95} = \ln(20)\,\frac{S}{1-\rho}
$$
*M/M/1, first come first served, with exponentially distributed service times, so even at idle the p95 is 3 times S; a reranker with a near-fixed service time has a tighter tail. As utilization approaches 1, both blow up.*

**Animation: Mean response time versus utilization (M/M/1)**
1. The cascade from lesson 8, S = 0.321 s: its mean fits a 400 ms budget at idle (its p95, about 0.96 s, does not). At 50% utilization the mean is 0.64 s; at 80% it is 1.61 s.
2. To keep the mean under 0.4 s, 1 - 0.321/0.4 gives utilization under about 20%. For a server that handles one query at a time, that is five times the GPU hours the throughput math suggests; a batching server degrades more gently, so measure latency against load on your own stack.
3. The cross-encoder alone, S = 0.056 s: even at 80% busy its mean is 0.28 s. Small service times leave room for load; that headroom is part of what the LLM stage costs.

Hosted APIs hide the queue but cap you with rate limits on requests and tokens per minute. Request limits punish many-call designs: at a limit of, say, 4,000 requests per minute, pointwise over 100 candidates serves at most 40 queries per minute, listwise with 9 windows 444, and a one-window cascade 4,000. Token limits bite all k = 100 designs alike, since they read about 20,000 tokens per query. Client-side limiting and retries are covered in the optional async-batching-caching course.

> **key:** In the M/M/1 model, for a server that does not batch, the latency users see is idle latency times $1/(1-\rho)$; the cost you pay is GPU-seconds divided by $\rho$. Running hotter makes a query cheaper and slower at once, so state the utilization behind every latency and cost number.

```
# Measure prefill throughput P and time per output token (TPOT) on a local model.
import json, random, urllib.request
URL = "http://localhost:11434/api/generate"
words = "retrieval ranking passage query model token latency cost window cache".split()
def run(n_words, n_out, seed):
    random.seed(seed)
    text = " ".join(random.choice(words) for _ in range(n_words))
    body = {"model": "qwen3:8b", "prompt": text + "\nRepeat the word cache forever:",
            "raw": True, "stream": False,
            "options": {"num_predict": n_out, "temperature": 0, "seed": seed}}
    r = json.load(urllib.request.urlopen(urllib.request.Request(
        URL, json.dumps(body).encode(), {"Content-Type": "application/json"})))
    p = r["prompt_eval_count"] / (r["prompt_eval_duration"] / 1e9)
    tpot_ms = r["eval_duration"] / 1e6 / max(1, r["eval_count"] - 1)
    return r["prompt_eval_count"], p, r["eval_count"], tpot_ms
for seed, n in [(1, 200), (2, 1600), (3, 1600)]:
    n_in, p, n_out, tpot = run(n, 60, seed)
    print(f"prompt {n_in:5d} tok  P = {p:6.0f} tok/s   out {n_out} tok  TPOT = {tpot:5.1f} ms")
# Output on an integrated GPU shared with other jobs (noisy):
# prompt   208 tok  P =    583 tok/s   out 60 tok  TPOT =  73.2 ms
# prompt  1609 tok  P =    938 tok/s   out 60 tok  TPOT =  47.5 ms
# prompt  1607 tok  P =    668 tok/s   out 60 tok  TPOT =  64.4 ms
```
*Measure P and TPOT before trusting any number here. qwen3:8b (4-bit) in Ollama on an integrated GPU shared with other jobs: 580 to 940 tokens/s, 47 to 73 ms. An idle rerun gave 840 to 950 tokens/s and about 22 ms, so measure under real load. Durations are in nanoseconds.*

**Quiz:** Your API account allows 4,000 requests per minute. Which reranker serves the most queries per minute within that limit at k = 100?
A. Pointwise, because its calls are independent
B. Listwise with 9 windows per query, about 444 queries per minute
C. PRP all-pairs, because each prompt is short
D. All the same, since the limit counts tokens

*Answer:* B. Listwise with 9 windows per query, about 444 queries per minute. Requests per query decide it: 100 for pointwise (40 queries per minute), 9 for listwise (444) and 9,900 for PRP all-pairs (under 1). Independence helps latency, not a request quota.

**Quiz:** A design measures 321 ms per query at idle. Under the M/M/1 model, what is the highest utilization that keeps its mean response time under 400 ms?
A. About 80%
B. About 50%
C. About 20%
D. Any utilization below 100%

*Answer:* C. About 20%. Solve 0.321/(1 - rho) = 0.4: rho = 1 - 0.321/0.4, about 0.20. Above that, queueing alone pushes the mean past the budget.

**Quiz:** For generated listwise reranking at k = 100 on a hosted API, which part of the bill is largest?
A. Output tokens, because they cost 5 times more
B. The per-request fee
C. The cache write premium
D. Input tokens, about 88% of the bill

*Answer:* D. Input tokens, about 88% of the bill. 19,080 input tokens at 1 unit versus 540 output tokens at 5 units: 19,080 against 2,700, so input is about 88%. Output dominates latency, not cost.

## Lesson 5: Cutting decode: FIRST and single-token listwise ranking

Lesson 1 showed decode is about 77% of a generated listwise window in our model. FIRST ([Reddy et al. 2024](https://arxiv.org/abs/2406.15657)) removes it. Instead of generating the whole sequence [5] > [1] > ..., it reads the logits (unnormalized scores over the vocabulary) at the **first** output position and ranks every candidate in the window by the logit of its identifier token. One forward pass, one token.

Why this can work: FIRST shows that RankZephyr, trained to generate full rankings, already has first-token logits that largely agree with the ranking it generates, while a pretrained LLM agrees considerably less. FIRST then fine-tunes Zephyr-beta (7B) with the usual language modeling loss (cross-entropy on predicting each next token of the target ranking) plus a learning-to-rank loss (a weighted RankNet loss on the first-token logits) so the first-token logits are trained to order candidates, with more weight on the top ranks. Setup: top 100 Contriever candidates, sliding window $m=20$, step 10, as in RankGPT.

**Animation: One window: generated permutation versus FIRST**
1. w = 20, L = 100: generation is 265 ms prefill plus 885 ms decode = 1,150 ms. FIRST stops after prefill: 265 ms.
2. w = 40: prefill grows to 515 ms for both. Generation adds 119 decode steps (1,785 ms), total 2,300 ms. The absolute gap grows with window size, as FIRST's latency figure shows.

**Animation: Latency of one window versus window size**
1. L = 100: at m = 20, 1.150 s versus 0.265 s. The decode term (3m - 1) x 15 ms grows linearly with m and does not depend on L.
2. L = 300: at m = 20, 1.650 s versus 0.765 s. The gap is still 885 ms, but it is a smaller share, so the relative saving falls as passages get longer.
3. At m = 60 with L = 300, 4.95 s versus 2.27 s: the absolute gap keeps growing with m. Simplified: published FIRST uses single-letter identifiers A to Z, so windows above 26 need another identifier scheme.

What FIRST measured: on a 40GB A100, averaged over 200 sampled queries, it lowered reranking latency by about 50%, and the gap widened as the window grew. Holding latency fixed, FIRST could rerank more candidates than sequence generation and scored better on six BEIR datasets. Our toy model predicts a 77% cut per window because it has no fixed per-call cost, assumes 3 tokens per identifier and an assumed TPOT; FIRST also excluded the bracket tokens from the generation timing. The direction and the growth with $m$ match; the size depends on your stack.

Per query at $k=100$ in our model: 9 windows x 265 ms = 2.39 s for FIRST, versus 10.35 s with generation. The windows are still a dependent chain; FIRST shortens each link, not the number of links.

> **key:** Output tokens are the expensive kind for latency. Prefer designs whose answer is one token or one logit: pointwise labels, PRP in scoring mode, or FIRST-style first-token ranking.

**Predict:** Reasoning rerankers do the opposite of FIRST. Rank1 writes a reasoning chain before its relevance judgment. Suppose a pointwise reasoning reranker writes 300 output tokens per candidate at the course TPOT of 15 ms. How long is one call, and where can it fit?

*Answer:* Prefill of 220 tokens is 27.5 ms; decode is 299 x 15 ms = 4.49 s, so about 4.5 s per call. Batching 100 candidates in parallel does not shorten any one chain, so a query takes at least 4.5 s even with spare GPUs, and it writes 30,000 output tokens. That fits only offline work, or a router that sends a few hard queries and their top few candidates to it. [Rank1](https://arxiv.org/abs/2502.18418) was trained on R1 reasoning chains generated with a 1,000-token cap (all came out shorter) and reports no latency numbers; on a shared integrated GPU, qwen3:8b with thinking wrote 305 to 585 tokens per judgment on four SciFact pairs (6.8 to 13.2 s each); the prerequisite course saw 152 to 334 on ten others.

> **warn:** FIRST needs two things a plain chat API may not give you: logits over the identifier tokens at the first position, and a model whose first-token logits are trained or validated to rank well. With a zero-shot model, check that the logit order matches its generated order before trusting it.

**Quiz:** At k=100, L=100, w=20, FIRST brings our modeled query latency from 10.35 s to 2.39 s. Which next change cuts FIRST's latency the most?
A. Raising the window step s while keeping w = 20, which removes windows and their prefill
B. Asking for a shorter permutation format
C. Using a higher sampling temperature
D. Adding a reasoning step before the ranking

*Answer:* A. Raising the window step s while keeping w = 20, which removes windows and their prefill. FIRST has no permutation to shorten, so the remaining time is prefill on a chain of windows. Fewer windows (or fewer tokens per window) is what is left, at a quality cost: as s nears w the windows stop overlapping, so a strong passage can no longer climb out of its window. A reasoning step would add decode tokens back.

**Quiz:** Why does the relative saving of FIRST shrink when passages get longer?
A. Longer passages make the first-token logits less accurate
B. FIRST must generate more tokens for long passages
C. Prefill grows with L while the decode time saved stays the same, so the saved share falls
D. Long passages force smaller windows

*Answer:* C. Prefill grows with L while the decode time saved stays the same, so the saved share falls. The saved part is (t_id m - 1) x TPOT, which does not depend on L. Prefill, which both methods pay, grows with mL.

## Lesson 6: Prefix caching, truncation and smaller candidate lists

With fewer output tokens, the remaining lever is input tokens. Three ways to read fewer of them: reuse work across calls (prefix caching), shorten what each passage contributes (truncation), and send fewer passages (smaller $k$, cascades, early exit).

**Prefix caching** stores the attention key and value tensors (the KV cache) of a prompt prefix and reuses them when a later request starts with the same tokens. At every layer, attention turns each token into a key vector and a value vector that later tokens look back at. A token's keys and values depend only on that token and the ones before it, so two prompts that begin with the same tokens get identical keys and values for that shared beginning, and those need computing only once.

In vLLM, an open-source LLM serving engine that stores the KV cache in fixed-size blocks of tokens, [Automatic Prefix Caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/) hashes each KV block together with every token before it, so a block is reused only if the whole prefix up to it matches; the [design notes](https://docs.vllm.ai/en/latest/design/prefix_caching/) say only full blocks are cached. SGLang, another open-source serving engine, has RadixAttention, which keeps prompt and output KV caches in a radix tree (a prefix tree in which prompts that share a beginning share one path, so that beginning is stored once) with LRU (least recently used) eviction, dropping the entries unused for longest when memory fills, and cache-aware scheduling. vLLM's docs are explicit about the limit: caching reduces prefill time, not decode time.

**Animation: KV blocks reused across pointwise calls of one query**
1. Call 1 computes every block: instruction, query, then passage 1.
2. Call 2 starts with the same instruction and query, so those blocks hit the cache (green). Only passage 2 is prefilled.
3. Every later call reuses the shared prefix. At k = 100: 120 + 100 x 100 = 10,120 prefill tokens instead of 22,000, a 54% cut (simplified: vLLM caches only full KV blocks, so a few prefix tokens past the last full block are recomputed).
4. Bug: put the passage first and the query last. Now prompts differ from the first token, and no block can be reused.

Order the prompt from most shared to least shared: static instruction and any few-shot examples, then the query, then passages. Across queries only the instruction is shared, so long instructions and demonstrations benefit most. RankGPT's pointwise relevance generation with 4 in-context demonstrations was its most token-hungry method (52,970 tokens per query, with text-curie-001): exactly the shape where a cached demo prefix pays off. In listwise windows, only instruction and query repeat; the passages in a window change from the first passage on.

Hosted APIs offer the same idea. [Anthropic's prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) works with automatic caching or explicit cache breakpoints, has a default 5-minute lifetime refreshed on each use, bills cache reads at a fraction of the base input price and cache writes at a premium. [OpenAI's prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) is on by default for supported models, needs the whole prefix to match, and bills cached input at a reduced rate. Both require a model-specific minimum prefix length, so a 120-token instruction plus query is usually too short to qualify; check the current docs for thresholds and rates.

**Truncation.** The RankGPT code cuts each passage to its first 300 words. Our model at $k=100$: $L=300$ means 55,080 input tokens and 14.85 s with generation; $L=100$ means 19,080 tokens and 10.35 s. **Smaller k.** At $k=30$ the window loop runs 2 windows (4,240 tokens, 2.30 s); at $k=20$, a single window. RankGPT used gpt-4 only on the top 30 after a gpt-3.5-turbo pass: 3,271 tokens and 1 request, versus 19,890 tokens and 10 requests to rerank the top 100 with gpt-4, about 16% of the tokens.

**Animation: Listwise per query: passage length and candidate count**
1. Input tokens per query (thousands): 55.08, 19.08, 4.24, 2.12. Cutting k removes whole windows; cutting L thins every window.
2. Seconds per query with generated permutations: 14.85, 10.35, 2.30, 1.15. Truncation helps prefill only, so decode keeps the k = 100 rows slow.
3. Seconds per query with FIRST: 6.89, 2.39, 0.53, 0.27. With decode gone, both levers now act directly on latency.

**Early exit.** Search usually cares about the top 10. PRP-Sliding-K is itself an early exit: $K$ bubble passes fix the top $K$. A heapsort that only extracts the top 10 needs, in our simulation, 269 to 291 comparisons (mean 280) instead of about 1,032 for a full sort of 100. A listwise pass with $w=2s$ carries the best $s$ of each window upward, so one pass is already aimed at the top. Setwise prompting, from the prerequisite course, shows $c$ passages per call and asks only for the best one, so each call writes a few tokens: with heapsort and $c=3$ the [Setwise paper](https://arxiv.org/abs/2310.09497) needed 125.4 calls and 8.0 s per query for the top 10 of the BM25 top 100 on TREC DL 2019 with Flan-T5-large, against 100 calls and 0.6 s for pointwise. Fewer calls than pairwise, but still a chain.

> **warn:** Every input saving has a quality price. Truncation can cut the sentence that made a passage relevant. A smaller $k$ means relevant documents retrieved at rank 31 or lower are never reranked. Measure NDCG@10 at each setting on your own queries before shipping the cheaper one.

**Quiz:** You run pointwise reranking on a self-hosted model with prefix caching enabled, but see no cache hits. Your prompt is: passage, then query, then instruction. What is the fix?
A. Raise the cache size
B. Lower the temperature
C. Send the passages in a single batch
D. Put the instruction first, then the query, then the passage

*Answer:* D. Put the instruction first, then the query, then the passage. Prefix caching matches from the first token. With the passage first, every prompt differs immediately. Static instruction, then query, then passage makes the first 120 tokens identical across a query's calls.

**Quiz:** Your listwise FIRST reranker at k=100 must drop from 2.39 s to under 1 s. Using the course model, which single change gets there?
A. Truncate passages from 100 to 50 tokens
B. Cut k to 30 (2 windows)
C. Enable prefix caching for instruction and query
D. Use a window of 40 with step 20

*Answer:* B. Cut k to 30 (2 windows). k = 30 gives 2 windows x 265 ms = 0.53 s. Halving L gives 9 x 140 ms = 1.26 s. Caching the 120-token prefix saves under 0.15 s per window chain. w = 40 gives 2.06 s.

## Lesson 7: Shortening the chain, and reranking only when it pays

Lesson 3 showed that sliding windows form a chain of 9 dependent calls at $k=100$, and that extra model copies on more GPUs cannot shorten it. Two structural levers remain. Change the algorithm so most windows do not depend on each other, and stop running the LLM on queries that do not need it.

**Top-down partitioning** ([Parry, MacAvaney and Ganguly 2024](https://arxiv.org/abs/2405.14589)), which the prerequisite course introduced, starts from the top. First it ranks the top $w=20$ candidates in one window. The document now at rank $w/2 = 10$ becomes the **pivot**; the documents above it form a candidate set A and the ones below go to a backfill set B. Every remaining document then goes into a window of the pivot plus $w-1 = 19$ new documents. Each such window depends only on the pivot, not on the others, so they can run at the same time; documents ranked above the pivot join A. A final window reorders A (the paper caps A at a budget, by default $w$). If nothing beats the pivot, the top is already sorted and the final window is skipped.

$$
C_{\text{TD}} = 1 + \left\lceil \frac{k-w}{w-1} \right\rceil + 1 = 7 \quad\text{calls}, \qquad \text{critical path} = 3 \text{ windows}
$$
*At k = 100, w = 20: one top window, five parallel windows (four of the pivot plus 19, one of the pivot plus 4), one final window. The paper writes the count as 2 + (k - w)/(w - 1), about 6.2, and its early stopping often needs fewer.*

**Animation: Sliding windows versus top-down partitioning at k = 100**
1. Sliding windows with generated permutations: 9 dependent windows of 1.15 s, 10.35 s.
2. Top-down partitioning on 5 GPUs: the top window (1.15 s), five pivot windows in parallel, then the final window. 7 calls but only 3 on the critical path: 3.45 s.
3. Same algorithm on one GPU: the five pivot windows batch together. Prefill 9,100 tokens / 8,000 = 1.14 s, decode steps shared, 0.885 s. Total 4.32 s, still 2.4 times faster than sliding.
4. With FIRST-style single-token windows both get faster: sliding 2.39 s, top-down 0.80 s on 5 GPUs. Our extrapolation: the paper tested generating rerankers such as RankZephyr and LiT5.

What the paper measured: on average 5.2 to 7.5 calls per query instead of 9.0, about 33% fewer at depth 100, with nDCG@10 matching sliding windows in most in-domain settings (RankZephyr on SPLADE++ candidates, TREC DL19: 0.780 versus 0.777). Two caveats. The paper reports call counts, not wall-clock time (its Table 1 lists, for example, 7.4 calls of which 5.4 can run in parallel, which fits a 3-window critical path), so the timeline above is the course model. And a weak first stage gives a weak pivot: with BM25 candidates, LiT5 on DL19 fell from 0.723 to 0.687. Notice that the latency win (3 links instead of 9) is far larger than the call-count win (7 instead of 9).

**Tournaments** push the same idea further. [TourRank](https://arxiv.org/abs/2406.11678) (Chen et al. 2024) splits 100 candidates into groups that run in parallel and keep the best of each group through 5 serial stages: 100 to 50 to 20 to 10 to 5 to 2, 13 calls per tournament. Running $R$ tournaments in parallel and summing points makes it robust to input order. In the course model one tournament has a 2.21 s critical path and reads about 20,060 input tokens, close to sliding's 19,080. With gpt-3.5-turbo on DL19, nDCG@10 was 68.19 for RankGPT, 69.54 with 2 tournaments and 71.63 with 10. Ten tournaments cost 10 times the tokens but add no latency: here quality is bought with money, not time.

**Smaller links.** Every window still pays for its model size. [LiT5](https://arxiv.org/abs/2312.16098) (Tamber, Pradeep and Lin 2023) does zero-shot listwise reranking with T5 encoder-decoder models from 220M to 3B parameters and reports results competitive with much larger LLM rerankers. Forward FLOPs per token scale with parameters, so a 3B link costs about 2.3 times less per token than a 7B one, and a 220M link about 30 times less.

**Adaptive reranking.** Some queries do not need the LLM. [Meng et al. 2024](https://arxiv.org/abs/2404.18185) studied ranked list truncation, choosing the reranking depth per query, for LLM rerankers: an oracle per-query depth beats every fixed depth, and about 5% of queries with BM25 (about 30% with RepLLaMA, a dense retriever fine-tuned from LLaMA-2) need no reranking at all. But the learned predictors they tested did not clearly beat a well-chosen fixed depth, and they struggled most to predict when no reranking was needed. A simpler gate is the cross-encoder's own confidence: skip the LLM when its top score beats the second by a wide margin.

$$
\mathbb{E}[\text{cost}] = C_{\text{CE}} + (1-f)\,C_{\text{LLM}} \qquad T_{p95} = \begin{cases} T_{\text{CE}} + T_{\text{LLM}} & f < 0.95 \\ T_{\text{CE}} & f \ge 0.95 \end{cases}
$$
*f is the fraction of queries that skip the LLM stage. Simplified: assumes every reranked query takes the same time and ignores queueing.*

**Predict:** The cascade from lesson 8 takes 56 ms of cross-encoder time plus a 265 ms FIRST window. A gate lets 60% of queries skip the LLM. What happens to the mean, the p95 and the LLM bill?

*Answer:* Mean: 56 + 0.4 x 265 = 162 ms, half of 321 ms. LLM bill: 40% of before. p95: still 321 ms, because 40% of queries, far more than 5%, still take the slow path. Skipping lowers the mean and the bill at once but leaves the tail alone until at least 95% of queries skip. If the p95 is the budget, the slow path itself must fit.

```
import json, math, sys
rows = [json.loads(l) for l in open(sys.argv[1])]
def ndcg10(ranked, rel):
    dcg = sum(rel.get(d, 0) / math.log2(i + 2) for i, d in enumerate(ranked[:10]))
    ideal = sorted(rel.values(), reverse=True)[:10]
    return dcg / sum(g / math.log2(i + 2) for i, g in enumerate(ideal))
def p95(xs):
    xs = sorted(xs); return xs[min(len(xs) - 1, math.ceil(0.95 * len(xs)) - 1)]
print("gate (skip if margin >)  skip%  nDCG@10  LLM calls/q  mean s  p95 s")
for t in [-1, 0.25, 0.5, 1.0, 2.0, math.inf]:   # -1: always skip, inf: never skip
    nd, calls, lat = [], 0, []
    for r in rows:
        margin = r["ce"][0] - r["ce"][1]
        if margin > t:                            # confident: keep CE order
            ranked, secs = r["cand"], r["ce_s"]
        else:                                     # rerank CE top 10 by P(yes)
            top = sorted(range(10), key=lambda i: -r["llm"][i])
            ranked = [r["cand"][i] for i in top] + r["cand"][10:]
            secs, calls = r["ce_s"] + r["llm_prefill_s"], calls + 10
        nd.append(ndcg10(ranked, {d: g for d, g in r["rel"].items()}))
        lat.append(secs)
    skip = 100 * (1 - calls / 10 / len(rows))
    name = "always skip" if t < 0 else "never skip" if t == math.inf else f"{t:.2f}"
    print(f"{name:>22}  {skip:4.0f}  {sum(nd)/len(nd):7.3f}  {calls/len(rows):11.1f}"
          f"  {sum(lat)/len(lat):6.2f}  {p95(lat):5.2f}")
```
*The gate harness. Each line of rows.jsonl (written by a collection script not shown here: BM25 top 30, the cross-encoder, then 10 Ollama calls per query) holds one query's candidates in cross-encoder order, the CE scores, the LLM's P(yes) for the top 10, the measured times and the relevance labels.*

Output of the harness on 40 SciFact test claims (BM25 top 30, then the MiniLM-L6 cross-encoder, which truncates each pair at 256 tokens, on CPU with 2 threads, then qwen3:8b through Ollama scoring P(yes) for the cross-encoder's top 10 from first-token log probabilities, about 240 prompt tokens per call, each passage cut to its first 120 words):

```
gate (skip if margin >)  skip%  nDCG@10  LLM calls/q  mean s  p95 s
           always skip   100    0.769          0.0    0.36   0.46
                  0.25    95    0.770          0.5    0.44   2.38
                  0.50    88    0.767          1.2    0.73   3.58
                  1.00    70    0.761          3.0    1.23   4.90
                  2.00    52    0.739          4.8    1.73   5.20
            never skip     0    0.528         10.0    3.41   5.36
```

**Animation: Gate sweep on 40 SciFact claims (measured)**
1. nDCG@10: 0.769, 0.770, 0.767, 0.761, 0.739 and 0.528. Here the zero-shot 8B LLM makes rankings worse, and the gate limits the damage by sending it few queries.
2. LLM calls per query: 0, 0.5, 1.2, 3.0, 4.8 and 10. The cost falls in direct proportion to the skip rate.
3. Mean seconds per query: 0.36, 0.44, 0.73, 1.23, 1.73 and 3.41. The mean tracks the skip rate.
4. p95 seconds: 0.46, 2.38, then 3.58 to 5.36. The 2.38 is not the LLM path: with exactly 5% reranked, the p95 lands on a skipped query whose cross-encoder call took 2.38 s. From 12% reranked on, the p95 is the slow path.

Latency is cross-encoder wall time plus Ollama's reported prefill time for 10 serial calls, measured while other jobs shared the GPU. Ollama's `prompt_eval_duration` counts only uncached prompt tokens, and the first five claims report 0.23 to 0.62 s for their 10 calls against 2.1 to 5.2 s for the rest, so some of those prompts were likely already cached; two early cross-encoder calls also took 2.4 and 2.7 s. Treat the timings as rough.

The surprise: this zero-shot LLM does not pay here. The gate at 1.0 skipped 28 queries where the cross-encoder already scored 0.922, and sent 12 hard ones where the LLM's order (0.385) was slightly worse than the cross-encoder's (0.411). This is a 40-claim sample (the first 40 SciFact test claims by id, bm25s with English stopwords and no stemming, top 30 only), so 0.769 is not comparable to full-set SciFact figures, where this cross-encoder scores about 0.68 over all 300 claims. With 40 queries the differences are noisy; the method, not the numbers, is the point.

> **warn:** Check quality on the two groups separately: nDCG@10 on queries the gate skipped (where the cheap order must be good) and on queries it sent to the LLM (where the LLM must help). A single average can hide a gate that skips exactly the queries the LLM would have fixed, and a threshold tuned on one dataset rarely transfers.

> **key:** Draw the Pareto front before choosing: nDCG@10 against cost and against p95 latency for each setting of k, window scheme and skip threshold. Keep only settings no other setting beats on both, then pick by budget.

**Quiz:** Your listwise reranker must get faster for single queries, and you can add GPUs. Which change uses the extra GPUs to cut latency?
A. A larger sliding-window step s, which removes windows but keeps them dependent
B. A larger window w with the same step ratio
C. More tournaments in TourRank
D. Top-down partitioning, whose pivot windows run in parallel

*Answer:* D. Top-down partitioning, whose pivot windows run in parallel. Of these options, only pivot partitioning turns dependent windows into independent ones, so more GPUs shorten the critical path to 3 windows. A larger step removes links but they remain a chain on one GPU, and more tournaments add work in parallel without shortening any path.

**Quiz:** A gate skips the LLM stage for 80% of queries. In the course model (fixed slow-path time, no queueing), which number does it NOT improve?
A. The mean latency
B. The LLM token bill
C. The p95 latency
D. GPU hours per 1,000 queries

*Answer:* C. The p95 latency. 20% of queries still take the slow path, more than the 5% the p95 ignores, so the p95 stays at the slow-path time. Real slow-path times vary and queues shrink when fewer queries arrive, so a measured p95 does fall somewhat (5.36 to 3.58 s in this lesson's harness, with 12% reranked), but far less than the mean. The mean, the bill and the GPU hours all fall with the skip rate.

**Quiz:** TourRank with 10 tournaments beats 2 tournaments on DL19 (71.63 versus 69.54 nDCG@10). What does the extra quality cost in the course model?
A. About 5 times the tokens and no extra critical-path latency, since tournaments run in parallel
B. 5 times the latency, since tournaments run one after another
C. Nothing, because the groups are cached
D. Twice the latency and the same tokens

*Answer:* A. About 5 times the tokens and no extra critical-path latency, since tournaments run in parallel. Tournaments are independent, so 10 of them read about 5 times the tokens of 2 but share the same 5-stage critical path, given enough parallel capacity.

## Lesson 8: Distilled 7B rerankers versus a cross-encoder: choosing a design

Model size multiplies every token. **Distillation** trains a smaller model to imitate a large teacher's outputs. RankVicuna ([Pradeep et al. 2023](https://arxiv.org/abs/2309.15088)) fine-tuned 7B Vicuna on RankGPT-3.5 listwise orderings and matched zero-shot GPT-3.5 reranking on TREC DL19 and DL20 (the TREC Deep Learning track's 2019 and 2020 query sets), slightly behind GPT-4, with deterministic open weights. RankZephyr ([Pradeep et al. 2023](https://arxiv.org/abs/2312.02724)) fine-tuned 7B Zephyr-beta on RankGPT-3.5 data, then on GPT-4 orderings for 5K queries, with variable window sizes and shuffled input orders; it closes the gap with RankGPT-4 and in a few cases goes beyond it.

Self-hosting a 7B reranker also unlocks the levers from earlier lessons: you control batching, you can enable prefix caching, and you can read logits, which FIRST needs. Note that the call and token counts do not change with distillation; the cost per token does.

The baseline to beat is a cross-encoder. The [MiniLM-L6-v2 cross-encoder](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2) has 22.7M parameters and its card lists NDCG@10 74.30 on TREC DL19 and 1,800 docs/s on a V100, so 100 candidates take about 56 ms. A forward pass costs about 2 FLOPs (floating-point operations) per non-embedding parameter per token ([Kaplan et al. 2020](https://arxiv.org/abs/2001.08361), ignoring attention), because each weight takes part in one multiply and one add for every token. About half of MiniLM-L6's 22.7M parameters are its token embedding table, a lookup that costs no multiplies, leaving about 10.8M.

$$
\frac{2 \cdot 7\times10^{9} \cdot 19{,}080}{2 \cdot 1.08\times10^{7} \cdot 12{,}000} \approx \frac{2.67\times10^{14}}{2.59\times10^{11}} \approx 1{,}000
$$
*7B listwise over the top 100 versus the MiniLM-L6 cross-encoder (10.8M non-embedding parameters) on 100 pairs of 120 tokens: 2 times 7 billion operations on each of 19,080 tokens, about 267 trillion, against 2 times 10.8 million on each of 12,000 tokens, about 259 billion. Forward FLOPs only.*

Between these two sits a **fine-tuned pointwise LLM reranker**: one forward pass per candidate, the score read from the logits of a yes and a no token, so every call is independent and needs no decode. [Qwen3-Reranker](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) from the prerequisite course, comes in 0.6B, 4B and 8B sizes and scores exactly this way. With the course model over 100 candidates of 220 tokens: $2 \times 0.6\times10^{9} \times 22{,}000 \approx 2.6\times10^{13}$ FLOPs (counting all 0.6B parameters; counting only its 0.44B non-embedding parameters, as for MiniLM above, gives $1.9\times10^{13}$), about 10 times less than the 7B listwise pass and about 100 times more than MiniLM. If prefill throughput scaled inversely with parameter count (optimistic: small models saturate a GPU less well), $P \approx 8{,}000 \times 7/0.6 \approx 93{,}000$ tokens/s and the 100 candidates take about 0.24 s on one GPU. The real prompt adds a system prefix and suffix, so count its actual tokens.

**Animation: A cascade: cheap stages first, the LLM only where it pays**
1. Retrieval returns 100 candidates cheaply. Retrieval time is outside this course's model.
2. The cross-encoder scores all 100 in about 56 ms (1,800 docs/s on a V100, per its card).
3. Only the top 20 go to the 7B listwise model: one window of 2,120 tokens. With generated permutations that is 1,150 ms in our model.
4. With FIRST-style single-token ranking the window is 265 ms, so the cascade is about 321 ms of model time, versus 10.35 s for generated listwise over all 100.

A practical order of levers, roughly from cheapest to most invasive:

1. Shorten the critical path: fewer dependent calls, parallel independent calls, pivot partitioning instead of sliding windows.
2. Shorten outputs: one label, one logit, or FIRST instead of a permutation.
3. Read fewer input tokens: smaller $k$, truncation, prefix-friendly prompt order.
4. Skip the LLM stage on queries where the first stage is already confident.
5. Use a smaller or cheaper model: a distilled 7B listwise reranker, a sub-1B pointwise LLM reranker, LiT5, or [quantized](https://docs.vllm.ai/en/latest/features/quantization/) 8- or 4-bit weights, which shrink the bytes every decode step reads; check quality after quantizing.
6. Cascade: a cross-encoder narrows the list, the LLM orders the top few.

> **key:** Write the cost model before choosing the method: calls on the critical path, input tokens, output tokens, and model size. Then check quality on your own queries: the cheapest design that holds your NDCG@10 wins.

> **warn:** Do not compare quality numbers across papers as if the setups matched. First-stage retrievers, candidate depth and datasets differ (RankGPT and PRP rerank BM25 top 100; FIRST reranks Contriever top 100). Re-measure on one pipeline.

**Quiz:** Budget: 400 ms of model time per query, 100 retrieved candidates. Using the course model, which design fits?
A. Cross-encoder over 100, then a FIRST-style 7B on the top 20
B. Generated listwise with a 7B model over all 100
C. Pointwise 7B over all 100 on one GPU
D. PRP-Sliding-10 with a 7B model

*Answer:* A. Cross-encoder over 100, then a FIRST-style 7B on the top 20. Cross-encoder 56 ms plus one 265 ms FIRST window is about 321 ms. The others: 10.35 s, 2.75 s and about 39.6 s. Under load, queueing stretches that 321 ms, so check the budget at your planned utilization too (lesson 4).

**Quiz:** RankZephyr is distilled into 7B from GPT-4 orderings. Which cost quantity does distillation change?
A. The number of windows per query
B. The input tokens per window
C. The compute per token, plus access to batching, caching and logits when self-hosted
D. The number of output tokens per window

*Answer:* C. The compute per token, plus access to batching, caching and logits when self-hosted. Calls and tokens follow from k, w, s and L. Distillation shrinks the model, so each token costs less compute, and hosting it yourself unlocks the serving levers.

**Quiz:** Our estimate says the 7B listwise pass uses about 1,000 times the forward FLOPs of the MiniLM cross-encoder on the same 100 candidates. What is a valid reason to still use the LLM?
A. It reads fewer tokens
B. On your measured queries it ranks the top results better, and a cascade can limit it to a short list
C. Its calls are independent
D. FLOPs do not affect GPU time

*Answer:* B. On your measured queries it ranks the top results better, and a cascade can limit it to a short list. The LLM is used for quality, not efficiency. A cascade confines the expensive model to the few candidates where order matters most.

## Sources

- [Sun et al.: Is ChatGPT Good at Search? (RankGPT)](https://arxiv.org/abs/2304.09542)
- [RankGPT code (sliding window, passage truncation)](https://github.com/sunnweiwei/RankGPT)
- [Qin et al.: Pairwise Ranking Prompting (PRP)](https://arxiv.org/abs/2306.17563)
- [Reddy et al.: FIRST, single token listwise reranking](https://arxiv.org/abs/2406.15657)
- [Pradeep et al.: RankVicuna](https://arxiv.org/abs/2309.15088)
- [Pradeep et al.: RankZephyr](https://arxiv.org/abs/2312.02724)
- [Zhong et al.: DistServe (TTFT, TPOT, prefill versus decode)](https://arxiv.org/abs/2401.09670)
- [vLLM: Automatic Prefix Caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/)
- [Zheng et al.: SGLang and RadixAttention](https://arxiv.org/abs/2312.07104)
- [Anthropic docs: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [OpenAI docs: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Model card: cross-encoder/ms-marco-MiniLM-L6-v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)
- [Parry, MacAvaney and Ganguly: Top-Down Partitioning for Efficient List-Wise Ranking](https://arxiv.org/abs/2405.14589)
- [Chen et al.: TourRank, tournament-inspired LLM ranking](https://arxiv.org/abs/2406.11678)
- [Tamber, Pradeep and Lin: LiT5, efficient listwise reranking with encoder-decoder models](https://arxiv.org/abs/2312.16098)
- [Meng et al.: Ranked List Truncation for LLM-based Re-Ranking](https://arxiv.org/abs/2404.18185)
- [Weller et al.: Rank1, test-time compute for reranking](https://arxiv.org/abs/2502.18418)
- [Model card: Qwen3-Reranker-0.6B](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B)
- [Anthropic docs: Pricing (read 2026-11-29)](https://platform.claude.com/docs/en/about-claude/pricing)
- [Lambda: GPU cloud pricing (read 2026-11-29)](https://lambda.com/pricing)
- [M/M/1 queue: response time distribution](https://en.wikipedia.org/wiki/M/M/1_queue)
- [Ollama API: generate and chat (durations, logprobs)](https://docs.ollama.com/api/generate)
