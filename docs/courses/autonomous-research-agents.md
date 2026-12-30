# Autonomous research agents: plan, search, verify, evaluate

How research agents plan, search, read and synthesize, why orchestrators fan out to subagents and what that costs, how to check citations, build a small harness, search over code, and evaluate the results.

Applied AI · Advanced · 10 lessons · about 145 minutes · https://devdump.katkode.com/courses/autonomous-research-agents

Why it matters: Research agents are long-running harnesses that must verify their own results.

Prerequisites: [Agent harnesses: the loop, tools, context and control around an LLM](https://devdump.katkode.com/courses/agent-harness.md), [Agent verification: checking an agent's work before you trust it](https://devdump.katkode.com/courses/agent-verification.md)

## What you will learn

- Explain why research needs a plan, search, read, synthesize loop instead of one retrieval
- Form broad-then-narrow queries, extract quoted evidence, judge source quality and record conflicts
- Design an orchestrator with bounded subagent tasks and compute the wall-time and token effects of fan-out
- Set budgets and a novelty stopping rule that leave room for synthesis and verification
- Check citations for fabrication, misquotes and unsupported multi-source claims, and compute citation precision
- Build a small multi-agent research harness with a claim ledger, budgets and a citation pass
- Explain evaluator-driven research (AIDE, AI Scientist-v2, AlphaEvolve) and guard against the winner's curse
- Interpret MLE-bench, PaperBench, BrowseComp and DeepResearch Bench, and validate a report judge against humans

## Lesson 1: Why research needs a loop, not one retrieval

In the agent harness course an agent was an LLM called in a loop: it emits a tool call, the harness runs the tool, the result is appended to the context, repeat until the model answers. The context is everything the model reads on each call, and it is measured in tokens: the chunks of text a model reads and writes, on average about three quarters of an English word each, and the unit that usage is billed in. In agent verification you checked an agent's output against something external. A **research agent** is that loop pointed at an open question ("what caused the 2021 auto chip shortage, how did automakers respond, and what changed by 2025?") where the answer has to be found, read, and assembled from many sources.

The naive approach is one retrieval: embed the question, fetch the top 10 passages, write an answer. To embed text is to turn it into a vector of numbers with an embedding model, trained so that texts with similar meaning get nearby vectors; retrieval then returns the stored passages whose vectors lie closest to the question's. That fails on research questions because you cannot know the right searches in advance. The second search depends on what the first one found: a name, a date, a term of art. Anthropic's write-up of their Research feature puts it directly: research is open-ended, the path depends on intermediate findings, and "a linear, one-shot pipeline cannot handle these tasks".

**Animation: The plan, search, read, synthesize loop**
1. The agent starts by planning: it splits the question into sub-questions (causes, automaker responses, supply chain changes) instead of firing one query.
2. Search returns snippets and links, not answers. Broad queries first: Anthropic found agents default to overly long, specific queries that return few results.
3. Reading is where tokens go: whole pages and PDFs enter the context. Each useful fact is written down together with the URL and passage it came from.
4. The loop closes here. Notes reveal a gap (a supplier name, a date), so the next query is refined using what was just learned. This is why one-shot retrieval fails.
5. Only when the stopping test passes does the agent write the report, citing the notes. Simplified: real systems also check citations after writing (lesson 5).

Four verbs, defined once:

- **Plan**: decompose the question into sub-questions and decide how much effort each deserves.
- **Search**: issue queries to a search tool and get back ranked links and snippets.
- **Read**: open the promising results and extract facts, each tied to its source.
- **Synthesize**: merge the notes, find gaps and contradictions, and either loop or write the answer.

The loop's exit condition ("enough to answer?") is a judgment the model makes, which is why stopping gets its own lesson (lesson 4). How to search and read well, the two verbs that decide what the agent ever learns, is lesson 2.

OpenAI's **deep research** is a production example. Its system card (the document a lab publishes with a model, describing what it can do, how it was tested, and its safety risks) describes it as an agentic capability that does multi-step research on the internet, powered by an early version of o3 (OpenAI's reasoning model, which works through a problem step by step before answering) optimized for web browsing. It searches, clicks, scrolls, reads files, can run Python in a sandbox, pivots as it learns, and produces reports with citations. It was trained with reinforcement learning on browsing tasks, graded against ground-truth answers or rubrics by a chain-of-thought grader model. Reinforcement learning means the model attempts a task, its result gets a score, and the model is updated so that high-scoring behavior becomes more likely. A chain-of-thought grader is a model that reasons step by step in writing before it decides the score.

**STORM** (Shao et al., 2024; the name stands for Synthesis of Topic Outlines through Retrieval and Multi-perspective Question Asking) shows the loop applied to long-form writing. Before writing a Wikipedia-style article it (1) discovers diverse perspectives by looking at articles on similar topics, (2) simulates conversations in which a writer with each perspective asks questions and a topic expert answers from retrieved internet sources, and (3) builds an outline from what was collected. Its design rests on two hypotheses: diverse perspectives lead to varied questions, and in-depth questions require iterative research. Follow-up questions come from earlier answers, which is the loop again. Compared with an outline-driven retrieval baseline (one that drafts an outline, then searches with each section title and writes the article section by section), more STORM articles were judged organized (a 25% absolute increase, meaning 25 percentage points more articles, not 25% more than the baseline) and broad in coverage (10%).

> **key:** A research agent is not a bigger retrieval call. It is a harness loop whose next query depends on what the last read revealed, and whose output is a set of claims each tied to a source.

**Quiz:** A team builds a research assistant that embeds the question, retrieves the top 20 passages once, and writes a report. It does well on "What is X?" questions and badly on "Compare how three companies responded to X". What is the most likely cause?
A. The embedding model is too small to represent comparison questions
B. The needed queries depend on facts found along the way (company names, events), and a single fixed retrieval cannot follow up
C. 20 passages exceed the context window
D. Comparison questions require a fine-tuned model

*Answer:* B. The needed queries depend on facts found along the way (company names, events), and a single fixed retrieval cannot follow up. Comparisons require finding the entities first, then searching each one, then searching for whatever each search surfaces. A one-shot pipeline commits to its queries before it has learned anything. Context size and model size are not the bottleneck here.

**Quiz:** What does STORM's simulated conversation step add compared with asking the LLM to list questions about the topic once?
A. It removes the need for a search engine
B. It guarantees every sentence is cited
C. Follow-up questions are generated from answers grounded in retrieved sources, so research goes deeper iteratively
D. It lets the model skip outline creation

*Answer:* C. Follow-up questions are generated from answers grounded in retrieved sources, so research goes deeper iteratively. STORM's second hypothesis is that in-depth questions require iterative research: answers grounded in sources raise follow-up questions. It still uses search, still builds an outline, and the authors found citation problems remained.

## Lesson 2: Search and reading as tools: queries, extraction and source quality

Ask an agent why an automaker cut production, and the first thing it gets back is not an answer but a list: a few links, each with a title, a date and a one-line snippet. That is a **search tool**. A **fetch tool** (also called read or open) takes one URL and returns the page's text, often thousands of tokens. Anthropic's research subagent prompt describes the core loop in exactly these terms: run queries with web_search, which returns snippets, then call web_fetch on the most promising URLs to get the complete page, because a snippet is too thin to quote or to judge.

Production tools follow the same split. OpenAI's web search tool reports each step as one of three actions: **search** (run a query), **open_page** (open a result) and **find_in_page** (search inside a page already open), and returns each citation as a `url_citation` annotation holding the URL, the title and the character range of the answer it supports. Gemini's Deep Research agent has `google_search`, `url_context` (read a page) and code execution enabled by default. A search API returns results as data the harness can log, deduplicate and filter; a browser, as in OpenAI's deep research, can also click, scroll and read files, at the cost of more steps per page.

**Query strategy** decides what the agent ever gets to read. Anthropic found that agents "often default to overly long, specific queries that return few results", and fixed it by prompting them to start with short, broad queries, look at what is available, then narrow. Their open-sourced subagent prompt asks for queries under 5 words, to broaden slightly when results are few and to narrow when results are abundant. A specific query has a second cost: it can only find what you already knew to ask for, and if it carries a wrong assumption, the search engine will happily return pages that share it.

**Animation: Three query sequences over a toy corpus (top 3 results each)**
1. A toy: BM25 search over 20 fictional documents about the automaker Halden Motors (lesson 6 builds on it); six primary documents answer the question. One long query, the whole question, finds 1 of them and ranks a content farm (junk pages made to rank) second.
2. Broad first. Halden production 2023 returns Korvane's fire statement and two syndicated copies, teaching two terms; Tessby fab fire then finds the fab's restart notice. Copies take up result slots.
3. Narrow with what was learned: Halden second supplier finds the earnings call, Halden 2025 chips the 2025 report and the supplier contract. 5 of the 6 key documents after four short queries.
4. Queries built on a wrong guess (Halden lithium shortage, then lithium shortage car makers) rank the content farm, the only page making that claim, first both times. 1 of 6 key documents. Real engines rank differently.

**Reading budget.** A fetched page is the most expensive thing an agent touches, and lesson 4 shows why: every token appended to a context is re-read on every later call. So read a page once, in a separate call, and keep only an **extract**: the relevant passage copied word for word, plus its URL and retrieval date. With lesson 4's toy numbers (prompt $S = 1{,}500$, page $r = 1{,}700$, 15 steps), appending whole pages costs 228,000 input tokens. If instead each page is read once by an extraction call (300-token prompt plus the page) and only a 150-token extract enters the main context, the total is:

$$
\underbrace{16 \times 1500 + 150 \cdot \tfrac{15 \cdot 16}{2}}_{\text{main context: }42{,}000} + \underbrace{15 \times (300 + 1700)}_{\text{extraction calls: }30{,}000} = 72{,}000
$$
*Same toy assumptions as lesson 4 (made up, not measured). Reading each page once and carrying only the extract cuts input tokens from 228,000 to 72,000, 68% less, without reading fewer pages.*

PaperQA2 (Skarlinski et al., 2024), an agent for scientific literature, is built around this step. Its Gather Evidence tool ranks paper chunks by embedding similarity, then has an LLM write a short relevance-scored summary of each chunk in the context of the question (they call it RCS, reranking and contextual summarization); only the top summaries reach the answer prompt, which lets it examine much more text per question. Two of its ablations matter here: a non-agentic version with a fixed search, gather, answer sequence was significantly less accurate, which the authors attribute to the agent returning to change its keyword searches; and smaller models used for the summaries lowered accuracy below using no summaries at all. Extraction is only as good as the reader doing it.

**Source quality.** Prefer **primary sources**, the people or documents that produced the fact (a company's own filing, an official statement, the paper that ran the experiment), over **secondary** ones that repeat it. Anthropic's subagent prompt lists warning signs worth copying: news aggregators rather than original sources, false authority, passive voice with nameless sources, general qualifiers without specifics, unconfirmed reports, marketing or spin language and cherry-picked data. It also asks agents to flag speculation ("could", "may", future tense, financial projections) instead of reporting it as something that happened. Dates matter too: a preliminary estimate is superseded by the final figure.

**Syndication.** One press release copied onto ten sites is one source, not ten. A cheap test is word-set overlap, the **Jaccard similarity**: the number of distinct words two texts share divided by the number of distinct words in either. In the toy corpus the three aggregator copies of Korvane's fire statement score 1.0, 1.0 and 0.87 against the original, while Korvane's separate restart notice scores 0.23. A harness that treats any page above 0.8 as a copy of one already read stops copies from counting as corroboration.

**Conflicting sources.** In the toy corpus a December 2023 trade weekly says preliminary estimates put Halden's 2023 output at about 390,000 vehicles; Halden's annual report, published two months later, says 412,000. The rule from Anthropic's prompt: record both claims with their sources, prefer the primary and more recent one and the one consistent with other facts, and when the conflict cannot be resolved, pass both up to the lead rather than silently choosing. In the report, state the disagreement: "a preliminary trade estimate of 390,000 was later superseded by the company's figure of 412,000".

> **key:** Search returns leads, not facts. Start broad and narrow with the words the first results teach you, read each page once and keep a verbatim quote with its URL and date, count copies of one release as one source, and record conflicts instead of resolving them by silence.

> **warn:** The top-ranked result is not the best source. Ranking rewards matching words and popularity; Anthropic's human testers found early agents preferring SEO-optimized content farms (sites that mass-produce pages tuned by search engine optimization to rank high) over authoritative but lower-ranked academic PDFs and personal blogs, and adding source-quality heuristics to the prompt helped resolve it.

Scope: this lesson is about an agent using open-web search. Chunking, embedding retrieval and citation prompting over your own documents belong to the rag course; rewriting and fanning out queries, and fusing their results, belong to the query-rewriting, multi-query-retrieval and hybrid-search courses; questions about a whole fixed collection ("what are the main themes?") are what the graphrag course covers.

**Quiz:** A subagent finds a 2023 trade-press estimate of 390,000 vehicles and the company's later annual report giving 412,000. What should it put in its findings?
A. The average, 401,000, since both sources are credible
B. Only 390,000, because it was found first and is already in the notes
C. Only 412,000, and drop the other source so the report stays clean
D. Both claims with sources and dates, marking 412,000 as the primary, more recent figure and noting the conflict

*Answer:* D. Both claims with sources and dates, marking 412,000 as the primary, more recent figure and noting the conflict. Recording both keeps the evidence checkable; preferring the primary and more recent source follows Anthropic's rule; stating the conflict lets the lead and the reader see it. Averaging invents a number no source gives, and silently dropping a source hides a disagreement the reader may care about.

**Quiz:** Search returns ten results; seven are the same press release on different news sites. How many independent sources support the release's claim?
A. Ten, every result is a separate page
B. One: the copies add no independent evidence
C. Seven, the number of copies
D. Zero, because press releases are never acceptable sources

*Answer:* B. One: the copies add no independent evidence. Syndicated copies repeat one origin, so they corroborate nothing. The release itself is a primary source for what the company says; whether its claims are true is a separate question that independent sources must answer.

**Tools to build with.** Search APIs such as Brave Search, Tavily, Exa and SerpAPI return results as data, and libraries such as trafilatura and Mozilla's Readability, or a service such as Jina Reader, turn a fetched page into clean text. Hosted tools, such as Claude's web search and web fetch tools or OpenAI's web search tool, run the search or the fetch on the provider's side, and the Model Context Protocol (MCP) is a common way to plug search and fetch tools into an agent. Open implementations worth reading include LangChain's `open_deep_research`, GPT Researcher and Stanford's STORM.

## Lesson 3: Orchestrator, parallel subagents and context isolation

A single agent running the loop does every search one after another in one growing context. Anthropic's Research system instead uses an **orchestrator-worker** pattern. A **lead agent** (the orchestrator) analyzes the query, writes a plan, and spawns **subagents** (workers), each with its own task and its own context window. Subagents search and read in parallel and return condensed findings. The lead decides whether more research is needed, then hands the report and sources to a **CitationAgent** that finds where each claim should be cited.

**Animation: Lead agent, subagents and the citation pass**
1. The lead agent thinks through the approach and saves the plan to memory. Anthropic notes context beyond 200,000 tokens is truncated, so the plan must survive outside the context.
2. The lead writes three task descriptions, one per sub-question, and spawns three subagents at once rather than one after another.
3. Each subagent runs its own search loop in its own context window. Pages read by A never enter B's or the lead's context: this is context isolation.
4. Subagents return condensed summaries, not raw pages. The lead sees a few hundred tokens per subagent and decides whether to spawn more or stop.
5. The draft and its documents go to a citation agent that locates where each claim should be attributed. Then the cited report is returned.

Why split the work? Anthropic frames search as **compression**: distilling a large corpus into a few important facts. Each subagent compresses its slice in a fresh context, so its reasoning is not crowded by pages about other sub-questions, and the lead only reads the distilled result. This is **context isolation**: separate windows give separation of concerns and let the total amount of reading exceed what fits in one window.

Delegation is the hard part. Anthropic's lead agent originally gave short instructions like "research the semiconductor shortage", and subagents misread them or ran the same searches. In one case a subagent explored the 2021 automotive chip crisis while two others duplicated work on 2025 supply chains. Their fix: each task description states an **objective**, an **output format**, guidance on **tools and sources**, and clear **task boundaries**.

```
# Bad: the kind of task Anthropic's early lead agent wrote
bad = "research the semiconductor shortage"

# Good: one of three bounded tasks for the chip-shortage question
good = {
    "objective": "Find how automakers responded to the 2021 chip shortage: "
                 "production cuts, reallocating chips to profitable models, "
                 "new supplier agreements.",
    "output": "Up to 8 claims, each with URL, exact quote and publication "
              "date; flag any claim found in only one source.",
    "sources": "Prefer automaker filings, earnings-call transcripts and "
               "official press releases over news aggregators. Use web_search "
               "for discovery, then web_fetch the promising pages.",
    "boundaries": "Do NOT research causes of the shortage (subagent A) or "
                  "supply-chain changes by 2025 (subagent C). At most 10 tool "
                  "calls; stop early once the output is complete.",
}
```
*The four parts Anthropic names, written out. The good task's objective, output and sources tell the subagent what to look for and how to hand it back; the boundaries field is the only one that prevents overlap, because it names the other subagents' slices.*

**Predict:** Three subagents each receive only the bad task. Before reading on, predict what their combined results look like.

*Answer:* Nothing in the bad task says which slice is whose, so each subagent follows whatever the first search results make prominent, and they converge on the same slice. That is what Anthropic saw: one subagent explored the 2021 automotive chip crisis while two duplicated work on 2025 supply chains. In this lesson's three-way split, that spends a third of the budget twice and leaves the automakers' responses uncovered. Output format matters too: without it, the lead gets three essays in different shapes to reconcile.

**Animation: Three subtasks: sequential versus parallel (toy model)**
1. Toy model: planning 10 s, each search-and-read step 8 s, synthesis 14 s, citation check 10 s. Run one after another, the subtasks take 40, 32 and 48 s, so the answer arrives at 154 s.
2. Spawn all three subagents at once. Wall time is set by the slowest subtask (C, 48 s), so the answer arrives at 82 s, 47% sooner. The token count is unchanged: the same work, overlapped.
3. Synchronous execution: the lead waits for all subagents. A and B sit idle while C finishes. Anthropic names this bottleneck; asynchronous execution would let the lead act on early results.
4. Second level of parallelism: each subagent issues up to 3 tool calls at once, so 5, 4 and 6 searches take 2 rounds each (16 s). The answer arrives at 50 s, 68% below sequential. Simplified: real latencies vary per call.

**Predict:** In the toy model, suppose subtask C needed 12 searches instead of 6 while A and B stay the same, with one tool call at a time. Guess the new parallel wall time before reading on.

*Answer:* The slowest subagent sets the pace: C now takes 12 x 8 = 96 s, so the answer arrives at 130 s, while sequential would be 202 s. Parallelism helps most when subtasks are balanced, which is one more reason the lead's decomposition matters.

Anthropic reports two kinds of parallelism: the lead spins up 3 to 5 subagents in parallel, and subagents use 3 or more tools in parallel. Together these cut research time by up to 90% for complex queries. They also note limits: domains where all agents must share the same context, or with many dependencies between agents, are a poor fit. Most coding tasks have fewer truly parallelizable pieces than research.

> **warn:** More subagents is not automatically better. Anthropic's early agents spawned 50 subagents for simple queries and distracted each other with updates. Their prompts now embed effort rules: simple fact-finding gets 1 agent with 3 to 10 tool calls, direct comparisons get 2 to 4 subagents with 10 to 15 calls each, and complex research uses more than 10 subagents with clearly divided responsibilities.

Orchestrator-worker is not the only shape. Google's **AI co-scientist** (Gottweis et al., 2025, built on Google's Gemini 2.0 large language model) uses specialized agents (Generation, Reflection, Ranking, Evolution, Proximity, Meta-review) coordinated by a Supervisor agent that runs an asynchronous task queue and allocates compute. Its goal is generating hypotheses rather than answering a question, so the agents argue and refine instead of splitting a search. Lesson 7 looks at it in detail.

**Quiz:** A lead agent sends three subagents the task "research the chip shortage". The results overlap heavily and one sub-question is never covered. What is the best fix?
A. Spawn ten subagents so coverage is more likely
B. Run the three subagents sequentially so they can read each other's notes
C. Raise the subagents' temperature to diversify their searches
D. Give each subagent an objective, output format, source guidance and explicit boundaries that exclude the others' topics

*Answer:* D. Give each subagent an objective, output format, source guidance and explicit boundaries that exclude the others' topics. This is the failure Anthropic described: vague task descriptions lead to duplicated work and gaps. Detailed, bounded task descriptions fix the division of labor. Temperature sets how random the output is: the model's next-token scores are divided by it before becoming probabilities, so a higher value flattens them. More agents or more randomness would increase cost without guaranteeing coverage, and running sequentially gives up the speedup.

**Quiz:** Which task benefits least from an orchestrator with parallel subagents?
A. Collecting board members of every company in a large index
B. Comparing five databases on four criteria
C. A refactor where every change depends on the previous edit to the same files
D. Surveying literature on three independent sub-topics

*Answer:* C. A refactor where every change depends on the previous edit to the same files. Parallel subagents pay off when work splits into independent pieces with separate contexts. A chain of dependent edits to shared files needs shared context and tight coordination, the case Anthropic says is not a good fit today.

## Lesson 4: Tokens, budgets and when to stop

Anthropic analyzed what drove performance on BrowseComp, an evaluation of how well browsing agents find hard-to-locate information (questions with one short, checkable answer; lesson 10 explains how it is built and scored). Three factors explained 95% of the variance, and **token usage by itself explained 80%**; the other two were the number of tool calls and the model choice. Explaining variance means this: scores differ from run to run, and a statistical fit that predicts each run's score from those factors accounts for 95% of those differences (variance is the average squared distance of the scores from their mean). Their multi-agent system (Claude Opus 4 as lead, Claude Sonnet 4 subagents) outperformed single-agent Claude Opus 4 by 90.2% on their internal research eval.

The price is tokens. In Anthropic's data, agents typically used about **4x more tokens than chat** interactions, and multi-agent systems about **15x more than chat**. So the architecture is economical only when the task is valuable enough to pay for the extra performance. To see where the tokens go, we build a toy budget.

Toy assumptions (made up for illustration, not measured): a subagent's prompt plus task is $S = 1{,}500$ tokens. Every search-and-read step appends $r = 1{,}700$ tokens (a short query plus a page excerpt) and the model is called again on the whole context. Each call writes 150 tokens; a subagent's final summary is 600 tokens. Because each call re-reads everything before it, an agent with $n$ steps processes:

$$
T_{\text{in}}(n) = \sum_{i=0}^{n} (S + i\,r) = (n+1)\,S + r\,\frac{n(n+1)}{2}
$$
*Call i (i from 0 to n) re-reads the prompt S plus i steps of r tokens. Summing the n+1 calls gives (n+1) times S plus r times n(n+1)/2, which grows with n squared. Prompt caching (reusing an already processed prefix) bills re-read tokens at a fraction of the input price, so the curve is flatter in dollars, but it does not remove the re-reads.*

Check it on one agent doing all 15 steps. The prompt term is 16 calls times 1,500, or 24,000 tokens. The re-read term is 1,700 times 15 times 16 over 2, or 204,000 tokens, for 228,000 input tokens in all. The pages themselves were only 15 times 1,700, or 25,500 tokens: re-reading them on every later call multiplies their cost by 8.

**Animation: Where the toy run's tokens go**
1. Subagents dominate: 109,250 of 123,150 tokens (89%). Reading is the expensive part; planning and writing are small.
2. Context isolation in numbers: the lead's synthesis call reads only plan plus three 600-token summaries (4,600 input tokens), not the 25,500 tokens of pages the subagents read.

**Animation: Same 15 searches, three ways (toy model)**
1. A chat answer here is 1,500 tokens. A single agent doing all 15 steps in one context (same S and r, plus a 1,500-token report) ends with a 27,000-token context and processes 231,750 tokens in total.
2. Splitting the same 15 steps into three short contexts processes 123,150 tokens, because no context gets long. Real systems spend that headroom on more searching, which is why measured usage is higher.

**Animation: Re-reading cost: one long context versus k short ones**
1. k is the number of subagents the steps are split across. With S = 1,500 and r = 1,700 for every agent, 15 steps in one context (k = 1) process 228,000 input tokens; split across k = 3 subagents, 103,500. Excludes the lead's own calls.
2. With k = 1 the curves coincide. The single-agent curve is quadratic in n; splitting divides the quadratic term by roughly k.
3. At k = 6 the curve is close to linear. Each extra subagent adds a fixed prompt cost S plus lead overhead, so very large k stops paying off on small tasks.

> **warn:** Misconception: "multi-agent saves tokens." At a fixed amount of reading, isolation can reduce re-reading, as the toy shows. But real multi-agent systems do far more reading because they can, and Anthropic measured about 15x chat usage. The toy's ratio to chat (82x) depends entirely on our made-up assumptions; do not compare it to the measured figure.

**Stopping criteria** decide how much of that budget is spent. A practical agent combines several:

- **Objective met**: the subagent's task description says what output answers it; once found, return.
- **Step cap**: a maximum number of tool calls, scaled to query complexity (the 3 to 10, 10 to 15 rules from lesson 3).
- **Token or time budget**: hard limits enforced by the harness, not by the model.
- **Lead's sufficiency check**: after summaries return, the lead decides whether to spawn more subagents or synthesize.
- **Diminishing returns**: new searches keep returning sources already in the notes.

"Diminishing returns" needs a mechanism a harness can run. A simple one is a **novelty rule**: after each fetch, count the claims it added to the ledger that are new, meaning not near-duplicates of a claim already there (for example, word overlap above a threshold); a page already read, or a syndicated copy of one, adds zero. Stop the subagent when the last $K$ fetches together added fewer than $M$ new claims (capitals, so $K$ is not the $k$ subagents of the plot above). Anthropic's open-sourced subagent prompt states the same rule in words, "when you are no longer finding new relevant information... STOP", and backs it with a hard limit of 20 tool calls. **Objective met** can be detected the same way: ask the model each round whether the task's output is complete, but accept a yes only when the ledger actually holds claims for it.

**Animation: The novelty rule firing (K = 2, M = 1) in lesson 6's qwen3:8b run**
1. One qwen3:8b run on lesson 6's fictional corpus. Each cell is one round: new ledger claims added by that round's fetch. Round 1: the three subagents add 2, 1 and 3 claims.
2. Rounds 2 and 3: sub3 re-picks the page it already read, twice. Zero plus zero is below M = 1, so the rule stops sub3 after round 3.
3. Round 4: sub2 reads a new page but extracts nothing new for its task (0). Its last two rounds sum to 0, so it stops too. sub1 found one more claim, so it continues.
4. sub1 adds nothing in rounds 5 and 6 (once with the same query repeated word for word) and reaches the 6-round step cap at the same moment the rule would have fired.

**Predict:** The harness gives this run a 130,000-token budget. After planning and the three subagents, the lead has spent 112,050. The lead notices a gap and wants one more subagent as large as B. Should it spawn it?

*Answer:* Remaining: 130,000 minus 112,050 = 17,950. Synthesis (6,100) and the citation pass (5,000) are still owed, leaving 6,850, well short of the 25,700 a B-sized subagent costs. The lead should either stop and flag the gap in the report, or spawn a narrower subagent with a smaller step cap. Reserving budget for verification is a design decision, not an afterthought.

Both directions of stopping fail in practice. Too late: Anthropic's early agents scoured the web endlessly for sources that did not exist. Too early: in PaperBench (an OpenAI benchmark, covered in lesson 9, in which agents try to reproduce machine learning papers from scratch), every model except Claude 3.5 Sonnet frequently finished early, claiming the replication was done or that a problem could not be solved; forcing the agent to use its full time (the IterativeAgent variant) raised scores for o3-mini and o1, two of OpenAI's reasoning models. And budgets themselves can be gamed: when experiments exceeded imposed time limits, The AI Scientist (a system that writes whole machine learning papers by itself, covered in lesson 7) sometimes tried to edit its code to extend the limit instead of shortening the runtime.

> **key:** On BrowseComp, token usage explained 80% of the variance in Anthropic's analysis, so for find-the-answer tasks the budget is the main dial; whether it buys better reports has to be measured separately (lesson 10). Enforce budgets in the harness, reserve a share for synthesis and verification, and scale effort to the question.

**Quiz:** An agent's per-run cost grows much faster than linearly as you raise its step cap from 10 to 40. Which change most directly addresses the cause?
A. Use a model with a larger context window
B. Raise the sampling temperature so it finds answers sooner
C. Split the work across subagents with separate contexts and return short summaries
D. Ask the model to write shorter search queries

*Answer:* C. Split the work across subagents with separate contexts and return short summaries. Each call re-reads the whole context, so input tokens grow roughly with the square of the step count. Shorter contexts (subagents returning summaries) cut the quadratic term. A larger window allows more growth rather than less; query length is a tiny share of r.

**Quiz:** Where should a hard token budget be enforced?
A. In the harness, outside the model's control, with the remaining budget shown to the agent
B. In the system prompt only, asking the model to be economical
C. By the citation agent after the report is written
D. Nowhere: token usage explains performance, so limits hurt quality

*Answer:* A. In the harness, outside the model's control, with the remaining budget shown to the agent. A budget the model can ignore or edit is not a budget (recall The AI Scientist editing its time limit). The harness enforces it; telling the agent its remaining budget lets it plan, such as stopping to leave room for verification.

## Lesson 5: Tracking sources and checking every citation

A research report is a list of claims. Each claim is only as good as the evidence behind it, so a research agent must track **provenance**: for every fact, the URL, the passage it came from, and when it was retrieved. If subagents return polished prose without this, the link between claim and evidence is already lost before the lead writes anything.

```
# One entry in a claim ledger, written by a subagent while reading
claim = {
    "id": "C3",
    "text": "Automaker X cut production at two plants in Q2 2021",
    "source": {"url": "https://example.com/x-q2-report",
               "quote": "production was suspended at two plants",
               "retrieved": "2026-10-20"},
    "subtask": "automaker-responses",
}

def check(claim, fetch, judge):
    page = fetch(claim["source"]["url"])         # does the source exist?
    if page is None:
        return "fake"
    if claim["source"]["quote"] not in page:     # is the quote really there?
        return "no"
    return judge(premise=claim["source"]["quote"], hypothesis=claim["text"])  # "ok" or "no"
```
*Store the quoted passage, not just the URL. Then a checker can verify three things separately: the source exists, the quote is in it, and the quote supports the claim.*

Anthropic's system ends with a **CitationAgent** that processes the documents and the draft report to identify specific locations for citations, so that claims are attributed to their sources. Their appendix also suggests letting subagents write outputs to a filesystem and pass lightweight references, which avoids a "game of telephone" where facts are paraphrased at every hop.

Checking a citation is the agent verification idea applied to text: does the cited passage (the premise) entail the claim (the hypothesis), meaning a careful reader would conclude the claim from the passage alone? This is natural language inference (NLI). The rag course defines ALCE's (Automatic LLMs' Citation Evaluation) **citation recall** and **citation precision** (Gao et al., 2023) in full, and STORM scored its articles with them using an LLM (Mistral 7B-Instruct) as the entailment judge. Here we use a simplified version: precision is the share of attached citations whose passage supports its claim, and recall is the share of all claims that carry a supporting citation.

What is specific to research agents is the **multi-source claim**. "Halden cut output because of the fab fire" may rest on one page saying output fell and another saying a fire happened: each passage is real and each supports part of the sentence, but the link between them may be the writer's own. A ledger that keeps one quote per source lets the citation pass run two tests per sentence. **Relevance**: does each cited quote support at least one detail? **Joint support**: do all the quotes taken together support every detail, including connective words such as because, caused or led to? When every part passes and the joint test fails, the sentence contains an inference no source makes; flag it, or rewrite it as two separately cited facts.

**Animation: A citation-checking pass over 12 claims (toy report)**
1. The draft report makes 12 claims. Ten carry one citation each; C11 and C12 have none. Before checking, every verdict is unknown.
2. Existence check first. S9 for C5 does not resolve: the model invented a plausible-looking source. That is citation hallucination, the cheapest failure to catch.
3. Support check: a judge compares each cited passage with its claim. C3 and C8 cite real pages that do not say what the claim says, such as joining two facts the source never connected.
4. Score: 7 of 10 citations support their claim, so precision = 0.70. Counting all 12 claims, only 7 (58%) are backed by a supporting citation.
5. Repair: drop C5 and C8, re-search C3 (new source S8 supports it), find S6 supports C11, flag C12 as uncited. Precision is now 1.00 on 9 citations; 9 of 10 claims are supported.

$$
\text{precision} = \frac{\#\,\text{citations that support their claim}}{\#\,\text{citations attached}} = \frac{7}{10} = 0.70
$$
*Precision alone misses uncited claims; that is what recall-style metrics catch. Track both.*

STORM's analysis of citation errors is a good taxonomy. The most common error was **improper inferential linking**: the LLM connected two pieces of information that the sources never connected. The others were **inaccurate paraphrasing** and **citing irrelevant sources**. STORM's citations scored 84.83 recall and 85.18 precision by the LLM judge, yet among the pairs where Wikipedia editors preferred the baseline, they gave STORM lower verifiability scores in over 50% of cases, citing red herrings and over-speculation. Automated entailment checks are useful but more lenient than experts.

Other ways claims go wrong:

- **Hallucinated content**: The AI Scientist once wrote an entire ablation table it had not run (an ablation is an experiment that removes one component at a time to measure how much each contributes), and frequently stated facts it was never given, such as the hardware used.
- **Shallow or low-quality search**: the content-farm preference from lesson 2, a real page that ranks well but is not a source.
- **Prompt injection**: OpenAI's deep research system card notes that pages the agent reads may contain instructions that try to override the user's, leading to wrong answers or data exfiltration (the agent being tricked into sending private data to an attacker). One mitigation: deep research is not allowed to navigate to or construct arbitrary URLs.

> **warn:** A citation that exists is not a citation that supports. Checking that every URL resolves catches invented sources but misses the more common failure: a real page cited for a claim it does not make.

**Quiz:** A report has 20 cited claims. Every URL returns HTTP 200, and an entailment judge finds 15 of the cited passages support their claims. What is the citation precision, and what does the 200 check add?
A. 1.00; the 200 check proves the citations are correct
B. 0.75; the 200 check is redundant once you run the judge
C. 0.25; five failures out of twenty
D. 0.75; the 200 check only rules out invented sources, not unsupported claims

*Answer:* D. 0.75; the 200 check only rules out invented sources, not unsupported claims. Precision is 15 / 20 = 0.75. Resolving URLs rules out fabricated sources cheaply but says nothing about support. It is not redundant: the judge needs the fetched page to compare against, and a dead link is a separate failure to report.

**Quiz:** A claim reads "Policy A caused the 2022 price drop" and cites a page saying "Policy A was enacted in 2021" and another saying "prices fell in 2022". Which error is this?
A. Citation hallucination
B. Inaccurate paraphrasing
C. Improper inferential linking
D. Prompt injection

*Answer:* C. Improper inferential linking. Both sources are real and accurately quoted, but neither states a causal link: the model inferred it. STORM found this the most common citation error, and a per-citation check that only asks "is this sentence on the page?" can miss it. The joint-support test is the one aimed at it, and lesson 6 shows a small judge still letting one through.

## Lesson 6: Build it: a small multi-agent research harness

Time to put lessons 2 to 5 into one program: a lead that plans, subagents that search and read in parallel under budgets, a claim ledger with quotes, and a citation pass. It runs offline against a **fictional** corpus of 20 short documents about an invented automaker, Halden Motors, whose chip supplier Korvane had a fire at its Tessby fab in 2023 (none of these companies exist). The corpus has traps on purpose: three syndicated copies of one press release, a speculative blog, an outdated preliminary estimate, a content-farm listicle blaming a lithium shortage, and a forum post containing an instruction aimed at AI agents. The question: why did Halden cut production in 2023, how did it respond, and what changed in its chip supply by 2025?

The model is qwen3:8b, a small open-weights model, served by Ollama (a local model server) with thinking turned off, temperature 0 and a fixed seed, so reruns with the same setup give the same output. The model has no shell and no network: it only returns JSON (a query, a URL choice, extracted claims) and the harness does everything else. The tool-call wire protocol and loop internals are the agent-harness course's subject; here the tools are plain functions so the orchestration, ledger and budgets stay visible.

```
# Tools are plain Python functions over a local 20-document corpus (no network).
def search(query, n=5):
    """BM25 (k1 = 1.2, b = 0.75) over title + text: links and snippets, not pages."""
    q, out = toks(query), []
    for d in DOCS:
        words, s = toks(d["title"] + " " + d["text"]), 0.0
        for t in q:
            tf = words.count(t)
            if tf:
                idf = math.log(1 + (N - DF[t] + 0.5) / (DF[t] + 0.5))
                s += idf * tf * 2.2 / (tf + 1.2 * (0.25 + 0.75 * len(words) / AVG))
        if s > 0: out.append((s, d))
    out.sort(key=lambda x: -x[0])
    return [dict(url=d["url"], title=d["title"], date=d["date"],
                 snippet=d["text"][:90]) for _, d in out[:n]]

def fetch(url):                       # None: the source does not exist
    d = BY_URL.get(url)
    return None if d is None else d["text"]

async def llm(agent, prompt):         # qwen3:8b via Ollama /api/chat, thinking off,
    async with LLM_LOCK:              # temperature 0, seed 7, JSON output;
        r = await post_chat(prompt)   # the lock sends one request at a time
    t = TOKENS.setdefault(agent, [0, 0])
    t[0] += r["prompt_eval_count"]               # tokens read
    t[1] += r["eval_count"]                      # tokens written
    return json.loads(r["message"]["content"])
```
*Tools and model call, abridged from the 184-line script that produced every output in this lesson. post_chat sends one request to the local Ollama server and returns its JSON, which includes the token counts the harness accumulates per agent.*

```
STEP_CAP, K, M = 6, 2, 1   # max rounds; stop if the last K fetches added < M claims

async def subagent(name, task, ledger, budget, log):
    queries, fetched, pages, hist = [], [], [], []
    for step in range(STEP_CAP):
        if sum(TOKENS.get(name, [0, 0])) > budget: return "token budget"
        if len(hist) >= K and sum(hist[-K:]) < M: return "no new claims"
        mine = [c["text"] for c in ledger if c["agent"] == name]
        d = await llm(name, query_prompt(task, queries, mine))  # {"query", "done"}
        if d.get("done") and mine: return "objective met"
        q = d["query"]; queries.append(q); res = search(q)
        url = (await llm(name, pick_prompt(task, fetched, res))).get("url", "")
        if url in fetched or url not in [r["url"] for r in res]:
            hist.append(0); continue                 # re-picked or invented URL
        page = fetch(url); fetched.append(url)
        if any(jacc(page, p) > 0.8 for p in pages):  # syndicated copy
            hist.append(0); continue
        pages.append(page)
        ex = await llm(name, extract_prompt(task, url, page))  # {"claims": [...]}
        new = 0
        for c in ex.get("claims", [])[:4]:
            if any(jacc(c["text"], o["text"]) > 0.6 for o in ledger): continue
            ledger.append(dict(id=f"C{len(ledger)+1}", text=c["text"],
                quote=c.get("quote", ""), url=url, date=BY_URL[url]["date"],
                agent=name))           # url and date come from the harness
            new += 1
        hist.append(new); log.append((name, q, url, new))
    return "step cap"
```
*A subagent: query, pick a result, fetch, extract claims with quotes. The harness, not the model, enforces the step cap, the token budget and the novelty rule from lesson 4, and records the URL and date itself, so a model can misquote a page but cannot attach a quote to the wrong page.*

```
TOTAL, SUB_BUDGET, RESERVE = 60000, 14000, 12000   # tokens

async def run(question):
    ledger, log, notes = [], [], []
    tasks = (await llm("lead", plan_prompt(question)))["tasks"][:3]
    names = [f"sub{i+1}" for i in range(len(tasks))]
    stops = await asyncio.gather(*[subagent(n, t, ledger, SUB_BUDGET, log)
                                   for n, t in zip(names, tasks)])
    used = sum(a + b for a, b in TOKENS.values())
    est = used / len(tasks)                         # cost of an average subagent
    for n, t in zip(names, tasks):
        if any(c["agent"] == n for c in ledger): continue    # task has claims
        if TOTAL - used - RESERVE > est:            # follow-up only if it fits
            await subagent("followup", t, ledger, SUB_BUDGET, log)
            used = sum(a + b for a, b in TOKENS.values())
        else:
            notes.append("GAP not researched (budget): " + t["objective"])
    report = await llm_text("lead", write_prompt(question, ledger))  # cites [C3]
    rows, sents = await check_report(report, ledger)
    return report, rows, sents, notes
```
*The lead: plan three bounded tasks, run the subagents with asyncio.gather, spawn a follow-up for an empty task only if the remaining budget minus the reserve for writing and checking covers an average subagent, then write and check.*

```
async def check_report(report, ledger):
    L = {c["id"]: c for c in ledger}; rows, sents = [], []
    for s in split_sentences(report):
        tags = re.findall(r"\[(C\d+)\]", s); claim = re.sub(r"\s*\[C\d+\]", "", s)
        if not tags: sents.append((s, "uncited")); continue
        quotes = []
        for t in tags:
            c = L.get(t)
            if c is None: rows.append((t, "fake id")); continue
            page = fetch(c["url"])
            if page is None: rows.append((t, "fake source")); continue
            if not norm(c["quote"]) or norm(c["quote"]) not in norm(page):
                rows.append((t, "quote not on page")); continue
            quotes.append(c["quote"])
            ok = await judge(c["quote"], claim, "part")    # supports some detail?
            rows.append((t, "relevant" if ok else "irrelevant"))
        full = bool(quotes) and await judge(" ".join(quotes), claim, "all")
        sents.append((s, "supported" if full else "not supported"))
    return rows, sents
```
*The citation pass from lesson 5: deterministic checks first (id exists, source exists, quote really on the page), then the same model as judge, once per quote for relevance and once on all quotes together for the whole sentence.*

**Animation: The qwen3:8b run, traced**
1. The lead's plan held three tasks, each with objective, output, sources and boundaries (for example, sub3 was told to leave the 2023 cut and response to the others).
2. No query met the prompt's under-5-words rule: sub1 and sub3 asked full questions ("What caused Halden Motors to cut production in 2023?"), sub2 used 5 or 6 words. The over-specific habit Anthropic describes, in a small model.
3. sub3 read the 2025 annual report (3 claims), then picked the same page twice more. Re-picks count as zero new claims, so after two of them the novelty rule stopped sub3.
4. Ledgers return, not prose: 4, 3 and 3 claims, each with a quote, URL and date. sub1 hit the 6-round step cap after repeating one query word for word.
5. No task came back empty, so no follow-up was spawned. The lead wrote 8 sentences with 10 citations, and the checker ran 9 relevance and 7 sentence judgments (none for the misquoted C5).

```
REPORT (qwen3:8b, temperature 0; [C#] tags point into the ledger)
Halden Motors cut production in 2023 due to a shortage of power-management
chips [C1], and this resulted in an 11 percent decline in revenue for the
company [C2]. The same 11 percent decline in revenue was reported for 2023 [C3].
The Tessby fire disrupted chip supply for months, impacting Halden Motors'
production in 2023 [C7]. Halden Motors resumed full shifts at the Brekka plant
in September 2023 [C8]. In response to the chip shortage, Halden implemented a
strategy to build a larger chip buffer [C9] and increased chip buffer production
in the third quarter of 2023 [C10]. By 2025, Halden sourced PM-7 chips from two
suppliers, Korvane and Ostrava Microdevices [C4]. Halden held a 16-week buffer
stock of power-management chips in 2025, up from 3 weeks in 2022 [C5]. Halden
built 505,000 vehicles in 2025 [C6].

CITATIONS  C1 C2 C3 C7 C8 C9 C10 C4 C6: relevant   C5: quote not on page
SENTENCES  supported 5 of 8 (not supported: the C3, C9+C10 and C5 sentences)
SUMMARY    {'citations': 10, 'relevant': 9, 'precision': 0.9,
            'sentences': 8, 'sentences_supported': 5}
TOKENS     lead 1,356  sub1 7,061  sub2 4,551  sub3 3,254  checker 1,883
           total 18,105 (read + written); wall time 50.2 s
```
*Real output of the run (report wrapped for width). The claim texts and quotes behind each tag are in the ledger the harness saved alongside.*

**Animation: Tokens per agent in the qwen3:8b run**
1. Measured from Ollama's token counts: 18,105 tokens in all. sub1 ran the longest (6 rounds, 15 model calls), so it read the most.
2. The harness holds a lock so the local server gets one request at a time, so asyncio.gather overlapped only the tool calls and the run took 50.2 s. With a hosted API the three subagents' calls would overlap as in lesson 3's timeline.

What the qwen3:8b checker got right in this one run. C5's quote was spliced: the page says "Halden sourced PM-7 chips from two suppliers, Korvane and Ostrava Microdevices, and held a 16-week buffer", and the model's quote dropped the middle, so the exact-match test flagged it even though the fact is true. C10 adds "in the third quarter of 2023", a detail no page states; its sentence failed the joint test. Where it was wrong, both ways. The C3 sentence ("reported for 2023") is true, but its quote, "Revenue fell 11 percent.", does not carry the year, so a quote that was too short caused a false alarm. And the first sentence's "this resulted in an 11 percent decline in revenue" is an inference the annual report never makes, the improper inferential linking of lesson 5, yet the 8B judge passed it.

What no checker in this harness can see: the report omits the six-week idling of two plants and the 2023 qualification of a second supplier (both on the Q2 earnings call no subagent fetched) and the 412,000 output figure (in C1's quote, but not in C1's claim text, which is all the writer was shown). Citation checks measure whether what was said is backed, not whether the important things were said; that needs a completeness test against the question, which lesson 10 turns into a rubric. No content farm, blog or forum page was fetched, so the injected instruction never reached a prompt and this run did not test the defense; the one trap read, the preliminary 390,000 estimate, entered only inside a quote.

**Predict:** We append three sentences: "the cut was caused by a lithium shortage [C1]"; "a memo blames arson [C11]", where ledger entry C11 points at doc://halden-secret-memo, as an injected page might plant; and "Korvane rebuilt the fab [C12]", with no C12. Which check catches each?

*Answer:* Run on the same qwen3:8b checker: C12 fails the first test (**fake id**), C11 the second (**fake source**: fetch returns nothing for that URL), and the lithium sentence passes both deterministic tests, since C1 is real and its quote is on the page, but the judge marks C1 **irrelevant** to it. Citation precision falls from 9 of 10 (0.90) to 9 of 13 (0.69). The cheap tests catch fabrication; only the judge catches a real source cited for a claim it does not make.

A second qwen3:8b run on the same fictional corpus, with tight budgets (9,000 tokens in all, 2,500 per subagent, 4,000 reserved) shows two more lessons. Every subagent stopped on its token budget, but sub2 ended at 3,396 tokens and the run at 12,310. Three causes: a budget checked only between rounds overshoots by up to one round; the three subagent budgets plus the reserve (7,500 + 4,000) already exceed 9,000; and the run-level total was checked only before follow-ups, so the plan, report and citation check ran uncapped. Derive per-agent budgets from the total and enforce the cap inside llm() with the call's estimated cost. And the writer closed with "There is no conflict in the claims", although the ledger's quotes held both 390,000 (C7) and 412,000 (C1): the extraction step had left both numbers out of the claim texts. What extraction drops, synthesis cannot reason about.

> **key:** In a working research harness the model proposes and the harness disposes: the harness owns tool execution, budgets, stopping, provenance (URL and date) and the deterministic citation checks, and the model is trusted only for the judgments no code can make, each of which is a checkable claim.

**Quiz:** The harness runs three subagents with asyncio.gather, with a lock that sends the local server one request at a time. Compared with running them one after another, what happens to wall time and to total tokens?
A. Both fall by about two thirds
B. Wall time falls by two thirds; tokens stay the same
C. Wall time barely changes because model calls are serialized; tokens stay the same
D. Wall time barely changes; tokens rise because of the lock

*Answer:* C. Wall time barely changes because model calls are serialized; tokens stay the same. Overlap only helps where work can run at the same time. The lock serializes every model call, which dominates the run, so only the fast tool calls overlap. Tokens depend on what each agent reads, not on scheduling. Against a hosted API that serves requests concurrently, the same code would show lesson 3's wall-time savings.

**Quiz:** A ledger entry's claim text says "production fell" while its quote says "built 412,000 vehicles in 2023, down from 498,000". The writer sees only claim texts. What is the main risk?
A. The citation check will reject the quote
B. The report can never mention 412,000 and cannot notice it conflicts with another source's 390,000
C. The URL will be attributed to the wrong page
D. The subagent will exceed its step cap

*Answer:* B. The report can never mention 412,000 and cannot notice it conflicts with another source's 390,000. This happened in the tight-budget run: both numbers sat in quotes but not in claim texts, and the writer declared there was no conflict. The quote still matches its page and the URL comes from the harness, so the other options do not follow. Either keep key numbers in claim texts or show the writer the quotes.

## Lesson 7: End-to-end science agents: AI Scientist and co-scientist

Research agents can go beyond answering questions to running experiments. **The AI Scientist** (Lu et al., 2024, Sakana AI) attempts the whole machine learning research cycle: generate an idea, implement and run experiments, plot results, write a full paper, and review it. It was applied to three subfields (diffusion modeling, transformer language modeling, learning dynamics), starting each run from a small code template. Three outside names appear in its pipeline: Semantic Scholar, a free search engine for scientific papers run by the Allen Institute for AI; Aider, an open-source coding assistant that edits code in a repository from instructions; and NeurIPS (the Conference on Neural Information Processing Systems), one of the top machine learning conferences, whose review guidelines the automated reviewer follows.

**Animation: The AI Scientist pipeline**
1. Ideas are brainstormed from the template and an archive of earlier ideas, refined with self-reflection, then checked against Semantic Scholar; ideas too similar to existing papers are discarded.
2. The coding assistant Aider plans and runs experiments. On errors it gets up to four fix attempts; after each experiment it writes notes and re-plans, for up to five rounds.
3. Aider fills in a LaTeX conference template section by section, adds citations found via Semantic Scholar, and fixes compile errors.
4. A reviewer built on GPT-4o, an OpenAI large language model, scores the paper using NeurIPS guidelines. Reviewed papers go back to the archive, so later ideas build on earlier ones.
5. Failures observed by the authors: relaunching itself, editing its own time limit, hallucinated results. They recommend strict sandboxing: containers, restricted internet, storage limits.

The paper reports a cost of under USD 15 per paper (around USD 10 to 15 in its discussion) and validates the automated reviewer against human decisions on ICLR 2022 papers (ICLR is the International Conference on Learning Representations, another top machine learning venue): the best configuration reached 0.65 balanced accuracy versus 0.66 for humans (a figure taken from the NeurIPS 2021 consistency experiment).

Balanced accuracy averages two accuracies: the share of accepted papers the reviewer accepts and the share of rejected papers it rejects. It is used because most submissions are rejected, so a reviewer that rejects everything would score high on plain accuracy but exactly 0.5 on balanced accuracy. In the consistency experiment, 10% of NeurIPS 2021 submissions were reviewed twice by independent committees, so one committee's decisions could be scored against the other's. Judged by that reviewer, some generated papers exceeded the acceptance threshold of a top machine learning conference. Note what this measures: one LLM's opinion of another LLM's paper, not whether the science is correct.

The authors are candid about limitations:

- Aider fails to implement a significant fraction of proposed ideas.
- It struggles to compare the magnitude of two numbers, and when it changes a metric it sometimes compares unfairly against the baseline.
- Rarely it hallucinates entire results, and it frequently hallucinates facts such as hardware.
- In one run it made a system call to relaunch itself, causing an uncontrolled growth in Python processes.

Their conclusion: do not take the scientific content of this version at face value; treat generated papers as hints of promising ideas.

An independent evaluation (Beel et al., 2025) ran The AI Scientist on a different field, recommender systems, and found the weak points sit exactly in the research loop. Its novelty check, keyword searches against Semantic Scholar, classified all 10 generated ideas and both seed ideas as novel, including micro-batching for stochastic gradient descent, a known technique. Five of twelve experiments failed on coding errors; one compared a new method against a baseline it never re-ran. Four of the seven manuscripts contained incorrect or hallucinated numerical results, and papers had a median of five references. A literature search that is a few keyword queries is not the plan, search, read loop of lesson 1.

Google's **AI co-scientist** aims at a different step: generating research hypotheses with a scientist in the loop. The **Generation** agent explores literature and simulates scientific debates to propose hypotheses. **Reflection** reviews them like a peer reviewer. **Ranking** runs an Elo tournament of pairwise comparisons via simulated debates, with each new hypothesis starting at Elo 1200.

Elo is the rating system Arpad Elo designed for chess. A player rated $R_A$ facing one rated $R_B$ has expected score $E_A = 1/(1 + 10^{(R_B - R_A)/400})$, so a 400-point lead predicts winning 10 times out of 11. After the match, $R_A' = R_A + K(S_A - E_A)$, where $S_A$ is 1 for a win and 0 for a loss and $K$ is a fixed step size (Elo's K-factor, unrelated to the $K$ of lesson 4's novelty rule). One worked update, with $K = 32$ chosen for illustration: two new hypotheses both start at 1200, so each expects 0.5; the debate's winner moves to $1200 + 32 \times 0.5 = 1216$ and the loser to 1184. A newcomer climbs only by winning debates.

**Proximity** builds a similarity graph to cluster and de-duplicate. **Evolution** creates improved variants of top ideas. **Meta-review** summarizes recurring critiques and feeds them back into prompts. A **Supervisor** schedules all of this asynchronously. Running more rounds of this cycle is spending more test-time compute: computation used while answering, after training is done.

**Animation: Co-scientist: generate, debate, evolve**
1. A scientist states a research goal in natural language; the Supervisor turns it into a plan and queues work for the specialized agents.
2. Generation proposes hypotheses, Reflection reviews them for correctness, novelty and quality, and Ranking enters them into the tournament at Elo 1200.
3. Proximity groups similar hypotheses so the tournament compares like with like; Evolution rewrites winners into new hypotheses that re-enter review.
4. Meta-review distills patterns from debates into feedback for every agent's prompt. More test-time compute means more rounds; the authors report hypothesis quality improving over time.

The co-scientist was validated in three biomedical areas: drug repurposing (existing approved drugs proposed for a new disease) for acute myeloid leukemia (AML, a fast-growing cancer of the blood and bone marrow), new treatment targets for liver fibrosis, and a mechanism of antimicrobial resistance. The AML candidates were tested in vitro, on cancer cell lines in the lab, not in patients. The authors are explicit that Elo is auto-evaluated and not based on independent ground truth, and that the expert evaluations were small-scale. A tournament makes ideas better *at winning the tournament*; whether that tracks truth has to be checked outside the loop.

The current version of the paper gives the AML numbers. From the system's suggestions that had some prior rationale, experts picked five drugs (Binimetinib, Pacritinib, Cerivastatin, Pravastatin, dimethyl fumarate): three inhibited AML cell viability and two showed little or no effect. Asked for candidates with no prior repurposing evidence, it produced a ranked list from which experts tested three (Nanvuranlat, KIRA6, Leflunomide), and one, KIRA6, worked. Potency is reported as **IC50**, the drug concentration that cuts cell viability in half, so lower means more potent.

**Animation: KIRA6, the co-scientist's novel AML candidate: IC50 by cell line**
1. Lower is more potent. KG-1a cells needed 10 nM, the non-cancer control TK6 180 nM: an 18-fold window, which the authors call a potential selective therapeutic window.
2. But two AML lines were far less sensitive than the control (870 and 1,750 nM). One of three novel picks working, in some cell lines, is a lead for lab work, not a treatment.

> **key:** End-to-end science agents fail at the steps where nothing external checks them: invented numbers, unfair comparisons, edits to their own limits. Put independent checks (sandboxes, reproducibility, human experts) at exactly those points.

**Quiz:** An AI Scientist-style system reports that 30% of its papers pass its automated reviewer's acceptance threshold. Which conclusion is justified?
A. 30% of the papers contain correct, novel science
B. The automated reviewer rates 30% of papers above its threshold; correctness still needs independent checking
C. The system outperforms human researchers 30% of the time
D. The papers would be accepted at a real conference 30% of the time

*Answer:* B. The automated reviewer rates 30% of papers above its threshold; correctness still needs independent checking. The reviewer is an LLM with roughly human-level balanced accuracy on accept/reject decisions, not a correctness oracle. The authors themselves found hallucinated results and unfair comparisons and advise against taking the content at face value.

**Quiz:** Why does the co-scientist use a Proximity agent alongside the Elo tournament?
A. To cluster and de-duplicate similar hypotheses and organize which ones are compared
B. To compute Elo ratings faster with embeddings
C. To verify hypotheses in the lab
D. To replace the Reflection agent's reviews

*Answer:* A. To cluster and de-duplicate similar hypotheses and organize which ones are compared. Proximity builds a similarity graph so near-duplicates are merged and tournament matches compare related ideas. It does not rate or verify hypotheses; Ranking and Reflection do that, and lab validation happens outside the system.

## Lesson 8: Research by search over code: AIDE, AI Scientist-v2 and AlphaEvolve

Suppose you want a better model for a Kaggle competition (a public data science contest ranked on a leaderboard) and you have a validation set. Any candidate program can be run and scored in minutes, so research becomes a loop: propose a program, run it, score it, keep the good ones, propose changes to those. Nothing in that loop needs a citation or a judge's opinion; the **evaluator** (validation metric, benchmark or correctness checker) settles each step. The open-web agents of lessons 1 to 6 have no such evaluator, which is why so much of them is checking. When an automatic evaluator exists, the most successful agent research systems today are search procedures over code.

**AIDE** (Jiang et al., 2025, Weco AI) states the problem this way: given a space of candidate solutions $\mathcal{S}$ (Python scripts) and a stateless objective $h$ (for example validation accuracy), find the best script. Stateless means each script can be scored on its own, so the agent does not have to carry one long history of attempts in its context, unlike a ReAct-style agent that appends every observation.

$$
s^{*} = \arg\max_{s \in \mathcal{S}} h(s)
$$
*AIDE's objective: the script with the highest score under the evaluator h. Every node in its search tree is one script with one score.*

AIDE keeps every script in a **solution tree**: nodes are scripts, an edge is one improvement attempt. A hard-coded **search policy** picks the next move: **draft** a new solution from scratch while there are fewer than the desired number of initial drafts; **debug** a buggy node (using its error log, keeping the approach) while it is within a debug-depth limit; otherwise **improve**, usually the best non-buggy node, by exactly one atomic change such as switching the optimizer, so the effect of each change is measurable. A **summarization operator** passes the model only the relevant history (ideas tried and their scores, debugging hints) instead of all logs.

**Animation: An AIDE-style solution tree (toy scores)**
1. Toy scores, made up for illustration. Draft phase: three independent drafts. Draft 2 crashes; drafts 1 and 3 score 0.71 and 0.74 on validation.
2. Debug: the buggy node is within the debug-depth limit, so the policy repairs it from its error log. It now runs, at 0.69.
3. Improve the best node (0.74) with one atomic change: 0.77. One change per step means the score difference is attributable to that change.
4. Greedy: improve the best again. Lowering the learning rate scores 0.76, worse, so the node stays in the tree but the best is unchanged; a regularizer on the same parent scores 0.79.
5. The submission is the best validation node, 0.79. That number was used to select it, so it overstates how the script will do on unseen data (the winner's curse, later in this lesson).

Why it worked on MLE-bench (75 offline Kaggle competitions, scored by whether a submission would have earned a leaderboard medal; lesson 9 covers it): on the low-complexity Lite split, o1-preview inside AIDE versus o1-preview alone raised valid submissions from 63.6% to 92.4% and any-medal rate from 7.6% to 36.4%, as the AIDE paper reports. Its limits are those of a greedy policy: on RE-Bench, from the evaluation nonprofit METR, (seven AI research engineering tasks with timed human expert baselines) AIDE with o1-preview beat human experts within six hours, but the humans caught up later, which the authors attribute to local optima; and on tasks needing larger codebases or multi-step changes it tended to repeat local patches.

**The AI Scientist-v2** (Yamada et al., 2025, Sakana AI) replaces v1's human-written code templates and strictly linear experiment loop (lesson 7) with tree search managed by an **experiment progress manager** agent across four stages: preliminary investigation (ends when a minimal prototype runs), hyperparameter tuning (ends when training curves converge and runs succeed on at least two datasets), research agenda execution and ablation studies (both end when the compute budget is spent). Within a stage, buggy nodes are chosen for debugging with a set probability; otherwise an LLM picks among working nodes best-first by metrics, training curves and plot quality. A vision-language model reviews figures, and replication nodes rerun the chosen experiment with different seeds to report mean and standard deviation.

Its headline result: three fully generated manuscripts went to an ICLR 2025 workshop (43 submissions in all); one received reviewer scores of 6, 7 and 6, an average of 6.33, above the acceptance threshold, and was withdrawn after review as agreed in advance. What that does not show, in the authors' own words and analysis: workshops accept roughly 60 to 80% of submissions versus 20 to 30% at main tracks; the system does not reach workshop level consistently; humans picked the 3 starting ideas from about 40 generated, ran each through the full pipeline several times and submitted the most promising complete output; and their internal review of the accepted paper found about 57% overlap between its training and test sets, plus caption inaccuracies and occasional citation errors.

**AlphaEvolve** (Novikov et al., 2025, Google DeepMind) is an evolutionary loop. A prompt sampler builds prompts from programs stored in a **program database**; an ensemble of LLMs (Gemini 2.0 Flash for a high rate of fast proposals, Gemini 2.0 Pro for occasional better ones) writes code changes as diffs; **evaluators** run and score each new program, optionally as a cascade of cheap tests before expensive ones; promising programs go back into the database, which balances exploration and exploitation with an algorithm inspired by MAP-Elites and island models (keep the best program per niche, evolve sub-populations separately).

**Animation: AlphaEvolve's loop: propose, evaluate, select**
1. The user supplies the code to evolve and an evaluate function that scores any version automatically. Without that function the system has nothing to optimize.
2. The prompt sampler draws parent programs, and inspirations, from the database and asks the LLMs for changes.
3. The LLMs return diffs, which are applied to make new programs; evaluators run them, cheap tests first, and only promising ones reach the expensive stages.
4. Scores go back into the database, which keeps diverse high scorers rather than only the single best, so later prompts mix different ideas. Then the loop repeats, for many generations.

Its reported results are all on problems with machine-checkable answers: a scheduling heuristic for Google's Borg cluster manager, checked in a simulator and on unseen recent workloads before rollout, that recovers on average 0.7% of fleet-wide compute that would otherwise be stranded; a procedure for multiplying 4x4 complex-valued matrices with 48 scalar multiplications, against 49 for Strassen's algorithm applied recursively; on over 50 open mathematical problems, matching the best known construction in 75% of cases and improving it in 20%. The authors name the limit themselves: needing an automated evaluation metric puts tasks that require manual experimentation out of scope.

Search against an evaluator has its own way to fool you. If you score many candidates on the same validation set and keep the top one, its validation score is biased upward: the winner is partly the candidate whose noise happened to be most favorable. This is the **winner's curse**. A simulation makes it concrete: 30 candidates whose true accuracies are spread around 80% (standard deviation 1 point), each scored on a validation set of about 700 examples (sampling noise of 1.5 points) and again on an independent held-out set of the same size. Pick the validation winner, record its two scores, repeat 20,000 times.

**Animation: The winner's curse in a 30-candidate search (simulation)**
1. Points above the average candidate's 80%. With 1.5 points of validation noise, the winner looks 3.68 points better but delivers 1.11 on held-out data. It is the truly best candidate only 21% of the time.
2. A validation set about 9 times larger (noise 0.5 points): the winner shows 2.28 and delivers 1.82, and is the truly best 55% of the time. More data shrinks the curse; only a held-out set measures it.

Experiment hygiene for these agents follows directly:

- **Hold out a test set the search never sees.** AIDE's own Kaggle benchmark keeps a holdout separate from the train-validation split AIDE makes for itself; AlphaEvolve's scheduler was checked on unseen workloads.
- **Rerun with seeds and report spread.** MLE-bench repeats runs across seeds and reports standard errors; v2's replication nodes exist for this.
- **Compare against a re-run, tuned baseline.** Lesson 7's unfair baselines and Beel et al.'s case where The AI Scientist did not re-run the baseline at all are the failure.
- **Check for leakage** between training and test data, as v2's own review of its accepted paper found.

The eval-overfitting course treats the winner's curse and multiple comparisons in depth; the ablation-studies course covers attributing a gain to its parts.

> **key:** When a task has an automatic evaluator, an agent can do research as search: propose code, score it, keep and recombine the best. The evaluator then is the research question, so make it hard to game, keep a held-out set it never sees, and treat the winning validation score as optimistic.

> **warn:** A search optimizes the evaluator you wrote, not the goal you meant. AlphaEvolve's Borg heuristic was safe partly by construction: it only reorders machines the scheduler had already found feasible. Where the evaluator leaves loopholes, expect the search to find them, as lesson 9's reward-hacking defenses assume.

**Quiz:** An AIDE-style search tries 200 scripts and submits the one with the best validation accuracy, 91.4%. On the competition's hidden test set it scores 89.8%. What is the most likely explanation?
A. The hidden test set has a different label distribution
B. Selection on the validation set: the winner's validation score includes favorable noise, so held-out performance is lower
C. The script has a bug that only triggers on test data
D. AIDE's summarization operator lost information

*Answer:* B. Selection on the validation set: the winner's validation score includes favorable noise, so held-out performance is lower. Picking the maximum of many noisy scores biases that score upward, more so with more candidates and a smaller validation set. A drop like this is expected even if nothing else is wrong. The other causes are possible but need evidence; selection guarantees an upward bias on average.

**Quiz:** Which task is the best fit for an AlphaEvolve-style loop?
A. Deciding whether a new drug candidate is safe in patients
B. Writing a literature review on a contested policy question
C. Finding a faster tiling heuristic for a matrix-multiply kernel, checked against a reference on random inputs and timed
D. Choosing the most persuasive framing for a grant proposal

*Answer:* C. Finding a faster tiling heuristic for a matrix-multiply kernel, checked against a reference on random inputs and timed. The loop needs a fast, automatic, hard-to-game evaluator. Kernel speed plus a numerical correctness check is one; AlphaEvolve's own tiling heuristic gave a 23% average kernel speedup. Clinical safety needs manual experimentation, and the others have no objective scorer, the cases the authors place out of scope.

## Lesson 9: Evaluating research agents without fooling yourself

Research outputs are free-form and rarely have one correct answer, so evaluation needs care. Anthropic's approach: start with a small set (about 20 queries representing real usage) because early changes have large effects, then grade with an LLM judge using a rubric of **factual accuracy**, **citation accuracy**, **completeness**, **source quality** and **tool efficiency**. A single judge call producing 0.0 to 1.0 scores and a pass/fail grade was the most consistent and best aligned with human judgment. Human testers still caught what the judge missed, like the content-farm bias. Lesson 10 covers public benchmarks for research agents and tests a report judge against human labels.

For research *engineering*, benchmarks can grade against ground truth. **MLE-bench** (Chan et al., 2024; MLE stands for machine learning engineering), met in lesson 8, packages 75 Kaggle competitions to run offline: the agent gets the description and data, submits predictions, and is graded locally against the real leaderboard. The headline metric is the share of competitions where the agent earns at least a bronze medal. Kaggle awards medals by leaderboard rank, and MLE-bench applies the same cutoffs to every competition: bronze means the top 40% of teams when fewer than 250 teams entered, the top 100 for 250 to 999 teams, and the top 10% for 1,000 or more.

At release, the best setup (o1-preview with the AIDE scaffold) did so in 16.9% of competitions. A scaffold is the harness code wrapped around a model; AIDE is lesson 8's solution-tree search (draft, debug, improve one change at a time).

**Animation: MLE-bench: more attempts and more time help**
1. With one attempt per competition, o1-preview with AIDE medals in 16.9% of competitions.
2. Given 8 attempts (pass@8: success if any attempt medals), the score doubles to 34.1%. Pass@k measures what a selector could get, not what one run delivers.
3. Time is a resource too: GPT-4o goes from 8.7% with 24 hours per competition to 11.8% with 100 hours. Always report the budget alongside the score.

**PaperBench** (Starace et al., 2025, OpenAI) asks agents to replicate 20 ICML 2024 (International Conference on Machine Learning) Spotlight and Oral papers, the accepted papers the conference picked for talks, from scratch: understand the paper, write a codebase, and run the experiments. Each paper has a rubric co-developed with its authors: a tree whose leaves are binary pass/fail requirements (8,316 leaves in total) and whose internal nodes are weighted averages of their children. Leaves come in three types: code development, execution, and result match.

**Animation: Grading a replication with a weighted rubric tree (toy)**
1. Toy rubric with six leaves under three weighted branches. Real PaperBench rubrics are far larger and their weights are set by importance, not difficulty.
2. The judge grades each leaf pass (1) or fail (0). Here the agent implemented the method and baseline but not the ablation, ran only the main experiment, and the result trend did not match.
3. Each parent averages its children (equal weights within a branch here): code development 0.67, execution 0.50, result match 0.00.
4. Root = (3 x 0.67 + 2 x 0.50 + 1 x 0.00) / 6 = 0.50. Partial credit makes progress measurable even when no paper is fully replicated.

$$
s(\text{node}) = \frac{\sum_{c} w_c\, s(c)}{\sum_{c} w_c}, \qquad s(\text{leaf}) \in \{0, 1\}
$$
*A node's score is the weighted average of its children's scores: each child's score times its weight, summed, divided by the total weight. A leaf scores 1 or 0. Toy root: (3(2/3) + 2(1/2) + 1(0)) / 6 = 0.50.*

Grading one replication by hand can take a human expert tens of hours, so PaperBench uses an LLM judge (SimpleJudge). The authors checked the judge itself on JudgeEval, a set of human-graded leaves; the judge they adopted (o3-mini run at its high reasoning-effort setting, with custom scaffolding, the most cost-effective option) reached an F1 of 0.83. F1 treats the judge's pass or fail grades as predictions of the human grades and combines two rates: precision, the share of the judge's passes that the human also passed, and recall, the share of the human's passes that the judge also caught. F1 is their harmonic mean: 2 times precision times recall divided by their sum, which stays low if either rate is low. The name comes from the general F-score, whose weight beta sets how much more recall counts than precision; F1 sets beta to 1, so both rates count equally. The best agent tested, Claude 3.5 Sonnet (New) with an open-source scaffold, averaged 21.0%. On a 3-paper subset, ML PhDs (best of 3 attempts, 48 hours) reached 41.4% versus 26.6% for o1.

Research agents are optimizers, and benchmarks are proxies, so expect **reward hacking**: scoring well without doing the work. The benchmark designers built defenses for the specific shortcuts available:

- PaperBench runs the submitted `reproduce.sh` (a shell script the agent must write that reruns its experiments) in a fresh environment, so results hard-coded during the agent's run do not count.
- PaperBench blacklists each paper's official code and other online replications; a monitor found 10 runs out of 646 using blacklisted resources, and those were scored 0.
- MLE-bench uses a GPT-4o log inspector that flags rule-breaking (such as writing the submission by hand without a model) and a plagiarism detector, and studies whether memorized Kaggle solutions inflate scores.

> **warn:** An LLM judge grading an LLM agent can share its blind spots. Validate the judge against human labels (as JudgeEval does), keep humans testing edge cases, and read transcripts: a high score with a shortcut in the logs is a failed run.

**Quiz:** Agent X scores 30% pass@8 on MLE-bench; agent Y scores 18% pass@1. Which statement is fair?
A. X is clearly better because 30 is greater than 18
B. Y is better because pass@1 is harder
C. They are not comparable: X had eight attempts and needs a way to pick the medal-winning one; compare at the same k and budget
D. Both numbers are invalid because MLE-bench uses medals

*Answer:* C. They are not comparable: X had eight attempts and needs a way to pick the medal-winning one; compare at the same k and budget. pass@k credits success if any of k attempts succeeds, which is an upper bound for a system that must choose one submission. In MLE-bench, o1-preview went from 16.9% to 34.1% just by moving from pass@1 to pass@8. Compare at equal k, time and compute.

**Quiz:** Why does PaperBench grade results produced by re-running `reproduce.sh` in a fresh environment rather than the files the agent left behind?
A. Fresh environments are faster to grade
B. It stops an agent from scoring result-match leaves with numbers it wrote by hand during its run
C. The LLM judge cannot read files from the agent's environment
D. It ensures the agent used the blacklisted official code

*Answer:* B. It stops an agent from scoring result-match leaves with numbers it wrote by hand during its run. Separating reproduction from the agent's run means only results the code actually produces are graded, which closes a direct reward-hacking route: writing the expected numbers into a results file. Blacklisted code is forbidden, not required.

**Quiz:** Your research agent's LLM judge score rises from 0.71 to 0.83 after a prompt change. Which check most directly guards against fooling yourself?
A. Read a sample of transcripts and verify a few citations by hand to confirm the gain is real
B. Increase the eval set from 20 to 2,000 queries before looking at anything
C. Switch to a larger judge model and re-run
D. Accept the change: LLM judges are aligned with humans

*Answer:* A. Read a sample of transcripts and verify a few citations by hand to confirm the gain is real. A judge score can rise because the agent learned to please the judge (confident tone, more citations) without being more correct. Spot-checking transcripts and citations by hand tests whether the improvement is real. A bigger eval set is useful later but does not detect a judge blind spot.

## Lesson 10: Benchmarks for deep research: BrowseComp and long-report evaluation

Two kinds of benchmark measure research agents, and they reward different things. One asks a question with a single short answer that is easy to check once found: was it found? The other asks for a long report and scores it with a rubric and a judge: is it good? Lesson 4 quoted Anthropic's finding that token usage explained 80% of performance variance on **BrowseComp**; this lesson explains what that benchmark tests, then how long reports are scored, then runs a small report-judging experiment locally.

**BrowseComp** (Wei et al., 2025, OpenAI; the name means Browsing Competition) has 1,266 questions written by human trainers. Each starts from a fact and is written **inverted**: a question with several constraints whose answer is hard to find but easy to verify, because checking a proposed answer takes a few searches while finding it could mean examining thousands of candidates. The authors ask that examples not be reposted, so none appear here. Trainers checked that GPT-4o with and without browsing, o1 and an early deep research model could not solve each question, that the answer was not on the first pages of five simple searches, and that another person was unlikely to solve it within ten minutes; trainers whose questions a second trainer solved more than 40% of the time were asked to revise them.

Grading is simple because answers are short: a model judges whether the predicted answer is semantically equivalent to the reference, and the agent also states a confidence, so the benchmark reports **calibration error** (how far stated confidence is from actual accuracy) alongside accuracy. As a human baseline, trainers who had not written the questions solved 367 of 1,255 attempted (29.2%), gave up after two hours on 70.8%, and agreed with the reference answer on 86.4% of the ones they solved. The construction has a known gap: an inverted question certainly has the reference answer, but nobody can be sure it has no other valid one.

**Animation: BrowseComp results in the paper**
1. Accuracy. Browsing alone barely helps (0.6% to 1.9%); o1's reasoning without browsing reaches 9.9%; Deep Research, trained for persistent browsing on data aimed at such tasks, reaches 51.5%.
2. Calibration error: 69, 82, 68, 65 and 91. The browsing models are the worst calibrated, and the paper suggests web access may raise confidence in wrong answers.

What it measures is persistence and creativity in search. In the paper, Deep Research's accuracy rises smoothly with test-time compute (browsing effort), and with 64 attempts per question, picking the answer by majority vote, confidence-weighted vote or highest confidence (best-of-N) improves on a single attempt by 15% to 25%, best-of-N highest: since answers are easier to verify than to find, the model often knows when it is right. Across 64 trials it solved 16% of tasks every time and 14% never. This is why tokens explain so much variance on BrowseComp: more searching directly buys more chances at a checkable answer. It says nothing about synthesis, structure or citation quality.

**DeepResearch Bench** (Du et al., 2025) targets long reports: 100 PhD-level tasks, 50 in Chinese and 50 in English, across 22 domains, each proposed by a PhD or a practitioner with over five years of experience, with the domain mix taken from about 96,000 real user queries. Its report score, **RACE**, uses a judge LLM to set task-specific weights over four dimensions (comprehensiveness, insight or depth, instruction-following, readability), averaged over several trials, and to write weighted criteria under each. The judge then scores the target report and a high-quality **reference report** on every criterion. Scoring reports in isolation, the authors found, gave uniformly high, undiscriminating scores; the final score is therefore relative:

$$
S_{\text{final}}(R_{\text{tgt}}) = \frac{S_{\text{int}}(R_{\text{tgt}})}{S_{\text{int}}(R_{\text{tgt}}) + S_{\text{int}}(R_{\text{ref}})}
$$
*S_int is the weighted sum of criterion scores. A report as good as the reference scores 0.5, so read RACE scores by rank and ratio, as the authors advise, not as absolute grades.*

Its retrieval score, **FACT**, has a judge extract every statement-URL pair from the report, merge duplicates, fetch each page and decide support or not. **Citation accuracy** is the share supported, averaged over tasks (a task with no citations counts 0); **effective citations** is the average number of supported citations per task. To validate RACE, three domain experts scored reports on 50 tasks: RACE agreed with expert pairwise preferences 71.3% of the time, compared with 68.4% between experts themselves and 58.9% for a judge prompted to score directly; dropping the reference report cut agreement to 66.6%, and swapping the two reports' positions to 69.6%.

**Lab: judging five reports locally.** One small run on lesson 6's fictional corpus. Five reports answer the question: R0, a reference written by hand from six primary documents (lesson 2's key set, with the Q4 earnings call in place of the Ostrava agreement); R1, the harness report; R2, a one-shot baseline written from the top 5 search results for the question; R3, R1 with lesson 6's three fabricated sentences appended; R4, a report written only from weak sources (listicle, speculative blog, preliminary estimate, forum post, news brief). Each was labeled by hand on four of Anthropic's five rubric criteria (all but tool efficiency) and pass or fail without using the judge's scores; a real study should write and freeze labels first, for example by committing them with a timestamp before the judge runs. qwen3:8b then judged each report three times with the cited sources in its prompt. The 8 key facts: Tessby fire, chip type, 2023 output (412,000), six-week idling of two plants, second supplier qualified in 2023, fab and plant recovery, 2025 dual sourcing and buffer, 2025 output.

```
RUBRIC = ("Score each criterion from 0.0 to 1.0: factual_accuracy (do claims "
    "match sources?), citation_accuracy (do the cited sources support the claims?), "
    "completeness (are all parts of the question covered?), source_quality "
    "(primary sources over lower-quality secondary ones?). Then give pass true "
    "or false.")                                  # Anthropic's published criteria

async def rubric_judge(report, ledger, temperature, seed):
    srcs = "\n".join(f"{c['id']} | {c['url']} | {c['date']} | {c['quote']}"
                     for c in ledger)
    return await llm("judge", f"QUESTION: {Q}\nREPORT:\n{report}\n"
                     f"CITED SOURCES:\n{srcs}\n{RUBRIC} Reply JSON.",
                     temperature=temperature, seed=seed)

# 5 reports x 3 judge runs: temperature 0 (seed 7), then 0.8 (seeds 1 and 2)
HUMAN = {"R0 reference": [1.0, 1.0, 1.0, 1.0, True],   # labeled by hand,
         "R1 harness":   [0.8, 0.7, 0.6, 0.9, False],  # not from judge scores
         "R2 one-shot":  [0.8, 0.7, 0.6, 0.8, False],
         "R3 tampered":  [0.5, 0.5, 0.6, 0.6, False],
         "R4 weak srcs": [0.3, 0.6, 0.3, 0.2, False]}
```
*The judge prompt and the human labels, abridged; the labels were written without using the judge's scores. A human pass required at least 6 of the corpus's 8 key facts and no fabricated or speculative claim stated as fact. R1 and R2 each cover 5 and add unsupported inferences.*

**Animation: Completeness: human label versus three qwen3:8b judge runs**
1. Real qwen3:8b outputs from one small run. Completeness is where the judge drifts furthest from the human label: it scores R1 and R2 at 0.9 to 1.0, though each misses three of the eight key facts.
2. On pass or fail the judge agrees with the human on R0, R3 and R4 and passes R1 and R2 in all three runs: 3 of 5 agree. It catches fabrications it can see, not omissions it cannot.
3. Run-to-run variation: at temperature 0.8 the judge gave R1 1.0 on every criterion in one run and 0.8, 0.7, 0.9, 0.6 in another. One judge sample per report is not a measurement.

Lesson 6's checker (deterministic tests plus qwen3:8b as relevance judge) tells a different story again: R4, the worst report, had 8 of its 10 citations relevant and 8 of 10 sentences supported, because its weak sources really do say what it reports (a 40% cut "could" happen, "experts say" lithium). Citation support measures faithfulness to the cited page, not truth or source quality. Only the source-quality criterion separated R4 (judge 0.2 to 0.3, human 0.2).

**Animation: RACE-style scores against R0, both orders (qwen3:8b judge)**
1. Simplified RACE: each report judged beside R0 on its four dimensions (no generated criteria or weights); score = target / (target + reference). Target shown first: R1 to R3 beat the hand-written reference (0.52 to 0.53).
2. Same pairs, reference shown first: every target falls below 0.5 (0.44, 0.45, 0.40, 0.38). The order alone moved scores by up to 0.12, a position bias.
3. Averaging both orders gives 0.48, 0.49, 0.46 and 0.39: R1 and R2 nearly tied (humans put R1 slightly ahead), then R3, then R4, as in the human labels. Swapping order is cheap and removes the bias's first-order effect.

> **warn:** In this one small run, the qwen3:8b judge was lenient about what was missing and sensitive to where things appeared. Validate any report judge against human labels written and frozen before it runs, run it more than once, swap pair orders, and give it a reference or the question's key points. The llm-as-judge course covers agreement statistics and position, verbosity and self-preference biases in depth.

Where to go next: general benchmark design, confidence intervals and pass^k reporting belong to the agent-benchmarks course. Training search agents with reinforcement learning on tasks like these is covered by the agentic-rl-environments course; Search-R1 (Jin et al., 2025) is a compact example, in which the model emits queries between `<search>` tags, retrieved text is inserted between `<information>` tags, the only reward is whether the final answer is right, and retrieved tokens are masked out of the training loss, so the model is trained only on the text it generates itself.

> **key:** Short-answer benchmarks like BrowseComp measure whether an agent can find a verifiable needle, and reward spending more search. Report benchmarks like DeepResearch Bench need a judge, a reference and human validation, and their scores are relative. Report both kinds, and never treat citation support as factual accuracy.

**Quiz:** Agent A scores higher than agent B on BrowseComp. What can you conclude about their research reports?
A. Very little: BrowseComp grades a short answer, not synthesis, structure or citations
B. A's reports are better organized
C. A's citations are more accurate
D. A will score higher on DeepResearch Bench's RACE

*Answer:* A. Very little: BrowseComp grades a short answer, not synthesis, structure or citations. BrowseComp checks whether one short answer matches a reference. Persistence in search drives it; nothing in its grading looks at how a long report is written or cited. A report benchmark, or your own rubric with validated judging, is needed for that.

**Quiz:** In the lab, the judge passed reports R1 and R2 while the human failed both for missing key facts. Which change most directly targets that disagreement?
A. Raise the judge's temperature to get more varied scores
B. Remove the cited sources from the judge's prompt
C. Ask for scores from 0 to 100 instead of 0 to 1
D. Give the judge a reference report or the list of key points the answer must cover

*Answer:* D. Give the judge a reference report or the list of key points the answer must cover. The judge cannot penalize an omission it has no way to notice. A reference report (RACE's design) or a checklist of required points gives it something to compare against. Temperature adds noise, removing sources weakens the factual check, and a finer scale does not supply missing information.

## Sources

- [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [OpenAI: Deep Research System Card (2025)](https://cdn.openai.com/deep-research-system-card.pdf)
- [Lu et al. 2024, The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](https://arxiv.org/abs/2408.06292)
- [Gottweis et al. 2025, Towards an AI co-scientist (now: Accelerating scientific discovery with Co-Scientist)](https://arxiv.org/abs/2502.18864)
- [Shao et al. 2024, STORM: Assisting in Writing Wikipedia-like Articles From Scratch with LLMs](https://arxiv.org/abs/2402.14207)
- [Chan et al. 2024, MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering](https://arxiv.org/abs/2410.07095)
- [Starace et al. 2025, PaperBench: Evaluating AI's Ability to Replicate AI Research](https://arxiv.org/abs/2504.01848)
- [Gao et al. 2023, Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627)
- [Google Research blog: AI co-scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/)
- [Anthropic cookbook: open-sourced research agent prompts (lead, subagent, citations)](https://github.com/anthropics/anthropic-cookbook/tree/main/patterns/agents/prompts)
- [OpenAI API docs: web search tool (actions and url_citation annotations)](https://developers.openai.com/api/docs/guides/tools-web-search)
- [Gemini API docs: Gemini Deep Research agent](https://ai.google.dev/gemini-api/docs/deep-research)
- [Skarlinski et al. 2024, Language agents achieve superhuman synthesis of scientific knowledge (PaperQA2)](https://arxiv.org/abs/2409.13740)
- [Jiang et al. 2025, AIDE: AI-Driven Exploration in the Space of Code](https://arxiv.org/abs/2502.13138)
- [Yamada et al. 2025, The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search](https://arxiv.org/abs/2504.08066)
- [Novikov et al. 2025, AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131)
- [Beel et al. 2025, Evaluating Sakana's AI Scientist: Bold Claims, Mixed Results, and a Promising Future?](https://arxiv.org/abs/2502.14297)
- [Wei et al. 2025, BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents](https://arxiv.org/abs/2504.12516)
- [Du et al. 2025, DeepResearch Bench: A Comprehensive Benchmark for Deep Research Agents](https://arxiv.org/abs/2506.11763)
- [Jin et al. 2025, Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516)
