# Conversational query refinement: tracking search state across turns

Keep a structured search state across a conversation: a tested LLM tracker for add, replace, remove and reset, grounded values, preferences and free text, references, topic shifts, empty results and JGA.

Search and retrieval · Core · 9 lessons · about 110 minutes · https://devdump.katkode.com/courses/conversational-query-state

Why it matters: Multi-turn refinement rewrites queries using chat state.

Prerequisites: [Query rewriting and decomposition](https://devdump.katkode.com/courses/query-rewriting.md), [LLM query parsing: natural language to structured filters](https://devdump.katkode.com/courses/llm-query-parsing.md)

## What you will learn

- Explain why last-message, append-only and transcript-concatenation designs lose or resurrect constraints across turns.
- Represent search state as a fixed filters schema and map each turn to add, replace, remove, reset or carryover per slot.
- Emit state diffs with schema-constrained function calling and build the query from the state in code.
- Write a tracker prompt with slot descriptions and exemplars, and test it with a per-operation table of expected diffs.
- Split state into hard filters, weighted preferences and free text, and compute relative edits from stored values.
- Resolve ordinal, attribute and set references against a stored list of shown results, and decide when to ask a clarifying question.
- Handle implicit topic shifts and empty results with visible relaxation suggestions while a user profile survives resets.
- Compute joint goal accuracy and slot accuracy for a session and explain why slot accuracy overstates quality.

## Lesson 1: Why a multi-turn search needs explicit state

A job seeker types five messages into a search assistant:

1. Senior backend engineer jobs in the US, at least 150k
2. now only remote ones
3. actually make it staff level
4. drop the salary limit
5. start over: data engineer roles in Canada

Only the first message is a complete search. Every later message is an **edit** to the search that is already running: it adds a constraint, changes one, deletes one, or throws everything away.

The prerequisite course rewrote a follow-up like *How does it elect a leader?* (after *What is Raft?*) into a standalone query that names Raft. That works when the query is a question. In filtered search the query is mostly a **set of constraints** (role, level, location, remote, minimum salary), and the user manages that set across turns. This course treats the set as an explicit, structured object, the **search state**, and updates it every turn.

Three designs that do not keep explicit state, and how each one breaks:

- **Last message only.** Search with whatever the latest message says. *now only remote ones* forgets role, level, location and salary.
- **Append only.** Accumulate every constraint ever mentioned. *drop the salary limit* has nothing to append, so the limit silently stays.
- **Concatenate the transcript.** Hand the whole chat to the retriever as text. Deleted constraints are still in the text, so a deletion looks the same as a mention.

**Animation: Matching jobs per turn in a 12-posting toy index**
1. Correct state tracking: 2, 1, 2, 3, 2 matches. Removing the salary limit at T4 lets the 135k staff job back in, so the count rises from 2 to 3.
2. Last message only: T2 searches just remote=true and returns 9 jobs of every role. T4 has no constraint at all and returns all 12. Every constraint the user built is lost.
3. Append only: identical until T4, where the salary limit is never removed. The user asked for more results and sees the same 2. Nothing errors; the system just ignores the request.

**Predict:** Under the append-only design, the user says *drop the salary limit* at T4 and the result count stays at 2. What will a typical user conclude, and what will your logs show?

*Answer:* The user concludes the assistant did not understand and either repeats themselves or leaves. Your logs show a successful query with results and no error, so the failure is invisible unless you evaluate the **state** itself. Silent wrong state is the main failure mode of conversational search, which is why lesson 9 measures state accuracy directly.

The research record agrees that context errors compound. In TREC CAsT 2019 (the Conversational Assistance Track of TREC, the Text REtrieval Conference, a yearly shared evaluation run by the US National Institute of Standards and Technology), each test item, called a **topic**, was a scripted conversation of user turns on one subject, and rankings were scored with NDCG@3 (normalized discounted cumulative gain at rank 3), a score for the top three results. Its name lists the steps of the computation: each result's relevance grade is its gain, the gain is discounted by rank (divided by the log base 2 of the rank plus 1, so the first result counts in full and the third counts half), the discounted gains are summed (cumulative), and the sum is divided by the best sum possible for that query (normalized), so 1 means a perfect top three.

Automatic systems fell from about 0.30 mean NDCG@3 at the first turn to about 0.23 by turn eight, a statistically significant 23% drop, while runs (a run is one system's submitted rankings) given manually resolved utterances, follow-ups that people had rewritten into standalone queries, ended statistically level with their first turn. The best manual run beat the best automatic one by about 35%. Understanding the conversation, not ranking, was the bottleneck.

Zamani et al.'s survey *Conversational Information Seeking* (CIS) draws the line this course uses. Task-oriented dialogue systems keep an explicit **frame**: a schema of typed slots and their values, updated by a task called **dialogue state tracking (DST)**. Open-domain conversational search usually has no such schema and relies on query rewriting instead. Job, product, flight and real-estate search all have a filter schema, so they sit on the task-oriented side, and the DST literature is the right toolbox.

**Animation: One turn of a stateful search assistant**
1. The tracker reads the new message together with the previous state, not just the message. Context lives in the state.
2. The tracker outputs a small diff (remove salary_min). Plain code applies it, so the update rules are deterministic and testable.
3. The query is built from the state, never from the raw chat text. The same state always produces the same query.
4. The ids of the results the user actually saw are saved too, so the next turn can resolve *the second one* (lesson 5).

> **key:** The state object, not the transcript, is the source of truth for what the user wants right now. The LLM proposes changes to it; code applies them; the query is a pure function of it.

> **warn:** Misconception: a good standalone rewrite makes state unnecessary. To handle *drop the salary limit*, the rewrite must restate every surviving constraint as text, and the search engine must parse those constraints back into filters. That is two lossy conversions per turn, and a deleted constraint can come back if either one slips.

**Quiz:** At T2 (*now only remote ones*) the last-message-only design returns 9 jobs. Why is this worse than returning zero?
A. Because 9 results are slower to rank than 0
B. Because the results look plausible, so the user may not notice that role, level, location and salary were all dropped
C. Because remote=true is an invalid filter on its own
D. It is not worse; more results always help recall

*Answer:* B. Because the results look plausible, so the user may not notice that role, level, location and salary were all dropped. Zero results signals a problem; 9 remote jobs of mixed roles look like an answer. Silent, plausible errors are the costly ones in conversational search, because neither the user nor the logs flag them.

**Quiz:** Which product is the best fit for explicit slot-based state tracking rather than pure query rewriting?
A. A job search with filters for role, level, location, remote and salary
B. An open-domain assistant answering follow-up questions about history
C. A chatbot that summarizes a single uploaded PDF
D. A spell checker

*Answer:* A. A job search with filters for role, level, location, remote and salary. Slot-based tracking needs a schema of constraints. The job search has one, which puts it on the task-oriented side of the line the CIS survey draws. Open-domain QA has no fixed schema and usually relies on rewriting.

## Lesson 2: The filters object and its four update operations

In DST, the **dialogue state** (also called the belief state) is the set of slot-value pairs that describe the user's goal so far. MultiWOZ, a dataset of about 10,000 human-human dialogues released by Budzianowski et al. in 2018, labels this state at every turn. The name means multi-domain Wizard-of-Oz: crowd workers played both sides, one as a customer with a booking goal and one as the system, the wizard, a person standing in for the machine. MultiWOZ 2.1 (Eric et al., 2019) is a corrected re-release of the same dialogues, a version many papers test on (lesson 9). Each slot is a domain plus a name, such as *hotel-area*. TRADE (Wu et al., 2019), short for transferable dialogue state generator, is a tracker that reads the dialogue and generates each slot's value, copying words from the dialogue when it can. TRADE's five-domain setup has 30 such slots and over 4,500 possible values.

For search, the state is a **filters object** with a fixed schema. Every slot is always present; a slot the user has not constrained holds `null`. Keeping all keys present makes diffs, comparisons and evaluation simple.

```
{
  "role": "backend engineer",
  "level": "senior",
  "location": "US",
  "remote": null,
  "salary_min": 150000
}
```
*The state after T1. remote is null: the user has said nothing about it, so no filter is applied.*

DST models distinguish two special values. **null** (TRADE calls it *none*) means the slot has not been mentioned. **dontcare** means the user said explicitly that any value is fine. TRADE's slot gate is a three-way classifier per slot over *ptr*, short for pointer (copy a value from the dialogue), *none* and *dontcare*. SOM-DST (Kim et al., 2020), short for selectively overwriting memory for DST, treats the previous state as a memory and overwrites only the slots that change. It goes one step further and predicts an **operation** per slot each turn: CARRYOVER, DELETE, DONTCARE or UPDATE. An LLM tracker gets the same four operations from the diff schema in lesson 3: a value in `set` is UPDATE, a slot named in `remove` is DELETE, the value `dontcare` (for slots whose type allows it) is DONTCARE, and leaving a slot null in `set` and out of `remove` is CARRYOVER.

$$
V_t^j = \begin{cases} V_{t-1}^j & \text{CARRYOVER} \\ \text{NULL} & \text{DELETE} \\ \text{DONTCARE} & \text{DONTCARE} \\ v & \text{UPDATE (new value } v\text{)} \end{cases}
$$
*SOM-DST's update rule for slot j at turn t: the new value is the old value under CARRYOVER, null under DELETE, dontcare under DONTCARE, and a newly generated value v under UPDATE. Only UPDATE needs a generated value; the other three are cheap.*

Product teams usually name four user-facing operations. They map onto the SOM-DST set:

- **add**: a null slot gets a value (*now only remote ones*). UPDATE.
- **replace**: a slot changes value (*make it staff level*). UPDATE.
- **remove**: a slot goes back to null (*drop the salary limit*). DELETE.
- **reset**: every slot goes to null, then new values are added (*start over*). DELETE on every filled slot, then UPDATE.

Every slot not touched is carried over. Carryover is the default, not something the model must decide to do.

**Animation: Slot value transitions**
1. Add: an unconstrained slot gets its first value. *now only remote ones* moves remote from null to true.
2. Replace: the slot already has a value and the user names another. *make it staff level* moves level from senior to staff. Old and new are both values, so this is an UPDATE.
3. Remove: the user deletes a constraint. The slot returns to null and the filter disappears from the query.
4. Dontcare: the user says any value is fine (*any level works*). For filtering it behaves like null, but it also records that the question was answered, so the system should not ask about it again.
5. Reset: every slot returns to null in one step, then the new message's values are added. Without it, old slots leak into the new search.

**Predict:** SOM-DST reports how often each operation occurs per slot per turn on the MultiWOZ 2.1 test set. Guess the order from most to least frequent, and guess which one the model is worst at.

*Answer:* CARRYOVER dominates (212,297 slot-turns, 96.04%), then UPDATE (8,399, 3.80%), DONTCARE (235, 0.11%) and DELETE (109, 0.05%). F1 scores each operation as a classification: precision is the share of predicted DELETEs that really were DELETEs, recall is the share of real DELETEs the model caught, and F1 is their harmonic mean, $2PR/(P+R)$, where P is precision and R is recall, so it is low when either is low. The test F1 follows the same order: 98.66, 80.10, 32.51 and **2.86** for DELETE. The rare operations are the ones models barely learn: with only 109 DELETE examples there is little training signal, and lesson 4 shows a prompted model failing the same way on turns like *drop the salary limit*.

**Animation: SOM-DST operations on MultiWOZ 2.1 test**
1. Share of all 221,040 slot-turn operations (percent). Almost every slot on almost every turn is simply carried over.
2. Test F1 per operation (from SOM-DST Table 5). DELETE scores 2.86: with only 109 examples to learn from, this tracker almost never gets a deletion right.

> **warn:** Deletes and resets are rare in training data and rare in casual testing, so they are the operations most likely to be broken in your system. Test them on purpose: write cases for *drop X*, *any X is fine*, *never mind the Y* and *start over*.

One more schema decision: is a slot **single-valued** or **multi-valued**? If location is a list, *also Canada* adds to it and *Canada instead* replaces it. If it is single-valued, both replace. Decide this per slot in the schema, because the tracker cannot guess it, and the same words produce different states under the two choices.

> **key:** Model the state as a fixed schema where every slot is present and null means unconstrained. Each turn applies one of a few explicit operations per slot, and carryover is the default.

**Quiz:** The user says *any seniority is fine*. Which state change is most faithful to what they said?
A. Leave level as it was (carryover)
B. Set level to null
C. Set level to dontcare
D. Reset the whole state

*Answer:* C. Set level to dontcare. Null and dontcare both remove the filter, but dontcare also records that the user answered the question. A system that later asks *which level?* would be asking something already answered. Carryover keeps the old filter, which is the wrong behavior here.

**Quiz:** Location is a multi-valued list currently holding [US]. The user says *also Canada*. What should the new value be?
A. [Canada]
B. null
C. dontcare
D. [US, Canada]

*Answer:* D. [US, Canada]. With a multi-valued slot, *also* adds to the list. [Canada] would be the result of *Canada instead*. The schema has to declare the slot multi-valued for this to work at all.

## Lesson 3: A five-turn session: diffs, state and generated queries

Now run the whole toy session. The tracker (an LLM, opened up in lesson 4) reads the previous state and the new message and emits a **diff**: which slots to set, which to remove, and whether to reset. Plain code applies the diff, and a query builder turns the state into a search query. The LLM never writes the query directly.

Why a diff instead of the full state? SOM-DST measured this: TRADE generates a value for all 30 slots every turn, while SOM-DST generates values only for slots it decides to UPDATE, 1.14 on average per turn on MultiWOZ 2.1 test. A diff is shorter, every change is explicit and auditable, and carryover cannot go wrong because the model never retypes unchanged slots.

Function calling (tool use) is a natural way to get a diff out of an LLM. You declare a tool whose input is a JSON Schema, a standard JSON document that describes what valid input looks like: which keys exist, the type of each, and which are required. The model returns a call with arguments matching it. Anthropic's API returns a `tool_use` block; setting `strict: true` on the tool makes sampling constrained to the schema: at each token step the decoder blocks any token that would break the schema, so a complete output always parses. OpenAI's strict mode requires `additionalProperties: false` (no keys beyond the declared ones) and every property in `required`, with optional fields written as a union with null (a type such as integer or null), which is why the schema below uses null for *no change*.

```
{
  "name": "update_search_filters",
  "description": "Edit the job search filters to match the user's latest message.",
  "strict": true,
  "input_schema": {
    "type": "object",
    "properties": {
      "reset": {"type": "boolean"},
      "set": {
        "type": "object",
        "properties": {
          "role":       {"type": ["string", "null"]},
          "level":      {"type": ["string", "null"]},
          "location":   {"type": ["string", "null"]},
          "remote":     {"type": ["boolean", "null"]},
          "salary_min": {"type": ["integer", "null"]}
        },
        "required": ["role", "level", "location", "remote", "salary_min"],
        "additionalProperties": false
      },
      "remove": {"type": "array", "items": {"type": "string", "enum": ["role", "level", "location", "remote", "salary_min"]}}
    },
    "required": ["reset", "set", "remove"],
    "additionalProperties": false
  }
}
```
*A diff tool. In set, null means no change for that slot; deletions go in remove, so the two meanings of null never collide.*

> **warn:** Strict mode guarantees the diff is **schema-valid**, not that it is **right**. A perfectly typed `{"remove": []}` for *drop the salary limit* is still a wrong state. Schema enforcement removes parsing failures; only evaluation (lesson 9) catches meaning failures.

**Animation: The state after each turn**
1. T1 *Senior backend engineer jobs in the US, at least 150k*: four adds. Query: "backend engineer" AND level:senior AND location:US AND salary_min>=150000. 2 matches (J1, J2).
2. T2 *now only remote ones*: one add, four carryovers. Query gains AND remote:true. 1 match (J1). The message never mentions backend or the US; the state supplies them.
3. T3 *actually make it staff level*: one replace. Query has level:staff instead of level:senior. 2 matches (J4, J12).
4. T4 *drop the salary limit*: one remove. The salary clause disappears from the query. 3 matches (J4, J5, J12): J5 pays 135k and was hidden before.
5. T5 *start over: data engineer roles in Canada*: reset, then two adds. Query: "data engineer" AND location:Canada. 2 matches (J8, J9).

Where did `150000` and `US` come from? The user typed *150k* and *in the US*. Turning surface strings into the canonical values the index stores is the normalization step of the query parsing prerequisite: a lookup and a similarity search in plain code, with the model never inventing an ID. In this session the tracker already emits clean values; lesson 6 covers the multi-turn cases, such as *bump it by 20k*, that need the stored value instead of the user's words.

```
T1  "backend engineer" AND level:senior AND location:US AND salary_min>=150000               matches: J1, J2
T2  "backend engineer" AND level:senior AND location:US AND remote:true AND salary_min>=150000 matches: J1
T3  "backend engineer" AND level:staff AND location:US AND remote:true AND salary_min>=150000  matches: J4, J12
T4  "backend engineer" AND level:staff AND location:US AND remote:true                          matches: J4, J5, J12
T5  "data engineer" AND location:Canada                                                          matches: J8, J9
```
*Generated queries and matches against the 12-posting toy index (computed by script; the query strings are a readable rendering, and a production builder emits structured clauses, as in lesson 6, never a string built from model output).*

**Animation: Applying the T4 and T5 diffs**
1. T4 starts from the T3 state. dict(state) copies it, so every slot is carried over unless the diff says otherwise.
2. remove lists salary_min, so that slot becomes None. Nothing else changes.
3. to_query skips None and dontcare slots, so the salary clause is simply absent.
4. T5 has reset=true: every slot is cleared before anything is set.
5. Then the two values from the message are added.
6. The new query carries nothing from the old search.

```
ONE = ["role", "level", "location", "remote", "salary_min"]
LISTS = ["exclude_companies"]

def empty():
    return {**dict.fromkeys(ONE), **{k: [] for k in LISTS}, "version": 0}

def apply_diff(st, d):
    n = empty() if d.get("reset") else dict(st)
    for k, v in d.get("set", {}).items():
        if v is not None: n[k] = list(v) if k in LISTS else v
    for k, vs in d.get("append", {}).items():
        n[k] = n[k] + [v for v in vs if v not in n[k]]
    for k in d.get("remove", []):
        n[k] = [] if k in LISTS else None
    n["version"] = st["version"] + 1
    return n

def to_query(s):
    p = ['"%s"' % s["role"]] if s["role"] not in (None, "dontcare") else []
    p += ["%s:%s" % (k, s[k]) for k in ("level", "location") if s[k] not in (None, "dontcare")]
    if s["remote"] is not None: p.append("remote:" + str(s["remote"]).lower())
    if s["salary_min"]: p.append("salary_min>=%d" % s["salary_min"])
    p += ["NOT company:" + c for c in s["exclude_companies"]]
    return " AND ".join(p)

turns = [{"set": {"role": "backend engineer", "level": "senior",
    "location": "US", "salary_min": 150000}},
    {"set": {"remote": True}}, {"set": {"level": "staff"}},
    {"remove": ["salary_min"]},
    {"reset": True, "set": {"role": "data engineer", "location": "Canada"}}]
s, h = empty(), []
for d in turns:
    s = apply_diff(s, d); h.append(s); print(s["version"], to_query(s))
a = apply_diff(h[3], {"append": {"exclude_companies": ["Hooli"]}})
b = apply_diff(a, {"append": {"exclude_companies": ["Globex"]}})
c = apply_diff(b, {"set": {"exclude_companies": ["Acme"]}})
print([x["exclude_companies"] for x in (a, b, c)])
```
*The full state machine, runnable (run here). set replaces a value, or a whole list for a list slot, and null in set means no change, as in the tool schema; append adds to a list without duplicates; remove empties a slot; reset starts from an empty state; every diff bumps version.*

```
1 "backend engineer" AND level:senior AND location:US AND salary_min>=150000
2 "backend engineer" AND level:senior AND location:US AND remote:true AND salary_min>=150000
3 "backend engineer" AND level:staff AND location:US AND remote:true AND salary_min>=150000
4 "backend engineer" AND level:staff AND location:US AND remote:true
5 "data engineer" AND location:Canada
[['Hooli'], ['Hooli', 'Globex'], ['Acme']]
```
*Its output. The five queries are the ones in the table above. The last line shows append twice on the T4 state (Hooli, then Globex) and then set replacing the whole list. To get append from an LLM, the diff tool gains an append field for list slots, as in lesson 4.*

**Predict:** Suppose the tracker misses the reset at T5 and emits only *set role = data engineer, location = Canada*. What query runs, and how many of the 12 postings match?

*Answer:* Level staff and remote true are carried over from the old search, so the query is `"data engineer" AND level:staff AND location:Canada AND remote:true`, which matches **1** posting (J9) instead of 2. The user asked for a fresh search and got one silently narrowed by constraints from a search they abandoned.

> **key:** Let the LLM decide **what changed**; let code decide **what the state is** and **what the query is**. This split makes carryover free, makes every change visible in logs, and turns the hardest part into a small, testable classification problem.

**Quiz:** In the diff schema above, `set` uses null to mean *no change*. What goes wrong if you also used `set.salary_min = null` to mean *remove the salary limit*?
A. Nothing, the two meanings are the same
B. The schema becomes invalid in strict mode
C. apply_diff cannot tell *leave salary alone* from *delete salary*, so either every turn deletes it or no turn can
D. The query builder would crash on null

*Answer:* C. apply_diff cannot tell *leave salary alone* from *delete salary*, so either every turn deletes it or no turn can. One value cannot carry two meanings. Keeping removals in their own list (or using an explicit operation enum per slot, as SOM-DST does) keeps *no change* and *delete* distinguishable.

**Quiz:** Which turn in the session is a replace rather than an add?
A. T2 now only remote ones
B. T3 actually make it staff level
C. T4 drop the salary limit
D. T1 the first search

*Answer:* B. T3 actually make it staff level. Level already held senior and changes to staff, so it is a replace. T2 fills a null slot (add), T4 empties a slot (remove), and T1 is four adds onto an empty state.

## Lesson 4: The tracker prompt: slot descriptions, examples and a test table

Lesson 3 treated the tracker as a box that turns a message into a diff. Open it for *drop the salary limit* at T4 and it holds six things: a description of every slot with its allowed values, the previous state as JSON, the list on screen, the last system and user turns, a few rules, and a handful of worked examples. Each part exists to prevent a specific mistake, and a small test table tells you whether it does.

The slot descriptions come from the **Schema-Guided Dialogue** (SGD) dataset of Rastogi et al. (2019): over 16,000 multi-domain conversations spanning 16 domains, in which every service supplies a **schema** listing its intents and slots with natural-language descriptions. A single model reads those descriptions as input instead of learning a fixed slot list, so a new service can be supported without new training data. Their baseline still did worse on services absent from training, mainly because those had many more out-of-vocabulary values (values never seen in training). For an LLM tracker the description and the list of allowed values are the only definition of a slot it gets.

```
You update the filters of a job search assistant.

Slots (null = not constrained):
- role: job title family. One of: backend engineer, frontend engineer, data engineer.
- level: seniority. One of: mid, senior, staff, or dontcare if the user says any level is fine.
- location: country the job is in. One of: US, Canada.
- remote: true if the user wants remote-only jobs.
- salary_min: minimum yearly salary in USD as an integer (150k = 150000).
- exclude_companies: list of company names the user wants hidden.

Output only the CHANGE to the state for the latest user message.
- set: slots whose value is added or replaced (null = no change).
- remove: slots the user wants dropped (back to null).
- append: company names to add to exclude_companies.
- reset: true only if the user starts a new search; then put the new search's values in set.
- open: position (1-based) in the shown list if the user asks about one result, else null.
Untouched slots are carried over automatically; do not repeat them.

Examples:
State: {"role": "frontend engineer", "location": "Canada", ...}
User: remote only please
Change: {"reset": false, "set": {"remote": true, ...}, "remove": [], ...}
(more examples)

Now the real turn.
State: {"role": "backend engineer", "level": "staff", "location": "US",
        "remote": true, "salary_min": 150000, "exclude_companies": []}
Shown: 1. J4 Umbrella 190k  2. J12 Vandelay 180k
System: Here are the matching jobs.
User: drop the salary limit
Change:
```
*The prompt used in the run below, with the examples shortened. Ollama's format option forces the reply into a JSON schema: lesson 3's diff plus append (for the list slot) and open (for an ordinal reference).*

The examples are the second lever. IC-DST (Hu et al., 2022) does dialogue state tracking by **in-context learning**: the model gets a task description and a few labeled example turns in its prompt and decodes the answer with no parameter updates. Three choices made it work. Each example and the test turn show the **previous state plus the latest turn**, not the whole dialogue. The label is the **state change**, which code applies by copying the previous state and running the add, delete and change operations. And the examples are **retrieved per test turn** from a labeled pool by a sentence-embedding retriever (SBERT) fine-tuned so that turns with similar state changes land close together.

**Animation: IC-DST ablation: what the examples show (JGA, %)**
1. From IC-DST Table 3 (100 MultiWOZ 2.4 dev dialogues, 5% of training data as the example pool, Codex). Context shown, then label type. Full-state labels: 45.0 with the whole dialogue as context, 47.9 with the previous state plus the latest turn.
2. Labeling examples with state changes instead: 52.0, 55.8 and 58.7. The best setup, previous state plus latest turn with change labels, is the design lessons 3 and 4 use.

Joint goal accuracy (JGA), defined in lesson 9, is the share of turns whose whole predicted state matches the gold (correct, human-labeled) state. MultiWOZ 2.4 is a later re-annotation of the MultiWOZ 2.1 validation and test sets, and Codex was an OpenAI GPT model trained on code. With 10 retrieved examples per prompt, IC-DST with Codex reached 48.35% joint goal accuracy on MultiWOZ 2.4 using 1% of the training dialogues as its pool, and 62.43% using all of them. The authors also point out the practical win: by adding or removing examples you can change the model's predictions and correct mistakes without retraining. That is how you fix a tracker that misses deletes.

How far does a general model get with no examples? Heck et al. (2023) prompted ChatGPT with a plain-language task description, slot names with short descriptions and value candidates for categorical slots, but no formal schema and no examples, and measured 31.5% zero-shot JGA on the MultiWOZ 2.1 test set, against close to 60% for the best supervised systems. Their error analysis names failures you will meet: **dontcare predicted too often**, slots the schema never listed, inconsistent normalization of values, and occasionally the full state instead of the requested update. They argue that no prompt guarantees the model reads input as intended, and expect in-context learning to become a tool for building dedicated trackers rather than a replacement for them; later work (FnCTOD, Li et al., 2024) framed tracking as function calling, the design in lesson 3, and improved on those zero-shot results, so measure your own model on your own table.

Now test your own. A **test table** lists cases of (previous state, message, expected state), two or more for most operations, with the rare ones (remove, dontcare, reset) overrepresented on purpose. The run below used qwen3:8b, a small open model, locally through Ollama, at temperature 0, with 14 cases (each with the list that was on screen at that point in the session) and three prompt versions: three examples of adds and replaces only; plus one example each of remove, dontcare, reset and append; plus one rule and one more remove example.

```
CASES = [  # (operation, previous state, shown list, message, expected state)
  ("add",      T1, SH1, "now only remote ones",         {**T1, "remote": True}),
  ("replace",  T2, SH2, "actually make it staff level", {**T2, "level": "staff"}),
  ("remove",   T3, SH3, "drop the salary limit",        {**T3, "salary_min": None}),
  ("remove",   T3, SH3, "never mind the remote filter", {**T3, "remote": None}),
  ("remove",   T3, SH3, "forget about the level",       {**T3, "level": None}),
  ("dontcare", T1, SH1, "any seniority is fine",        {**T1, "level": "dontcare"}),
  ("reset",    T4, SH4, "start over: data engineer roles in Canada",
               {**EMPTY, "role": "data engineer", "location": "Canada"}),
  ("append",   T4h, SH4h, "also hide Globex",
               {**T4h, "exclude_companies": ["Hooli", "Globex"]}),
  ("reference", T4, SH4, "tell me more about the second one", T4),  # open = 2
  # ... 14 cases in all
]
passed = defaultdict(list)
for op, prev, shown, msg, want in CASES:
    diff = tracker(prompt(EXAMPLES, prev, shown, msg))   # one LLM call
    got = apply_diff(prev, diff)   # flat append list, as in this tool
    got.pop("version", None)       # compare slots, not the counter
    passed[op].append(got == want)
for op, oks in passed.items():
    print(op, "%d/%d" % (sum(oks), len(oks)))
```
*An excerpt of the table and the loop. Each case carries the list that was on screen at that point in the session. A case passes when the applied diff gives exactly the expected state. Scoring states rather than raw diffs accepts harmless restatements.*

**Animation: How the adds-only prompt reproduces the T4 bug**
1. The real diff the adds-only prompt returned for *drop the salary limit*. It restates three slots and leaves remove empty: it has never seen an example of remove.
2. The applied set writes back values the state already had. Nothing changes.
3. The remove loop has nothing to do, so salary_min survives: exactly the append-only failure of lesson 1, now caused by the prompt.
4. The query still has the salary clause and returns J4 and J12 instead of J4, J5 and J12.

**Animation: Test table pass rate per operation, by prompt version (%)**
1. Adds-only examples: 10 of 14. All three removes fail, and one reset carries staff and remote into the new data engineer search, the bug lesson 3 predicted.
2. Plus one example each of remove, dontcare, reset and append: 12 of 14. Resets now pass, but only *drop the salary limit* among the removes, the one on the same slot as the remove example (*forget the pay requirement*).
3. Plus the rule *to drop a filter, name it in remove* and a two-slot remove example: 11 of 14. Two removes now pass, but both replaces fail: the model also lists untouched slots in remove. One remove still fails, in an instructive way (below).

**Predict:** With the final prompt, *forget about the level* comes back as level = dontcare instead of removing level. Is that a tracker bug, a label bug, or neither?

*Answer:* It is a **policy question** the table must settle. Both values drop the filter, so the query is identical; they differ only in whether the system may later ask about level (lesson 2). Heck et al. saw the same tendency in ChatGPT, which overpredicted dontcare. Decide what you want, write it in the slot description (*forget about X* means remove), and keep the case in the table so the decision stays tested.

> **warn:** Fourteen cases, one model, one run at temperature 0: these numbers show the mechanism, not a benchmark. They also show why the table gates every change: the remove rule fixed one remove and broke both replaces. A real table has hundreds of cases from logs (lesson 9) and is rerun on every prompt, model or schema change. Also avoid copying test phrases into the examples, or the table only measures memorization.

> **key:** The tracker is a prompt you engineer and test: describe every slot and its allowed values, show the previous state and the shown list, ask for the change only, include examples of every operation (especially the rare ones), and gate each prompt change on a per-operation test table.

**Quiz:** You add a visa_sponsorship slot (the employer sponsors a work visa). What has to change for the tracker to handle it reliably?
A. Only the JSON schema; the model will infer the meaning from the slot name
B. Only the examples; descriptions are optional
C. Nothing; LLM trackers generalize to new slots automatically
D. The schema and slot description (meaning, allowed values), a few examples that set and remove it, and test cases for add, remove and dontcare on it

*Answer:* D. The schema and slot description (meaning, allowed values), a few examples that set and remove it, and test cases for add, remove and dontcare on it. SGD's point is that the description is the slot's definition for the model, and IC-DST's that examples steer predictions without retraining. The schema alone lets the model emit the key but not know when. And without test cases nobody knows whether *no sponsorship needed* comes out as remove, dontcare or false.

**Quiz:** IC-DST retrieves examples whose state changes resemble the test turn's. Why is that a better similarity target than similar wording?
A. Because the model must produce a change, so the most useful examples are ones that demonstrate that kind of change, whatever words they use
B. Because wording similarity is too slow to compute
C. Because state changes are always longer than utterances
D. It is not better; IC-DST found surface similarity worked best

*Answer:* A. Because the model must produce a change, so the most useful examples are ones that demonstrate that kind of change, whatever words they use. *forget the pay requirement* and *drop the salary limit* share almost no words but the same change. IC-DST fine-tunes its retriever so that turns with similar changes are close, and its ablation shows change labels and previous state plus turn give the highest JGA.

## Lesson 5: Resolving the second one and those against what was shown

After T4 the assistant shows three jobs, sorted by salary:

1. J4, Umbrella, 190k
2. J12, Vandelay, 180k
3. J5, Hooli, 135k

The user replies *tell me more about the second one*, then *hide the Hooli one*, then *save those*. None of these words name a job. They point at **what the system showed**.

References in search sessions come in a few kinds:

- **Ordinal**: *the second one*, *the last one*. Needs the shown list in display order.
- **Attribute**: *the Hooli one*, *the remote one*. Needs the attributes of the shown items.
- **Set**: *those*, *these*. Needs the whole shown list.
- **Entity**: *that company*, *same team*. Needs the entity mentioned or shown most recently.

TREC CAsT shows why this matters for evaluation design. In 2019, organizers made later turns depend only on earlier user utterances, not on system responses, so topics stayed reusable. The biggest change in CAsT 2020 was that utterances refer to previous system responses, and the organizers had to supply a single **canonical response** per turn so every system was interpreted against the same shown content. Your system has the same problem: references are resolved against a specific response.

So the state needs a second part besides the filters: a **shown** record holding the ordered ids of the results on screen, tagged with the turn that produced them. The tracker sees this list with positions and attributes and outputs a reference such as *ordinal 2*; code maps it to an id.

**Animation: Resolving references after T4**
1. T4 runs as before. The app stores the filters and also the ordered ids shown: [J4, J12, J5] as shown list v4.
2. The app sends the message plus shown v4 with positions. The tracker returns a reference, not an id it typed itself. Code maps ordinal 2 to J12.
3. Read as the company, this attribute reference becomes a filter edit: add Hooli to an exclude_companies slot (to hide only this posting, store its id, J5, in a hidden list instead). The new results are J4 and J12, saved as shown v6.
4. *those* is a set reference. It resolves to the list on screen now, shown v6, so the app saves J4 and J12, not the three jobs from v4.

**Predict:** A developer resolves *the second one* by re-running the current query and taking result 2, instead of reading the stored shown list. In testing it works. What breaks in production?

*Answer:* Anything that changes the ranking between the two turns: a new posting is indexed, a job closes, a ranking model is updated, personalization differs, or the user changed the sort. Result 2 of a fresh run is then a different job from the one the user saw in position 2. References must resolve against the stored list the user actually saw, which is why that list is part of the state.

*those* has two readings that lead to different operations. In *save those* or *compare those*, it is a **set of ids**, frozen at the moment of the message. In *only those in Austin* it is a **constraint**: keep the current filters and add one. A useful test is whether the result should change if new postings arrive tomorrow. If yes, it is a filter; if no, it is a set of ids.

> **warn:** Do not ask the LLM to copy job ids out of text. Give it the shown list with positions and attributes and let it output a position or an attribute match; code does the lookup. A model that types ids can produce a well-formed id that was never shown.

> **key:** References point at a response, not at the conversation. Store the ordered ids you displayed, with a version, and resolve ordinals, attributes and *those* against that stored list.

**Quiz:** Shown list v4 is [J4, J12, J5]. The user says *hide the Hooli one*, and the assistant shows [J4, J12]. The user then says *open the second one*. Which job should open?
A. J5, because it was second in the original search
B. J12, because it is second in the list currently on screen
C. J12, because the tracker remembers it from the previous turn
D. Ask a clarifying question every time

*Answer:* B. J12, because it is second in the list currently on screen. Ordinals refer to the most recent list the user saw, here shown v6 = [J4, J12]. J12 happens to be second in both lists, but the reason it is right is the current list; the third option names the right job for the wrong reason, and would fail if the lists differed.

**Quiz:** Which use of *those* should become a filter edit rather than a frozen set of ids?
A. save those
B. email me those
C. only those that are remote
D. compare those

*Answer:* C. only those that are remote. *only those that are remote* narrows the search, and should keep working as postings change, so it is a constraint added to the filters. Saving, emailing and comparing act on the specific items on screen.

## Lesson 6: Values, preferences and free text across turns

The five-turn session hid three problems, because every value arrived clean and every constraint was a must-have. Here is a six-turn variant:

1. Backend engineer jobs in the US, at least 150k
2. preferably remote
3. something with Kubernetes
4. bump it by 20k
5. ideally fintech
6. not crypto

Turn 4 edits a stored number relative to itself. Turns 2 and 5 are wishes, not requirements. Turns 3 and 6 say what the job should involve, which no filter slot holds.

First, values. The normalization step recalled in lesson 3 (lookup, then similarity search, in plain code) runs on every diff, and one new case appears: the **relative edit**. *bump it by 20k* or *a bit higher* means nothing without the stored value, so the tracker should emit the kind of edit and the number, and code should compute the new value from the canonical value in the state, not from the user's earlier words.

```
def salary(edit, stored):
    kind, n = edit                    # ("abs", n) or ("delta", n)
    n = n * 1000 if n < 1000 else n   # product rule: bare 170 means 170k
    return n if kind == "abs" else stored + n

print(salary(("delta", 20000), 150000))   # bump it by 20k
print(salary(("abs", 170), 150000))       # at least 170
print(salary(("abs", 170000), 150000))    # at least 170k
```
*Run here: all three print 170000. The tracker only says which kind of edit and which number; the arithmetic happens in code on the stored value. The thousands rule is a product decision, so write it down and test it.*

> **warn:** Do not let the LLM do the arithmetic from the transcript. A model that rereads *at least 150k* and adds 20k works until the user has changed the salary with a filter chip, a click that never appears in the chat. Then it adds to a value that is no longer in the state. The state, not the transcript, holds the current value (lesson 9).

Second, wishes. *preferably remote* and *ideally fintech* are **soft constraints**: the user would rather have them but does not want to lose every other job for them. The query parsing prerequisite drew this line in Elasticsearch terms: hard constraints go in filter clauses that remove documents, while should clauses only add score and reorder what remains. The conversational part is the decision per turn. Hedges such as *preferably*, *ideally*, *would be nice* and *if possible* mark a preference; *only*, *must* and *at least* mark a filter.

So the state gets a **preferences** part holding a weight per wish, and the tracker's diff gains a field for it. Conversational recommender systems have long worked this way: Jannach et al.'s survey describes critiquing systems, where the user reacts to shown items with critiques such as *cheaper*, and one such system updates the weights of the attributes involved in each critique and then ranks items by multi-attribute utility, a weighted sum of how well each attribute satisfies the user.

Third, free text. *something with Kubernetes* and *not crypto* are not values of any slot: they describe content only text retrieval can match. Keep them as a **text** part of the state. When the user edits it (*more Terraform than Kubernetes*), produce the new standalone description from the old one plus the message, with the conversational rewriting technique from the query rewriting prerequisite, while filters stay structured. Keep exclusions in their own list: a plain keyword query for *not crypto* would match documents that contain *crypto*.

**Animation: The three-part state over the six turns**
1. T1: three filters. 5 jobs match (J1, J2, J4, J6, J12), all with score 0. Toy score, simplified: 1 if the text mentions the about term, plus each satisfied preference's weight.
2. T2 *preferably remote*: a preference with weight 1.0, not a filter. Still 5 jobs; the remote ones (J1, J4, J12) move above J2 and J6 instead of the on-site ones vanishing.
3. T3 *something with Kubernetes*: free text. J4 and J12 (remote and Kubernetes) score 2; J1, J2 and J6 score 1. Free text reorders here; it removes nothing.
4. T4 *bump it by 20k*: code computes 150000 + 20000 = 170000 from the stored value. J1 (160k) and J2 (155k) drop out: J4, J12, J6.
5. T5 *ideally fintech*: weight 0.5. J12 (remote, Kubernetes, fintech) rises to 2.5, ahead of J4 at 2.0 and J6 at 1.5.
6. T6 *not crypto*: an exclusion removes J4 (Umbrella, crypto custody). Final ranking: J12 (2.5), then J6 (1.5).

```
{"query": {"bool": {
  "filter": [
    {"term":  {"role": "backend engineer"}},
    {"term":  {"location": "US"}},
    {"range": {"salary": {"gte": 170000}}}],
  "should": [
    {"match": {"description": "Kubernetes"}},
    {"term":  {"remote":   {"value": true,      "boost": 1.0}}},
    {"term":  {"industry": {"value": "fintech", "boost": 0.5}}}],
  "must_not": [
    {"match": {"description": "crypto"}},
    {"term":  {"industry": "crypto"}}]}}}
```
*The T6 state compiled by code into an Elasticsearch bool query. With filter clauses present, minimum_should_match defaults to 0, so the should clauses are optional boosts, as the query parsing course showed. Real should clauses also score by text relevance, so the weights mean exactly what the toy score says only if each preference is wrapped in constant_score.*

**Animation: How each part of the state reaches the search engine**
1. Filters compile to filter clauses: a job that fails one is gone. These are the only parts that should hold must-haves.
2. Preferences and the about text compile to should clauses. They change the order of the jobs that passed the filters and never remove one.
3. Exclusions compile to must_not, which removes like a filter, so prefer a structured field such as industry where one exists: a text match on crypto also removes a posting that says no crypto experience needed. *not crypto* is a hard exclusion here; *ideally not crypto* would be a negative boost instead.

**Predict:** After T6 the user says *actually, remote only*. What changes in the three parts of the state, and which of the toy jobs remain?

*Answer:* The remote preference is removed and a remote filter is added: the same attribute moves from soft to hard. J6 is on-site, so it drops out, and J12 is the only job left. The tracker must emit both halves (remove the preference, set the filter); emitting only the filter leaves a dead preference in the state that would come back if the filter is later removed.

> **key:** Keep three parts: hard filters with canonical values, soft preferences with weights, and a standalone free-text description with its exclusions. Relative edits are computed in code from stored values, and each part compiles to its own clause type.

**Quiz:** After T1 the user says *remote would be nice*. What should the tracker emit?
A. A remote filter, because the user mentioned remote
B. A remote preference with a weight, because *would be nice* is a hedge: on-site jobs should rank lower, not disappear
C. Nothing, because the message has no hard constraint
D. A clarifying question, because every preference is ambiguous

*Answer:* B. A remote preference with a weight, because *would be nice* is a hedge: on-site jobs should rank lower, not disappear. Hedges mark soft constraints. A filter would remove J2 and J6, which the user never ruled out. Ignoring it loses information that should reorder results. Asking is costly and, by the cost model in the next lesson, unnecessary when a wrong guess (a boost) is cheap and visible.

## Lesson 7: When to ask a clarifying question instead of guessing

Sometimes a message has more than one reasonable state update. After T3 the user has just set two slots, level (T3) and remote (T2). If they now say *drop that*, the tracker cannot know which one. The system can guess, or it can take the initiative and ask: *Drop the staff level or the remote filter?* A system that can ask is called **mixed-initiative**.

Aliannejadi et al. (SIGIR 2019, the main conference of the Special Interest Group on Information Retrieval of the ACM, the Association for Computing Machinery) formalized asking clarifying questions in open-domain information-seeking conversations and built **Qulac**, named for questions for lack of clarity: over 10,000 question-answer pairs for 198 TREC topics with 762 facets. The topics come from the TREC Web Track (2009 to 2012), where each topic is a short query plus its facets, the distinct needs a user typing it might have. An ambiguous query has several unrelated meanings; a faceted query has one meaning but several narrower needs within it. With an oracle that always picks the best question, asking just one question improved retrieval by over 170% in P@1, precision at 1: the fraction of queries whose top result is relevant. Gains were larger for ambiguous queries than for faceted ones, and larger for shorter queries. The oracle is an upper bound; the paper also shows real selected questions that lowered performance.

Asking is not free. The CIS survey frames it as a decision the system makes at every step: ask a clarifying question, or show results. In a ten-blue-links interface (the classic results page of ten ranked links) a user can skip a clarification, but in a speech-only or single-answer interface the question costs a full turn. TREC CAsT 2022 added a mixed-initiative subtask in which the system could ask a clarifying or follow-up question instead of answering.

A simple cost model makes the decision concrete. Let $p$ be the probability that your best interpretation is wrong, $C_w$ the cost of acting on a wrong interpretation, and $C_a$ the cost of one extra question. Guessing has expected cost $p\,C_w$: with probability $p$ you pay $C_w$, otherwise nothing. Asking costs $C_a$. So ask exactly when $p\,C_w$ is greater than $C_a$, and dividing both sides by $C_w$ (a positive cost) turns that into a threshold on $p$ set by the ratio of the two costs: ask when $p$ is greater than $C_a / C_w$.

$$
\text{ask if } p \, C_w > C_a \text{, so if } p > \frac{C_a}{C_w}
$$
*Simplified: it ignores that a question can itself be misunderstood and that asking too often annoys users. Research systems learn this policy instead of fixing costs; in practice, estimate p by sampling the tracker a few times and measuring how often the applied states disagree.*

**Animation: Expected cost of guessing vs asking**
1. With Ca = 0.3 and Cw = 1, the lines cross at p = 0.3. Below it guessing is cheaper on average; above it, asking is.
2. A wrong guess that is cheap to undo (say an extra result the user can ignore, Cw = 0.4) pushes the threshold to 0.75. Guess and show the interpretation.
3. A wrong guess that is expensive (a reset that throws away a long session, Cw = 1.2) lowers the threshold to 0.25. Ask sooner.

Apply it to the session. At T2, *now only remote ones* after *in the US* has two readings: remote jobs open to US candidates (keep location) or remote jobs anywhere (drop location). In the toy index the first gives 1 match (J1) and the second gives 2 (J1, J7). A wrong guess costs one extra or one missing posting and is easy to see and fix, so guess the more literal reading and keep location.

**Predict:** After T3 the user says *drop that*. Both level and remote were set in the last two turns. Should the system guess or ask, by the cost model?

*Answer:* Ask. There are two nearly equally likely readings, so $p$ is close to 0.5, and a wrong guess removes a filter the user wanted while keeping the one they wanted gone; they may not notice which. With any asking cost below about half the cost of a wrong guess, asking wins. A short question listing the two options (*the staff level or the remote filter?*) costs one turn and fully resolves it.

> **tip:** Show the state as editable chips (backend engineer, staff, US, remote) next to the results. The user can see your interpretation and fix a wrong guess in one click. This lowers the cost of a wrong guess, which by the cost model lets you ask less often.

> **warn:** Do not ask about what the state already answers, or about slots marked dontcare. Repeated or redundant questions are the fastest way to make mixed-initiative feel worse than a plain search box.

> **key:** Ask when the readings are close in probability and a wrong guess is costly or hard to notice. Otherwise, guess the most literal reading, act on it, and make the interpretation visible.

**Quiz:** Your system asks a clarifying question whenever the tracker's top reading has confidence below 0.9. Users complain it asks too much. Using the cost model, what is the principled fix?
A. Raise the confidence threshold to 0.99
B. Never ask clarifying questions
C. Set the threshold per situation from the cost ratio: ask only when the chance of being wrong exceeds Ca / Cw, and lower Cw by showing editable filter chips
D. Ask two questions at once so the conversation is shorter

*Answer:* C. Set the threshold per situation from the cost ratio: ask only when the chance of being wrong exceeds Ca / Cw, and lower Cw by showing editable filter chips. A fixed confidence cutoff ignores how costly a wrong guess is. The threshold should be Ca / Cw, which is high when mistakes are cheap and visible. Raising the cutoff to 0.99 makes the system ask even more.

**Quiz:** In Qulac, which kind of query benefited more from clarification?
A. Ambiguous queries, more than faceted ones
B. Long, very specific queries
C. Faceted queries, more than ambiguous ones
D. Neither; clarification helped all queries equally

*Answer:* A. Ambiguous queries, more than faceted ones. Aliannejadi et al. found larger improvements for ambiguous topics than for faceted ones, and a negative correlation between query length and the best question's gain, so shorter queries need clarification more often.

## Lesson 8: Topic shifts and zero results across a session

Stateful search has two common dead ends. Here is the first. After T4 (backend engineer, staff, US, remote: 3 matches) the user types *what about data engineer roles?* There is no *start over*. Read it as a replace of role, and the query is data engineer, staff, US, remote, which matches **0** of the 12 toy postings. Read it as a new search, and data engineer alone matches **3** (J8, J9, J10). The same carryover that made the five-turn session work makes a topic shift look like an edit.

Signals that a message starts a new search instead of editing the current one:

- **Which slot it sets.** Changing the anchor slot (role, the thing being searched for) moves the need more than changing a modifier such as salary.
- **How much it restates.** A message that names most of a search (*data engineer roles in Canada, at least 120k*) is probably a new one.
- **Conflict with the rest of the state.** If keeping the other filters leaves nothing, they probably belonged to the old need.
- **Time since the last turn.** A message that arrives hours later is more often a new task.

Benchmarks contain such shifts too. In TREC CAsT 2019 one team (CMU) identified context shifts using the KL divergence, a measure of how different two probability distributions are, and the organizers noted that even manual runs dropped at turn 5, possibly because of shifting subtopics.

Then decide with the cost model from lesson 7. A wrong replace leaves staff, US and remote in place and shows an empty or tiny list: easy to see, cheap to fix if the screen offers the fix. A wrong reset silently discards constraints the user built, which is expensive because they may not notice. So when only the anchor slot changes and nothing is restated, take the literal reading (replace), and if it returns nothing, offer the new search as one of the suggestions shown below. Ask outright when both readings return results and the results differ a lot.

A reset clears the search, not the user. TREC iKAT 2023, the Interactive Knowledge Assistance Track that followed CAsT, gives each conversation a **Personal Text Knowledge Base (PTKB)**: a set of narrative sentences about the user, assumed to come from their earlier conversations with the system, and one of its tasks is ranking which PTKB statements matter for each turn. Its 2023 edition had 11 training and 25 test topics, each with 1 to 3 conversations by different personas. In a job assistant the equivalent is the profile: work authorization, *I never want to relocate*, saved jobs. These survive *start over*; filters, preferences, free text and the shown list do not.

**Animation: Session state versus persistent profile under a reset**
1. Before the reset. Session state (left) and long-lived user data (right) both feed the next query.
2. *start over* clears the three session parts: filters, preferences and the shown list (free text too, not drawn).
3. The profile and saved jobs are untouched. The new search for data engineers is still built with the user's work authorization, and their saved jobs are still saved.

The second dead end is the empty page. Constraints accumulate, so long sessions drift toward over-constraint. Go back to the state after T4 and let the next message be *only ones paying at least 200k*. Nothing matches: the best-paid remote staff backend job in the US pays 190k. The query parsing prerequisite's fallback ladder already has the basic move: on zero hits, **relax** one filter, rerun, and tell the user which one was dropped. A session adds two things: you know which constraint the user added last, and you can offer the options instead of choosing one.

**Animation: Matches after one change to the empty T4 + 200k state**
1. Computed by script on the 12-posting toy. Of the five one-filter removals, only dropping the 200k minimum or allowing on-site brings anything back; lowering the new minimum also works.
2. Show the non-empty options as suggestions: 190k gives J4, 180k gives J4 and J12, allowing on-site gives J6 at 200k. Dropping location, level or role would add a click that still shows nothing.

A reasonable default order: relax the value of the newest constraint first (190k, then 180k), because it caused the empty page; then offer older constraints, newest first; never offer constraints the product treats as never-relaxed, such as work authorization. Each suggestion is an ordinary diff, applied by code and logged when clicked. The conversational recommender survey by Jannach et al. describes both styles: a chatbot concept that asks the user to remove some preferences, and systems that relax constraints automatically and tell the user what was relaxed.

> **warn:** Do not relax silently. If the system quietly drops the 200k minimum and shows J4, J12 and J5, the user believes every job on screen pays at least 200k. That is the invisible state change lesson 1 warned about, and the state now disagrees with what the user thinks they asked for.

> **key:** A topic shift without *start over* looks like an edit; use the anchor slot, restatement, conflict and time as signals, and the cost model to choose. An empty page gets visible, counted relaxation suggestions, newest constraint first. A reset clears the session, never the profile.

**Quiz:** The user says *start over: frontend jobs in Canada*. Which stored items must survive the reset?
A. Everything, since the user may come back to the old search
B. Only the filters, because they are the expensive part to rebuild
C. Nothing; a reset should wipe all stored data
D. The profile (such as work authorization) and saved jobs; filters, preferences, free text and the shown list are cleared

*Answer:* D. The profile (such as work authorization) and saved jobs; filters, preferences, free text and the shown list are cleared. A reset ends one search need, not the relationship with the user. iKAT's PTKB models exactly this split: personal statements persist across conversations while each conversation's context does not. Keeping the old filters would leak them into the new search; wiping saved jobs would destroy the user's work.

**Quiz:** After T4 the user asks *what about data engineer roles?* The literal replace returns 0 jobs. What should the system show?
A. The empty page with suggestions, including *new search: data engineer (3 jobs)* and the per-filter relaxations
B. Silently reset and show the 3 data engineer jobs
C. The empty page with *no results*
D. An open question: *what do you mean?*

*Answer:* A. The empty page with suggestions, including *new search: data engineer (3 jobs)* and the per-filter relaxations. The empty literal result is itself evidence of a topic shift, and the suggestion makes the reset one click away. A silent reset might be right, but the user cannot see that staff, US and remote were dropped. A bare empty page and an open-ended question both make the user do the work the system could have done.

## Lesson 9: Storing state server-side and measuring it

Where does the state live between turns? Two designs:

- **Re-derive**: store only the transcript. Each turn, the model reads the history and outputs the **full** state. TRADE works like this: it encodes the recent dialogue history and generates a value for every slot every turn.
- **Stored state**: keep the state object on the server, keyed by session. Each turn, the model reads the previous state plus the latest turns and outputs a **diff**. SOM-DST works like this: its input is the previous turn, the current turn and the previous state, used as an explicit memory.

**Animation: Re-derive vs stored state**
1. Re-derive: stateless servers and self-healing (a mistake can be fixed next turn by re-reading), but input grows with every turn and every slot is regenerated, so an untouched slot can flip.
2. Stored: input stays small, only changed slots are produced, and UI actions (clicking a chip to remove a filter) update the state directly. But a wrong state persists until something corrects it.

Two practical points decide most real systems. First, users edit filters by **clicking**, not only by typing, and those edits are not in the chat transcript. A re-derive design must write UI events into the history, or the next turn will undo them. Second, stored state makes errors persistent. The common compromise is to store the state **and** an append-only event log of diffs and UI events per session, so you can replay, audit, re-derive when you change the tracker, and support *undo* or *go back to the previous search* by restoring an earlier version.

> **tip:** Version the state (turn number or counter) and send the version with each request. If two requests race, for example a chip click and a typed message, the server can reject the stale one instead of silently merging.

Evaluation measures the state directly, per turn. The TRADE paper reports the two standard metrics, defined as follows. **Joint goal accuracy (JGA)**: a turn counts as correct only if every slot in the predicted state matches the gold state exactly (gold means the correct state, written by human annotators). **Slot accuracy**: each slot is compared to its gold value separately, and the score is the fraction that match.

$$
\text{JGA} = \frac{1}{T}\sum_{t=1}^{T} \mathbb{1}\left[\hat{B}_t = B_t\right] \qquad \text{slot acc} = \frac{1}{TJ}\sum_{t=1}^{T}\sum_{j=1}^{J} \mathbb{1}\left[\hat{V}_t^j = V_t^j\right]
$$
*T turns, J slots, B the full state, V a single slot value; hats are predictions and the 1 is 1 when the match holds, else 0. JGA averages over turns whether the whole state matches; slot accuracy averages over every turn and slot whether that one value matches.*

**Animation: Per-slot correctness of two trackers on the toy session**
1. Tracker A reads *now only remote ones* as dropping location. The error is carried over until the reset at T5. Slot accuracy 22/25 = 0.88; JGA 2/5 = 0.40.
2. Tracker B gets T2 right but misses the delete at T4, keeping salary_min = 150000. Slot accuracy 24/25 = 0.96; JGA 4/5 = 0.80.

**Predict:** Tracker A's location error at T3 and T4 does not change the results at all (both give the same jobs as the gold state). Only T2 shows a wrong job (J7, a Canadian posting). If you evaluated only retrieval quality per turn, what would you conclude about tracker A, and why is that misleading?

*Answer:* Retrieval would look wrong only at T2 and perfect at T3 and T4, because the toy index has no non-US staff remote backend jobs. The state is still wrong on three turns, and the bug will surface as soon as such a posting exists. State metrics catch latent errors that end-to-end metrics hide; report both.

Slot accuracy is easy to inflate because most slots on most turns are null and simply carried over. TRADE on MultiWOZ reports 96.92% slot accuracy but 48.62% joint goal accuracy across 30 slots (MultiWOZ 2.0 figures). As a rough sanity check, if each slot were right independently with probability $a$, a turn would be fully right only if all J slots were, and independent probabilities multiply, so joint accuracy would be $a$ to the power $J$, $a$ multiplied by itself $J$ times; with $a = 0.9692$ and $J = 30$ that gives about 0.39. Real errors are correlated, so the measured 0.4862 is higher, but the lesson holds: JGA is the honest headline number.

**Animation: Joint accuracy if slot errors were independent**
1. With 30 slots, a = 0.9692 gives about 0.39 under independence. TRADE's measured JGA (0.4862) sits above the curve because real slot errors cluster in the same turns.
2. With 5 slots, like the toy schema, the same per-slot accuracy gives about 0.86. Bigger schemas make joint accuracy much harder to achieve.

Build your own evaluation set from real sessions: gold state after every turn, written by annotators. Report JGA, per-slot accuracy, and per-operation precision and recall, with deletes and resets broken out. Expect label noise: MultiWOZ 2.1 re-annotated the original data and changed over 32% of state annotations across 40% of dialogue turns, so double-annotate a sample and measure agreement before trusting small differences.

A cheap recipe for that set:

1. **Seed from logs.** Sample real sessions, making sure long sessions and sessions with chip clicks are in it.
2. **Label the change per turn.** Annotators see the previous gold state and write the diff, the same thing the tracker predicts; code accumulates the gold states.
3. **Add synthetic edge cases.** Removes, dontcares and resets are rare in logs (0.05% of slot-turns in the MultiWOZ 2.1 test set were DELETE), so write extra turns for them and report them as their own slice.
4. **Score state and results.** Report JGA, per-operation recall and, per turn, how well the predicted state's results match the gold state's results (set overlap, or nDCG with the gold results as the relevant ones).
5. **Gate prompt changes** on the test table from lesson 4: a new prompt ships only if no operation's recall drops.

**Predict:** Score tracker A's results per turn by set overlap: the size of the intersection over the size of the union of the predicted and gold result sets (the Jaccard index). What is it at T2, and at T3?

*Answer:* At T2 the gold state returns {J1} and tracker A's state, which dropped location, returns {J1, J7}: 1 shared job out of 2, so **0.5**. At T3 both return {J4, J12}, so **1.0**, although the state is still wrong. The result metric locates the turn where the user saw a wrong job; JGA locates every turn where the state was wrong. Report both.

> **key:** Store the state server-side with a version and an event log; evaluate it with joint goal accuracy and per-operation recall, not just slot accuracy or end-to-end clicks.

**Quiz:** Tracker X has 99% slot accuracy and 60% JGA. Tracker Y has 97% slot accuracy and 70% JGA, on the same data. Which better reflects how often a user sees a fully correct search?
A. X, because slot accuracy is higher
B. Y, because JGA counts a turn correct only when every slot is right, which is what the user experiences
C. They are equivalent
D. Neither metric relates to user experience

*Answer:* B. Y, because JGA counts a turn correct only when every slot is right, which is what the user experiences. One wrong slot makes the whole search wrong for the user. JGA measures exactly that. X's errors are spread across more turns, so although each slot is usually right, fewer complete states are.

**Quiz:** Your app stores only the chat transcript and re-derives state each turn. A user removes the remote filter by clicking its chip, then types *show staff roles too*. What is the likely bug?
A. The click is lost: the re-derived state brings remote back because the transcript still says only remote ones
B. The query builder crashes on a missing slot
C. Joint goal accuracy cannot be computed
D. There is no bug; re-derivation handles UI edits automatically

*Answer:* A. The click is lost: the re-derived state brings remote back because the transcript still says only remote ones. UI edits are not in the transcript unless you write them there. Re-deriving from text alone resurrects the removed filter. Either log UI events into the history or keep server-side state that the click updates directly.

## Sources

- [Budzianowski et al. (2018), MultiWOZ: A Large-Scale Multi-Domain Wizard-of-Oz Dataset](https://arxiv.org/abs/1810.00278)
- [Wu et al. (2019), Transferable Multi-Domain State Generator (TRADE)](https://arxiv.org/abs/1905.08743)
- [Kim et al. (2020), Efficient Dialogue State Tracking by Selectively Overwriting Memory (SOM-DST)](https://arxiv.org/abs/1911.03906)
- [Eric et al. (2019), MultiWOZ 2.1: state corrections and baselines](https://arxiv.org/abs/1907.01669)
- [Dalton, Xiong and Callan, TREC CAsT 2019 overview](https://arxiv.org/abs/2003.13624)
- [Dalton, Xiong and Callan, CAsT 2020 overview (TREC 2020)](https://trec.nist.gov/pubs/trec29/papers/OVERVIEW.C.pdf)
- [Owoicho et al., TREC CAsT 2022 overview: initiative and response generation](https://trec.nist.gov/pubs/trec31/papers/Overview_cast.pdf)
- [Zamani, Trippas, Dalton and Radlinski, Conversational Information Seeking](https://arxiv.org/abs/2201.08808)
- [Aliannejadi et al. (SIGIR 2019), Asking Clarifying Questions in Open-Domain Information-Seeking Conversations](https://arxiv.org/abs/1907.06554)
- [Claude docs: tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Claude docs: strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [OpenAI docs: function calling](https://developers.openai.com/api/docs/guides/function-calling)
- [Rastogi et al. (2019), Towards Scalable Multi-domain Conversational Agents: The Schema-Guided Dialogue Dataset](https://arxiv.org/abs/1909.05855)
- [Hu et al. (2022), In-Context Learning for Few-Shot Dialogue State Tracking (IC-DST)](https://arxiv.org/abs/2203.08568)
- [Heck et al. (2023), ChatGPT for Zero-shot Dialogue State Tracking: A Solution or an Opportunity?](https://arxiv.org/abs/2306.01386)
- [Jannach et al., A Survey on Conversational Recommender Systems](https://arxiv.org/abs/2004.00646)
- [Aliannejadi et al., TREC iKAT 2023: The Interactive Knowledge Assistance Track Overview](https://arxiv.org/abs/2401.01330)
- [Elasticsearch docs: Boolean query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-bool-query)
- [Ollama docs: structured outputs](https://docs.ollama.com/capabilities/structured-outputs)
- [Li et al. (2024), Large Language Models as Zero-shot Dialogue State Tracker through Function Calling (FnCTOD)](https://arxiv.org/abs/2402.10466)
