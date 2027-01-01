# Autonomous research agents: plan, search, verify, evaluate

How research agents plan, search, read and synthesize. Why orchestrators send work to subagents in parallel, and what that costs. How to check citations, build a small harness, search over code, and evaluate the results.

Applied AI · Advanced · 10 lessons · about 145 minutes · https://devdump.katkode.com/courses/autonomous-research-agents

Why it matters: Research agents are long-running harnesses that must verify their own results.

Prerequisites: [Agent harnesses: the loop, tools, context and control around an LLM](https://devdump.katkode.com/courses/agent-harness.md), [Agent verification: checking an agent's work before you trust it](https://devdump.katkode.com/courses/agent-verification.md)

## What you will learn

- Explain why research needs a plan, search, read, synthesize loop instead of one retrieval
- Write broad queries first and then narrow them, extract quoted evidence, judge source quality and record conflicts
- Design an orchestrator that gives subagents bounded tasks, and compute how fan-out changes wall time and token use
- Set budgets and a novelty stopping rule that leave room for synthesis and verification
- Check citations for fabrication, misquotes and unsupported multi-source claims, and compute citation precision
- Build a small multi-agent research harness with a claim ledger, budgets and a citation pass
- Explain evaluator-driven research (AIDE, AI Scientist-v2, AlphaEvolve) and guard against the winner's curse
- Interpret MLE-bench, PaperBench, BrowseComp and DeepResearch Bench, and check a report judge against human ratings

## Lesson 1: Why research needs a loop, not one retrieval

In the agent harness course, an agent was an LLM called in a loop. The model emits a tool call, the harness runs the tool, and the harness appends the result to the context. The loop repeats until the model answers.

The context is everything the model reads on each call. We measure the context in tokens: the chunks of text that a model reads and writes. A token is on average about three quarters of an English word. Providers bill usage in tokens.

In the agent verification course, you checked an agent's output against something external. A **research agent** is the same loop pointed at an open question. The agent must find, read and assemble the answer from many sources. An example question: "what caused the 2021 auto chip shortage, how did automakers respond, and what changed by 2025?"

The naive approach is one retrieval: embed the question, fetch the top 10 passages, and write an answer. To embed text is to turn it into a vector of numbers with an embedding model. Training teaches the model to give texts with similar meaning nearby vectors. Retrieval then returns the stored passages whose vectors lie closest to the question's vector.

One retrieval fails on research questions, because you cannot know the right searches in advance. The second search depends on what the first search found: a name, a date, a technical term. Anthropic's write-up of their Research feature states the problem directly. Research is open-ended, and the path depends on intermediate findings. In their words, "a linear, one-shot pipeline cannot handle these tasks".

**Animation: The plan, search, read, synthesize loop**
1. The agent starts by planning: it splits the question into sub-questions (causes, automaker responses, supply chain changes) instead of firing one query.
2. Search returns snippets and links, not answers. Broad queries first: Anthropic found agents default to overly long, specific queries that return few results.
3. Reading is where tokens go: whole pages and PDFs enter the context. Each useful fact is written down together with the URL and passage it came from.
4. The loop closes here. Notes reveal a gap (a supplier name, a date), so the next query is refined using what was just learned. This is why one-shot retrieval fails.
5. Only when the stopping test passes does the agent write the report, citing the notes. Simplified: real systems also check citations after writing (lesson 5).

We use four verbs in this course:

- **Plan**: split the question into sub-questions and decide how much effort each one deserves.
- **Search**: send queries to a search tool and get back ranked links and snippets.
- **Read**: open the promising results and extract facts, and tie each fact to its source.
- **Synthesize**: merge the notes, find gaps and contradictions, then either loop again or write the answer.

The loop's exit condition ("enough to answer?") is a judgment that the model makes. For this reason, stopping gets its own lesson (lesson 4). Search and read decide what the agent ever learns. Lesson 2 covers how to search and read well.

OpenAI's **deep research** is a production example. A system card is the document that a lab publishes with a model. The system card describes what the model can do, how the lab tested it, and its safety risks.

The deep research system card describes deep research as an agentic capability that does multi-step research on the internet. An early version of o3, optimized for web browsing, powers deep research. o3 is OpenAI's reasoning model, which works through a problem step by step before it answers. Deep research searches, clicks, scrolls, reads files and can run Python in a sandbox. It changes direction as it learns, and it produces reports with citations.

OpenAI trained deep research with reinforcement learning on browsing tasks. A chain-of-thought grader model graded its results against ground-truth answers or rubrics.

Reinforcement learning means that the model attempts a task, and its result gets a score. Then training updates the model so that high-scoring behavior becomes more likely. A chain-of-thought grader is a model that reasons step by step in writing before it decides the score.

**STORM** (Shao et al., 2024) shows the loop applied to long-form writing. The name stands for Synthesis of Topic Outlines through Retrieval and Multi-perspective Question Asking. Before STORM writes a Wikipedia-style article, it takes three steps:

1. It discovers diverse perspectives by looking at articles on similar topics.
2. It simulates conversations. In each one, a writer with one perspective asks questions, and a topic expert answers from retrieved internet sources.
3. It builds an outline from what it collected.

STORM's design rests on two hypotheses. First, diverse perspectives lead to varied questions. Second, in-depth questions require iterative research. Follow-up questions come from earlier answers, which is the loop again.

The authors compared STORM with an outline-driven retrieval baseline. The baseline drafts an outline, then searches with each section title and writes the article section by section.

More STORM articles were judged organized: a 25% absolute increase. Absolute means 25 percentage points more articles, not 25% more than the baseline. More STORM articles were also judged broad in coverage (10%).

> **key:** A research agent is not a bigger retrieval call. It is a harness loop, and its next query depends on what the last read revealed. Its output is a set of claims, and each claim is tied to a source.

**Quiz:** A team builds a research assistant. It embeds the question, retrieves the top 20 passages once, and writes a report. It does well on "What is X?" questions and badly on "Compare how three companies responded to X". What is the most likely cause?
A. The embedding model is too small to represent comparison questions
B. The needed queries depend on facts found along the way (company names, events), and a single fixed retrieval cannot follow up
C. 20 passages exceed the context window
D. Comparison questions require a fine-tuned model

*Answer:* B. The needed queries depend on facts found along the way (company names, events), and a single fixed retrieval cannot follow up. A comparison needs several steps. First find the entities, then search each one, then search for whatever each search surfaces. A one-shot pipeline commits to its queries before it has learned anything. Context size and model size are not the bottleneck here.

**Quiz:** What does STORM's simulated conversation step add compared with asking the LLM to list questions about the topic once?
A. It removes the need for a search engine
B. It guarantees every sentence is cited
C. Follow-up questions are generated from answers grounded in retrieved sources, so research goes deeper iteratively
D. It lets the model skip outline creation

*Answer:* C. Follow-up questions are generated from answers grounded in retrieved sources, so research goes deeper iteratively. STORM's second hypothesis is that in-depth questions require iterative research. Answers grounded in sources raise follow-up questions. STORM still uses search and still builds an outline. The authors also found that citation problems remained.

## Lesson 2: Search and reading as tools: queries, extraction and source quality

Ask an agent why an automaker cut production. The first thing the agent gets back is not an answer but a list. The list holds a few links, each with a title, a date and a one-line snippet. That list comes from a **search tool**. A **fetch tool** (also called read or open) takes one URL and returns the page's text, often thousands of tokens.

Anthropic's research subagent prompt describes the core loop in exactly these terms. A subagent is a helper agent that a lead agent starts for one part of the task. Lesson 3 covers subagents. The agent runs queries with web_search, which returns snippets. Then it calls web_fetch on the most promising URLs to get the complete page. A snippet is too thin to quote or to judge.

Production tools use the same split. OpenAI's web search tool reports each step as one of three actions:

- **search**: run a query.
- **open_page**: open a result.
- **find_in_page**: search inside a page that is already open.

The tool returns each citation as a `url_citation` annotation. The annotation holds the URL, the title and the character range of the answer that the citation supports. Gemini's Deep Research agent has `google_search` and `url_context` (read a page) enabled by default.

A search API returns results as data that the harness can log, deduplicate and filter. A browser, as in OpenAI's deep research, can also click, scroll and read files. The cost is more steps per page.

**Query strategy** decides what the agent ever gets to read. Anthropic found that agents "often default to overly long, specific queries that return few results". Anthropic fixed the problem with a prompt: start with short, broad queries, look at what is available, then narrow. Their open-sourced subagent prompt asks for queries under 5 words. The prompt asks the agent to broaden slightly when results are few, and to narrow when results are abundant.

A specific query has a second cost: it can only find what you already knew to ask for. If the query carries a wrong assumption, the search engine will readily return pages that share the assumption.

**Animation: Three query sequences over a toy corpus (top 3 results each)**
1. A toy: BM25 search over 20 fictional documents about the automaker Halden Motors (lesson 6 builds on it); six primary documents answer the question. One long query, the whole question, finds 1 of them and ranks a content farm (junk pages made to rank) second.
2. Broad first. Halden production 2023 returns Korvane's fire statement and two syndicated copies, teaching two terms; Tessby fab fire then finds the fab's restart notice. Copies take up result slots.
3. Narrow with what was learned: Halden second supplier finds the earnings call, Halden 2025 chips the 2025 report and the supplier contract. 5 of the 6 key documents after four short queries.
4. Queries built on a wrong guess (Halden lithium shortage, then lithium shortage car makers) rank the content farm, the only page making that claim, first both times. 1 of 6 key documents. Real engines rank differently.

**Reading budget.** A fetched page is the most expensive thing an agent touches. Lesson 4 shows why: the model re-reads every token of the context on every later call. So read a page once, in a separate call, and keep only an **extract**. An extract is the relevant passage copied word for word, plus its URL and retrieval date.

Take lesson 4's toy numbers: prompt $S = 1{,}500$, page $r = 1{,}700$, 15 steps. Appending whole pages costs 228,000 input tokens. Instead, an extraction call can read each page once (a 300-token prompt plus the page). Then only a 150-token extract enters the main context, and the total is:

$$
\underbrace{16 \times 1500 + 150 \cdot \tfrac{15 \cdot 16}{2}}_{\text{main context: }42{,}000} + \underbrace{15 \times (300 + 1700)}_{\text{extraction calls: }30{,}000} = 72{,}000
$$
*Same toy assumptions as lesson 4 (made up, not measured). The agent reads each page once and carries only the extract. That change cuts input tokens from 228,000 to 72,000, 68% less, without reading fewer pages.*

PaperQA2 (Skarlinski et al., 2024), an agent for scientific literature, is built around the extraction step. Its Gather Evidence tool first ranks paper chunks by embedding similarity. Then an LLM writes a short summary of each chunk in the context of the question, with a relevance score. The authors call this method RCS (reranking and contextual summarization). Only the top summaries reach the answer prompt, so PaperQA2 can examine much more text per question.

Two of PaperQA2's ablations matter here. (An ablation is an experiment that removes or changes one part to measure how much that part contributes.)

- A non-agentic version with a fixed search, gather, answer sequence was significantly less accurate. The authors attribute the difference to the agent returning to change its keyword searches.
- When smaller models wrote the summaries, accuracy fell below the accuracy with no summaries at all.

Extraction is only as good as the reader doing it.

**Source quality.** Prefer **primary sources** over **secondary** ones. A primary source is the person or document that produced the fact: a company's own filing, an official statement, the paper that ran the experiment. A secondary source repeats the fact. Anthropic's subagent prompt lists warning signs worth copying:

- news aggregators rather than original sources
- false authority
- passive voice with nameless sources
- general qualifiers without specifics
- unconfirmed reports
- marketing or spin language
- cherry-picked data

The prompt also asks agents to flag speculation ("could", "may", future tense, financial projections). Agents must not report speculation as something that happened. Dates matter too: the final figure supersedes a preliminary estimate.

**Syndication.** One press release copied onto ten sites is one source, not ten. A cheap test is word-set overlap, the **Jaccard similarity**. Jaccard similarity is the number of distinct words that two texts share, divided by the number of distinct words in either text.

In the toy corpus, the three aggregator copies of Korvane's fire statement score 1.0, 1.0 and 0.87 against the original. Korvane's separate restart notice scores 0.23. A harness can treat any page above 0.8 as a copy of a page already read. Then copies do not count as corroboration.

**Conflicting sources.** In the toy corpus, a December 2023 trade weekly says preliminary estimates put Halden's 2023 output at about 390,000 vehicles. Halden's annual report, published two months later, says 412,000. Anthropic's prompt gives a rule for this case:

- Record both claims with their sources.
- Prefer the primary source, the more recent one, and the one consistent with other facts.
- When the conflict cannot be resolved, pass both claims up to the lead agent. Do not choose silently.

In the report, state the disagreement: "a preliminary trade estimate of 390,000 was later superseded by the company's figure of 412,000".

> **key:** Search returns leads, not facts. Follow these rules:
> 
> - Start broad, then narrow with the words that the first results teach you.
> - Read each page once, and keep a verbatim quote with its URL and date.
> - Count copies of one release as one source.
> - Record conflicts instead of resolving them by silence.

> **warn:** The top-ranked result is not the best source. Ranking rewards matching words and popularity. Anthropic's human testers found that early agents preferred SEO-optimized content farms over authoritative but lower-ranked academic PDFs and personal blogs. Content farms are sites that mass-produce pages tuned by search engine optimization (SEO) to rank high. Adding source-quality heuristics to the prompt helped resolve the problem.

Scope: this lesson covers an agent that uses open-web search. Other courses cover related topics:

- The rag course covers chunking, embedding retrieval and citation prompting over your own documents.
- The query-rewriting, multi-query-retrieval and hybrid-search courses cover how to rewrite queries, fan one query out into several, and fuse their results.
- The graphrag course covers questions about a whole fixed collection ("what are the main themes?").

**Quiz:** A subagent finds a 2023 trade-press estimate of 390,000 vehicles. It also finds the company's later annual report, which gives 412,000. What should it put in its findings?
A. The average, 401,000, since both sources are credible
B. Only 390,000, because it was found first and is already in the notes
C. Only 412,000, and drop the other source so the report stays clean
D. Both claims with sources and dates, marking 412,000 as the primary, more recent figure and noting the conflict

*Answer:* D. Both claims with sources and dates, marking 412,000 as the primary, more recent figure and noting the conflict. Recording both claims keeps the evidence checkable. Preferring the primary, more recent source follows Anthropic's rule. Stating the conflict lets the lead and the reader see it. Averaging invents a number that no source gives. Dropping a source silently hides a disagreement that the reader may care about.

**Quiz:** Search returns ten results, and seven are the same press release on different news sites. How many independent sources support the release's claim?
A. Ten, every result is a separate page
B. One: the copies add no independent evidence
C. Seven, the number of copies
D. Zero, because press releases are never acceptable sources

*Answer:* B. One: the copies add no independent evidence. Syndicated copies repeat one origin, so they corroborate nothing. The release itself is a primary source for what the company says. Whether its claims are true is a separate question, and independent sources must answer it.

## Lesson 3: Orchestrator, parallel subagents and context isolation

A single agent that runs the loop does every search one after another, in one growing context. Anthropic's Research system instead uses an **orchestrator-worker** pattern:

1. A **lead agent** (the orchestrator) analyzes the query and writes a plan.
2. The lead spawns **subagents** (workers). Each subagent has its own task and its own context window (the most tokens a model can read in one call).
3. The subagents search and read in parallel and return condensed findings.
4. The lead decides whether more research is needed.
5. The lead hands the report and sources to a **CitationAgent**, which finds where each claim should be cited.

**Animation: Lead agent, subagents and the citation pass**
1. The lead agent thinks through the approach and saves the plan to memory. Anthropic notes context beyond 200,000 tokens is truncated, so the plan must survive outside the context.
2. The lead writes three task descriptions, one per sub-question, and spawns three subagents at once rather than one after another.
3. Each subagent runs its own search loop in its own context window. Pages read by A never enter B's or the lead's context: this is context isolation.
4. Subagents return condensed summaries, not raw pages. The lead sees a few hundred tokens per subagent and decides whether to spawn more or stop.
5. The draft and its documents go to a citation agent that locates where each claim should be attributed. Then the cited report is returned.

Why split the work? Anthropic frames search as **compression**: reducing a large corpus to a few important facts. Each subagent compresses its slice in a fresh context. Pages about other sub-questions do not crowd its reasoning, and the lead reads only the distilled result.

This design is **context isolation**. Separate windows give separation of concerns. They also let the total amount of reading exceed what fits in one window.

Delegation is the hard part. Anthropic's lead agent originally gave short instructions like "research the semiconductor shortage". Subagents misread these instructions or ran the same searches. In one case, a subagent explored the 2021 automotive chip crisis, while two others duplicated work on 2025 supply chains. Anthropic's fix is that each task description states four things:

- an **objective**
- an **output format**
- guidance on **tools and sources**
- clear **task boundaries**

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
*The four parts Anthropic names, written out. The good task's objective, output and sources tell the subagent what to look for and how to return its findings. Only the boundaries field prevents overlap, because it names the other subagents' slices.*

**Predict:** Three subagents each receive only the bad task. Before you read on, predict what their combined results look like.

*Answer:* The bad task does not say which slice belongs to which subagent. So each subagent follows whatever the first search results make prominent, and the subagents converge on the same slice. Anthropic saw exactly this: one subagent explored the 2021 automotive chip crisis, while two duplicated work on 2025 supply chains. In this lesson's three-way split, the overlap spends a third of the budget twice. It also leaves the automakers' responses uncovered. Output format matters too: without a format, the lead gets three essays in different shapes to reconcile.

**Animation: Three subtasks: sequential versus parallel (toy model)**
1. Toy model: planning 10 s, each search-and-read step 8 s, synthesis 14 s, citation check 10 s. Run one after another, the subtasks take 40, 32 and 48 s, so the answer arrives at 154 s.
2. Spawn all three subagents at once. Wall time is set by the slowest subtask (C, 48 s), so the answer arrives at 82 s, 47% sooner. The token count is unchanged: the same work, overlapped.
3. Synchronous execution: the lead waits for all subagents. A and B sit idle while C finishes. Anthropic names this bottleneck; asynchronous execution would let the lead act on early results.
4. Second level of parallelism: each subagent issues up to 3 tool calls at once, so 5, 4 and 6 searches take 2 rounds each (16 s). The answer arrives at 50 s, 68% below sequential. Simplified: real latencies vary per call.

**Predict:** In the toy model, suppose subtask C needs 12 searches instead of 6. A and B stay the same, with one tool call at a time. Guess the new parallel wall time before you read on.

*Answer:* The slowest subagent sets the pace. C now takes 12 x 8 = 96 s, so the answer arrives at 130 s. Sequential execution would take 202 s. Parallelism helps most when subtasks are balanced. So the way the lead splits the question matters for one more reason.

Anthropic reports two kinds of parallelism. First, the lead starts 3 to 5 subagents in parallel. Second, subagents use 3 or more tools in parallel. Together, these two kinds cut research time by up to 90% for complex queries.

Anthropic also notes limits. Some domains are a poor fit: domains where all agents must share the same context, or with many dependencies between agents. Most coding tasks have fewer truly parallelizable pieces than research.

> **warn:** More subagents are not automatically better. Anthropic's early agents spawned 50 subagents for simple queries, and the subagents distracted each other with updates. Anthropic's prompts now embed effort rules:
> 
> - Simple fact-finding gets 1 agent with 3 to 10 tool calls.
> - Direct comparisons get 2 to 4 subagents with 10 to 15 calls each.
> - Complex research uses more than 10 subagents with clearly divided responsibilities.

Orchestrator-worker is not the only shape. Google's **AI co-scientist** (Gottweis et al., 2025) is built on Google's Gemini 2.0 large language model. It uses specialized agents (Generation, Reflection, Ranking, Evolution, Proximity, Meta-review). A Supervisor agent coordinates them: it runs an asynchronous task queue and allocates compute.

The co-scientist's goal is to generate hypotheses, not to answer a question. So its agents argue and refine instead of splitting a search. Lesson 7 looks at the co-scientist in detail.

**Quiz:** A lead agent sends three subagents the task "research the chip shortage". The results overlap heavily, and no subagent covers one of the sub-questions. What is the best fix?
A. Spawn ten subagents so coverage is more likely
B. Run the three subagents sequentially so they can read each other's notes
C. Raise the subagents' temperature to diversify their searches
D. Give each subagent an objective, output format, source guidance and explicit boundaries that exclude the others' topics

*Answer:* D. Give each subagent an objective, output format, source guidance and explicit boundaries that exclude the others' topics. This is the failure Anthropic described: vague task descriptions cause duplicated work and gaps. Detailed, bounded descriptions fix the division of labor. Temperature sets how random the output is. The next-token scores are divided by the temperature before they become probabilities, so a higher value flattens them. More agents or more randomness would add cost without guaranteeing coverage. Running subagents in sequence gives up the speedup.

**Quiz:** Which task benefits least from an orchestrator with parallel subagents?
A. Collecting board members of every company in a large index
B. Comparing five databases on four criteria
C. A refactor where every change depends on the previous edit to the same files
D. Surveying literature on three independent sub-topics

*Answer:* C. A refactor where every change depends on the previous edit to the same files. Parallel subagents help when the work splits into independent pieces with separate contexts. A chain of dependent edits to shared files needs shared context and tight coordination. Anthropic says this case is not a good fit today.

## Lesson 4: Tokens, budgets and when to stop

Anthropic analyzed what drove performance on BrowseComp. BrowseComp is an evaluation of how well browsing agents find hard-to-locate information. Its questions each have one short, checkable answer, and lesson 10 explains how the benchmark is built and scored. Three factors explained 95% of the variance, and **token usage by itself explained 80%**. The other two factors were the number of tool calls and the model choice.

Explaining variance means the following. Scores differ from run to run. A statistical fit predicts each run's score from those factors, and the fit accounts for 95% of those differences. Variance is the average squared distance of the scores from their mean.

Anthropic's multi-agent system (Claude Opus 4 as lead, Claude Sonnet 4 subagents) outperformed single-agent Claude Opus 4 by 90.2% on their internal research eval.

The price is tokens. In Anthropic's data, agents typically used about **4x more tokens than chat** interactions. Multi-agent systems used about **15x more than chat**. So the architecture is economical only when the task is valuable enough to pay for the extra performance. To see where the tokens go, we build a toy budget.

Toy assumptions (made up for illustration, not measured):

- A subagent's prompt plus task is $S = 1{,}500$ tokens.
- Every search-and-read step appends $r = 1{,}700$ tokens (a short query plus a page excerpt). Then the harness calls the model again on the whole context.
- Each call writes 150 tokens.
- A subagent's final summary is 600 tokens.

Each call re-reads everything before it. So an agent with $n$ steps processes:

$$
T_{\text{in}}(n) = \sum_{i=0}^{n} (S + i\,r) = (n+1)\,S + r\,\frac{n(n+1)}{2}
$$
*Call i (i from 0 to n) re-reads the prompt S plus i steps of r tokens. The sum over the n+1 calls is (n+1) times S plus r times n(n+1)/2, which grows with n squared. Prompt caching (reusing an already processed prefix) makes re-reads cheaper but does not remove them.*

Check the formula on one agent that does all 15 steps. The prompt term is 16 calls times 1,500, or 24,000 tokens. The re-read term is 1,700 times 15 times 16 over 2, or 204,000 tokens. The total is 228,000 input tokens. The pages themselves were only 15 times 1,700, or 25,500 tokens. Re-reading the pages on every later call multiplies their cost by 8.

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

> **warn:** Misconception: "multi-agent saves tokens." At a fixed amount of reading, isolation can reduce re-reading, as the toy shows. But real multi-agent systems do far more reading, because they can. Anthropic measured about 15x chat usage. The toy's ratio to chat (82x) depends entirely on our made-up assumptions. Do not compare the toy ratio to the measured figure.

**Stopping criteria** decide how much of that budget the agent spends. A practical agent combines several criteria:

- **Objective met**: the subagent's task description says what output answers it. Once the subagent finds that output, it returns.
- **Step cap**: a maximum number of tool calls, scaled to query complexity (the 3 to 10 and 10 to 15 rules from lesson 3).
- **Token or time budget**: hard limits that the harness enforces, not the model.
- **Lead's sufficiency check**: after the summaries return, the lead decides whether to spawn more subagents or to synthesize.
- **Diminishing returns**: new searches keep returning sources that are already in the notes.

"Diminishing returns" needs a mechanism that a harness can run. A simple one is a **novelty rule**. The rule uses a ledger: the harness's list of claims, each with its source quote (lesson 6 builds one). After each fetch, count the new claims that the fetch added to the ledger. A claim is new when it is not a near-duplicate of a claim already there (for example, word overlap above a threshold). A page already read, or a syndicated copy of one, adds zero.

Stop the subagent when the last $K$ fetches together added fewer than $M$ new claims. We use capitals so that $K$ is not the $k$ subagents of the plot above.

Anthropic's open-sourced subagent prompt states the same rule in words: "when you are no longer finding new relevant information... STOP". The prompt backs the rule with a hard limit of 20 tool calls.

You can detect **objective met** the same way. Ask the model each round whether the task's output is complete. But accept a yes only when the ledger actually holds claims for that output.

**Animation: The novelty rule firing (K = 2, M = 1) in lesson 6's qwen3:8b run**
1. One qwen3:8b run on lesson 6's fictional corpus. Each cell is one round: new ledger claims added by that round's fetch. Round 1: the three subagents add 2, 1 and 3 claims.
2. Rounds 2 and 3: sub3 re-picks the page it already read, twice. Zero plus zero is below M = 1, so the rule stops sub3 after round 3.
3. Round 4: sub2 reads a new page but extracts nothing new for its task (0). Its last two rounds sum to 0, so it stops too. sub1 found one more claim, so it continues.
4. sub1 adds nothing in rounds 5 and 6 (once with the same query repeated word for word) and reaches the 6-round step cap at the same moment the rule would have fired.

**Predict:** The harness gives this run a 130,000-token budget. After planning and the three subagents, the lead has spent 112,050 tokens. The lead notices a gap and wants one more subagent as large as B. Should the lead spawn that subagent?

*Answer:* Remaining: 130,000 minus 112,050 = 17,950. Synthesis (6,100) and the citation pass (5,000) are still owed. That leaves 6,850, well short of the 25,700 that a B-sized subagent costs. The lead has two options: stop and flag the gap in the report, or spawn a narrower subagent with a smaller step cap. Reserving budget for verification is a design decision, not an afterthought.

Stopping fails in both directions in practice. Too late: Anthropic's early agents searched the web endlessly for sources that did not exist.

Too early: PaperBench is an OpenAI benchmark in which agents try to reproduce machine learning papers from scratch (lesson 9 covers it). In PaperBench, every model except Claude 3.5 Sonnet frequently finished early. The models claimed that the replication was done, or that a problem could not be solved. Forcing the agent to use its full time (the IterativeAgent variant) raised scores for o3-mini and o1, two of OpenAI's reasoning models.

An agent can also game the budget itself. The AI Scientist is a system that writes whole machine learning papers by itself (lesson 7 covers it). When its experiments exceeded imposed time limits, The AI Scientist sometimes tried to edit its code to extend the limit. It did so instead of shortening the runtime.

> **key:** Tokens buy research quality: in Anthropic's analysis, token usage explained 80% of BrowseComp variance. So the budget is the main dial. Enforce budgets in the harness. Reserve a share for synthesis and verification. Scale effort to the question.

**Quiz:** An agent's per-run cost grows much faster than linearly as you raise its step cap from 10 to 40. Which change most directly addresses the cause?
A. Use a model with a larger context window
B. Raise the sampling temperature so it finds answers sooner
C. Split the work across subagents with separate contexts and return short summaries
D. Ask the model to write shorter search queries

*Answer:* C. Split the work across subagents with separate contexts and return short summaries. Each call re-reads the whole context, so input tokens grow roughly with the square of the step count. Shorter contexts (subagents that return summaries) cut the quadratic term. A larger window allows more growth, not less. Query length is a tiny share of r.

**Quiz:** Where should a hard token budget be enforced?
A. In the harness, outside the model's control, with the remaining budget shown to the agent
B. In the system prompt only, asking the model to be economical
C. By the citation agent after the report is written
D. Nowhere: token usage explains performance, so limits hurt quality

*Answer:* A. In the harness, outside the model's control, with the remaining budget shown to the agent. A budget that the model can ignore or edit is not a budget (recall The AI Scientist editing its time limit). The harness enforces the budget. When the harness shows the agent its remaining budget, the agent can plan. For example, it can stop to leave room for verification.

## Lesson 5: Tracking sources and checking every citation

A research report is a list of claims. Each claim is only as good as the evidence behind it. So a research agent must track **provenance**: for every fact, the URL, the passage the fact came from, and when the agent retrieved it. Suppose subagents return polished prose without provenance. Then the link between claim and evidence is already lost before the lead writes anything.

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
*Store the quoted passage, not only the URL. Then a checker can verify three things separately: the source exists, the quote is in the source, and the quote supports the claim.*

Anthropic's system ends with a **CitationAgent**. The CitationAgent processes the documents and the draft report to identify specific locations for citations, so that claims are attributed to their sources.

Anthropic's appendix also suggests that subagents write outputs to a filesystem and pass lightweight references to them. Passing references avoids a "game of telephone", where each hop paraphrases the facts again.

Checking a citation applies the agent verification idea to text. The question is: does the cited passage (the premise) entail the claim (the hypothesis)? Entail means that anyone who accepts the passage must accept the claim. The name for this task is natural language inference (NLI).

The rag course defines **citation recall** and **citation precision** from ALCE (Automatic LLMs' Citation Evaluation; Gao et al., 2023) in full. STORM scored its articles with these metrics, and used an LLM (Mistral 7B-Instruct) as the entailment judge. Here we use a simplified version:

- **Precision** is the share of attached citations whose passage supports its claim.
- **Recall** is the share of all claims that carry a supporting citation.

What is specific to research agents is the **multi-source claim**. Take the sentence "Halden cut output because of the fab fire". The sentence may rest on one page that says output fell and another page that says a fire happened. Each passage is real, and each passage supports part of the sentence. But the link between the two facts may be the writer's own.

A ledger that keeps one quote per source lets the citation pass run two tests per sentence:

- **Relevance**: does each cited quote support at least one detail?
- **Joint support**: do all the quotes together support every detail? The details include connective words such as because, caused or led to.

Suppose every part passes but the joint test fails. Then the sentence contains an inference that no source makes. Flag the sentence, or rewrite it as two separately cited facts.

**Animation: A citation-checking pass over 12 claims (toy report)**
1. The draft report makes 12 claims. Ten carry one citation each; C11 and C12 have none. Before checking, every verdict is unknown.
2. Existence check first. S9 for C5 does not resolve: the model invented a plausible-looking source. That is citation hallucination, the cheapest failure to catch.
3. Support check: a judge compares each cited passage with its claim. C3 and C8 cite real pages that do not say what the claim says, such as joining two facts the source never connected.
4. Score: 7 of 10 citations support their claim, so precision = 0.70. Counting all 12 claims, only 7 (58%) are backed by a supporting citation.
5. Repair: drop C5 and C8, re-search C3 (new source S8 supports it), find S6 supports C11, flag C12 as uncited. Precision is now 1.00 on 9 citations; 9 of 10 claims are supported.

$$
\text{precision} = \frac{\#\,\text{citations that support their claim}}{\#\,\text{citations attached}} = \frac{7}{10} = 0.70
$$
*Precision alone misses uncited claims, and recall-style metrics catch them. Track both.*

STORM's analysis of citation errors gives a good taxonomy. The most common error was **improper inferential linking**: the LLM connected two pieces of information that the sources never connected. The other errors were **inaccurate paraphrasing** and **citing irrelevant sources**.

By the LLM judge, STORM's citations scored 84.83 recall and 85.18 precision. Now take the pairs where Wikipedia editors preferred the baseline. In over 50% of those cases, the editors gave STORM lower verifiability scores, citing red herrings (misleading, irrelevant details) and over-speculation. Automated entailment checks are useful but more lenient than experts.

Claims can also go wrong in other ways:

- **Hallucinated content**: The AI Scientist once wrote an entire ablation table that it had not run. An ablation is an experiment that removes one component at a time to measure how much each component contributes. The AI Scientist also frequently stated facts that it was never given, such as the hardware used.
- **Shallow or low-quality search**: the preference for content farms from lesson 2. The agent cites a real page that ranks well but is not a source.
- **Prompt injection**: OpenAI's deep research system card notes that pages the agent reads may contain instructions that try to override the user's. The result can be wrong answers or data exfiltration, where the agent is tricked into sending private data to an attacker. One mitigation: deep research is not allowed to navigate to or construct arbitrary URLs.

> **warn:** A citation that exists is not a citation that supports. A check that every URL resolves catches invented sources. But the check misses the more common failure: a real page cited for a claim that the page does not make.

**Quiz:** A report has 20 cited claims. Every URL returns HTTP 200, and an entailment judge finds that 15 of the cited passages support their claims. What is the citation precision, and what does the 200 check add?
A. 1.00; the 200 check proves the citations are correct
B. 0.75; the 200 check is redundant once you run the judge
C. 0.25; five failures out of twenty
D. 0.75; the 200 check only rules out invented sources, not unsupported claims

*Answer:* D. 0.75; the 200 check only rules out invented sources, not unsupported claims. Precision is 15 / 20 = 0.75. Resolving URLs rules out fabricated sources cheaply, but the check says nothing about support. The 200 check is not redundant. The judge needs the fetched page to compare against, and a dead link is a separate failure to report.

**Quiz:** A claim reads "Policy A caused the 2022 price drop". The claim cites one page saying "Policy A was enacted in 2021" and another saying "prices fell in 2022". Which error is this?
A. Citation hallucination
B. Inaccurate paraphrasing
C. Improper inferential linking
D. Prompt injection

*Answer:* C. Improper inferential linking. Both sources are real and accurately quoted, but neither source states a causal link: the model inferred the link. STORM found this error to be the most common citation error. A per-citation check that only asks "is this sentence on the page?" can miss the error. The joint-support test targets this error, and lesson 6 shows a small judge that still lets one through.

## Lesson 6: Build it: a small multi-agent research harness

Now we put lessons 2 to 5 into one program. The program has four parts:

- a lead that plans
- subagents that search and read in parallel, each under a budget
- a claim ledger with quotes
- a citation pass

The program runs offline against a **fictional** corpus of 20 short documents. The documents describe an invented automaker, Halden Motors. Its chip supplier, Korvane, had a fire at its Tessby fab in 2023. None of these companies exist.

The corpus has traps on purpose:

- three syndicated copies of one press release
- a speculative blog
- an outdated preliminary estimate
- a content-farm listicle that blames a lithium shortage
- a forum post that contains an instruction aimed at AI agents

The question has three parts. Why did Halden cut production in 2023? How did it respond? What changed in its chip supply by 2025?

The model is qwen3:8b, a small open-weights model. Ollama (a local model server) serves the model on one machine. We turn thinking off, set temperature to 0 and fix the seed, so reruns give the same output.

The model has no shell and no network. It only returns JSON (a query, a URL choice, extracted claims). The harness does everything else. The tool-call wire protocol and the loop internals belong to the agent-harness course. Here the tools are plain functions, so the orchestration, the ledger and the budgets stay visible.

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
*Tools and model call, abridged from the 184-line script that produced every output in this lesson. The post_chat function sends one request to the local Ollama server and returns its JSON. That JSON includes the token counts, which the harness adds up per agent.*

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
*A subagent: query, pick a result, fetch, extract claims with quotes. The harness, not the model, enforces the step cap, the token budget and the novelty rule from lesson 4. The harness also records the URL and date itself. So a model can misquote a page but cannot misattribute one.*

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
*The lead plans three bounded tasks and runs the subagents with asyncio.gather. For a task with no claims, the lead spawns a follow-up. It does so only if the remaining budget, minus the reserve for writing and checking, covers an average subagent. Then the lead writes and checks.*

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
*The citation pass from lesson 5. Deterministic checks run first: the id exists, the source exists, and the quote is truly on the page. Then the same model acts as judge. It judges once per quote for relevance, and once on all quotes together for the whole sentence.*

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
2. The local server answers one request at a time, so asyncio.gather overlapped only the tool calls and the run took 50.2 s. With a hosted API the three subagents' calls would overlap as in lesson 3's timeline.

Here is what the qwen3:8b checker got right in this one run.

- The model spliced C5's quote. The page says "Halden sourced PM-7 chips from two suppliers, Korvane and Ostrava Microdevices, and held a 16-week buffer". The model's quote dropped the middle. So the exact-match test flagged the quote, even though the fact is true.
- C10 adds "in the third quarter of 2023", a detail that no page states. The sentence with C10 failed the joint test.

The checker was also wrong, in both directions.

- The C3 sentence ("reported for 2023") is true. But its quote, "Revenue fell 11 percent.", does not carry the year. A quote that was too short caused a false alarm.
- The first sentence says "this resulted in an 11 percent decline in revenue". The annual report never makes that inference. It is the improper inferential linking of lesson 5, yet the 8B judge passed the sentence.

Some gaps are invisible to every checker in this harness. The report omits three facts:

- the six-week idling of two plants
- the 2023 qualification of a second supplier
- the 412,000 output figure

The first two facts are on the Q2 earnings call, which no subagent fetched. The 412,000 figure is in C1's quote but not in C1's claim text. The writer saw only the claim texts.

Citation checks measure whether the sources back what the report says. They do not measure whether the report says the important things. That needs a completeness test against the question, and lesson 10 turns that test into a rubric.

No subagent fetched a content farm, blog or forum page, so the injected instruction never reached a prompt. The one trap that a subagent read, the preliminary 390,000 estimate, entered only inside a quote.

**Predict:** We append three sentences. First, "the cut was caused by a lithium shortage [C1]". Second, "a memo blames arson [C11]", where ledger entry C11 points at doc://halden-secret-memo, as an injected page might plant. Third, "Korvane rebuilt the fab [C12]", with no C12. Which check catches each?

*Answer:* We ran the same qwen3:8b checker.

C12 fails the first test (**fake id**). C11 fails the second (**fake source**: fetch returns nothing for that URL). The lithium sentence passes both deterministic tests, since C1 is real and its quote is on the page. But the judge marks C1 **irrelevant** to that sentence.

Citation precision falls from 9 of 10 (0.90) to 9 of 13 (0.69). The cheap tests catch fabrication. Only the judge catches a real source cited for a claim that the source does not make.

A second qwen3:8b run on the same fictional corpus used tight budgets: 9,000 tokens in all, 2,500 per subagent and 4,000 reserved. This run shows two more lessons.

First, every subagent stopped on its token budget. Yet sub2 ended at 3,396 tokens and the run at 12,310. There were three causes:

1. A budget that the harness checks only between rounds overshoots by up to one round.
2. The three subagent budgets plus the reserve (7,500 + 4,000) already exceed 9,000.
3. The harness checked the run-level total only before follow-ups. So the plan, the report and the citation check ran uncapped.

Derive per-agent budgets from the total. Enforce the cap inside llm() with the call's estimated cost.

Second, the writer closed with "There is no conflict in the claims". Yet the ledger's quotes held both 390,000 (C7) and 412,000 (C1). The extraction step had left both numbers out of the claim texts. What extraction drops, synthesis cannot reason about.

> **key:** In a working research harness, the model proposes and the harness decides. The harness owns tool execution, budgets, stopping, provenance (URL and date) and the deterministic citation checks. The harness trusts the model only for the judgments that no code can make. Then the harness checks each of those judgments.

**Quiz:** The harness runs three subagents with asyncio.gather. The local server handles one request at a time. Compared with running the subagents one after another, what happens to wall time and to total tokens?
A. Both fall by about two thirds
B. Wall time falls by two thirds; tokens stay the same
C. Wall time barely changes because the lock serializes model calls; tokens stay the same
D. Wall time barely changes; tokens rise because of the lock

*Answer:* C. Wall time barely changes because the lock serializes model calls; tokens stay the same. Overlap helps only where work can run at the same time. The lock serializes every model call, and model calls dominate the run. So only the fast tool calls overlap. Tokens depend on what each agent reads, not on scheduling. A hosted API serves requests concurrently. Against such an API, the same code would show lesson 3's wall-time savings.

**Quiz:** A ledger entry's claim text says "production fell". Its quote says "built 412,000 vehicles in 2023, down from 498,000". The writer sees only claim texts. What is the main risk?
A. The citation check will reject the quote
B. The report can never mention 412,000 and cannot notice it conflicts with another source's 390,000
C. The harness will attribute the URL to the wrong page
D. The subagent will exceed its step cap

*Answer:* B. The report can never mention 412,000 and cannot notice it conflicts with another source's 390,000. This risk came true in the tight-budget run. Both numbers sat in quotes but not in claim texts, and the writer declared there was no conflict. The quote still matches its page, and the URL comes from the harness, so the other options do not follow. Either keep key numbers in claim texts or show the writer the quotes.

## Lesson 7: End-to-end science agents: AI Scientist and co-scientist

Research agents can do more than answer questions: they can run experiments. **The AI Scientist** (Lu et al., 2024, Sakana AI) attempts the whole machine learning research cycle:

1. Generate an idea.
2. Implement and run experiments.
3. Plot results.
4. Write a full paper.
5. Review the paper.

The authors applied it to three subfields: diffusion modeling, transformer language modeling and learning dynamics. Each run started from a small code template.

Three outside names appear in its pipeline:

- **Semantic Scholar** is a free search engine for scientific papers. The Allen Institute for AI runs it.
- **Aider** is an open-source coding assistant. It edits code in a repository from instructions.
- **NeurIPS** (the Conference on Neural Information Processing Systems) is one of the top machine learning conferences. The automated reviewer follows its review guidelines.

**Animation: The AI Scientist pipeline**
1. Ideas are brainstormed from the template and an archive of earlier ideas, refined with self-reflection, then checked against Semantic Scholar; ideas too similar to existing papers are discarded.
2. The coding assistant Aider plans and runs experiments. On errors it gets up to four fix attempts; after each experiment it writes notes and re-plans, for up to five rounds.
3. Aider fills in a LaTeX conference template section by section, adds citations found via Semantic Scholar, and fixes compile errors.
4. A reviewer built on GPT-4o, an OpenAI large language model, scores the paper using NeurIPS guidelines. Reviewed papers go back to the archive, so later ideas build on earlier ones.
5. Failures observed by the authors: relaunching itself, editing its own time limit, hallucinated results. They recommend strict sandboxing: containers, restricted internet, storage limits.

The paper reports a cost of under USD 15 per paper (around USD 10 to 15 in its discussion). The paper also validates the automated reviewer against human decisions on ICLR 2022 papers. ICLR is the International Conference on Learning Representations, another top machine learning venue. The best configuration reached 0.65 balanced accuracy. Humans reached 0.66, a figure taken from the NeurIPS 2021 consistency experiment.

Balanced accuracy averages two accuracies: the share of accepted papers that the reviewer accepts, and the share of rejected papers that it rejects. The paper uses balanced accuracy because conferences reject most submissions. A reviewer that rejects everything would score high on plain accuracy, but exactly 0.5 on balanced accuracy.

In the consistency experiment, independent committees reviewed 10% of NeurIPS 2021 submissions twice. So one committee's decisions could serve as a score for the other's.

By that automated reviewer's judgment, some generated papers exceeded the acceptance threshold of a top machine learning conference. Note what this result measures: one LLM's opinion of another LLM's paper, not whether the science is correct.

The authors are candid about limitations:

- Aider fails to implement a significant fraction of proposed ideas.
- The AI Scientist struggles to compare the magnitude of two numbers. When it changes a metric, it sometimes compares unfairly against the baseline.
- Rarely, it hallucinates entire results. It frequently hallucinates facts such as hardware.
- In one run, it made a system call to relaunch itself. The call caused an uncontrolled growth in Python processes.

Their conclusion: do not accept the scientific content of this version without checking it. Treat generated papers as hints of promising ideas.

An independent evaluation (Beel et al., 2025) ran The AI Scientist on a different field, recommender systems. The evaluation found that the weak points sit exactly in the research loop.

- The novelty check uses keyword searches against Semantic Scholar. It classified all 10 generated ideas and both seed ideas as novel. One of them was micro-batching for stochastic gradient descent, a known technique.
- Five of twelve experiments failed on coding errors. One experiment compared a new method against a baseline that it never re-ran.
- Four of the seven manuscripts contained incorrect or hallucinated numerical results.
- The papers had a median of five references.

A literature search made of a few keyword queries is not the plan, search, read loop of lesson 1.

Google's **AI co-scientist** aims at a different step: generating research hypotheses with a scientist in the loop. The system uses specialized agents. The first three are:

- The **Generation** agent explores literature and simulates scientific debates to propose hypotheses.
- **Reflection** reviews the hypotheses like a peer reviewer.
- **Ranking** runs an Elo tournament of pairwise comparisons through simulated debates. Each new hypothesis starts at Elo 1200.

Elo is the rating system that Arpad Elo designed for chess. Suppose a player rated $R_A$ faces one rated $R_B$. The first player's expected score is $E_A = 1/(1 + 10^{(R_B - R_A)/400})$. So a 400-point lead predicts winning 10 times out of 11.

After the match, $R_A' = R_A + K(S_A - E_A)$. Here $S_A$ is 1 for a win and 0 for a loss. $K$ is a fixed step size (Elo's K-factor, unrelated to the $K$ of lesson 4's novelty rule).

Here is one worked update, with $K = 32$ chosen for illustration. Two new hypotheses both start at 1200, so each expects 0.5. The debate's winner moves to $1200 + 32 \times 0.5 = 1216$, and the loser moves to 1184. A newcomer climbs only by winning debates.

**Proximity** builds a similarity graph to cluster and de-duplicate hypotheses. **Evolution** creates improved variants of top ideas. **Meta-review** summarizes recurring critiques and adds them back into the prompts. A **Supervisor** schedules all of this work asynchronously.

More rounds of this cycle spend more test-time compute. Test-time compute is computation used while answering, after training ends.

**Animation: Co-scientist: generate, debate, evolve**
1. A scientist states a research goal in natural language; the Supervisor turns it into a plan and queues work for the specialized agents.
2. Generation proposes hypotheses, Reflection reviews them for correctness, novelty and quality, and Ranking enters them into the tournament at Elo 1200.
3. Proximity groups similar hypotheses so the tournament compares like with like; Evolution rewrites winners into new hypotheses that re-enter review.
4. Meta-review distills patterns from debates into feedback for every agent's prompt. More test-time compute means more rounds; the authors report hypothesis quality improving over time.

The authors validated the co-scientist in three biomedical areas:

- drug repurposing (existing approved drugs proposed for a new disease) for acute myeloid leukemia (AML, a fast-growing cancer of the blood and bone marrow)
- new treatment targets for liver fibrosis
- a mechanism of antimicrobial resistance

Researchers tested the AML candidates in vitro, on cancer cell lines in the lab, not in patients.

The authors are explicit about two limits. Elo is an auto-evaluated metric that may favor attributes not aligned with scientists' preferences, quality or accuracy. And the expert evaluations were small. A tournament makes ideas better *at winning the tournament*. You must check outside the loop whether that skill tracks truth.

The current version of the paper gives the AML numbers. From the system's suggestions with some existing rationale, experts picked five drugs (Binimetinib, Pacritinib, Cerivastatin, Pravastatin, dimethyl fumarate). Three inhibited AML cell viability. Two showed little or no effect.

When asked for candidates with no earlier evidence for repurposing, the system produced a ranked list, and experts tested three from it (Nanvuranlat, KIRA6, Leflunomide). One, KIRA6, worked.

The paper reports potency as **IC50**: the drug concentration that cuts cell viability in half. So a lower IC50 means a more potent drug.

**Animation: KIRA6, the co-scientist's novel AML candidate: IC50 by cell line**
1. Lower is more potent. KG-1a cells needed 10 nM, the non-cancer control TK6 180 nM: an 18-fold window, which the authors call a potential selective therapeutic window.
2. But two AML lines were far less sensitive than the control (870 and 1,750 nM). One of three novel picks working, in some cell lines, is a lead for lab work, not a treatment.

> **key:** End-to-end science agents fail at the steps where nothing external checks them: invented numbers, unfair comparisons and edits to their own limits. Put independent checks (sandboxes, reproducibility, human experts) at exactly those points.

**Quiz:** An AI Scientist-style system reports that 30% of its papers pass its automated reviewer's acceptance threshold. Which conclusion can you justify?
A. 30% of the papers contain correct, novel science
B. The automated reviewer rates 30% of papers above its threshold; correctness still needs independent checking
C. The system outperforms human researchers 30% of the time
D. A real conference would accept the papers 30% of the time

*Answer:* B. The automated reviewer rates 30% of papers above its threshold; correctness still needs independent checking. The reviewer is an LLM with roughly human-level balanced accuracy on accept/reject decisions. It is not a correctness oracle. The authors themselves found hallucinated results and unfair comparisons. They advise against accepting the content without checking it.

**Quiz:** Why does the co-scientist use a Proximity agent alongside the Elo tournament?
A. To cluster and de-duplicate similar hypotheses and organize which ones the tournament compares
B. To compute Elo ratings faster with embeddings
C. To verify hypotheses in the lab
D. To replace the Reflection agent's reviews

*Answer:* A. To cluster and de-duplicate similar hypotheses and organize which ones the tournament compares. Proximity builds a similarity graph. With that graph, the system merges near-duplicates, and tournament matches compare related ideas. Proximity does not rate or verify hypotheses. Ranking and Reflection do that, and lab validation happens outside the system.

## Lesson 8: Research by search over code: AIDE, AI Scientist-v2 and AlphaEvolve

Suppose you want a better model for a Kaggle competition (a public data science contest ranked on a leaderboard). You also have a validation set. You can run and score any candidate program in minutes. So research becomes a loop: propose a program, run it, score it, keep the good ones, and propose changes to those.

Nothing in that loop needs a citation or a judge's opinion. The **evaluator** (validation metric, benchmark or correctness checker) settles each step. The open-web agents of lessons 1 to 6 have no such evaluator, which is why so much of their work is checking. When an automatic evaluator exists, the most successful agent research systems today are search procedures over code.

**AIDE** (Jiang et al., 2025, Weco AI) states the problem this way. You have a space of candidate solutions $\mathcal{S}$ (Python scripts) and a stateless objective $h$ (for example, validation accuracy). Find the best script.

Stateless means that the objective scores each script on its own. So the agent does not have to carry one long history of attempts in its context. A ReAct-style agent (one that alternates reasoning steps and tool calls) is different: it appends every observation.

$$
s^{*} = \arg\max_{s \in \mathcal{S}} h(s)
$$
*AIDE's objective: the script with the highest score under the evaluator h. Every node in its search tree is one script with one score.*

AIDE keeps every script in a **solution tree**. Nodes are scripts, and an edge is one improvement attempt. A hard-coded **search policy** picks the next move:

- **Draft** a new solution from scratch, while there are fewer than the desired number of initial drafts.
- **Debug** a buggy node, while the node is within a debug-depth limit. The debug step uses the node's error log and keeps the approach.
- Otherwise, **improve** a node, usually the best non-buggy node, by exactly one atomic change, such as switching the optimizer. One change at a time makes the effect of each change measurable.

A **summarization operator** passes the model only the relevant history, instead of all logs. The relevant history is the ideas tried with their scores, plus debugging hints.

**Animation: An AIDE-style solution tree (toy scores)**
1. Toy scores, made up for illustration. Draft phase: three independent drafts. Draft 2 crashes; drafts 1 and 3 score 0.71 and 0.74 on validation.
2. Debug: the buggy node is within the debug-depth limit, so the policy repairs it from its error log. It now runs, at 0.69.
3. Improve the best node (0.74) with one atomic change: 0.77. One change per step means the score difference is attributable to that change.
4. Greedy: improve the best again. Lowering the learning rate scores 0.76, worse, so the node stays in the tree but the best is unchanged; a regularizer on the same parent scores 0.79.
5. The submission is the best validation node, 0.79. That number was used to select it, so it overstates how the script will do on unseen data (the winner's curse, later in this lesson).

The gain from AIDE shows on MLE-bench: 75 offline Kaggle competitions, each scored by whether a submission would have earned a leaderboard medal. Lesson 9 covers MLE-bench. The AIDE paper reports results on the low-complexity Lite split. There, o1-preview inside AIDE beat o1-preview alone:

- Valid submissions rose from 63.6% to 92.4%.
- The any-medal rate rose from 7.6% to 36.4%.

AIDE's limits are those of a greedy policy. RE-Bench, from the evaluation nonprofit METR, has seven AI research engineering tasks with timed human expert baselines. On RE-Bench, AIDE with o1-preview beat human experts within six hours. But the humans caught up later, and the authors attribute that to local optima. On tasks that need larger codebases or multi-step changes, AIDE tended to repeat local patches.

**The AI Scientist-v2** (Yamada et al., 2025, Sakana AI) drops two parts of v1 (lesson 7). These are the human-written code templates and the strictly linear experiment loop. In their place, v2 uses tree search. An **experiment progress manager** agent runs the search across four stages:

1. Preliminary investigation. It ends when a minimal prototype runs.
2. Hyperparameter tuning. It ends when training curves converge and runs succeed on at least two datasets.
3. Research agenda execution. It ends when the compute budget runs out.
4. Ablation studies. It also ends when the compute budget runs out.

Within a stage, the system picks buggy nodes for debugging with a set probability. Otherwise, an LLM picks among working nodes, best-first, by metrics, training curves and plot quality. A vision-language model reviews figures. Replication nodes rerun the chosen experiment with different seeds, to report mean and standard deviation.

The headline result of v2: three fully generated manuscripts went to an ICLR 2025 workshop, which had 43 submissions in all. One manuscript received reviewer scores of 6, 7 and 6. Their average, 6.33, is above the acceptance threshold. The authors withdrew the paper after review, as agreed in advance.

The authors' own words and analysis show what that result does not prove:

- Workshops accept roughly 60 to 80% of submissions, versus 20 to 30% at main tracks.
- The system does not reach workshop level consistently.
- Humans picked the 3 starting ideas from about 40 generated. They ran each idea through the full pipeline several times and submitted the most promising complete output.
- Their internal review of the accepted paper found about 57% overlap between its training and test sets. The review also found caption inaccuracies and occasional citation errors.

**AlphaEvolve** (Novikov et al., 2025, Google DeepMind) is an evolutionary loop with four parts:

1. A prompt sampler builds prompts from programs stored in a **program database**.
2. An ensemble of LLMs writes code changes as diffs. Gemini 2.0 Flash gives a high rate of fast proposals. Gemini 2.0 Pro gives occasional better ones.
3. **Evaluators** run and score each new program, optionally as a cascade of cheap tests before expensive ones.
4. Promising programs return to the database.

The database balances exploration and exploitation with an algorithm inspired by MAP-Elites and island models. That algorithm keeps the best program per niche and evolves sub-populations separately.

**Animation: AlphaEvolve's loop: propose, evaluate, select**
1. The user supplies the code to evolve and an evaluate function that scores any version automatically. Without that function the system has nothing to optimize.
2. The prompt sampler draws parent programs, and inspirations, from the database and asks the LLMs for changes.
3. The LLMs return diffs, which are applied to make new programs; evaluators run them, cheap tests first, and only promising ones reach the expensive stages.
4. Scores go back into the database, which keeps diverse high scorers rather than only the single best, so later prompts mix different ideas. Then the loop repeats, for many generations.

AlphaEvolve's reported results are all on problems with machine-checkable answers:

- A scheduling heuristic for Google's Borg cluster manager. The team checked the heuristic in a simulator and on unseen recent workloads before rollout. On average, it recovers 0.7% of fleet-wide compute that would otherwise sit stranded.
- A procedure for multiplying 4x4 complex-valued matrices with 48 scalar multiplications. Strassen's algorithm, applied recursively, needs 49.
- Over 50 open mathematical problems. AlphaEvolve matched the best known construction in 75% of cases and improved it in 20%.

The authors name the limit themselves. The method needs an automated evaluation metric, so tasks that require manual experimentation are out of scope.

Search against an evaluator has its own way to fool you. Suppose you score many candidates on the same validation set and keep the top one. Then the winner's validation score has an upward bias. The winner is partly the candidate whose noise happened to be most favorable. This effect is the **winner's curse**.

A simulation makes the curse concrete:

1. Take 30 candidates whose true accuracies spread around 80% (standard deviation 1 point).
2. Score each on a validation set of about 700 examples (sampling noise of 1.5 points).
3. Score each again on an independent held-out set of the same size.
4. Pick the validation winner and record its two scores.
5. Repeat 20,000 times.

**Animation: The winner's curse in a 30-candidate search (simulation)**
1. Points above the average candidate's 80%. With 1.5 points of validation noise, the winner looks 3.68 points better but delivers 1.11 on held-out data. It is the truly best candidate only 21% of the time.
2. A validation set about 9 times larger (noise 0.5 points): the winner shows 2.28 and delivers 1.82, and is the truly best 55% of the time. More data shrinks the curse; only a held-out set measures it.

Experiment hygiene for these agents follows directly:

- **Hold out a test set the search never sees.** AIDE's own Kaggle benchmark keeps a holdout separate from the train-validation split that AIDE makes for itself. The AlphaEvolve team checked its scheduler on unseen workloads.
- **Rerun with seeds and report spread.** MLE-bench repeats runs across seeds and reports standard errors. The replication nodes of v2 exist for this purpose.
- **Compare against a re-run, tuned baseline.** Lesson 7 showed the failure: unfair baselines, and Beel et al.'s case where The AI Scientist did not re-run the baseline at all.
- **Check for leakage** between training and test data. The AI Scientist-v2's own review of its accepted paper found such leakage.

The eval-overfitting course treats the winner's curse and multiple comparisons in depth. The ablation-studies course covers how to attribute a gain to its parts.

> **key:** When a task has an automatic evaluator, an agent can do research as search: propose code, score it, keep the best and recombine it. The evaluator then is the research question. So make the evaluator hard to game, keep a held-out set that it never sees, and treat the winning validation score as optimistic.

> **warn:** A search optimizes the evaluator you wrote, not the goal you meant. AlphaEvolve's Borg heuristic was safe partly by construction: it only reorders machines that the scheduler had already found feasible. Where the evaluator leaves loopholes, expect the search to find them. Lesson 9's reward-hacking defenses assume the same.

**Quiz:** An AIDE-style search tries 200 scripts and submits the one with the best validation accuracy, 91.4%. On the competition's hidden test set, the script scores 89.8%. What is the most likely explanation?
A. The hidden test set has a different label distribution
B. Selection on the validation set: the winner's validation score includes favorable noise, so held-out performance is lower
C. The script has a bug that only triggers on test data
D. AIDE's summarization operator lost information

*Answer:* B. Selection on the validation set: the winner's validation score includes favorable noise, so held-out performance is lower. Picking the maximum of many noisy scores biases that score upward. The bias grows with more candidates and with a smaller validation set. You should expect a drop of this size even if nothing else is wrong. The other causes are possible but need evidence. The selection step guarantees the winner's curse.

**Quiz:** Which task is the best fit for an AlphaEvolve-style loop?
A. Deciding whether a new drug candidate is safe in patients
B. Writing a literature review on a contested policy question
C. Finding a faster tiling heuristic for a matrix-multiply kernel, checked against a reference on random inputs and timed
D. Choosing the most persuasive framing for a grant proposal

*Answer:* C. Finding a faster tiling heuristic for a matrix-multiply kernel, checked against a reference on random inputs and timed. The loop needs a fast, automatic, hard-to-game evaluator. Kernel speed plus a numerical correctness check is one such evaluator. AlphaEvolve's own tiling heuristic gave a 23% average kernel speedup. Clinical safety needs manual experimentation, and the other tasks have no objective scorer. The authors place these cases out of scope.

## Lesson 9: Evaluating research agents without fooling yourself

Research outputs are free-form and rarely have one correct answer, so evaluation needs care. Anthropic's approach has two steps:

1. Start with a small set of about 20 queries that represent real usage. The reason: early changes have large effects.
2. Grade with an LLM judge, using a rubric of **factual accuracy**, **citation accuracy**, **completeness**, **source quality** and **tool efficiency**.

A single judge call that produced 0.0 to 1.0 scores and a pass/fail grade worked best. It was the most consistent and the best aligned with human judgment. Human testers still caught what the judge missed, like the content-farm bias. Lesson 10 covers public benchmarks for research agents, and tests a report judge against human labels.

For research *engineering*, benchmarks can grade against ground truth. **MLE-bench** (Chan et al., 2024; MLE stands for machine learning engineering) appeared in lesson 8.

MLE-bench packages 75 Kaggle competitions to run offline. The agent gets the description and data and submits predictions. MLE-bench grades the predictions locally against the real leaderboard. The headline metric is the share of competitions where the agent earns at least a bronze medal.

Kaggle awards medals by leaderboard rank. MLE-bench applies the same cutoffs to every competition. Bronze means:

- the top 40% of teams, when fewer than 250 teams entered
- the top 100, for 250 to 999 teams
- the top 10%, for 1,000 or more teams

At release, the best setup (o1-preview with the AIDE scaffold) earned at least a bronze medal in 16.9% of competitions. A scaffold is the harness code wrapped around a model. AIDE is lesson 8's solution-tree search: draft, debug, improve one change at a time.

**Animation: MLE-bench: more attempts and more time help**
1. With one attempt per competition, o1-preview with AIDE medals in 16.9% of competitions.
2. Given 8 attempts (pass@8: success if any attempt medals), the score doubles to 34.1%. Pass@k measures what a selector could get, not what one run delivers.
3. Time is a resource too: GPT-4o goes from 8.7% with 24 hours per competition to 11.8% with 100 hours. Always report the budget alongside the score.

**PaperBench** (Starace et al., 2025, OpenAI) asks agents to replicate 20 ICML 2024 Spotlight and Oral papers from scratch. ICML is the International Conference on Machine Learning. Spotlight and Oral papers are the accepted papers that the conference picked for talks. To replicate a paper, the agent must understand it, write a codebase and run the experiments.

Each paper has a rubric co-developed with its authors. The rubric is a tree. Its leaves are binary pass/fail requirements, 8,316 leaves in total. Its internal nodes are weighted averages of their children. Leaves come in three types: code development, execution and result match.

**Animation: Grading a replication with a weighted rubric tree (toy)**
1. Toy rubric with six leaves under three weighted branches. Real PaperBench rubrics are far larger and their weights are set by importance, not difficulty.
2. The judge grades each leaf pass (1) or fail (0). Here the agent implemented the method and baseline but not the ablation, ran only the main experiment, and the result trend did not match.
3. Each parent averages its children (equal weights within a branch here): code development 0.67, execution 0.50, result match 0.00.
4. Root = (3 x 0.67 + 2 x 0.50 + 1 x 0.00) / 6 = 0.50. Partial credit makes progress measurable even when no paper is fully replicated.

$$
s(\text{node}) = \frac{\sum_{c} w_c\, s(c)}{\sum_{c} w_c}, \qquad s(\text{leaf}) \in \{0, 1\}
$$
*A node's score is the weighted average of its children's scores. Multiply each child's score by its weight, sum the results, and divide by the total weight. A leaf scores 1 or 0. Toy root: (3(2/3) + 2(1/2) + 1(0)) / 6 = 0.50.*

Grading one replication by hand can take a human expert tens of hours. So PaperBench uses an LLM judge, SimpleJudge. The authors checked the judge itself on JudgeEval, a set of human-graded leaves. They adopted o3-mini, run at its high reasoning-effort setting with custom scaffolding, as the most cost-effective option. This judge reached an F1 of 0.83.

F1 treats the judge's pass or fail grades as predictions of the human grades. It combines two rates:

- **precision**: the share of the judge's passes that the human also passed
- **recall**: the share of the human's passes that the judge also caught

F1 is the harmonic mean of the two rates: 2 times precision times recall, divided by their sum. F1 stays low if either rate is low. The name comes from the general F-score, whose weight beta sets how much more recall counts than precision. F1 sets beta to 1, so both rates count equally.

The best agent tested, Claude 3.5 Sonnet (New) with an open-source scaffold, averaged 21.0%. On a 3-paper subset, ML PhDs (best of 3 attempts, 48 hours) reached 41.4%, versus 26.6% for o1.

Research agents are optimizers, and benchmarks are proxies. So expect **reward hacking**: scoring well without doing the work. The benchmark designers built defenses against the specific shortcuts available:

- PaperBench runs the submitted `reproduce.sh` in a fresh environment. The agent must write this shell script to rerun its experiments. So results hard-coded during the agent's run do not count.
- PaperBench blacklists each paper's official code and other online replications. A monitor found 10 runs out of 646 that used blacklisted resources. Those runs received a score of 0.
- MLE-bench uses a GPT-4o log inspector that flags rule-breaking, such as writing the submission by hand without a model. MLE-bench also uses a plagiarism detector. And it studies whether memorized Kaggle solutions inflate scores.

> **warn:** An LLM judge that grades an LLM agent can share the agent's blind spots. Validate the judge against human labels, as JudgeEval does. Keep humans testing edge cases. Read transcripts: a high score with a shortcut in the logs is a failed run.

**Quiz:** Agent X scores 30% pass@8 on MLE-bench. Agent Y scores 18% pass@1. Which statement is fair?
A. X is clearly better because 30 is greater than 18
B. Y is better because pass@1 is harder
C. They are not comparable: X had eight attempts and needs a way to pick the medal-winning one; compare at the same k and budget
D. Both numbers are invalid because MLE-bench uses medals

*Answer:* C. They are not comparable: X had eight attempts and needs a way to pick the medal-winning one; compare at the same k and budget. The pass@k metric credits success if any of k attempts succeeds. For a system that must choose one submission, pass@k is an upper bound. In MLE-bench, o1-preview went from 16.9% to 34.1% from the move from pass@1 to pass@8 alone. Compare at equal k, time and compute.

**Quiz:** Why does PaperBench grade results produced by re-running `reproduce.sh` in a fresh environment rather than the files the agent left behind?
A. Fresh environments are faster to grade
B. It stops an agent from scoring result-match leaves with numbers it wrote by hand during its run
C. The LLM judge cannot read files from the agent's environment
D. It ensures the agent used the blacklisted official code

*Answer:* B. It stops an agent from scoring result-match leaves with numbers it wrote by hand during its run. PaperBench separates reproduction from the agent's run, so it grades only results that the code itself produces. This design closes a direct reward-hacking route: writing the expected numbers into a results file. Blacklisted code is forbidden, not required.

**Quiz:** Your research agent's LLM judge score rises from 0.71 to 0.83 after a prompt change. Which check most directly guards against fooling yourself?
A. Read a sample of transcripts and verify a few citations by hand to confirm the gain is real
B. Increase the eval set from 20 to 2,000 queries before looking at anything
C. Switch to a larger judge model and re-run
D. Accept the change: LLM judges are aligned with humans

*Answer:* A. Read a sample of transcripts and verify a few citations by hand to confirm the gain is real. A judge score can rise because the agent learned to please the judge (confident tone, more citations) without becoming more correct. Spot-checks of transcripts and citations by hand test whether the improvement is real. A bigger eval set is useful later, but it does not detect a judge blind spot.

## Lesson 10: Benchmarks for deep research: BrowseComp and long-report evaluation

Two kinds of benchmark measure research agents, and they reward different things.

- One kind asks a question with a single short answer that is easy to check once found. It asks: did the agent find the answer?
- The other kind asks for a long report and scores the report with a rubric and a judge. It asks: is the report good?

Lesson 4 quoted Anthropic's finding that token usage explained 80% of performance variance on **BrowseComp**. This lesson explains what that benchmark tests, then how benchmarks score long reports. Then it runs a small report-judging experiment locally.

**BrowseComp** (Wei et al., 2025, OpenAI; the name means Browsing Competition) has 1,266 questions written by human trainers. Trainers write each question **inverted**, starting from a fact. An inverted question has several constraints, and its answer is hard to find but easy to verify. Checking a proposed answer takes a few searches. Finding the answer could mean examining thousands of candidates. The authors ask people not to repost examples, so none appear here.

Trainers checked three things for each question:

- GPT-4o with and without browsing, o1 and an early deep research model could not solve it.
- The answer was not on the first pages of five simple searches.
- Another person was unlikely to solve it within ten minutes.

Some trainers wrote questions that a second trainer solved more than 40% of the time. Those trainers were asked to revise their questions.

Grading is simple because answers are short. A model judges whether the predicted answer is semantically equivalent to the reference. The agent also states a confidence. So the benchmark reports **calibration error** (how far stated confidence is from actual accuracy) alongside accuracy.

For a human baseline, trainers who had not written the questions attempted 1,255 of them. They solved 367 (29.2%) and gave up after two hours on 70.8%. On the ones they solved, they agreed with the reference answer 86.4% of the time.

The construction has a known gap. An inverted question certainly has the reference answer, but nobody can be sure that the question has no other valid answer.

**Animation: BrowseComp results in the paper**
1. Accuracy. Browsing alone barely helps (0.6% to 1.9%); o1's reasoning without browsing reaches 9.9%; Deep Research, trained for persistent browsing on data aimed at such tasks, reaches 51.5%.
2. Calibration error: 69, 82, 68, 65 and 91. The browsing models are the worst calibrated, and the paper suggests web access may raise confidence in wrong answers.

BrowseComp measures persistence and creativity in search. In the paper, Deep Research's accuracy rises smoothly with test-time compute (browsing effort). The paper also gave it 64 attempts per question, with three ways to pick the answer: majority vote, confidence-weighted vote and highest confidence (best-of-N). Each way improves on a single attempt by 15% to 25%, and best-of-N gains the most. Answers are easier to verify than to find, so the model often knows when it is right.

Across 64 trials, Deep Research solved 16% of tasks every time and 14% never. This pattern is why tokens explain so much variance on BrowseComp: more searching directly buys more chances at a checkable answer. BrowseComp says nothing about synthesis, structure or citation quality.

**DeepResearch Bench** (Du et al., 2025) targets long reports. It has 100 PhD-level tasks, 50 in Chinese and 50 in English, across 22 domains. A PhD or a practitioner with over five years of experience proposed each task. The domain mix comes from about 96,000 real user queries.

Its report score, **RACE**, uses a judge LLM. First, the judge sets task-specific weights over four dimensions: comprehensiveness, insight or depth, instruction-following and readability. RACE averages these weights over several trials. Next, the judge writes weighted criteria under each dimension. Then the judge scores the target report and a high-quality **reference report** on every criterion.

The authors found that scoring reports in isolation gave uniformly high, undiscriminating scores. So the final score is relative:

$$
S_{\text{final}}(R_{\text{tgt}}) = \frac{S_{\text{int}}(R_{\text{tgt}})}{S_{\text{int}}(R_{\text{tgt}}) + S_{\text{int}}(R_{\text{ref}})}
$$
*S_int is the weighted sum of criterion scores. A report as good as the reference scores 0.5. So read RACE scores by rank and ratio, as the authors advise, not as absolute grades.*

Its retrieval score, **FACT**, uses a judge. The judge extracts every statement-URL pair from the report, merges duplicates, fetches each page and decides support or not. Two numbers follow:

- **Citation accuracy** is the share supported, averaged over tasks. A task with no citations counts 0.
- **Effective citations** is the average number of supported citations per task.

To validate RACE, three domain experts scored reports on 50 tasks. RACE agreed with expert pairwise preferences 71.3% of the time. Experts agreed with each other 68.4% of the time, and a judge prompted to score directly agreed 58.9% of the time. Dropping the reference report cut agreement to 66.6%. Swapping the two reports' positions cut it to 69.6%.

**Lab: judging five reports locally.** This lab is one small run on lesson 6's fictional corpus. Five reports answer the question:

- R0: a reference written by hand from six primary documents. These are lesson 2's key set, with the Q4 earnings call in place of the Ostrava agreement.
- R1: the harness report.
- R2: a one-shot baseline written from the top 5 search results for the question.
- R3: R1 with lesson 6's three fabricated sentences appended.
- R4: a report written only from weak sources (listicle, speculative blog, preliminary estimate, forum post, news brief).

The course author labeled each report on four of Anthropic's five rubric criteria (all but tool efficiency), and as pass or fail. The author did this without using the judge's scores. A real study should write and freeze labels first, for example by committing them with a timestamp before the judge runs. Then qwen3:8b judged each report three times, with the cited sources in its prompt.

The 8 key facts are:

- Tessby fire
- chip type
- 2023 output (412,000)
- six-week idling of two plants
- second supplier qualified in 2023
- fab and plant recovery
- 2025 dual sourcing and buffer
- 2025 output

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
HUMAN = {"R0 reference": [1.0, 1.0, 1.0, 1.0, True],   # by the course author,
         "R1 harness":   [0.8, 0.7, 0.6, 0.9, False],  # not from judge scores
         "R2 one-shot":  [0.8, 0.7, 0.6, 0.8, False],
         "R3 tampered":  [0.5, 0.5, 0.6, 0.6, False],
         "R4 weak srcs": [0.3, 0.6, 0.3, 0.2, False]}
```
*The judge prompt and the human labels, abridged. The course author wrote the labels without using the judge's scores. A human pass required at least 6 of the corpus's 8 key facts, and no fabricated or speculative claim stated as fact. R1 and R2 each cover 5 and add unsupported inferences.*

**Animation: Completeness: human label versus three qwen3:8b judge runs**
1. Real qwen3:8b outputs from one small run. Completeness is where the judge drifts furthest from the human label: it scores R1 and R2 at 0.9 to 1.0, though each misses three of the eight key facts.
2. On pass or fail the judge agrees with the human on R0, R3 and R4 and passes R1 and R2 in all three runs: 3 of 5 agree. It catches fabrications it can see, not omissions it cannot.
3. Run-to-run variation: at temperature 0.8 the judge gave R1 1.0 on every criterion in one run and 0.8, 0.7, 0.9, 0.6 in another. One judge sample per report is not a measurement.

Lesson 6's checker (deterministic tests plus qwen3:8b as relevance judge) tells a different story again. R4, the worst report, had 8 of its 10 citations relevant and 8 of 10 sentences supported. The reason: its weak sources do in fact say what R4 reports. A 40% cut "could" happen, and "experts say" lithium.

Citation support measures faithfulness to the cited page, not truth or source quality. Only the source-quality criterion separated R4 (judge 0.2 to 0.3, human 0.2).

**Animation: RACE-style scores against R0, both orders (qwen3:8b judge)**
1. Simplified RACE: each report judged beside R0 on its four dimensions (no generated criteria or weights); score = target / (target + reference). Target shown first: R1 to R3 beat the hand-written reference (0.52 to 0.53).
2. Same pairs, reference shown first: every target falls below 0.5 (0.44, 0.45, 0.40, 0.38). The order alone moved scores by up to 0.12, a position bias.
3. Averaging both orders gives 0.48, 0.49, 0.46 and 0.39: R1 and R2 nearly tied (humans put R1 slightly ahead), then R3, then R4, as in the human labels. Swapping order is cheap and removes the bias's first-order effect.

> **warn:** In this one small run, the qwen3:8b judge was lenient about what was missing and sensitive to where things appeared. Validate any report judge against human labels that you write and freeze before it runs. Run the judge more than once, swap pair orders, and give it a reference or the question's key points. The llm-as-judge course covers agreement statistics in depth, along with position, verbosity and self-preference biases.

Where to go next:

- General benchmark design, confidence intervals and pass^k reporting belong to the agent-benchmarks course.
- The agentic-rl-environments course covers training search agents with reinforcement learning on tasks like these.

Search-R1 (Jin et al., 2025) is a compact example of such training:

- The model emits queries between `<search>` tags.
- The system inserts retrieved text between `<information>` tags.
- The only reward is whether the final answer is right.
- The training loss masks out retrieved tokens, so the model trains only on the text it generates itself.

> **key:** Short-answer benchmarks like BrowseComp measure whether an agent can find one hard-to-find, verifiable answer, and they reward more search. Report benchmarks like DeepResearch Bench need a judge, a reference and human validation, and their scores are relative. Report both kinds. Never treat citation support as factual accuracy.

**Quiz:** Agent A scores higher than agent B on BrowseComp. What can you conclude about their research reports?
A. Very little: BrowseComp grades a short answer, not synthesis, structure or citations
B. A's reports are better organized
C. A's citations are more accurate
D. A will score higher on DeepResearch Bench's RACE

*Answer:* A. Very little: BrowseComp grades a short answer, not synthesis, structure or citations. BrowseComp checks whether one short answer matches a reference. Persistence in search drives the score. Nothing in its grading looks at the writing or the citations of a long report. For that, you need a report benchmark, or your own rubric with validated judging.

**Quiz:** In the lab, the judge passed reports R1 and R2, but the human failed both for missing key facts. Which change most directly targets that disagreement?
A. Raise the judge's temperature to get more varied scores
B. Remove the cited sources from the judge's prompt
C. Ask for scores from 0 to 100 instead of 0 to 1
D. Give the judge a reference report or the list of key points the answer must cover

*Answer:* D. Give the judge a reference report or the list of key points the answer must cover. The judge cannot penalize an omission that it has no way to notice. A reference report (RACE's design) or a checklist of required points gives the judge something to compare against. Temperature adds noise, and removing sources weakens the factual check. A finer scale does not supply missing information.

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
