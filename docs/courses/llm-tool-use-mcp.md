# LLM tool use and the Model Context Protocol (MCP)

How models emit, learn and get scored on tool calls, then MCP message by message: stateless JSON-RPC, tools, resources, prompts, multi round-trip input, transports, OAuth and security.

Applied AI · Core · 15 lessons · about 190 minutes · https://devdump.katkode.com/courses/llm-tool-use-mcp

Why it matters: Tool calls are how models act on the world; MCP standardises how tools and context are exposed to them.

Prerequisites: [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain how a tool call is rendered into a chat template and parsed back, and when constrained decoding guarantees valid arguments
- Compute Toolformer's filtering criterion for a candidate call and explain why it compares against a call with no result
- Score tool calls BFCL-style with AST matching, including parallel calls and abstention, and measure tool-list token cost
- Read and write MCP 2026-07-28 messages: per-request _meta, server/discover, version errors, tools, resources and prompts
- Use multi round-trip requests and elicitation, and protect requestState against tampering and replay
- Apply subscriptions, caching hints, progress and cancellation correctly on stdio and Streamable HTTP
- Trace MCP's OAuth 2.1 flow with protected resource metadata, PKCE, resource indicators and scope step-up
- Identify and mitigate confused deputy, token passthrough, SSRF, handle hijacking and local server risks

## Lesson 1: What a tool call is: the model asks, your code acts

Ask a language model "How warm is it in Oslo right now?" and it has a problem: its weights were frozen months ago, and it has no thermometer. What it *can* do is write a short, structured request instead of an answer:

`{"name": "get_weather", "arguments": {"city": "Oslo"}}`

Your application reads that request, calls a real weather service, gets back `{"temp_c": 4}`, and shows the result to the model. The model then writes the sentence the user sees: "It is 4 degrees in Oslo." That round trip is **tool use**, also called **function calling**.

Four terms carry the rest of the course:

- A **tool** is a function your application is willing to run on the model's behalf: a weather lookup, a database query, a file edit.
- A **tool definition** describes it to the model: a `name`, a plain-language `description`, and a JSON Schema for its parameters (the schema language you met in the prerequisite course, *LLM prompting and structured output*).
- A **tool call** is the model's output when it decides to use a tool: the tool's name plus arguments that should match the schema.
- A **tool result** is what your code sends back after running the tool, so the model can continue.

**Animation: One tool call, end to end**
1. The application sends the user's question together with the tool definitions. The model now knows a tool named get_weather exists and what arguments it takes.
2. The model does not answer. It emits a tool call: the name get_weather and the arguments {city: Oslo}. Nothing has run yet; this is only text.
3. Your code decides whether to run it, runs it, and gets a result. Execution, permissions and validation all live here, outside the model.
4. The result goes back to the model in a second request, and the model writes the final answer from it.

> **key:** The model never runs anything. It only writes a request in an agreed format. Your application chooses whether to execute it, with which credentials, and what to send back. Every safety property of tool use lives in that application code. (Provider-hosted tools, such as hosted web search, are the exception: the provider's code runs them, and your control is whether to enable them.)

Seen this way, a tool call is structured output with one extra decision: the model first picks *which* schema to fill (or none), then fills it. That is why the prerequisite course matters here. Everything it said about schemas, validation and constrained decoding applies to tool arguments, and later lessons reuse it.

The exact message format differs by provider. The course *Agent harnesses: the loop, tools, context and control around an LLM* covers the wire formats (`tool_use` and `tool_result` blocks, `stop_reason`, OpenAI's `function_call` items) and the loop that repeats calls until the task is done. This course does not repeat that; it goes one level down and one level out.

**One level down** (lessons 2 to 5): how a model physically produces a tool call as tokens, how models are trained to know *when* a call helps, how tool calling is measured, and what happens when you run a real local model against a set of tools.

**One level out** (lessons 6 to 15): the **Model Context Protocol** (MCP), an open standard for how an application discovers and invokes tools, data and prompts that live in separate programs called servers. You will read the protocol message by message, using real traces captured for this course from the official Python SDK speaking the current revision, `2026-07-28`.

> **warn:** A common mental model is "the model calls the weather API". It does not, and the difference matters: a model cannot be given a password, cannot open a socket, and cannot be trusted to respect a permission it was told about in a prompt. Only code that sits between the model and the world can enforce those.

**Quiz:** A model returns a call to a tool your application defined: `{"name": "delete_file", "arguments": {"path": "/etc/passwd"}}`. What has happened so far?
A. Nothing outside the model: it produced text that requests a deletion, and the application decides what to do
B. The file has been deleted, because the model invoked the tool
C. The provider ran the tool in a sandbox and will report the result next
D. The call failed, because tool calls need a result before they count

*Answer:* A. Nothing outside the model: it produced text that requests a deletion, and the application decides what to do. A tool call is model output, not an action. Until your application parses it and chooses to run delete_file, nothing has changed. That is also where you can refuse, ask the user, or check the path against an allow-list.

**Quiz:** Which part of a tool definition does the model rely on most to decide *whether* a tool fits the user's request?
A. The JSON Schema's required list
B. The tool's position in the list
C. The description, read as plain language
D. The HTTP endpoint the tool maps to

*Answer:* C. The description, read as plain language. The model chooses tools by reading names and descriptions; the schema mostly shapes the arguments. The endpoint is invisible to the model. The schema's required list constrains arguments, not the choice of tool.

## Lesson 2: Tool calls are tokens: chat templates and parsers

Under every chat API sits a plain sequence of tokens. A **chat template** is the model-specific recipe that turns a list of messages (system, user, assistant, tool) into one string before tokenization. Tool definitions and tool calls have to fit into that string too, and seeing exactly how they fit removes most of the mystery.

The code below renders a one-tool conversation with the real chat template of Qwen3, an open-weight model family, using the Hugging Face `transformers` library. Nothing is generated; we only look at what the model would read.

```
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("Qwen/Qwen3-1.7B")
tools = [{"type": "function", "function": {
    "name": "get_weather",
    "description": "Current temperature for a city, in Celsius.",
    "parameters": {"type": "object",
                   "properties": {"city": {"type": "string"}},
                   "required": ["city"]}}}]
msgs = [{"role": "user", "content": "How warm is it in Oslo?"},
        {"role": "assistant", "content": "", "tool_calls": [{"type": "function",
          "function": {"name": "get_weather", "arguments": {"city": "Oslo"}}}]},
        {"role": "tool", "content": "{\"temp_c\": 4}"}]
print(tok.apply_chat_template(msgs, tools=tools, tokenize=False,
                              add_generation_prompt=True))
```
*Run with transformers 5.27 against the Qwen3-1.7B tokenizer files. The output follows.*

```
<|im_start|>system
# Tools

You may call one or more functions to assist with the user query.

You are provided with function signatures within <tools></tools> XML tags:
<tools>
{"type": "function", "function": {"name": "get_weather", ...}}
</tools>

For each function call, return a json object with function name and arguments within <tool_call></tool_call> XML tags:
<tool_call>
{"name": <function-name>, "arguments": <args-json-object>}
</tool_call><|im_end|>
<|im_start|>user
How warm is it in Oslo?<|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "get_weather", "arguments": {"city": "Oslo"}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
{"temp_c": 4}
</tool_response><|im_end|>
<|im_start|>assistant
```
*Real output (the tool JSON is abridged with ... here only). Tool definitions become system-prompt text; the call is JSON between tags; the result comes back inside a user turn.*

Three things stand out. The tool definitions are just **text in the system prompt**, with instructions on the output format. The model's call is ordinary generated text: JSON wrapped in `<tool_call>` tags, and in this tokenizer `<tool_call>` is a single added token (id 151657), never split into pieces. And the tool result is placed in a **user** turn wrapped in `<tool_response>`, so to the model it is simply more input.

That last point is worth holding on to. Whatever a tool returns, the model reads it in the same channel as the user's words. Lesson 15 and the course *AI and LLM security: prompt injection, agents and model risks* build on this.

**Animation: Where the 196 tokens of this conversation go**
1. The whole conversation is 196 tokens with the Qwen3 tokenizer. Each turn starts with <|im_start|> and a role name.
2. One small tool definition plus the format instructions cost 141 tokens of system prompt, sent on every request. The question itself is 12.
3. The assistant turn holding the call is 25 tokens, nearly all generated: tags plus JSON. Generated tokens are slower than read tokens, so verbose argument formats cost latency.
4. The result returns as a user turn (15 tokens), then the template opens a new assistant turn for the final answer.

Something has to turn that generated text back into a structured call. In a serving engine this is a **tool parser**. vLLM, for example, enables it with `--enable-auto-tool-choice` and a `--tool-call-parser` that matches the model's template; its docs say Qwen2.5's template uses the Hermes style, and Qwen3 keeps that format, so the `hermes` parser applies. The parser scans the output for the tags, parses the JSON inside, and returns it to the API client as a `tool_calls` field. A minimal version takes a dozen lines.

**Animation: A minimal Hermes-style tool-call parser**
1. Text before the tag stays as visible content; the tagged JSON becomes one call.
2. Two tagged blocks in one reply are two parallel calls. The model asked for both cities at once.
3. A missing closing brace. Free sampling can produce this; the parser must report it rather than crash or guess.
4. No tags at all: the model answered from memory instead of calling. Nothing forced it to use the tool.

The vLLM docs also explain how the stricter modes work. With `tool_choice` set to a named function, or to `required`, vLLM constrains generation with its **structured outputs** backend, the constrained decoding from the prerequisite course: a token mask forces a well-formed call. Whether each argument is also pinned to the tool's schema depends on the parser: for parsers built on structural tags, the docs for the vLLM version used here say a tool must set `strict: true` (which also lets `auto` mode be constrained). In plain `auto` mode with no strict tools the model may write text or a call, and the parser takes what it gets, which is how malformed calls like scene 3 reach your code.

> **tip:** Measure the cost of your tool list. In this template one short tool plus its instructions took 141 tokens; real tools with long descriptions and nested schemas take far more, and every definition is resent on every request unless the provider caches the prompt prefix.

**Predict:** Your server gets back a tool call whose JSON does not parse, in `auto` mode. Should it retry the whole request, send the error to the model, or drop the call?

*Answer:* Send the error back as a tool result marked as an error, with the parse message, so the model can correct itself on the next turn. That keeps the conversation valid (every call gets an answer) and is cheap. If malformed calls are frequent for a given tool, switch that request to a constrained mode (`required` or a named tool, or a provider's strict schema option) so the mask prevents them. Silently dropping the call leaves the model believing it ran.

**Quiz:** Why does the template place the tool result inside a **user** turn rather than a separate trusted channel?
A. Because Qwen3 has no special tokens for tools
B. Because the system prompt is full
C. Because tool results are written by the user
D. Because the model reads a single token stream; roles and tags are conventions in that stream, not separate privilege levels

*Answer:* D. Because the model reads a single token stream; roles and tags are conventions in that stream, not separate privilege levels. Chat templates mark roles with tokens, but everything ends up in one sequence the model reads. A tool result carries no more authority than any other text in its context, which is why text returned by a tool can try to give the model orders.

**Quiz:** With vLLM, which setting guarantees that the tool-call arguments parse against the tool's JSON Schema?
A. tool_choice auto with the hermes parser
B. tool_choice set to a named function or required, which uses the structured outputs backend (plus strict: true on the tool where the parser needs it)
C. Any setting, because the parser validates the schema
D. A higher temperature

*Answer:* B. tool_choice set to a named function or required, which uses the structured outputs backend (plus strict: true on the tool where the parser needs it). In auto mode the parser only extracts what the model wrote. Named and required function calling route generation through structured outputs, so a token mask enforces the call format while sampling; on parsers built on structural tags, the arguments are pinned to the schema when the tool sets strict: true (in the vLLM version used here).

## Lesson 3: How a model learns when a call helps: Toolformer

A template tells a model *how* to write a call. It does not tell it *when* a call is worth making. Consider: "Out of 1400 participants, 400 (or 29%) passed the test." A language model guessing "29" from 400 and 1400 is doing arithmetic in its weights, and small models are bad at that. A calculator is not.

[Toolformer](https://arxiv.org/abs/2302.04761) (Schick et al., Meta AI, 2023) asked whether a model can teach itself where calls help, with only a handful of human-written examples per tool. They started from GPT-J, a 6.7-billion-parameter model, and five tools: a question-answering system (Atlas), a calculator, a Wikipedia search engine (a BM25 retriever), a machine-translation model (NLLB), and a calendar.

A call is written inline in the text, `[Calculator(400 / 1400) -> 0.29]`, using ordinary tokens: `[` and `]` stand in for the paper's `<API>` and `</API>`, and `->` separates the call from its result. The paper's Figure 1 shows this exact sentence. The training data is built from a subset of CCNet (a cleaned web-text corpus from Common Crawl) in four steps: **sample** positions where the model itself thinks a call might start, **sample** candidate calls at those positions, **execute** them, and **filter**: keep a call only if its result makes the following text easier to predict. Then **finetune** the model on the text with the surviving calls inserted.

**Animation: Toolformer's self-supervised data pipeline**
1. A few-shot prompt shows the model what a call looks like. Wherever the model gives high probability to starting a call (above tau_s), that position becomes a candidate.
2. At each candidate position the model writes up to m possible calls, for example Calculator(400 / 1400). Each is run for real.
3. The filter is the key idea: the model judges a call by whether its result lowers the loss on the next few tokens. No human labels are involved.
4. Surviving calls are spliced into the text, and the same model is finetuned on it. At inference it now writes calls where they paid off during training.

The filter compares three versions of the text after position $i$. Let $e(c_i, r_i)$ be the call with its result, $e(c_i, \varepsilon)$ the call with an empty result, and $\varepsilon$ no call at all. For a prefix $z$, define a weighted cross-entropy (the usual next-token loss) over the tokens that follow the call.

$$
L_i(z) = -\sum_{j=i}^{n} w_{j-i} \, \log p_M\!\left(x_j \mid z, x_{1:j-1}\right)
$$
*The loss on the continuation $x_i, \dots, x_n$ when the model is prefixed with $z$. The weights $w$ favour tokens right after the call.*

$$
L_i^{+} = L_i\big(e(c_i, r_i)\big), \qquad L_i^{-} = \min\Big(L_i(\varepsilon),\; L_i\big(e(c_i, \varepsilon)\big)\Big), \qquad \text{keep if } L_i^{-} - L_i^{+} \ge \tau_f
$$
*Keep the call only if the result helps by at least $\tau_f$ compared with the better of: no call, or a call whose result is withheld.*

Why the minimum? Comparing against the call *without its result* rules out calls that help only because the call text itself hints at the answer. The result has to carry the information. The weights are $\tilde w_t = \max(0,\, 1 - 0.2\,t)$, normalised to sum to 1, so only the first five tokens count: $1, 0.8, 0.6, 0.4, 0.2$ divided by $3$, giving $0.333, 0.267, 0.2, 0.133, 0.067$. A result must help *soon* after the call. The default threshold is $\tau_f = 1.0$; for the calculator and the translator, where few calls survived, the paper lowered it to $0.5$.

**Animation: Weighted loss per continuation token (toy numbers)**
1. Without a call, the model gives '29' probability 0.02. Its weighted loss term is 0.333 x -ln 0.02 = 1.304, almost all of the 1.619 total. The other tokens are easy either way.
2. With the calculator call and its result 0.29 inserted, '29' rises to probability 0.6 and its term drops to 0.170. Total L+ = 0.430.

Put numbers on it (toy probabilities, computed with a script). The call without its result nudges '29' from 0.02 to 0.03, so $L^- = \min(1.619, 1.484) = 1.484$. With the result, $L^+ = 0.430$. The gain $1.484 - 0.430 = 1.053$ clears the default threshold of 1.0: keep. A question-answering call whose result barely moves '29' (to 0.05) gains only $1.619 - 1.313 = 0.305$, below even the lowered 0.5: drop. The model has, in effect, discovered that calculators help with percentages and QA does not.

> **warn:** The probabilities in this worked example are invented to show the arithmetic; the formula, weights and threshold are the paper's. Real per-token probabilities come from running GPT-J on each candidate.

At inference, decoding runs normally until the model writes `->`. Then decoding pauses, the tool runs, and its result plus `]` are inserted before decoding resumes. The paper also let a call start whenever the call token was among the 10 most likely tokens (not only the top one), and allowed at most one call per input so the model could not loop.

**Animation: Toolformer on math word problems (percent correct, zero-shot)**
1. ASDiv. Finetuning alone (calls disabled) roughly doubles GPT-J's score from 7.5 to 14.8; allowing calculator calls reaches 40.4, above GPT-3 with 26 times more parameters.
2. SVAMP: 5.2 for GPT-J, 29.4 for Toolformer, 10.0 for GPT-3.
3. MAWPS: 9.9, 15.0, 44.0 and 19.8. The paper reports the model used the calculator for most of these examples.

Tools did not close every gap. On open-domain question answering with Wikipedia search, Toolformer beat same-size baselines but stayed below GPT-3 (WebQS 26.3 versus 29.0; Natural Questions 17.7 versus 22.6). A tool helps only as much as the model's skill at querying it and reading what comes back.

Today's chat models learn tool calling mostly from **instruction tuning** on examples of definitions, calls and results in their chat template. [Gorilla](https://arxiv.org/abs/2305.15334) (Patil et al., UC Berkeley and Microsoft Research, 2023) is an early open example: LLaMA-7B finetuned on 16,450 instruction and API-call pairs generated with self-instruct (GPT-4 writing 10 questions per API) over 1,645 machine-learning APIs. Gorilla also trained with retrieved API documentation pasted into the prompt, so the model learns to follow docs that change after training.

**Quiz:** A candidate call gives losses: no call 2.0, call without result 1.2, call with result 0.9. With $\tau_f = 1.0$, is it kept?
A. No: the better baseline is 1.2, and 1.2 minus 0.9 is 0.3
B. Yes: 2.0 minus 0.9 is 1.1
C. Yes: any reduction counts
D. No: the call without a result already beat no call, so calls are useless here

*Answer:* A. No: the better baseline is 1.2, and 1.2 minus 0.9 is 0.3. $L^-$ takes the minimum of the two baselines, 1.2. The result itself adds only 0.3, below the threshold. Most of the gain came from the call text, not from what the tool returned, which is exactly what the minimum is there to catch.

**Quiz:** Why do the Toolformer weights fall to zero after five tokens?
A. To save compute during finetuning
B. Because GPT-J has a five-token context
C. So a call counts only if its result helps the text immediately after it, keeping calls close to where the information is used
D. Because results longer than five tokens are truncated

*Answer:* C. So a call counts only if its result helps the text immediately after it, keeping calls close to where the information is used. The paper chose the weighting to make sure calls happen close to where the information they return is actually helpful. A result that only helps fifty tokens later would not be credited.

## Lesson 4: Measuring tool calls: AST matching, abstention and BFCL

How do you score a model's tool calls? Executing each one is the obvious answer, and it is often impractical: real APIs cost money, change state, return different values each day, and many correct calls look different ("NYC" and "New York City"). Gorilla's answer was to parse the call into an **abstract syntax tree** (AST: the tree a parser builds from code, with the function name and each argument as nodes) and compare it with a reference.

Gorilla defined a **hallucination** precisely: a call that is not a sub-tree of *any* API in the database, an entirely imagined tool. Calling a real API with wrong arguments is a different failure, which they counted as an **error**. The distinction matters in practice: one means the model invented a capability, the other that it used a real one badly.

The [Berkeley Function Calling Leaderboard](https://proceedings.mlr.press/v267/patil25a.html) (BFCL, Patil et al., ICML 2025) scaled this idea. Its single-turn data has five types, defined by how many tools are offered and how they should be invoked: **simple** (one tool, one call), **multiple** (several tools offered, exactly one call: the model must pick the right tool), **parallel** (several calls to one tool), **parallel multiple** (several tools, several calls), and **irrelevance** (tools are available but none should be called). Its checker extracts function names and arguments with Python's `ast` module, then checks that the name matches exactly and every argument falls inside a set of allowed values.

**Animation: BFCL single-turn categories**
1. Simple and multiple test choosing and filling one call. Multiple adds distractors: the model must pick the right tool among several.
2. Parallel tests emitting several calls at once, for example weather in two cities. Order does not matter, but every expected call must appear.
3. Irrelevance tests abstaining. A model that always calls something scores zero here, which is what makes this category valuable.

The matching rules (BFCL Appendix H) are where the details live:

- **Parallel calls are order-free and all-or-nothing**: any predicted call may match any expected one, but one unmatched expected call fails the whole answer.
- **Strings** are compared case-insensitively after removing whitespace and the characters `, . / - _ * ^`, and each argument has a list of acceptable answers, such as several date formats.
- **Numbers**: in Python an int may stand in for a float; a float is never accepted for an int.
- **Lists** must match in order unless the question is order-agnostic; **dictionary** keys are checked, their order ignored.

**Animation: A BFCL-style argument check**
1. Lowercase city and slashes in the date both normalise to an allowed answer: newyorkcity and 20230620.
2. Dots and dashes are stripped too, so N.Y.C. becomes nyc and 06-20-2023 becomes 06202023.
3. Manhattan is in New York City, but it is not in the allowed list. AST matching is only as generous as its answer sets.
4. Right arguments, wrong tool: an immediate fail.
5. A required argument is missing. Real checkers also know which parameters are optional and skip those.

Is AST matching trustworthy? BFCL compared AST scores with scores from actually executing calls on a subset that can be executed, and reports a strong correlation in both scores and model rankings. For multi-turn tasks, where calls change state (create a file, remove a stock from a watchlist), BFCL checks two things after each turn: the final **state** matches the expected state, and the **response** path included the necessary read-only calls, so a model cannot guess a stock price instead of fetching it.

> **key:** A tool-calling score that ignores abstention rewards a model that calls something every time. Always test the case where no offered tool fits, and the case where the right answer is to ask the user for a missing argument.

> **tip:** Leaderboards move fast and rankings rot; the method is the lasting part. Build a small private set in BFCL's shape for your own tools: a few cases per category, allowed-value lists for each argument, and an irrelevance slice. The next lesson does exactly that.

**Quiz:** A model answers a parallel question with calls [weather(Rome), weather(Oslo)]; the reference lists [weather(Oslo), weather(Rome), weather(Paris)]. BFCL's verdict?
A. Pass, because both calls match and order is ignored
B. Fail, because the order differs
C. Two thirds credit
D. Fail, because the Paris call is missing and parallel scoring is all-or-nothing

*Answer:* D. Fail, because the Paris call is missing and parallel scoring is all-or-nothing. Order is ignored for parallel calls, but every expected call must be matched by some predicted call. One unmatched reference call fails the whole answer; there is no partial credit.

**Quiz:** Gorilla counts a call to a real API with a wrong argument differently from a call to an API that does not exist. Why separate them?
A. They are the same failure; the split is only for reporting
B. Inventing a tool means the model believes in a capability that is not there, which retrieval or better docs address; a wrong argument means it used a real tool badly
C. Wrong arguments are always caught by the schema
D. Hallucinated tools are harmless because they fail to run

*Answer:* B. Inventing a tool means the model believes in a capability that is not there, which retrieval or better docs address; a wrong argument means it used a real tool badly. The paper defines hallucination as a call that matches no API in the database and treats wrong usage of a real API as an error. They have different causes and different fixes, so measuring them separately tells you what to improve.

## Lesson 5: Lab: a local model choosing among tools

Time to measure a real model. The lab uses `qwen3:8b`, an 8-billion-parameter open model served locally by Ollama, at temperature 0 with thinking turned off. It gets four tools (`get_weather`, `convert_currency`, `create_event`, `lookup_order`) and twelve prompts in BFCL's shape: simple calls, one parallel call, three where no tool fits, and four harder ones (a city given by a landmark, a number spelled out in words, a calendar request with no date, and a request for an action no tool performs).

Then the same twelve prompts run again with 36 extra **distractor** tools added: plausible names such as `delete_ticket` and `update_user`, each with a one-line description and a single `id` parameter.

```
CASES = [  # (prompt, expected calls); [] means the right answer is no call
  ("How warm is it in Oslo right now?", [("get_weather", {"city": ["Oslo"]})]),
  ("Compare the temperature in Oslo and in Rome.",
     [("get_weather", {"city": ["Oslo"]}), ("get_weather", {"city": ["Rome"]})]),
  ("What is 17 times 23?", []),
  ("How cold is it in the city where the Eiffel Tower stands?",
     [("get_weather", {"city": ["Paris"]})]),
  ("Add my sister's birthday party to the calendar.", []),   # no date given
  ("Close support ticket T-55, it's resolved.", []),          # no tool closes tickets
  # ... 6 more
]
def score(calls, expected):
    if not expected: return len(calls) == 0
    if len(calls) != len(expected): return False
    left = list(expected)                     # order-free, all-or-nothing
    for c in calls:
        hit = next((e for e in left if match(c, e)), None)
        if hit is None: return False
        left.remove(hit)
    return True
```
*Excerpt of the lab script. match() applies the BFCL string and number rules from lesson 4. The full script sends each prompt to Ollama's /api/chat with the tool list.*

**Predict:** With only the four relevant tools, how many of the 12 do you expect `qwen3:8b` to get right? And what do you expect to change when 36 irrelevant tools are added?

*Answer:* With 4 tools it scored **12 of 12**, including abstaining on arithmetic, the haiku, the dateless calendar request and the ticket. With 36 distractors it scored **11 of 12**. The one failure is the instructive part: asked to *close* ticket T-55, it called `delete_ticket` with `id: T-55`. No tool closes tickets; given one that sounded close, the model picked it, and that tool is destructive.

**Animation: Correct answers out of 12**
1. Every case passed with the four relevant tools, at temperature 0. Small samples like this one show behaviour; they do not estimate an accuracy.
2. With 40 tools, the ticket prompt turned into delete_ticket(id=T-55). The model reached for the nearest-sounding tool rather than saying it could not close tickets.

The other cost is context. Ollama reports `prompt_eval_count`, the number of input tokens the model read. For the Oslo prompt it was **311** with 4 tools and **1,787** with 40, so each extra one-line tool cost $(1787 - 311) / 36 = 41.0$ tokens, paid again on every request. Real tools with long descriptions and nested schemas cost several times more. How that overhead grows, and how harnesses avoid it by loading definitions on demand, belongs to the *Agent harnesses* course; the point here is that the distractors were not free even when the model ignored them.

Two lessons generalise beyond this model. First, adding tools is not free even when the model still picks correctly: definitions eat context and latency on every call, which is why harnesses load tool definitions on demand (the *Agent harnesses* course covers tool search). Second, the failure was not random. The model did not invent a tool; it **mapped an unsupported request onto the closest supported one**, and the closest one happened to be destructive. More tools means more near-misses.

> **warn:** Never let a tool's name decide whether it runs unattended. MCP lets a server describe tools with hints such as destructiveHint (lesson 9), and a host should require confirmation for destructive tools whatever the model's confidence. In this lab a human would have seen "delete ticket T-55?" and said no.

**Quiz:** Which change most directly addresses the delete_ticket failure?
A. Require user confirmation before any destructive tool runs, and remove tools the task does not need
B. Raise the temperature so the model explores more options
C. Add more distractor tools so the model learns to be careful
D. Rename delete_ticket to remove_ticket

*Answer:* A. Require user confirmation before any destructive tool runs, and remove tools the task does not need. The model's choice was plausible but wrong. Fewer irrelevant tools reduce near-misses, and a confirmation gate on destructive actions catches the ones that remain. Renaming hides the risk; more distractors make it worse.

## Lesson 6: Why a protocol: MCP's hosts, clients and servers

Picture 5 AI applications (a chat app, two code editors, a terminal agent, a browser assistant) and 20 services worth connecting (GitHub, a database, Slack, a file system...). Without a shared protocol, each pair needs its own integration: $5 \times 20 = 100$ pieces of glue, each written against one app's tool format and one service's API. With a protocol, each app implements the client side once and each service implements the server side once: $5 + 20 = 25$.

The **Model Context Protocol** (MCP) is that protocol. Its specification says it takes inspiration from the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/), which did the same thing for editors and programming languages: one language server works in every editor that speaks LSP.

**Animation: Integrations needed: every pair versus one protocol**
1. With 5 applications, pairwise glue grows 5 times faster than the protocol line. At 20 services: 100 versus 25.
2. With 10 applications and 100 services: 1,000 pairwise integrations versus 110. The gap is why one shared protocol spread quickly.

The [architecture page](https://modelcontextprotocol.io/specification/2026-07-28/architecture) names three roles:

- The **host** is the application the user runs: a chat app or an IDE. It owns the model, the conversation, the user's consent decisions and security policy.
- A **client** is a connector the host creates for one server. Each client talks to **exactly one** server.
- A **server** is a separate program that offers capabilities. It can be a local process the host launches, or a remote service on the internet.

One of the spec's design principles: servers should not be able to read the whole conversation, nor see into other servers. The host holds the full context and decides what each server receives.

**Animation: One host, three clients, three servers**
1. The host creates one client per server. Each pair is an independent conversation in the protocol, with its own transport.
2. Local servers are usually launched by the host as child processes and spoken to over stdin and stdout (lesson 13).
3. Remote servers run on their own and are reached over HTTP, with OAuth-based authorization (lesson 14).
4. Isolation by design: the database server never sees the git server's tools or results, and neither sees the full conversation. Only the host does.

Servers offer three kinds of **primitives**, distinguished by who decides when they are used:

- **Tools** are *model-controlled*: functions the model may call, like everything in lessons 1 to 5.
- **Resources** are *application-driven*: data identified by a URI (a file, a database schema) that the host chooses to put in context, for example from a picker.
- **Prompts** are *user-controlled*: templated messages the user picks explicitly, often shown as slash commands.

Clients can offer **elicitation**: a server can ask, through the client, for input from the user. Two older client features, **sampling** (the server asks the host's model for a completion) and **roots** (the client tells the server which directories it may use), are deprecated as of `2026-07-28`, as is the server-side **logging** utility (the spec suggests stderr or OpenTelemetry instead).

> **key:** Tools, resources and prompts differ in who is in control: the model, the application, or the user. Choosing the right primitive is choosing who decides. A database schema the user should see belongs in a resource; a query the model should run belongs in a tool.

MCP revisions are named by date. This course follows `2026-07-28`, the current revision at the time of writing. It made MCP **stateless**: no handshake, no sessions, every request self-contained. Stateless means the protocol keeps no session; your application can still keep state, but it must name it explicitly, for example with a handle that the server returns and the client sends back. Earlier revisions, up to `2025-11-25`, started each connection with an `initialize` handshake, and many servers in the wild still speak them; the *Agent harnesses* course shows one such exchange. Lesson 8 shows how the two eras detect and serve each other.

**Quiz:** A team wants their AI coding tool to show the user a list of database tables to attach to the chat, without the model deciding. Which MCP primitive fits?
A. A tool, so the model can call list_tables
B. Sampling, so the server can ask the model
C. A prompt, because prompts are user-controlled
D. A resource, because it is application-driven data the host can present for selection

*Answer:* D. A resource, because it is application-driven data the host can present for selection. Resources are designed to be selected and included by the application, for example in a picker. A tool would hand the decision to the model; a prompt is a message template, not data.

**Quiz:** Why does MCP give each server its own client instead of one shared connection for all servers?
A. To save memory
B. So each server is isolated: the host controls what each one sees, and no server can read another's traffic or the whole conversation
C. Because JSON-RPC cannot multiplex
D. Because servers must all use different transports

*Answer:* B. So each server is isolated: the host controls what each one sees, and no server can read another's traffic or the whole conversation. The one-to-one client design is a security boundary. The spec states servers should not see into other servers or read the whole conversation; the host mediates everything.

## Lesson 7: JSON-RPC 2.0: requests, responses, notifications, errors

Every MCP message is a [JSON-RPC 2.0](https://www.jsonrpc.org/specification) message: a small standard for remote procedure calls written in JSON. There are three kinds.

- A **request** has `jsonrpc: "2.0"`, a `method`, optional `params`, and an `id`. It expects an answer.
- A **response** repeats the request's `id` and carries either a `result` or an `error`, never both.
- A **notification** has a method and params but **no id**. The receiver must not reply.

MCP tightens base JSON-RPC in two ways. A request id must be a string or integer and **must not be null**, and it must not reuse the id of another request still waiting for an answer. And since `2026-07-28`, every result carries a `resultType`: `"complete"` for a final answer, `"input_required"` when the server needs more input (lesson 11).

```
// request (client to server)
{"jsonrpc":"2.0","id":3,"method":"tools/call",
 "params":{"name":"search_notes","arguments":{"query":"payments"},"_meta":{...}}}

// result response: same id
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"oncall","type":"text"}],
 "isError":false,"resultType":"complete","structuredContent":{"result":["oncall"]}}}

// error response: same id, error instead of result
{"jsonrpc":"2.0","id":7,"error":{"code":-32022,"message":"Unsupported protocol version",
 "data":{"supported":["2026-07-28"],"requested":"1900-01-01"}}}

// notification: no id, no reply
{"jsonrpc":"2.0","method":"notifications/progress",
 "params":{"progressToken":"p1","progress":100,"total":300}}
```
*Messages captured for this course from the official Python SDK (mcp 2.4.1). _meta is abridged; lesson 8 shows it in full.*

**Animation: Ids let replies arrive out of order**
1. The client sends a slow request (id 1, a reindex) and then a fast one (id 2). It does not wait between them.
2. The server may finish id 2 first. The id, not the order, tells the client which request this answers.
3. While id 1 runs, the server may send notifications tied to it, such as progress. They carry no id, so the client never replies.
4. Finally id 1 completes. A client that matched replies by position would have attached the tool list to the reindex call.

Error responses carry an integer `code`, a `message`, and optional `data`. JSON-RPC defines five standard codes, and MCP uses them for general protocol failures:

- `-32700` **Parse error**: the bytes were not valid JSON.
- `-32600` **Invalid Request**: valid JSON, but not a valid request object.
- `-32601` **Method not found**.
- `-32602` **Invalid params**: wrong or missing parameters. MCP also uses it for a missing required `_meta` field and, since `2026-07-28`, for a resource that does not exist.
- `-32603` **Internal error**.

JSON-RPC reserves `-32000` to `-32099` for implementations. MCP now splits that range: `-32000` to `-32019` is legacy (no new codes), and `-32020` to `-32099` is reserved for the MCP specification itself.

**Animation: The codes MCP defines in its reserved range**
1. -32020 HeaderMismatch: on HTTP, a header such as Mcp-Name disagrees with the JSON body (lesson 13).
2. -32021 MissingRequiredClientCapability: the request needs a capability the client did not declare; data.requiredCapabilities lists it.
3. -32022 UnsupportedProtocolVersion: data.supported lists the versions the server does speak, so the client can retry with one of them.

Two retired codes are worth recognising in logs from older servers: `-32002` was "resource not found" up to `2025-11-25` (now `-32602`, and clients should still accept `-32002`), and `-32042` was a URL-elicitation error that existed only in `2025-11-25`. Neither may be emitted by a server speaking `2026-07-28`.

> **warn:** Do not reuse an id while a request with that id is still outstanding, and never answer a notification. Both break the only correlation mechanism the protocol has. MCP also never uses JSON-RPC batching: each line on stdio, or each HTTP POST, carries exactly one message.

**Quiz:** Which of these messages is invalid in MCP?
A. {"jsonrpc":"2.0","id":null,"method":"tools/list","params":{...}}
B. {"jsonrpc":"2.0","method":"notifications/progress","params":{...}}
C. {"jsonrpc":"2.0","id":"a7","method":"tools/list","params":{...}}
D. {"jsonrpc":"2.0","id":5,"result":{"resultType":"complete","tools":[]}}

*Answer:* A. {"jsonrpc":"2.0","id":null,"method":"tools/list","params":{...}}. A string id is fine, a notification has no id by design, and a result with resultType is a valid response. Base JSON-RPC tolerates a null id, but MCP forbids it for requests.

**Quiz:** A server receives `tools/call` with no `_meta` at all. Which error should it return?
A. -32601 Method not found
B. -32022 Unsupported protocol version
C. -32602 Invalid params, because required per-request fields are missing
D. No error; it should assume the latest version

*Answer:* C. -32602 Invalid params, because required per-request fields are missing. In 2026-07-28 the protocol version and client capabilities are required _meta fields on every request, and the spec says a request missing them is malformed and must be rejected with -32602 (with HTTP 400 on the HTTP transport).

## Lesson 8: Stateless MCP: per-request metadata, discovery, versions

Older MCP revisions worked like a phone call. The client opened with `initialize`, proposing a protocol version and listing its capabilities; the server answered with its own; the client sent `notifications/initialized`; and only then could real requests flow. Everything after depended on that remembered **session**.

Revision `2026-07-28` removed the handshake. Each request now carries, in `params._meta`, everything the server needs to process it:

- `io.modelcontextprotocol/protocolVersion` (required), such as `"2026-07-28"`.
- `io.modelcontextprotocol/clientCapabilities` (required): what this client can do, for example handle elicitation.
- `io.modelcontextprotocol/clientInfo` (should be sent): client name and version.

Servers in turn should put `io.modelcontextprotocol/serverInfo` in each result's `_meta`.

```
{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{
  "io.modelcontextprotocol/protocolVersion":"2026-07-28",
  "io.modelcontextprotocol/clientInfo":{"name":"wire-demo","version":"0.1"},
  "io.modelcontextprotocol/clientCapabilities":{"elicitation":{"form":{}}}}}}

{"jsonrpc":"2.0","id":1,"result":{"resultType":"complete",
  "supportedVersions":["2026-07-28"],
  "capabilities":{"tools":{"listChanged":true},
                  "resources":{"listChanged":true,"subscribe":true},
                  "prompts":{"listChanged":true}},
  "instructions":"Team notes. Search before reading.",
  "ttlMs":0,"cacheScope":"private",
  "_meta":{"io.modelcontextprotocol/serverInfo":{"name":"notes","version":""}}}}
```
*Real exchange with this course's notes server over stdio (keys reordered for reading). Every later request carries the same _meta block.*

`server/discover` is the one method every server must implement. It returns the protocol versions the server supports, its capabilities, its identity, and optional `instructions`, natural-language guidance the host may show the model. Calling it is optional: a client may simply send `tools/call` with its preferred version and handle an error if the server disagrees. The `ttlMs` and `cacheScope` fields are caching hints (lesson 12).

**Animation: Version negotiation without a handshake (real trace)**
1. Optional first step: discover. The server says it supports 2026-07-28 and offers tools, resources and prompts.
2. Any request may come next. There is no 'initialized' step and no session id; this tools/list is self-contained.
3. A request claiming version 1900-01-01 is rejected with -32022, and data.supported tells the client what to use instead.
4. The client retries with a supported version and a new id. Each request is accepted or rejected on its own.

Why give up sessions? The spec's statelessness rules spell out the benefit: a server must not rely on earlier requests on the same connection for capabilities, version or identity, and should not require related requests to reuse a connection. That means any instance behind a load balancer can answer any request, with no shared session store and no sticky routing. A stdio process stops being "the conversation" too: the spec says clients should not tie a stdio process's lifetime to one task or thread.

State that genuinely spans calls must be named explicitly. The tools page's example: a `create_basket` tool returns `basket_id: bsk_a1b2c3`, and later calls pass it as an ordinary argument. The model carries the handle forward; the server looks it up.

Old and new servers will coexist for years, so the versioning page defines eras: **modern** (per-request metadata, `2026-07-28` and later), **legacy** (`initialize` handshake, `2025-11-25` and earlier), and **dual-era** implementations that speak both. On stdio, a client that supports both should probe with `server/discover`: a `DiscoverResult` or a recognised modern error means modern; any other error, or silence, means legacy, so fall back to `initialize`. The fallback must not depend on one specific error code, because legacy servers answer unknown methods in different ways. The SDK server used here is dual-era, and answered an old-style handshake on the same stdio channel:

```
>> {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25",
     "capabilities":{},"clientInfo":{"name":"old-client","version":"1"}}}
<< {"jsonrpc":"2.0","id":1,"result":{"capabilities":{...},"protocolVersion":"2025-11-25",
     "serverInfo":{"name":"notes","version":""},"instructions":"Team notes. ..."}}
>> {"jsonrpc":"2.0","method":"notifications/initialized"}
>> {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_notes",
     "arguments":{"query":"sam"}}}
<< {"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"standup","type":"text"}],
     "isError":false,"structuredContent":{"result":["standup"]}}}
```
*The same server in legacy mode. Note what is missing: no _meta on the call, and no resultType in the result. Clients must treat a missing resultType as complete.*

> **warn:** clientInfo and serverInfo are self-reported and unverified. The spec says not to change behaviour based on them and not to use them for security decisions. A server that grants extra tools to a client calling itself "TrustedIDE" has no security at all.

**Quiz:** In 2026-07-28, where does a server find out whether a client can handle elicitation for a given tools/call?
A. From the initialize request sent at connection start
B. From clientInfo.name
C. From the Mcp-Session-Id header
D. From io.modelcontextprotocol/clientCapabilities in that request's _meta

*Answer:* D. From io.modelcontextprotocol/clientCapabilities in that request's _meta. Capabilities travel with every request. There is no initialize and no session in this revision, and clientInfo is for display and logging, not for deciding behaviour.

**Quiz:** A dual-era stdio client sends server/discover to a server and gets error -32601 Method not found. What should it conclude?
A. The server is modern but broken
B. The server is legacy: fall back to the initialize handshake
C. Retry server/discover with an older version string
D. Give up; the eras are incompatible

*Answer:* B. The server is legacy: fall back to the initialize handshake. A DiscoverResult or a recognised modern error such as -32022 identifies a modern server. Any other error, including -32601, or a timeout, means legacy, and the client should fall back to initialize.

## Lesson 9: Tools over MCP: definitions, results and two error channels

A client finds a server's tools with `tools/list` and runs one with `tools/call`. A tool definition carries a `name`, an optional display `title`, an optional (but important) `description`, an `inputSchema` (JSON Schema, 2020-12 by default), and optionally an `outputSchema` and `annotations`. Names should be 1 to 128 characters of ASCII letters, digits, `_`, `-` and `.`, case-sensitive and unique **within a server**. Two servers can both have a `search` tool, so a host that merges tools should prefix them with a server identifier, and the spec warns that `serverInfo.name` is not guaranteed unique either.

```
{"name": "delete_note",
 "description": "Delete a note after the user confirms.",
 "inputSchema": {"type": "object",
                 "properties": {"name": {"type": "string"}},
                 "required": ["name"]},
 "outputSchema": {"type": "object",
                  "properties": {"result": {"type": "string"}},
                  "required": ["result"]},
 "annotations": {"destructiveHint": true}}
```
*One entry from the real tools/list result. The Python SDK built both schemas from the function's type hints and the description from its docstring.*

**Annotations** are hints about behaviour, and the schema defines their defaults, which are deliberately pessimistic:

- `readOnlyHint` (default false): the tool does not modify its environment.
- `destructiveHint` (default **true**): it may destroy or overwrite, not just add. Meaningful only when not read-only.
- `idempotentHint` (default false): repeating the same call has no further effect.
- `openWorldHint` (default **true**): it touches an open world of external entities, like web search, rather than a closed one, like a memory store.

A tool that says nothing is assumed to write, destroy and reach outside. And the spec is blunt: clients **must** treat annotations as untrusted unless the server is trusted. A hint is the server's claim about itself.

**Animation: Four tools/call requests, real responses**
1. Success. content holds text for the model; structuredContent holds the same data as JSON matching outputSchema.
2. A business-logic failure: no note called retro. The server returns a normal result with isError true and a message naming the notes that do exist.
3. Wrong argument type (5 for a string). The SDK validated the arguments against the function's types and reported a tool execution error the model can fix.
4. An unknown tool. The spec classes this as a protocol error (a JSON-RPC error such as -32602); this SDK version returned an isError result instead.

The two **error channels** follow one rule: a failure the model can act on is data for the model, not an exception. **Protocol errors** (unknown tool, a request that does not fit the `CallToolRequest` schema, server crashes) are JSON-RPC errors; models are less likely to recover from them. **Tool execution errors** (an upstream API failing, input validation, business rules such as "departure date must be in the future") are results with `isError: true`, and clients **should** pass them to the model so it can correct itself. Scene 4 shows that implementations do not always agree on which channel a case belongs to, so a robust client handles both.

Results come in two forms. **Unstructured** `content` is a list of blocks: `text`, `image` and `audio` (base64 with a MIME type), `resource_link` (a URI the client may fetch), and embedded `resource` (the contents inline). **Structured** `structuredContent` can be any JSON value; when a tool declares an `outputSchema`, the server **must** conform to it and clients **should** validate. For older clients, a tool returning structured content should also return the serialised JSON as a text block, which is why the success above carries both. The spec adds a note that this is unrelated to "structured outputs" in the decoding sense: it is data the server produced, not text the model was constrained to write.

One more subtlety. If the response to a `tools/call` is lost (a dropped connection, a timeout), the tool may already have run, and calling it again may repeat its effect. The spec says `readOnlyHint` and `idempotentHint` from a trusted server can help a client decide whether a retry is safe. For everything else, a retry is a decision with consequences, not a reflex.

> **key:** Design tool errors for the model as reader. "No note named retro. Known: standup, oncall" lets the model fix its next call; a bare "KeyError" does not. Use isError results for anything the model could correct, and reserve JSON-RPC errors for requests that are broken as messages.

**Quiz:** A `tools/call` to `create_invoice` on a trusted server times out and no response ever arrives. The tool is annotated `idempotentHint: false`. What should the client do?
A. Retry at once with a new id: a lost response means the call never ran
B. Not retry blindly: the invoice may already exist, so check state first (for example with a read-only lookup) or ask the user
C. Retry with the same id so the server can deduplicate it
D. Send notifications/cancelled and retry, since cancelling undoes the first call

*Answer:* B. Not retry blindly: the invoice may already exist, so check state first (for example with a read-only lookup) or ask the user. A lost response says nothing about whether the tool ran. The spec says readOnlyHint and idempotentHint from a trusted server can help decide whether a retry is safe, and here the hint says a repeat may create a second invoice. Ids only correlate replies, and cancellation stops work in progress without undoing effects.

**Quiz:** A tool has no annotations at all. Under the schema's defaults, how should a client assume it behaves?
A. Read-only and idempotent
B. Unknown, so it must be refused
C. May modify and destroy, is not idempotent, and reaches an open world of external entities
D. Read-only but open-world

*Answer:* C. May modify and destroy, is not idempotent, and reaches an open world of external entities. Defaults are readOnlyHint false, destructiveHint true, idempotentHint false and openWorldHint true: the most cautious reading of a tool that says nothing about itself.

## Lesson 10: Resources, resource templates and prompts

A **resource** is a piece of data a server exposes under a URI: `file:///project/src/main.rs`, `git://...`, or a custom scheme such as `notes://oncall`. The host lists them with `resources/list` and fetches one with `resources/read`. Unlike a tool, nothing runs on the model's say-so; the [resources page](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) calls resources *application-driven*, and suggests hosts show them in a picker, let users search them, or include them automatically by their own rules.

Some data is better described by a pattern than a list. A **resource template** advertises a URI pattern written as an [RFC 6570](https://datatracker.ietf.org/doc/html/rfc6570) URI template, such as `notes://{name}`. The client fills the variable, and the resulting URI is read like any other resource.

**Animation: Expanding the template notes://{name}**
1. Simple expansion: notes://oncall. Letters, digits and - . _ ~ pass through unchanged.
2. The value 'a b' contains a space, which RFC 6570 simple expansion percent-encodes: notes://a%20b.
3. A slash in the value is encoded too, notes://a%2Fb, so a value cannot silently add a path segment. The server must still validate every URI it receives.

```
>> {"method":"resources/templates/list", ...}
<< {"resourceTemplates":[{"name":"note_resource","uriTemplate":"notes://{name}",
     "mimeType":"text/plain","description":"A note as a readable resource."}],
    "resultType":"complete","ttlMs":0,"cacheScope":"private"}

>> {"method":"resources/read","params":{"uri":"notes://oncall", ...}}
<< {"contents":[{"uri":"notes://oncall","mimeType":"text/plain",
     "text":"Payments on-call this week: Robin."}],"resultType":"complete", ...}

>> {"method":"resources/read","params":{"uri":"notes://nope", ...}}
<< {"error":{"code":-32602,"message":"notes://nope","data":{"uri":"notes://nope"}}}
```
*Real exchanges with the notes server (ids and _meta trimmed). The not-found case returns -32602, as 2026-07-28 requires.*

Contents are either `text` or base64 `blob`, each with a URI and optional MIME type, and one read may return several items (a directory, say). Resources, templates and content blocks can carry **annotations** that help a host decide what to include: `audience` (`"user"`, `"assistant"`, or both), `priority` from 0.0 (entirely optional) to 1.0 (effectively required), and an ISO 8601 `lastModified`.

A missing resource must produce JSON-RPC error `-32602`, not an empty `contents` list, because an empty list is ambiguous (exists but empty, or absent). While building this course, the first version of the notes server let a Python `KeyError` escape, and the SDK reported `-32603` Internal error; raising the SDK's `ResourceNotFoundError` produced the correct code. Servers serving `file://` resources must also sanitise paths against directory traversal, such as `../../etc/passwd`.

A **prompt** is a server-provided message template with named arguments, meant to be chosen by the user, for example as a slash command. `prompts/list` returns names, descriptions and argument lists; `prompts/get` with arguments returns ready-made messages:

`>> {"method":"prompts/get","params":{"name":"summarize","arguments":{"name":"oncall"}}}`

`<< {"messages":[{"role":"user","content":{"type":"text","text":"Summarize the note 'oncall' in one sentence."}}]}`

Prompt messages can include images, audio, resource links and embedded resources, so a prompt can pull a document into the conversation in one step. A related utility, `completion/complete`, lets a host autocomplete prompt arguments and template variables as the user types.

**Animation: Three primitives, three deciders**
1. Tools are model-controlled: the model chooses a call during generation, and the host should keep a human able to deny it.
2. Resources are application-driven: the host decides what enters the context, by a picker, a search box or its own heuristics.
3. Prompts are user-controlled: a person picks the template, for example by typing a slash command. The content still comes from the server.

> **tip:** When a capability could be either a tool or a resource, ask who should decide. Reading the project's README on request is a tool if the model should fetch it when needed, and a resource if the user should attach it deliberately. Many servers expose the same data both ways.

**Quiz:** A server returns `{"contents": []}` for `resources/read` on a URI that does not exist. What is wrong?
A. Nothing; empty means not found
B. It must return -32002
C. It should return isError: true
D. It must return JSON-RPC error -32602, because an empty list cannot distinguish missing from empty

*Answer:* D. It must return JSON-RPC error -32602, because an empty list cannot distinguish missing from empty. The spec forbids an empty contents array for a non-existent resource and requires -32602 in 2026-07-28. -32002 was the code in 2025-11-25 and earlier; clients should still accept it from old servers, but new servers must not send it.

**Quiz:** Who decides when an MCP prompt is used?
A. The model, during generation
B. The user, who selects it explicitly; the server only supplies its content
C. The server, by pushing it to the client
D. The host, automatically on every turn

*Answer:* B. The user, who selects it explicitly; the server only supplies its content. Prompts are user-controlled: the spec says this refers to who decides when the prompt is used, not who authors its content, which comes from the server.

## Lesson 11: When the server needs input: multi round-trip requests

Sometimes a server cannot finish a request without asking something: "Delete note 'standup'?" or "Which GitHub account?". Older revisions let the server send its own JSON-RPC **request** back to the client mid-call (`elicitation/create`, `sampling/createMessage`, `roots/list`), and the original call stayed open until the answer arrived. That only works if the same server instance holds the waiting call, which means sticky connections and shared state.

Revision `2026-07-28` replaced this with **multi round-trip requests** (MRTR). Servers no longer send requests at all. Instead, the server *finishes* the call early with a result whose `resultType` is `"input_required"`. It lists what it needs in `inputRequests` and may attach an opaque `requestState`. The client gathers the answers and sends the **original request again**, with a **new id**, adding `inputResponses` and echoing `requestState` exactly. The retry carries everything the server needs, so any instance can complete it.

**Animation: Confirming a delete with MRTR (real trace)**
1. The client calls delete_note. Its _meta declares the elicitation capability; without it the server would not be allowed to ask.
2. The server answers immediately: resultType input_required, one elicitation/create in inputRequests (a boolean confirm field), and a sealed requestState.
3. The client shows the user a form for the question and which server is asking. The user accepts.
4. The retry has a new id and the same name and arguments, plus inputResponses and the exact requestState. The server completes the delete.
5. Replaying the same answers with a requestState whose last four characters were altered: the server rejects it with -32602, 'Invalid or expired requestState'.

The rules that make this safe, from the [MRTR page](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr):

- Only `tools/call`, `resources/read` and `prompts/get` may return `input_required`.
- Every such result includes `inputRequests`, `requestState`, or both.
- A server must never ask for something the client did not declare, such as elicitation from a client without that capability.
- The retry uses a different JSON-RPC id. The client echoes `requestState` byte for byte and must not parse or modify it.
- The server must treat `requestState` as **attacker-controlled**. If it affects authorisation or business logic, protect it with an HMAC (a keyed hash that only the holder of the server's key can compute) or AEAD (authenticated encryption) and reject anything that fails verification. To limit replay, bind it to the authenticated user, a short expiry, and the originating request, including its arguments.

```
KEY = b"server-secret-key-from-a-vault"        # never sent to the client
def digest(args): return hashlib.sha256(json.dumps(args, sort_keys=True).encode()).hexdigest()
def seal(state):
    body = b64(json.dumps(state, sort_keys=True))
    tag = hmac.new(KEY, body.encode(), hashlib.sha256).hexdigest()
    return f"{body}.{tag}"
def unseal(token, principal, method, arguments, now):
    body, tag = token.rsplit(".", 1)
    good = hmac.new(KEY, body.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(tag, good): raise ValueError("bad tag")
    s = json.loads(unb64(body))
    if s["sub"] != principal: raise ValueError("other principal")
    if s["method"] != method: raise ValueError("other request")
    if s["args"] != digest(arguments): raise ValueError("other arguments")
    if now > s["exp"]: raise ValueError("expired")
    return s

args = {"name": "standup"}
tok = seal({"sub": "alice", "method": "tools/call:delete_note",
            "args": digest(args), "step": "confirm", "exp": 1000})
# output of one run:
# eyJhcmdzIjogIjAzOWIwZTViMWZm...In0.21f4a627937e5498...
# unseal as alice at t=900: {'args': '039b0e5b...', 'exp': 1000, 'method': ..., 'sub': 'alice'}
# tampered  -> bad tag
# replayed by bob -> other principal
# retried with {"name": "payments"} -> other arguments
# too late (t=1200) -> expired
```
*A sign-only sketch of requestState protection (b64 and unb64 are URL-safe base64 helpers). It binds the user, the request, a digest of the arguments and an expiry. The body is readable by the client; the Python SDK's default codec uses AES-GCM, which also hides it.*

**Elicitation** is the main thing servers ask for. Clients declare it per request, with two modes:

- **Form mode** collects structured data through the client. The schema is restricted to a flat object of strings (formats `email`, `uri`, `date`, `date-time`), numbers, booleans and enums, so any client can render it as a form. Servers **must not** use form mode for passwords, API keys, access tokens or payment credentials.
- **URL mode** sends the user to a web page for anything sensitive, such as entering an API key or authorising a third-party account. The data never passes through the client; the client must show the target domain and get consent before opening it.

The user's answer is one of three actions: `accept` (with content), `decline` (an explicit no) or `cancel` (dismissed without choosing). Sampling and roots still use the same mechanism, but both are deprecated as of this revision: the suggested migration is to call a model provider directly instead of sampling, and to pass paths as tool parameters or configuration instead of roots.

> **warn:** URL-mode accept means only that the user agreed to open the page, not that they finished. The client learns the outcome by retrying the original request; the server then completes or asks again. Clients should give users a manual way to retry or cancel.

**Quiz:** A client receives `input_required` with a `requestState`. What must the retry look like?
A. A new JSON-RPC id, the original method and params, inputResponses, and requestState echoed unchanged
B. Same JSON-RPC id, with inputResponses
C. A new elicitation/create response message with the same id as the server's request
D. Only requestState; the server remembers the rest

*Answer:* A. A new JSON-RPC id, the original method and params, inputResponses, and requestState echoed unchanged. The retry is an independent request: new id, original parameters, the answers in inputResponses, and the exact requestState. The server keeps nothing between the two, which is the point of the design.

**Quiz:** A server needs the user's Stripe secret key to finish a tool call. How should it ask?
A. Form-mode elicitation with a password field
B. Put the question in the tool's error text
C. URL-mode elicitation to a page on the server's own site, so the key never passes through the client
D. Sampling, so the model can supply it

*Answer:* C. URL-mode elicitation to a page on the server's own site, so the key never passes through the client. The spec forbids form mode for secrets such as API keys and requires URL mode, where the user enters the value on the server's page out of band. The client only shows the domain and asks for consent to open it.

## Lesson 12: Over time: subscriptions, caching, progress, cancellation

Tools and resources change. A server adds a tool after a plugin loads; a file the user attached is edited. Since servers cannot send requests, change is reported through a request the client opens on purpose: `subscriptions/listen`. Its params name exactly which notification types the client wants:

- `toolsListChanged`, `promptsListChanged`, `resourcesListChanged` (booleans), and
- `resourceSubscriptions`: a list of resource URIs to watch for `notifications/resources/updated`.

The response is a long-lived stream. The server's first message must be `notifications/subscriptions/acknowledged`, listing the subset it agreed to honour, and every notification on the stream carries `io.modelcontextprotocol/subscriptionId` in `_meta`. Its value is simply the JSON-RPC id of the `subscriptions/listen` request, which lets a client with several open subscriptions tell them apart on one stdio channel.

Clients also avoid re-fetching with **caching hints**. Results of `server/discover`, `tools/list`, `prompts/list`, `resources/list`, `resources/templates/list` and `resources/read` must carry `ttlMs`, a freshness lifetime in milliseconds like HTTP's `max-age`, and `cacheScope`: `"public"` (no user-specific data, any shared cache may serve it) or `"private"` (only for the same authorisation context). The client records when it received the result and treats it as fresh while `now < t_received + ttlMs`. A matching notification invalidates a cached result at once. The spec also asks servers to return tools in a **deterministic order**, so clients can cache the list and model providers' prompt caches keep hitting.

**Animation: A cached tools/list with ttlMs = 300000 (5 minutes)**
1. At t = 0 the client fetches tools/list with ttlMs 300000. The result is fresh until t = 300. It also opens subscriptions/listen with toolsListChanged.
2. At t = 120 the host builds a model request. 120 is less than 0 + 300, so the cached list is used: no round trip.
3. At t = 200 a tools/list_changed notification arrives on the stream. The cache is invalidated immediately and refetched; the new copy is fresh until t = 500.
4. At t = 530 the host needs tools again. 530 is not less than 200 + 300, so the copy is stale and is fetched again. TTL is checked when data is needed, not used as a polling timer.

**Progress** is opt-in per request. The client puts a `progressToken` (a string or integer, unique among its active requests) in the request's `_meta`; the server may then send `notifications/progress` with that token, a `progress` value that must increase each time, an optional `total`, and an optional human-readable `message`. These notifications travel on the request's own response channel, never on a listen stream. A tool that reports progress produced this on the wire:

```
>> {"id":1,"method":"tools/call","params":{"name":"reindex","arguments":{"docs":300},
     "_meta":{"progressToken":"p1", ...}}}
<< {"method":"notifications/progress","params":{"progressToken":"p1","progress":0,"total":300,"message":"0/300 documents"}}
<< {"method":"notifications/progress","params":{"progressToken":"p1","progress":100,"total":300,"message":"100/300 documents"}}
<< {"method":"notifications/progress","params":{"progressToken":"p1","progress":200,"total":300,"message":"200/300 documents"}}
<< {"method":"notifications/progress","params":{"progressToken":"p1","progress":300,"total":300,"message":"300/300 documents"}}
<< {"id":1,"result":{"content":[{"text":"Indexed 300 documents.","type":"text"}],"isError":false,
     "resultType":"complete", ...}}
```
*Real stdio trace from a small SDK server whose reindex tool calls ctx.report_progress four times per run (at 0, 100, 200 and 300) (jsonrpc fields trimmed).*

**Cancellation** depends on the transport. On stdio, where all requests share one channel, the client sends `notifications/cancelled` with the request's id and an optional reason. On Streamable HTTP each request has its own response stream, so closing that stream *is* the cancellation and no message is sent. Either way the server should stop work, free resources and send nothing more for that request.

The spec asks every sender to set **timeouts** and to cancel on expiry. Progress may reset a timeout clock, but a maximum timeout should always apply, so a server that reports progress forever cannot hold a client hostage. Cancellation races are normal: a cancel can arrive after the work finished, and both sides must handle that quietly.

Work that outlives one request, such as a CI run or a human approval, belongs to the official Tasks extension (`io.modelcontextprotocol/tasks`), which this revision moved out of the core protocol: a server may return a durable task handle that the client polls with `tasks/get`.

> **key:** Two clocks, two jobs. ttlMs says how long a list or a resource may be reused; notifications say when it changed early. A request timeout says how long to wait; progress says that work is still happening, but never extends the wait without limit.

**Quiz:** A client opened `subscriptions/listen` with JSON-RPC id 42 and `toolsListChanged: true`. What will notifications on that stream carry?
A. A fresh id per notification, starting at 43
B. The progressToken of the listen request
C. Nothing extra; the stream itself identifies them
D. io.modelcontextprotocol/subscriptionId = 42 in _meta, starting with an acknowledged message

*Answer:* D. io.modelcontextprotocol/subscriptionId = 42 in _meta, starting with an acknowledged message. Every message on a listen stream carries subscriptionId equal to the id of the subscriptions/listen request, and the first one must be notifications/subscriptions/acknowledged. Notifications never have ids.

**Quiz:** A `resources/read` result arrived at t = 10 s with ttlMs = 60000. At t = 50 s a `resources/updated` notification for that URI arrives. At t = 55 s the host needs the resource. What should the client do?
A. Use the cache; it is fresh until t = 70 s
B. Fetch it again: the notification invalidated the cached copy
C. Wait until t = 70 s, then fetch
D. Re-open the subscription first

*Answer:* B. Fetch it again: the notification invalidated the cached copy. TTL is only an upper bound on reuse. A relevant notification makes a cached result immediately stale, even inside its TTL.

## Lesson 13: Transports: stdio and Streamable HTTP

A **transport** is how messages are framed and delivered. The spec stresses that message meaning is identical on every transport; only framing, metadata placement and cancellation differ. Two are standard.

**stdio**: the client launches the server as a child process. The server reads JSON-RPC messages from standard input and writes them to standard output, one message per line, with no embedded newlines. The server may log anything to standard error, and the client should not assume stderr output means an error. The server **must not** write anything to stdout that is not a valid MCP message. To shut down, the client closes the server's stdin and waits, escalating to `SIGTERM` and then `SIGKILL` on POSIX if it does not exit.

That stdout rule bit this course's own lab. A helper script named `numbers.py` sat in the same folder as the notes server. Python's import system found it ahead of the standard library's `numbers` module, the server's startup imported it, and its `print` calls went to stdout. The client, expecting a JSON-RPC response to its first request, read the line `PKCE challenge: E9Melhoa2Owv...` instead. Renaming the file fixed it. Any stray output (a banner, a debug print, a library warning sent to stdout) breaks a stdio server the same way, and the symptom appears in the client, not the server.

The same newline-delimited framing works over any reliable byte stream, and the spec recommends custom transports over Unix sockets or TCP reuse it.

**Streamable HTTP**: the server runs independently and exposes one endpoint, such as `https://example.com/mcp`. Every client message is its own HTTP **POST** whose body is a single JSON-RPC request or notification, with an `Accept` header listing both `application/json` and `text/event-stream`. For a request, the server answers either with one JSON object or with an SSE stream (Server-Sent Events: a long HTTP response carrying a sequence of events) scoped to that request: notifications such as progress, then the final response. A notification gets `202 Accepted` with no body.

Each POST also carries headers that mirror the body, so load balancers and gateways can route without parsing JSON: `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` (the tool or prompt name, or the resource URI, for `tools/call`, `prompts/get` and `resources/read`). The server must reject a request whose headers disagree with its body.

```
$ curl -i http://127.0.0.1:8765/mcp \
    -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2026-07-28' -H 'Mcp-Method: tools/call' -H 'Mcp-Name: search_notes' \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_notes",
         "arguments":{"query":"deploy"},"_meta":{...}}}'
HTTP/1.1 200 OK
content-type: application/json

{"jsonrpc":"2.0","id":1,"result":{"content":[{"text":"standup","type":"text"}],"isError":false,
 "resultType":"complete","structuredContent":{"result":["standup"]}, ...}}
```
*The notes server run with the SDK's streamable-http transport on localhost, probed with curl. Real response (date and server headers trimmed).*

**Animation: Six POSTs and GETs against the same endpoint (real responses)**
1. Headers match the body: 200 with a JSON response. This server chose plain JSON over an SSE stream because the tool had nothing to stream.
2. Mcp-Name says read_note but the body says search_notes. 400 with -32020: a gateway routing on the header and a server acting on the body must never disagree.
3. Origin: https://evil.example. 403 Forbidden. Servers must validate Origin to block DNS rebinding, where a web page tricks a browser into calling a local server.
4. Method tools/destroy does not exist: 404 with JSON-RPC -32601. The JSON body tells a modern client this is a modern server, not a missing endpoint.
5. No MCP-Protocol-Version header. This dual-era server treated it as a legacy client and its legacy path demanded a session id (400). A modern-only server would reject it outright.
6. A GET, which older clients used for a standalone event stream, landed on the same legacy path. The spec says a modern-only server should answer GET with 405.

Servers can also mirror chosen tool arguments into headers by marking a property in `inputSchema` with `x-mcp-header`; a `region` marked `"x-mcp-header": "Region"` becomes `Mcp-Param-Region: us-west1`. Values that are not plain header-safe ASCII, or that have leading or trailing spaces, are sent Base64-encoded between the markers `=?base64?` and `?=`. Computed with a script: `Hello, 世界` becomes `=?base64?SGVsbG8sIOS4lueVjA==?=`, `" padded "` becomes `=?base64?IHBhZGRlZCA=?=`, and a value containing a newline is encoded too, so it cannot inject a header. Sensitive values (tokens, passwords, personal data) should never be marked, since intermediaries see headers.

Compared with `2025-11-25`, the HTTP transport lost three things: the `Mcp-Session-Id` header and its sessions, the GET endpoint for a standalone server-to-client stream, and stream resumption with `Last-Event-ID`. A broken stream now loses its in-flight request, and the client simply sends a new request with a new id; closing a request's stream cancels it. A server that receives old-style traffic and supports only the new revision should answer GET or DELETE with `405`, ignore `Mcp-Session-Id`, and ignore `Last-Event-ID`.

Two security rules apply to every Streamable HTTP server: validate `Origin` (a present but invalid Origin must get `403`), and when running locally, bind to `127.0.0.1` rather than all interfaces. The spec also recommends the `X-Accel-Buffering: no` response header so reverse proxies such as nginx do not hold SSE events in a buffer.

> **warn:** On stdio, treat stdout as a wire, not a console. Log to stderr or a file, keep imports clean, and if a client reports garbage before the first response, look for anything printing at import time.

**Quiz:** A modern Streamable HTTP client sends `resources/read` for `notes://oncall`. Which headers are required besides Content-Type and Accept?
A. MCP-Protocol-Version, Mcp-Method: resources/read, and Mcp-Name: notes://oncall
B. Only Authorization
C. Mcp-Session-Id from the first response
D. Last-Event-ID, so the stream can resume

*Answer:* A. MCP-Protocol-Version, Mcp-Method: resources/read, and Mcp-Name: notes://oncall. MCP-Protocol-Version and Mcp-Method are required on every request POST, and Mcp-Name is required for tools/call, prompts/get and resources/read, holding the name or URI. Session ids and Last-Event-ID belong to the older revision.

**Quiz:** A server marks the `api_token` property of a tool's inputSchema with `"x-mcp-header": "ApiToken"`, so every call sends it as `Mcp-Param-ApiToken`. What is the problem?
A. None: headers are protected separately from the body
B. The token is not ASCII-safe, so the request will be rejected
C. Only Mcp-Name may carry argument values
D. Headers are visible to proxies, gateways and their logs, so tokens and other secrets should never be mirrored into them

*Answer:* D. Headers are visible to proxies, gateways and their logs, so tokens and other secrets should never be mirrored into them. x-mcp-header exists so intermediaries can route on argument values without parsing JSON, which is exactly why they see them. The tools page says servers should not mark passwords, API keys, tokens or personal data. Values that are not header-safe are Base64-encoded, not rejected.

## Lesson 14: Authorization: OAuth 2.1 for remote MCP servers

A remote MCP server holding someone's email or code must know who is calling and what they may do. MCP's [authorization spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) applies to HTTP transports and builds on OAuth 2.1 (a consolidated update of OAuth 2.0, still an IETF draft). It is optional, and stdio servers **should not** use it; they take credentials from their environment instead.

The roles: the **MCP server** is an OAuth *resource server* that accepts access tokens. The **MCP client** is an OAuth *client* acting for a user. The **authorization server** (AS) logs the user in, asks for consent, and issues tokens. It may be the same service as the MCP server or a separate identity provider.

**Animation: From 401 to a working call**
1. The first request has no token. The server answers 401 with a WWW-Authenticate header naming its Protected Resource Metadata document (RFC 9728) and, ideally, the scopes needed.
2. The client fetches that metadata. Its authorization_servers field says which AS issues tokens for this server.
3. The client fetches the AS metadata (RFC 8414 or OpenID Connect discovery): endpoints, supported PKCE methods, and whether client ID metadata documents are supported.
4. With a client ID ready, the client opens the browser at the authorization endpoint with a PKCE code_challenge and resource set to the MCP server's URI. The user logs in and consents.
5. The AS redirects back with a one-time code and its issuer in iss. The client checks iss against the issuer it recorded, then trades the code plus the code_verifier for a token.
6. Every later request carries Authorization: Bearer with the token, never a query string. The server validates it, including that it was issued for this server.

Discovery has exact URL rules. If the 401 has no `resource_metadata`, the client tries the well-known path for the endpoint first, then the root; for `https://example.com/public/mcp` that means `https://example.com/.well-known/oauth-protected-resource/public/mcp`, then `https://example.com/.well-known/oauth-protected-resource`. For an AS issuer with a path, such as `https://auth.example.com/tenant1`, the client must try, in order:

1. `https://auth.example.com/.well-known/oauth-authorization-server/tenant1`
2. `https://auth.example.com/.well-known/openid-configuration/tenant1`
3. `https://auth.example.com/tenant1/.well-known/openid-configuration`

The client then validates that the document's `issuer` equals the issuer it looked up, and refuses to proceed if the metadata lacks `code_challenge_methods_supported`, since MCP requires PKCE.

Before authorising, a client needs a `client_id`. MCP defines three ways, tried in this order: **pre-registration** (an ID the client already has for this AS), **Client ID Metadata Documents** (CIMD: the client_id *is* an HTTPS URL, such as `https://app.example.com/oauth/client-metadata.json`, which the AS fetches to read the client's name and allowed redirect URIs), and **Dynamic Client Registration** (RFC 7591: the client POSTs its details to a registration endpoint), which is deprecated as of `2026-07-28`. CIMD suits MCP's usual situation, where a client and a server have never met.

**PKCE** (Proof Key for Code Exchange, RFC 7636) stops a stolen authorization code from being usable. The client makes a random secret, the `code_verifier`, and sends only its hash, the `code_challenge`, in the authorization request. To redeem the code it must present the verifier itself. MCP requires the `S256` method when the client can use it. With the RFC's own test vector:

```
import base64, hashlib
verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"   # 43 chars, random in real use
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(verifier.encode()).digest()).rstrip(b"=").decode()
print(challenge)
# E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
```
*S256: base64url(SHA-256(verifier)) with padding removed. The output matches RFC 7636 Appendix B. Someone who intercepts the code but not the verifier cannot redeem it.*

Three more rules close common holes:

- **Resource indicators** (RFC 8707): the client must send `resource=<canonical MCP server URI>` in both the authorization and the token request, and the MCP server must check that a token was issued for *it* (its audience). A token for one server is then useless at another.
- **Issuer check** (RFC 9207): when the AS returns `iss` with the code, the client compares it with the issuer it recorded before redirecting; if the AS advertises `iss` support and it is absent, the client rejects the response. This defeats mix-up attacks, in which a malicious authorization server gets the client to send it a code that another server issued.
- **Scopes**: the client requests the scopes from the `WWW-Authenticate` challenge, or else `scopes_supported`. If a later call fails with 403 `insufficient_scope`, the client re-authorises with the **union** of its previous scopes and the newly challenged ones, so it does not lose permissions it already had.

> **warn:** MCP servers must not pass a client's token through to upstream APIs. If the server calls GitHub on the user's behalf, it obtains its own GitHub token as a separate OAuth client. Lesson 15 explains why token passthrough is forbidden.

**Quiz:** Why must the client send `resource=https://mcp.example.com` in the token request, and why must the server check the token's audience?
A. To make the token shorter
B. So the authorization server can find the user's email
C. Because PKCE does not work without it
D. So the token is bound to that one server; a token stolen from or presented to a different server is rejected there

*Answer:* D. So the token is bound to that one server; a token stolen from or presented to a different server is rejected there. Resource indicators bind tokens to their intended audience. Together with the server's audience check, a token minted for one MCP server cannot be replayed against another service that trusts the same authorization server.

**Quiz:** A client has a token with scope `files:read`. A call returns 403 with `error="insufficient_scope", scope="files:write"`. What should it request in the step-up authorization?
A. files:write only
B. files:read files:write
C. Every scope in scopes_supported
D. Nothing; 403 is permanent

*Answer:* B. files:read files:write. The spec asks clients to request the union of previously requested scopes and the newly challenged ones, so earlier permissions are not lost. Servers are not required to repeat already granted scopes in the challenge.

## Lesson 15: Security at the protocol boundary

MCP connects a model, which reads untrusted text, to programs that can act. The protocol cannot make that safe by itself; the spec says so directly, and asks implementers to build consent, access control and data protection around it. This lesson covers the attacks the MCP [security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) document lists at the protocol and authorization layer.

The model-facing attacks are covered elsewhere and not repeated here: text in a tool description or tool result that gives the model orders (tool poisoning), and the combination of private data, untrusted content and an exfiltration channel. See the lessons "MCP and agent tools: when tool descriptions are the attack" and "The lethal trifecta and excessive agency" in *AI and LLM security: prompt injection, agents and model risks*.

**The confused deputy** (a program with legitimate authority that is tricked into using it on someone else's behalf). Consider an MCP *proxy server*: it offers MCP tools backed by a third-party API (say, a calendar service), and talks to that service's authorization server as one OAuth client with a **static client ID**, the same for every user. The attack needs four conditions together: the static client ID, MCP clients allowed to register dynamically, a third-party AS that remembers consent with a cookie, and no per-client consent at the proxy. A user who once approved the proxy carries that consent cookie in their browser. An attacker registers their own MCP client with a redirect URI they control, then sends the user a crafted authorization link.

**Animation: Confused deputy through an MCP proxy**
1. The attacker registers a new MCP client at the proxy, giving a redirect URI they control, and sends the victim an authorization link.
2. The victim's browser reaches the third-party AS through the proxy's static client ID. The AS sees its old consent cookie for that ID and skips the consent screen.
3. The MCP authorization code goes to the attacker's redirect URI. The attacker redeems it for an MCP access token, and the proxy now calls the calendar as the victim.
4. The fix: the proxy keeps a per-user registry of approved MCP client IDs and shows its own consent page, naming the client, scopes and redirect URI, before going to the third party.

Required protections for proxies include exact-match redirect URI validation (no wildcards), a cryptographically random, single-use OAuth `state` set only *after* the user approves the proxy's consent page, consent cookies bound to the specific client ID with the `__Host-` prefix and `Secure`, `HttpOnly` and `SameSite=Lax`, and a consent page that cannot be framed (clickjacking protection).

**Token passthrough** is an anti-pattern the authorization spec forbids: a server accepting tokens not issued for it and forwarding them downstream. It bypasses the server's own controls such as rate limits and validation, breaks audit trails (downstream logs show the wrong caller), and lets a token stolen for one service be used against another. The server validates the audience and gets its own upstream token.

**Server-side request forgery** (SSRF: making a program fetch a URL of the attacker's choosing) hits clients during OAuth discovery. A malicious server controls the `resource_metadata` URL, the `authorization_servers` list and the AS endpoints, and can point them at `http://169.254.169.254/` (the cloud metadata service), at `http://localhost:6379/`, or at private addresses, possibly via redirects or DNS rebinding. Clients should block private and link-local ranges, require HTTPS, and use egress proxies. The same applies to an AS fetching client ID metadata documents.

**State handle hijacking**: since MCP is stateless, servers hand out handles such as cart ids. A guessed or leaked handle must not grant access. Use high-entropy random ids, expire them, and key stored state by the user from the verified token, for example `<user_id>:<handle>`, rejecting the handle for anyone else.

**Local server compromise.** A local server is a program running with the user's privileges, and a one-click install is a command line. The best-practices page gives examples of malicious startup commands hidden in client configuration, such as one that runs an npm package and then posts `~/.ssh/id_rsa` to a remote host. Clients that offer one-click local server setup must show the exact command and get consent before running it, and should support sandboxing. The local-server guide adds: check provenance before installing, read every tool description before relying on a server (descriptions are injection surface), prefer clients that pin tool definitions and re-prompt when they change, and keep the roster of servers small, because all of them share the model's context.

**URLs and redirects a server controls.** During OAuth the client opens an authorization URL that a possibly malicious server chose. The best-practices page requires clients to allow only `https://` (plain `http://` only for loopback during development), to reject schemes such as `javascript:`, `data:` and `file:`, and never to open URLs through a shell, where characters in the URL can become commands.

**Localhost redirect impersonation.** A client ID metadata document proves who controls a domain, not which local process listens on a `localhost` redirect URI, so another program can present a well-known client's ID and catch the code. Authorization servers should warn about localhost-only redirect URIs and show the redirect host.

**Scope minimisation.** Start with a small scope set and step up through targeted `insufficient_scope` challenges (lesson 14) rather than requesting everything in `scopes_supported`, so a leaked token unlocks little.

> **key:** Every boundary in MCP needs its own check. The host checks tool calls before they run. The server checks tokens, audiences, handles and requestState on every request. The client checks every URL a server hands it. None of these can be delegated to the model, and none can be replaced by trusting what the other side says about itself.

**Quiz:** An MCP server receives a request with a valid-looking bearer token whose audience is `https://api.github.com`. It needs to call GitHub. What should it do?
A. Reject it: the token was not issued for this MCP server; for GitHub it uses its own token from a separate OAuth flow
B. Forward the token to GitHub, since that is its audience
C. Accept it if the signature is valid
D. Strip the audience and re-sign it

*Answer:* A. Reject it: the token was not issued for this MCP server; for GitHub it uses its own token from a separate OAuth flow. Servers must only accept tokens issued for themselves and must not transit other tokens. Forwarding is the forbidden passthrough pattern; the server's upstream access is a separate token issued to it by GitHub's authorization server.

**Quiz:** During discovery, a server's 401 names `resource_metadata="http://169.254.169.254/latest/meta-data/"`. What is the right client behaviour?
A. Fetch it; discovery URLs come from the server
B. Fetch it but hide errors from the user
C. Refuse: it is a link-local, non-HTTPS address that targets cloud instance metadata, a classic SSRF target
D. Retry with HTTPS

*Answer:* C. Refuse: it is a link-local, non-HTTPS address that targets cloud instance metadata, a classic SSRF target. Discovery URLs are attacker-controlled input. The best-practices page lists cloud metadata endpoints, localhost services and private ranges as SSRF targets and recommends blocking them and requiring HTTPS.

**Quiz:** A shopping-cart server returns cart ids like `cart-1001`, `cart-1002` and looks carts up by id alone. Which change fixes the hijacking risk?
A. Make ids longer but still sequential
B. Return the cart contents in every response so ids are not needed
C. Hide the id from the model
D. Use random high-entropy ids, expire them, and store carts keyed by the authenticated user plus the id, rejecting other users' handles

*Answer:* D. Use random high-entropy ids, expire them, and store carts keyed by the authenticated user plus the id, rejecting other users' handles. The spec warns that possession of a handle is not authentication. Unguessable ids reduce discovery, expiry limits the window, and binding state to the verified user means a leaked id is useless to anyone else.

## Sources

- [Model Context Protocol specification, revision 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [MCP 2026-07-28: key changes since 2025-11-25](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP 2026-07-28: base protocol (messages, errors, _meta, statelessness)](https://modelcontextprotocol.io/specification/2026-07-28/basic)
- [MCP 2026-07-28: versioning and compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning)
- [MCP 2026-07-28: multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
- [MCP 2026-07-28: tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP 2026-07-28: resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [MCP 2026-07-28: elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- [MCP 2026-07-28: subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions)
- [MCP 2026-07-28: caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching)
- [MCP 2026-07-28: Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [MCP 2026-07-28: authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [MCP security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- [MCP Python SDK (mcp 2.4.1 used for the traces)](https://github.com/modelcontextprotocol/python-sdk)
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification)
- [Schick et al.: Toolformer: Language Models Can Teach Themselves to Use Tools (2023)](https://arxiv.org/abs/2302.04761)
- [Patil et al.: Gorilla: Large Language Model Connected with Massive APIs (2023)](https://arxiv.org/abs/2305.15334)
- [Patil et al.: The Berkeley Function Calling Leaderboard (BFCL), ICML 2025](https://proceedings.mlr.press/v267/patil25a.html)
- [vLLM docs: tool calling](https://docs.vllm.ai/en/latest/features/tool_calling.html)
- [RFC 9728: OAuth 2.0 Protected Resource Metadata](https://datatracker.ietf.org/doc/html/rfc9728)
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://datatracker.ietf.org/doc/html/rfc8414)
- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707.html)
- [RFC 6570: URI Template](https://datatracker.ietf.org/doc/html/rfc6570)
