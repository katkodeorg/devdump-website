# Durable execution: workflow engines, sagas and Temporal-style replay

How engines like Temporal make long-running processes survive crashes and deploys: a log of step results, deterministic replay, retries and timeouts, durable timers, sagas, versioning and history limits.

Storage, I/O and distributed · Advanced · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/durable-execution-workflows

Why it matters: Long-running business processes must survive crashes and deploys; durable execution makes that a library instead of hand-written state machines.

Prerequisites: [Distributed transactions: 2PC, Percolator and Spanner](https://devdump.katkode.com/courses/distributed-transactions.md)

## What you will learn

- Explain how a log of step results plus replay lets a function resume after a crash without repeating completed steps
- Identify code that breaks deterministic replay and rewrite it with recorded values or SDK APIs
- Trace a Temporal workflow from code to commands to history events, including a worker crash
- Choose retry policies and activity timeouts, and compute the resulting retry schedule
- Design idempotent steps and sagas with compensations and a pivot so effects happen exactly once
- Ship workflow code changes safely with patching, worker versioning and replay tests
- Size histories against engine limits and use continue-as-new for long-lived entity workflows
- Compare Temporal, Azure Durable Functions, AWS Step Functions, DBOS and Restate by where the log lives

## Lesson 1: A checkout that dies halfway: the problem durable execution solves

Ana orders two mugs for 30 euros. The checkout handler makes three calls in a row: **charge the card** (a payments API), **reserve the stock** (the inventory database) and **book a courier** (a shipping API). Each call commits on its own system the moment it returns.

Now the process running the handler dies right after the stock is reserved: a deploy restarts the pod, the kernel's out-of-memory killer picks it, or the cloud reclaims a spot machine. Ana has paid, two mugs are held for an order that will never ship, and no running process remembers that anything was in flight. The memory that knew "next: book courier" was the stack of a process that no longer exists.

**Animation: Three calls, one crash, two bad ways to restart**
1. The happy path: three calls in order. Each one commits on its own system as soon as it returns, so there is no single transaction to roll back.
2. The process is killed after the reservation commits. The card is charged and the stock is held, but nothing records that a courier is still owed.
3. Fix 1, rerun the whole request: the card is charged a second time and a second reservation is made, unless every call happens to be idempotent.
4. What we want: a new process that knows the first two calls already happened, skips them, and does only the missing one.

The obvious fixes each fail somewhere:

- **Retry the whole request.** Safe only if every call is idempotent, meaning that running it twice has the same effect as running it once. A card charge usually is not, unless you build that in.
- **Wrap it in try/except.** An exception handler runs inside the process. It never runs when the process itself is killed, so it cannot cover a kill, a power cut or a machine loss.
- **Write the progress down yourself.** This works, and it is how most teams do it. The next figure shows what "yourself" turns into.

**Animation: The state machine teams build by hand**
1. Start with a status column: placed, paid, reserved, shipped. The status is the program counter of the business process, stored where it survives a crash.
2. Each step becomes a message. The outbox (the next message is written to a table in the same transaction as the status change) makes 'change the row and emit the next step' atomic, and a relay feeds a queue (the Online data migration course covers the outbox).
3. A worker calls the external system, then writes the new status. If it dies between the two, the status is stale and the step will run again later.
4. Lost messages and dead workers leave rows stuck, so a sweeper scans for rows that have sat too long and re-enqueues them, with a retry counter and backoff.
5. 'Cancel if unpaid after 3 days' needs a timers table the sweeper also reads. Every box here is code you own, test and operate, and the order logic is now spread across all of them.

That machinery is a **durable state machine written by hand**. It works, but the business logic (charge, then reserve, then ship, and refund if shipping fails) is no longer in one place: it is spread across status values, message handlers, sweeper queries and timer rows. Adding one step means a new status, a new message type and new recovery cases.

**Durable execution** inverts this. You write the process as one ordinary function, and the platform records the function's progress so that after a crash the function continues where it stopped. Temporal's documentation describes a workflow execution as running the workflow function "effectively once and to completion", whether the code runs for seconds or for years. The engine owns the status column, the queue, the sweeper and the timers; you own the function.

The idea is older than the products. In the 1987 paper that introduced **sagas** (from the *Distributed transactions: 2PC, Percolator and Spanner* course), Hector Garcia-Molina and Kenneth Salem describe a saga execution component that writes every saga command to a log *before* acting on it, and a recovery mode where the system acts as a "persistent" executor: after a crash it restarts each active saga at the transaction that was interrupted. They note that this needs a reliable copy of the saga's code. That remark predicts the hardest operational problem of modern engines, changing code while executions are in flight, which lesson 11 covers.

The plan: lessons 2 to 4 build the core mechanism (a log of results plus replay) and the rule it imposes (determinism). Lessons 5 to 9 show how Temporal implements it at scale. Lessons 10 to 12 cover sagas, versioning and long-lived workflows, lesson 13 compares other engines, and lesson 14 is a lab.

> **key:** Durable execution = a durable record of what a function has already done, plus a way to bring the function back to that point after a crash. It removes the hand-written status machine. It does not by itself make external calls happen exactly once; that needs idempotent steps (lesson 8).

**Quiz:** Which of these failures can a `try/except` block inside the checkout handler recover from?
A. The pod is restarted during a deploy
B. The payments API returns HTTP 503 and the handler retries it
C. The out-of-memory killer ends the process
D. The machine loses power

*Answer:* B. The payments API returns HTTP 503 and the handler retries it. An exception handler runs inside the process, so it can react to an error the process observes, such as a 503 from the payments API. A restart, a kill or a power loss ends the process itself, and nothing inside it runs afterwards. Recovering from those needs state stored outside the process.

**Quiz:** The handler was killed after the charge and the reservation committed. A teammate proposes simply re-sending the original checkout request. What goes wrong?
A. Nothing, because the payments API remembers the request
B. The courier is booked twice
C. The card is charged again and a second reservation is made, unless those calls are idempotent
D. The request is rejected because the order already exists

*Answer:* C. The card is charged again and a second reservation is made, unless those calls are idempotent. Rerunning from the top repeats every call that already committed. Unless the payments and inventory calls deduplicate repeated requests (an idempotency key, lesson 8), Ana pays twice and stock is held twice. Only the courier booking was actually missing.

## Lesson 2: Record results, then replay: the idea under every engine

Start with a familiar idea. **Event sourcing**, as Martin Fowler defines it, means capturing every change to an application's state as an event in a sequence, and treating that sequence as the record of truth. The current state is never stored as the master copy: you get it by applying the events in order, a **fold** (start from nothing, apply event 1, then event 2, and so on).

Order 1042 as four events: OrderPlaced, PaymentCaptured, StockReserved, CourierBooked. The script below folds them into a status. Fowler lists what this buys you: a **complete rebuild** (throw the state away and recompute it from the log) and a **temporal query** (the state as of any earlier point is just a shorter fold).

```
events = [
    ("OrderPlaced",     {"order": "1042", "amount": 30}),
    ("PaymentCaptured", {"charge_id": "ch_1042"}),
    ("StockReserved",   {"qty": 2}),
    ("CourierBooked",   {"tracking": "TRK-1042"}),
]

def apply(state, event):
    kind, data = event
    if kind == "OrderPlaced":
        return {"status": "placed", **data}
    if kind == "PaymentCaptured":
        return {**state, "status": "paid", **data}
    if kind == "StockReserved":
        return {**state, "status": "reserved", **data}
    if kind == "CourierBooked":
        return {**state, "status": "shipped", **data}
    raise ValueError(kind)

state = None
for i, ev in enumerate(events):
    state = apply(state, ev)
    print(i, ev[0], "status:", state["status"])

# "temporal query": the state as of any earlier point is a shorter fold
as_of_2 = None
for ev in events[:2]:
    as_of_2 = apply(as_of_2, ev)
print("as of event 1:", as_of_2)
```
*fold.py: event sourcing in miniature. Run with python3 fold.py.*

```
0 OrderPlaced status: placed
1 PaymentCaptured status: paid
2 StockReserved status: reserved
3 CourierBooked status: shipped
as of event 1: {'status': 'paid', 'order': '1042', 'amount': 30, 'charge_id': 'ch_1042'}
```
*Real output.*

Fowler also names the catch, under *external updates*. If rebuilding state means re-applying events, and applying PaymentCaptured originally called the payment gateway, a naive rebuild would charge the card again. Fowler's answer is to route external calls through **gateways** that are switched off during replay. *External queries* have the mirror problem: a replay must see the answer the outside world gave the first time, not today's answer, so the gateway has to remember responses.

Durable execution takes that answer and applies it to code. The engine keeps a log for each run of the function. Every call that leaves the function (charge the card, read the exchange rate, sleep for an hour) goes through the engine, which writes the call's **result** into the log. Code between those calls is plain computation over values the function already has.

After a crash, the engine starts the function again **from its first line**, with the same input. Each time the function makes a call, the engine looks in the log:

1. If the log already holds a result for this call, return that result immediately, without calling out. This is **replay**.
2. If not, the function has reached the point where the crash happened. Make the call for real, log the result, and continue. Replay is over and normal execution has resumed.

Local variables, loop counters and the call stack are never saved. They are recomputed by running the same code over the same logged results, so they come out identical.

**Animation: A run's log, a crash, and the replay that follows**
1. First run: the input is logged, then each call's result is appended as it returns: the charge, then the reservation.
2. The process dies inside the ship call. Its stack is gone; the log on durable storage is all that survives.
3. Second run, from line one. The charge call finds a logged result and gets it back without contacting the payments API.
4. The reservation is replayed too. Local variables now hold exactly what they held before the crash.
5. The ship call has no logged result, so replay is over: it runs for real, its result is logged, and the function finishes.

**Predict:** In the run above, the process died inside the ship call. Counting both runs, how many times was the payments API actually called for order 1042?

*Answer:* **Once.** The second run asked for the charge again, but the engine answered from the log. That is the whole point: replay re-executes your code, not your side effects.

One gap remains. If the process dies *after* the payments API commits the charge but *before* the result reaches the log, the log has no entry, so the next run calls the API again. Lesson 3 shows the gap in code and lesson 8 closes it.

> **warn:** A common misconception is that the engine snapshots the process: its memory, stack and open sockets. No mainstream engine does that. It stores **results of calls** and rebuilds everything else by running your code again. This is why the code between calls must compute the same thing every time it runs (lesson 4).

Every engine in this course is a variation on this loop. Temporal calls the log the **event history**. Azure Durable Functions documents its orchestrations as using event sourcing over an append-only store and re-executing the orchestrator "from the start" to rebuild local state. DBOS checkpoints step outputs into Postgres tables. Restate calls its log a **journal**. They differ in where the log lives and who drives the replay, which lesson 13 compares.

**Quiz:** For replay to rebuild a run's state after a crash, what must the log contain at minimum?
A. A snapshot of the process memory at each step
B. The function's input and the result of every call that leaves the function
C. Every local variable after every line
D. Only the last call's result

*Answer:* B. The function's input and the result of every call that leaves the function. Given the same input and the same results for every outside call, deterministic code recomputes every local variable by itself. Snapshots of memory or variables are unnecessary, and keeping only the last result would lose the earlier ones the code needs during replay.

**Quiz:** Fowler's event-sourcing article warns about *external updates* during a rebuild. Which durable-execution behaviour answers that warning?
A. During replay, calls that already have a logged result return it without contacting the outside system
B. Replay disables the network for the whole worker
C. External updates are batched until the end of the run
D. The log is truncated after each external update

*Answer:* A. During replay, calls that already have a logged result return it without contacting the outside system. The risk is resending an external update while replaying history. Durable execution answers it by never re-issuing a call whose result is in the log, the same job Fowler gives to gateways that are disabled during replay.

## Lesson 3: Build it: a durable executor in 40 lines of Python

Time to make the idea concrete. The engine below is 40 lines of standard-library Python 3. Its log is one SQLite table, `journal`, with one row per completed call: the workflow id, the call's position `seq` (0 for the first call, 1 for the second, and so on), the step name, and the result as JSON.

A workflow is an ordinary function that receives a context object `ctx`. Instead of calling `charge_card(order)` directly, it calls `ctx.step("charge_card", charge_card, order)`. That one indirection is the whole interface. Step through it below; the scenes follow the second run of the checkout from lesson 1.

**Animation: durable.py: the whole engine**
1. One table holds every workflow's log. The primary key (wf, seq) means a workflow can have at most one result per call position.
2. run() loads this workflow's log in order and calls the workflow function with a fresh context. A fresh process after a crash does exactly the same thing.
3. Each call to step() takes the next position. The position is the call's identity: the first step() call is 0, the second is 1, on every run.
4. Position 0 is already in the log, so this is replay: check that the code asked for the same step, then return the stored result without calling charge_card.
5. If the code asks for a different step than the log recorded at this position, the engine refuses to continue. Lesson 4 is about why this happens.
6. Position 2 is past the end of the log: the crash happened here. Run the function for real, then insert its result in a transaction.
7. A permanent business failure is logged like a result and re-raised, so a replay sees the same failure instead of retrying the call.

```
import os, sys
from durable import Engine

CRASH = os.environ.get("CRASH_IN")          # name of a step to crash inside

def charge_card(order):
    return {"charge_id": "ch_" + order["id"], "amount": order["amount"]}

def reserve_stock(order):
    return {"reserved": order["qty"]}

def book_courier(order):
    if CRASH == "book_courier":
        print("  ** process killed inside book_courier **")
        os._exit(1)
    return {"tracking": "TRK-" + order["id"]}

def checkout(ctx, order):
    charge = ctx.step("charge_card", charge_card, order)
    stock = ctx.step("reserve_stock", reserve_stock, order)
    ship = ctx.step("book_courier", book_courier, order)
    return {"charge": charge["charge_id"], "tracking": ship["tracking"]}

if __name__ == "__main__":
    eng = Engine(sys.argv[1])
    order = {"id": "1042", "amount": 30, "qty": 2}
    print("result:", eng.run("order-1042", checkout, order))
```
*checkout.py: the workflow. CRASH_IN names a step to kill the process inside, with os._exit, which skips all cleanup like a real kill.*

Run it twice against the same journal file. The first run is killed inside `book_courier`; the second run is a new process that knows nothing except what is in `j.db`:

`CRASH_IN=book_courier python3 -u checkout.py j.db` and then `python3 -u checkout.py j.db`

```
== run 1
  execute charge_card: {'charge_id': 'ch_1042', 'amount': 30}
  execute reserve_stock: {'reserved': 2}
  ** process killed inside book_courier **
exit=1
== run 2
  replay  charge_card: {'charge_id': 'ch_1042', 'amount': 30}
  replay  reserve_stock: {'reserved': 2}
  execute book_courier: {'tracking': 'TRK-1042'}
result: {'charge': 'ch_1042', 'tracking': 'TRK-1042'}
```
*Real output of the two runs.*

The second process never called `charge_card` or `reserve_stock`; it received the stored dictionaries and carried on. A third run would replay all three steps and return the same result without touching any external system.

Notice what identifies a call: its position in the sequence of `step()` calls, checked against its name. Temporal does the same thing at a larger scale. During replay each command the code produces is compared with the event at the same place in the history, and for an activity the event must name the same activity type.

> **warn:** Look at lines 31 and 34 to 36: the call happens, then the insert. If the process dies between them, the external system has done the work but the journal has no row, so the next run calls it again. No ordering of these two lines fixes that in general: logging first would record a result you do not have yet. Steps are therefore **at-least-once**. Lesson 8 shows how idempotency turns that into exactly-once effects.

This toy is honest about the core but leaves out everything that makes a production engine large, and each later lesson adds one piece:

- **Who runs the workflow after a crash?** Here, you do, by hand. Temporal's service notices and hands the work to another worker (lessons 5 and 6).
- **Retries and timeouts** for steps that fail transiently or hang (lesson 7).
- **Waiting**: timers and messages from outside (lesson 9).
- **Two processes running the same workflow at once.** The primary key would reject the second insert, but a real engine prevents the race by routing each workflow to one owner (lesson 5).

**Quiz:** Suppose the first run had been killed inside `reserve_stock`, after the inventory database committed the reservation but before the journal insert. What does the second run do?
A. Replays both charge_card and reserve_stock, then books the courier
B. Calls all three steps again from scratch
C. Stops with a NonDeterminism error
D. Replays charge_card, calls reserve_stock again, then books the courier

*Answer:* D. Replays charge_card, calls reserve_stock again, then books the courier. Only charge_card has a journal row. reserve_stock committed in the inventory database, but its result never reached the journal, so the engine treats it as not done and calls it again. This is the at-least-once gap: inventory must deduplicate the repeated reservation.

**Quiz:** Why does the engine compare the step name at each position instead of only counting positions?
A. To make replay faster
B. To detect when the code now asks for different steps than the log recorded, instead of silently returning the wrong step's result
C. Because SQLite requires a name column
D. To allow steps to run in any order

*Answer:* B. To detect when the code now asks for different steps than the log recorded, instead of silently returning the wrong step's result. Without the check, if the code changed or behaved differently, position 1 might be a call to book_courier while the log holds reserve_stock's result, and the workflow would carry on with a wrong value. Refusing to continue is the safe choice, and Temporal does the same with its non-determinism error.

## Lesson 4: Determinism: why workflow code may not read the clock

Replay only works if running the function again, with the same input and the same logged results, makes **the same calls in the same order**. Temporal's documentation states the rule in nearly those words: any time workflow code is executed it must make the same workflow API calls in the same sequence, given the same input.

Here is the smallest way to break it. A reminder workflow sends a morning email before noon and an afternoon email after. The bad version reads the wall clock directly. The good version asks the engine for the time, as a step, so the reading is logged. `FAKE_HOUR` stands in for `datetime.now().hour` so the demo can replay at a different time of day.

```
import sys
from durable import Engine, NonDeterminism

FAKE_HOUR = int(sys.argv[2])                  # stands in for datetime.now().hour

def send(kind):
    return f"{kind} email sent"

def remind_bad(ctx):
    if FAKE_HOUR < 12:                          # reads the wall clock directly
        return ctx.step("morning_email", send, "morning")
    return ctx.step("afternoon_email", send, "afternoon")

def remind_good(ctx):
    hour = ctx.step("now_hour", lambda: FAKE_HOUR)   # the clock reading is recorded
    if hour < 12:
        return ctx.step("morning_email", send, "morning")
    return ctx.step("afternoon_email", send, "afternoon")

if __name__ == "__main__":
    eng, fn = Engine(sys.argv[1]), globals()[sys.argv[3]]
    try:
        print("result:", eng.run("remind-7", fn))
    except NonDeterminism as e:
        print("NonDeterminism:", e)
```
*clock_bug.py, using the engine from lesson 3.*

```
== bad, first run at 11:00
  execute morning_email: morning email sent
result: morning email sent
== bad, replay at 13:00
NonDeterminism: step 0: journal has morning_email, code asked for afternoon_email
== good, first run at 11:00
  execute now_hour: 11
  execute morning_email: morning email sent
result: morning email sent
== good, replay at 13:00
  replay  now_hour: 11
  replay  morning_email: morning email sent
result: morning email sent
```
*Real output: each version runs at 11:00, then replays at 13:00 against its own journal.*

The bad version's history says "morning email" at position 0. On replay at 13:00 the code takes the other branch and asks for "afternoon email" at position 0. The engine cannot hand back the morning result as if it were the afternoon one, so it stops. The good version logged `11` the first time, replays `11`, and takes the same branch.

Real SDKs ship this fix as APIs. In Temporal's Python SDK, `workflow.now()` returns the time of the last workflow task, which the SDK derives from the history, so it is the same on every replay; `workflow.random()` returns a random generator seeded per workflow execution; `workflow.uuid4()` returns replay-safe UUIDs. Azure Durable Functions has `CurrentUtcDateTime` for the same reason, and its docs tell you never to use `DateTime.Now` in an orchestrator.

**Animation: Temporal's example: a random number picks the branch**
1. First execution (from Temporal's docs): an activity (a logged step) imports data, then random() returns 84, so the code starts a 4-hour timer. Then the worker crashes.
2. A new worker replays. The first command, schedule the import activity, matches the first recorded event.
3. This time random() returns 14, so the code skips the timer and schedules the report activity. History expected a timer here: non-determinism error.

Temporal's Python SDK lists what workflow code must avoid: threading, randomness, external calls to processes, network I/O, mutation of global state, and the system date or time. Everything that talks to the outside world (HTTP calls, database queries, LLM calls, file reads) belongs in an **activity**, Temporal's name for a step like our `ctx.step`, whose result is logged.

Some non-determinism hides in innocent code. Python randomizes string hashing per process (controlled by `PYTHONHASHSEED`), so the iteration order of a `set` of strings can change between the original process and the one that replays it:

```
import os, subprocess
code = "print(list({'charge', 'reserve', 'ship', 'email'}))"
for seed in ["1", "2", "3"]:
    env = dict(os.environ, PYTHONHASHSEED=seed)
    out = subprocess.run(["python3", "-c", code], env=env,
                         capture_output=True, text=True).stdout.strip()
    print(f"PYTHONHASHSEED={seed}: {out}")

# output:
# PYTHONHASHSEED=1: ['reserve', 'ship', 'charge', 'email']
# PYTHONHASHSEED=2: ['ship', 'charge', 'email', 'reserve']
# PYTHONHASHSEED=3: ['charge', 'email', 'ship', 'reserve']
```
*hashorder.py and its real output: the same set literal, three processes, three orders (the exact orders hold on CPython 3.11 or later).*

A workflow that loops over such a set and schedules one activity per item would schedule them in a different order on replay and fail. Sort the items, or use a list.

What happens when the check fails? In Temporal a non-determinism error is a **workflow task failure**, not a workflow failure. A workflow task is one turn of running the workflow code on a worker. By default it is treated as transient and retried with backoff, and the workflow stays open. You can deploy a fix, restart the workers and the workflow carries on, which is very different from the run being marked failed. If a bug already sent a workflow down a wrong path, Temporal can also **reset** it (`temporal workflow reset`) to an earlier workflow task in its history, so it resumes from that point without losing the progress before it.

> **key:** Workflow code may decide, branch and compute, but every value that could differ between two runs (time, randomness, I/O, configuration read at runtime) must come from the engine: an activity result, a signal, or an SDK call such as `workflow.now()` whose value is derived from the history.

**Quiz:** Which line breaks replay in this workflow?

```
skus = set(order.skus)
for sku in skus:
    await workflow.execute_activity(reserve, sku, ...)
total = sum(p.price for p in order.items)
now = workflow.now()
```
A. `total = sum(...)`, because floating-point sums can differ
B. `now = workflow.now()`, because time moves between runs
C. `for sku in skus`, because set iteration order can differ between processes
D. None of them

*Answer:* C. `for sku in skus`, because set iteration order can differ between processes. Iterating a set of strings can give a different order in the replaying process, so the reserve activities would be scheduled in a different order than the history recorded. The sum is pure computation over the input, and workflow.now() is taken from the history, so both replay identically.

**Quiz:** A Temporal workflow hits a non-determinism error after a bad deploy. What state is it in by default?
A. Open: the workflow task is retried with backoff until the code is fixed
B. Failed, and it must be restarted from the beginning
C. Terminated by the server
D. Completed with the old result

*Answer:* A. Open: the workflow task is retried with backoff until the code is fixed. A non-determinism error fails the workflow task, which Temporal treats as transient: it retries the task and the execution stays open. Rolling back or fixing the code lets the workflow continue from where it was.

## Lesson 5: Temporal's moving parts: workers, task queues and history shards

The toy engine ran workflows in the same process that stored the log. Temporal splits those jobs, and the split explains most of its vocabulary:

- A **workflow definition** is your function. A **workflow execution** is one durable run of it, identified by a workflow id that you choose (often a business id such as `order-1042`) plus a run id that Temporal generates.
- **Activities** are the steps: functions that do I/O, whose results go into the history.
- **Workers** are your processes. They host both your workflow code and your activity code, and they **poll** the service for work. The service never connects into your code.
- The **Temporal Service** stores every execution's event history, keeps timers, and hands out work through **task queues**.

**Animation: One workflow start, through the Temporal Service**
1. A client asks the Frontend to start workflow order-1042. The Frontend checks rate limits and authorization, and hashes the workflow id to find the History host that owns it.
2. The History service appends WorkflowExecutionStarted and WorkflowTaskScheduled to the execution's history in persistence, and records a task to dispatch.
3. The workflow task is handed to Matching, which hosts the task queue named in the start request.
4. A worker is polling that task queue. Matching answers the poll with the task, and the worker runs the workflow code until it blocks.
5. The worker sends its commands back through the Frontend, History appends the resulting events, and the cycle repeats. The worker never stores anything durable itself.

The server itself is four services that scale independently:

- **Frontend**: a stateless gateway for rate limiting, authorization, validation and routing of every call.
- **History**: persists each execution's event history and **mutable state** (a compact summary of where the execution is now, such as its pending activities and timers), and keeps its timers and internal queues.
- **Matching**: hosts the task queues and matches tasks with polling workers.
- **Worker service**: runs Temporal's own internal background workflows (not your workers).

They can share one process for a small deployment. Temporal's docs give a real production example with 5 Frontend, 15 History, 17 Matching and 3 Worker service instances.

The unit of scaling is the **history shard**. Each shard maps to one persistence partition and assumes only one operation runs in that partition at a time, so the shard count is effectively the number of concurrent database operations the cluster can do. Every workflow execution is assigned to a shard by hashing its workflow id and **namespace** (Temporal's unit of isolation, similar to a tenant: workflow ids are unique within a namespace, and each namespace sets a **retention period**, how long closed executions are kept). Each shard holds the histories and mutable state of its executions plus internal queues: a **transfer queue** that transactionally dispatches new tasks to Matching, a **timer queue** that durably persists timers, and queues for replication and visibility.

That transfer queue is the outbox pattern again (*Online data migration (dual-write and backfill)* covers it): the new event and the "dispatch this task" record are written together, so a crash cannot leave one without the other.

> **warn:** The shard count is chosen before the database is set up and **cannot be changed** afterwards, because the hash of each workflow id depends on it. Temporal reports clusters running with anywhere from 1 to 128K shards, and suggests starting at 1 History process per 500 shards. You can add History processes later, up to the shard count, but never more shards.

Because each workflow lives on exactly one shard, and a shard allows only one operation at a time in its partition, there is one place that decides the order of a workflow's events. That is how Temporal avoids the race from lesson 3, where two processes might run the same workflow concurrently: two workers can both be handed tasks over time, but only one history accepts the results, in one order.

**Quiz:** A self-hosted cluster was created with 4 history shards and already runs 4 History processes, one per shard. History is saturated. Which change can add history capacity without rebuilding the cluster?
A. Run a 5th and 6th History process
B. Increase the shard count to 16 in the config and restart
C. None of these: History processes beyond 4 have no shard to own, and the shard count is fixed
D. Add more Frontend instances

*Answer:* C. None of these: History processes beyond 4 have no shard to own, and the shard count is fixed. The number of History processes can range from 1 up to the number of shards, so a 5th process has no shard to own, and the shard count cannot change after the database is set up. Frontends are stateless gateways and do not add history throughput. Past that, the options are bigger History hosts and a faster database, or a new cluster with more shards and a migration.

**Quiz:** When a worker receives a workflow task, who opened the network connection?
A. The History service pushes the task to a registered worker
B. The worker, through a poll on its task queue
C. The client that started the workflow
D. The persistence layer

*Answer:* B. The worker, through a poll on its task queue. Workers poll task queues. Nothing in the Temporal Service calls into your processes, which is why workers can run behind firewalls and why adding capacity is just starting more worker processes on the same task queue.

## Lesson 6: From code to commands to events: one workflow's history

Temporal's documentation walks through one workflow in detail, a pizza order, and it is worth following event by event because every later lesson relies on it. The workflow totals the price, calls a `get_distance` activity, fails if the customer is more than 25 km away, sleeps 30 minutes, then calls a `send_bill` activity.

Two vocabulary words first. A **command** is a request the worker sends to the service when it has run the workflow code as far as it can: "schedule this activity", "start this timer", "complete the workflow". An **event** is what the service appends to the history in response, or when something happens on its side (an activity finished, a timer fired). Statements that only compute, such as totalling the price, produce neither.

**Animation: The pizza workflow's history, with one worker crash**
1. A client starts the workflow. The service records the input, schedules a workflow task, and a worker picks it up. Totalling the price is internal: no command.
2. The activity call cannot finish without the service, so the worker completes the workflow task with one command, ScheduleActivityTask, and suspends the code.
3. An activity worker runs get_distance and reports 15 km. A new workflow task delivers the result, and the condition on line 11 is false.
4. asyncio.sleep inside a workflow becomes a durable timer: the worker sends StartTimer and holds no resources while it waits.
5. Thirty minutes later the timer fires and a workflow task is dispatched. The worker that takes it crashes. After the 10 s default workflow task timeout, the service schedules the task again.
6. The new worker fetches the history and replays from line 1: get_distance returns 15 from event 7 and the timer is already fired, so neither command is re-issued.
7. Past the crash point there are no matching events, so execution is live again: build the bill and schedule send_bill.
8. One more workflow task delivers the bill result; returning sends CompleteWorkflowExecution. The result is identical to a run without the crash.

Code adapted from Temporal's Python walkthrough (type hints removed); the event sequence follows the walkthrough, plus one WorkflowTaskStarted it leaves out. Counting it: **22 events** for the run without a crash, and 25 with it, because the failed attempt adds WorkflowTaskStarted, WorkflowTaskTimedOut and a fresh WorkflowTaskScheduled.

Two details from the walkthrough matter later. The start of each activity, ActivityTaskStarted, is written only when the activity closes, because the attempt count is one of its attributes; retries in between add no events. And the worker detected as crashed was found by a timeout, not by any connection loss: the **workflow task timeout**, 10 seconds by default, is how the service notices a worker that took a task and went silent.

A **workflow task** advances an execution by one step: the worker runs the code from where it was until every path is blocked, then returns its commands. The service schedules a new workflow task whenever something might change the workflow's state: the execution starts, a signal or update arrives, an activity completes or fails, a timer fires, a child workflow completes, or a workflow task fails and must be retried. All events since the last task are bundled into the next one.

Workflow task executions are normally fast, milliseconds, because no I/O happens inside them: activity results come from the history. How long an activity or a timer takes is unrelated to how long a workflow task takes.

Does every workflow task replay the whole history? No. Workers keep a **workflow cache**, an in-memory LRU cache of executions they have recently run, and the service routes the next task for that execution to the same worker through a dedicated **sticky queue**. A cached worker receives only the new events and continues from its in-memory state. Replay from the start happens on a cache miss: after a crash, a deploy, or an eviction to make room for other workflows. Replay is the recovery path, not the normal one.

Temporal also counts **state transitions**, its unit of persisted progress. Its docs give an example: a workflow with two sequential activities and no retries produces 11 state transitions, two for the start, four for each activity and one for completion.

**Predict:** The worker process running this pizza workflow is killed while the 30-minute timer is pending, and no workflow task is in flight. What happens to the timer?

*Answer:* **Nothing.** The timer lives in the service, in the history shard's durable timer queue, not in the worker. Event 11 already recorded TimerStarted. When the 30 minutes pass, the service appends TimerFired and schedules a workflow task, and whichever worker polls the queue picks it up and replays. The crashed worker held no resources for the timer in the first place.

**Quiz:** Which event is written to the history only when the activity closes, so that retries before that do not add events?
A. ActivityTaskScheduled
B. WorkflowTaskStarted
C. TimerFired
D. ActivityTaskStarted

*Answer:* D. ActivityTaskStarted. ActivityTaskStarted carries the attempt count, so Temporal writes it when the activity completes or finally fails. While an activity is retrying, use the describe API to see its current attempt number.

**Quiz:** Following the same pattern (start, then one workflow task plus three activity events per sequential activity, then completion), how many events does a workflow with 3 sequential activities, no timers and no failures produce?
A. 17
B. 20
C. 23
D. 11

*Answer:* C. 23. Start: WorkflowExecutionStarted plus the first workflow task's three events is 4. Each activity adds ActivityTaskScheduled, Started and Completed plus the next workflow task's three events: 6. Completion adds 1. So 4 + 3 x 6 + 1 = 23. With two activities and a timer instead (the pizza run), the same counting gives 22.

## Lesson 7: Activities: retries, backoff and the four timeouts

Workflow code may not do I/O, so all real work happens in **activities**, and activities fail: networks drop, services return 503, workers die. Temporal's default is to **retry an activity automatically**, with a growing delay, until it succeeds or is cancelled. Workflows themselves have no retry policy by default; a workflow failure usually means a bug or bad input, which rerunning the same deterministic code would not fix.

The default activity **retry policy** has five fields:

- initial interval: 1 second;
- backoff coefficient: 2.0;
- maximum interval: 100 x the initial interval;
- maximum attempts: unlimited (0 also means unlimited; 1 means no retries);
- non-retryable error types: none.

$$
\text{wait before retry } k = \min\left(I \cdot c^{\,k-1},\; M\right), \qquad k = 1, 2, 3, \dots
$$
*I is the initial interval, c the backoff coefficient, M the maximum interval. Temporal's docs state it as the initial interval times the coefficient raised to the number of retries so far, capped at the maximum.*

**Animation: Retry waits and total time spent waiting**
1. Defaults: waits of 1, 2, 4, 8, 16, 32 and 64 s, then the 100 s cap. After 8 retries the activity has spent 227 s waiting (attempt run time not included).
2. A coefficient of 1.5 grows more gently, so more retries happen early, before the cap.
3. A 30 s cap keeps a long outage from stretching waits out: after the cap, total waiting grows by a fixed 30 s per retry.

With the defaults and attempts that fail instantly, a script counting the schedule finds 42 attempts started within the first hour: the first at time 0, seven quick retries that reach the cap after 127 s, then one every 100 s. Unlimited attempts means unlimited: an activity that can never succeed keeps retrying until something else stops it. Temporal recommends bounding total retry time with the **Schedule-To-Close** timeout rather than with maximum attempts.

For errors that retrying cannot fix, such as invalid input, the activity raises an `ApplicationError` with `non_retryable=True`, or the caller lists the error type in the policy's non-retryable errors. Workflow tasks are different again: they ignore retry policies and retry with exponential backoff, capped at 10 minutes, until the workflow execution timeout, which is unlimited by default.

Retries need failure detection, and the service cannot see inside your worker. It relies on four timeouts:

- **Schedule-To-Start**: how long a task may wait in the queue before a worker picks it up. Default infinite. It does not trigger retries (a retry would land in the same queue); Temporal suggests monitoring the `temporal_activity_schedule_to_start_latency` metric instead.
- **Start-To-Close**: the maximum time for **one attempt**. No default of its own. The docs strongly recommend setting it, because the server does not detect a worker that crashes or loses its connection: this timeout is what forces the retry.
- **Schedule-To-Close**: the maximum time for the whole activity execution, all attempts included. Default infinite. If you set only this one, the service also uses it as Start-To-Close.
- **Heartbeat timeout**: the maximum gap between heartbeats from a long-running attempt.

You must set at least one of Start-To-Close or Schedule-To-Close, or the activity is rejected.

**Animation: A crashed attempt, found by Start-To-Close (illustrative times)**
1. Attempt 1 starts on worker A. The service arms a Start-To-Close timer of 10 s for this attempt.
2. Worker A dies at 3 s. No message reaches the service, so from its point of view the attempt is simply still running.
3. At 10 s the timer fires: the attempt has timed out. The retry policy allows another attempt after the first backoff interval of 1 s.
4. Attempt 2 runs on worker B and succeeds at 15 s. Only now are ActivityTaskStarted (attempt 2) and ActivityTaskCompleted written to the history.
5. The dangerous variant: worker A was not dead, only slow. Its attempt keeps running after the timeout and overlaps attempt 2. Both may perform the side effect.

> **warn:** A timeout does not stop the code. Temporal's docs say the activity code running on the worker is not stopped when its attempt times out. So two attempts of the same activity can run at the same time, which is one more reason every activity must be safe to run more than once.

**Heartbeats** handle long activities, such as processing a 2-hour file. The activity calls heartbeat periodically, which tells the service it is alive, can carry small **details** (for example, the index of the last item processed) that the next attempt receives if this one fails, and is also how a cancellation reaches the activity: an activity that never heartbeats cannot be cancelled. The service keeps only the latest details, and they count against the 2 MB default payload limit.

Workers throttle heartbeats. The interval is the smaller of 0.8 x the heartbeat timeout (or 30 s if none is set) and a 60 s maximum. A 20 s heartbeat timeout gives a 16 s interval; any heartbeat timeout above 75 s gives the 60 s cap.

**Quiz:** An activity sets only `schedule_to_close_timeout=1 hour`. Its worker crashes 2 minutes into the first attempt. What happens?
A. The service notices the lost connection and retries within seconds
B. The crash is noticed only when the hour runs out, and by then the whole budget is spent, so there is no retry
C. The activity retries every second for an hour
D. The workflow fails immediately

*Answer:* B. The crash is noticed only when the hour runs out, and by then the whole budget is spent, so there is no retry. The server does not detect worker crashes. With only Schedule-To-Close set, the service uses that hour as the per-attempt Start-To-Close too, so the dead attempt is declared timed out after an hour, exactly when the whole execution's budget ends. Setting a short Start-To-Close (say 30 s) lets the crash be detected quickly and retried within the budget.

**Quiz:** Activity tasks are piling up because too few workers poll the queue. Which signal does Temporal recommend watching to catch this?
A. The Start-To-Close timeout
B. The heartbeat timeout
C. The schedule-to-start latency metric
D. The workflow task timeout

*Answer:* C. The schedule-to-start latency metric. Schedule-to-start latency measures how long tasks sit in the queue before a worker takes them, which is exactly a backlog. The Schedule-To-Start timeout exists, but it is non-retryable by design, so Temporal suggests monitoring the metric instead of setting it.

## Lesson 8: Exactly-once effects from at-least-once steps

Lessons 3 and 7 found the same gap from two directions. A step can perform its side effect and then fail to report it: the process dies after the payments API commits, or an attempt is declared timed out while it is still running. The engine has no record of success, so it runs the step again. No engine can close this gap by itself, because the side effect happens in a system the engine does not control.

So be precise about what durable execution promises. The **workflow code** runs effectively once: its decisions are recorded and never re-made differently. Each **activity** runs **at least once**. Exactly-once *effects* require the external system to recognise a repeated request and not act on it twice. That is **idempotency**, and the usual tool is an **idempotency key**: a unique id sent with the request, which the server stores with the result so that a repeat returns the stored result instead of acting again.

**Animation: A retried charge, deduplicated by its key**
1. The service hands out attempt 1 of the charge activity. Its argument includes the key order-1042:charge, fixed when the workflow scheduled the activity.
2. Payments commits the charge and stores the key with the result. The reply never arrives: the worker dies.
3. Start-To-Close expires and the service hands out attempt 2, with the same recorded arguments, so the same key.
4. Payments sees a key it already holds and returns the original result without charging again. The activity completes; the history records one charge.

The key must be **the same on every attempt** and different for every distinct operation. Two good sources:

- Build it from ids the workflow already has: the workflow id plus a step name or number, such as `order-1042:charge`. Lesson 14 does exactly this.
- Generate it in **workflow code** with a replay-safe call such as `workflow.uuid4()` and pass it to the activity as an argument. Temporal's docs explain why that is stable: an activity that is already scheduled, including one that is retrying, uses the arguments recorded when it was scheduled, on every attempt.

The bad source is a random id generated **inside the activity**: each attempt makes a new one, so the server sees unrelated requests. How servers store keys, how long they keep them and what to do about concurrent duplicates is covered in *RPC in practice: deadlines, retries, hedging and idempotency keys*.

Azure's Durable Functions docs add a warning that applies to every engine. Suppose an activity `CheckStock` returns "available" and the orchestration then reserves the item. The recorded result is a historical observation, not a reservation: another customer can buy the stock in between, and replay will keep returning "available" forever. Their advice is to use stable, operation-specific idempotency keys with atomic deduplication on the service side, and they note that a plain check-before-write does not prevent concurrent duplicates.

When the side effect is a write to **a database you control**, you can do better than deduplication after the fact: commit the effect and the step's log record in the **same transaction**. Then either both happen or neither does, and the gap disappears. DBOS documents this for its datasource transactions: when a transaction runs inside a workflow, DBOS records the outcome atomically in the same database transaction, and on replay finds the record and returns the stored result instead of running the function again ([DBOS docs: transactions](https://docs.dbos.dev/python/tutorials/transaction-tutorial)). It is the same move as Kafka's transactional offsets in *Stream processing: logs, Kafka, Flink and exactly-once* and the outbox in the migration course: put the progress marker in the same transaction as the effect.

Idempotency matters at the front door too. A client that times out while starting a workflow will retry, and must not start two. Temporal guarantees that at most one execution with a given **workflow id** is open in a namespace at a time. With the default **conflict policy**, Fail, a second start with the same id returns a "Workflow execution already started" error; Use Existing returns the running execution instead. A separate **reuse policy** decides whether a *closed* execution's id may be used again (Allow Duplicate is the default; Reject Duplicate refuses), and it can only check closed executions still within the namespace's retention period.

> **key:** Exactly-once effect = at-least-once execution + an idempotent receiver. The key must be derived from something recorded (workflow id, step identity, or a value generated by replay-safe workflow code), never from a fresh random value inside the activity.

**Quiz:** Where should the idempotency key for a payment activity come from?
A. `workflow.uuid4()` called in workflow code and passed as an activity argument
B. `uuid.uuid4()` called inside the activity function
C. `time.time()` inside the activity
D. The worker's hostname plus the attempt number

*Answer:* A. `workflow.uuid4()` called in workflow code and passed as an activity argument. Arguments are recorded when the activity is scheduled and reused on every attempt, and workflow.uuid4() is replay-safe, so the key is stable across retries and replays. A UUID or timestamp made inside the activity changes per attempt, and hostname plus attempt number changes whenever a retry lands elsewhere or increments.

**Quiz:** A client calls StartWorkflow for id `order-1042`, times out, and calls it again while the first execution is still running. Default policies. What happens?
A. A second execution starts and both run
B. The second call fails with 'Workflow execution already started', and one execution runs
C. The first execution is terminated and replaced
D. The second call blocks until the first finishes

*Answer:* B. The second call fails with 'Workflow execution already started', and one execution runs. Only one open execution per workflow id is allowed, and the default conflict policy is Fail. Using business ids as workflow ids therefore makes starts idempotent. Use Existing would instead return the running execution's run id; Terminate Existing would replace it.

## Lesson 9: Waiting for days: durable timers, signals, queries and updates

Many business processes are mostly waiting. An expense claim waits up to 3 days for a manager; a trial subscription waits 14 days before billing; a shipment waits for a webhook. In the hand-built design from lesson 1 each wait is a row in a timers table plus a sweeper, and each incoming event is a handler that loads the row, checks the status and decides what to do.

In durable code the wait is a line of code. The trick is that waiting costs nothing: the engine records **when** the wait ends and **what** the workflow is waiting for, then lets the function stop. Nothing holds a thread or a process for three days. Here is that idea in the toy engine, with a fake clock so the demo runs instantly:

```
from durable import Engine

class Suspend(Exception): pass
CLOCK = {"now": 0}               # seconds; a fake clock so the demo is instant
SIGNALS = {}                     # workflow id: signal name (a durable table in real life)

def expense_approval(ctx, days):
    wake = ctx.step("start_timer", lambda: CLOCK["now"] + days * 86400)
    def outcome():
        if ctx.wf in SIGNALS:
            return SIGNALS[ctx.wf]
        if CLOCK["now"] >= wake:
            return "timed_out"
        raise Suspend(wake)      # nothing recorded: try again on a signal or at wake
    decision = ctx.step("decision", outcome)
    return ctx.step("notify", lambda: f"told requester: {decision}")

eng = Engine(":memory:")
def poke(wf, t):
    CLOCK["now"] = t
    print(f"t={t:>6}s  wake {wf}")
    try:
        print("  result:", eng.run(wf, expense_approval, 3))
    except Suspend as s:
        print(f"  suspended until t={s.args[0]}s (no process is waiting)")

poke("exp-1", 0); poke("exp-2", 0)
SIGNALS["exp-1"] = "approved"     # a manager clicks Approve an hour later
poke("exp-1", 3600)
poke("exp-2", 259200)             # nobody answered exp-2; its timer fires
```
*timers.py: a 3-day approval timer plus a signal, on the lesson 3 engine.*

```
t=     0s  wake exp-1
  execute start_timer: 259200
  suspended until t=259200s (no process is waiting)
t=     0s  wake exp-2
  execute start_timer: 259200
  suspended until t=259200s (no process is waiting)
t=  3600s  wake exp-1
  replay  start_timer: 259200
  execute decision: approved
  execute notify: told requester: approved
  result: told requester: approved
t=259200s  wake exp-2
  replay  start_timer: 259200
  execute decision: timed_out
  execute notify: told requester: timed_out
  result: told requester: timed_out
```
*Real output.*

The wake-up time is a logged step, so every replay sees the same deadline. Whether the workflow saw the approval or the timeout first is also a logged step, so a later replay cannot change its mind. Between pokes, both workflows exist only as rows.

Temporal does the same with **durable timers**. A call such as `asyncio.sleep` inside workflow code becomes a StartTimer command; the timer is persisted in the service (the history shard's timer queue from lesson 5), so it fires even if the worker or the service was down when the time came, as soon as they are back. The docs say workers use no resources while timers wait, so one worker can await millions of them. Durations can be a second or several years, but treat them as a minimum: an 11.97 s timer will likely fire closer to 12 s, and you should not rely on sub-second accuracy.

Workflows also receive **messages** while they run. Temporal has three kinds:

- **Signal**: an asynchronous write. It changes the workflow's state, is recorded in the history, and the sender cannot wait for the handler's result.
- **Query**: a read. It returns current state, cannot block, never adds anything to the history, and works on closed workflows too, as long as a worker can replay them.
- **Update**: a synchronous, tracked write. The sender waits for a result or an error, and the workflow can validate an update before accepting it into the history.

Each signal or update that arrives schedules a new workflow task, so the workflow code runs its handler and re-checks whatever it is waiting on.

**Animation: One approval workflow and its three message types**
1. The workflow starts and immediately waits for a condition, with a 3-day timeout that becomes a durable timer. The worker can forget it.
2. A dashboard asks for the status. The service passes the query to a worker, which answers from the workflow's current state; the answer goes back through the service and nothing is added to the history.
3. The manager approves. The signal is appended to the history and schedules a workflow task. The sender gets an acknowledgement, not the handler's result.
4. The handler sets approval_data, the wait condition becomes true, and the workflow completes. It finishes long before the 3 days are up.

```
@workflow.defn
class ApprovalWorkflow:
    def __init__(self):
        self.approval_data = None
        self.status = "PENDING"

    @workflow.run
    async def run(self, request_id, timeout_seconds):
        try:
            # Block until the Signal sets approval_data, or raise on timeout
            await workflow.wait_condition(
                lambda: self.approval_data is not None,
                timeout=timedelta(seconds=timeout_seconds),
            )
            self.status = self.approval_data.decision
            return f"Request {request_id} {self.status} by {self.approval_data.approver}"
        except asyncio.TimeoutError:
            self.status = "TIMEOUT"
            return f"Request {request_id} timed out"

    @workflow.signal
    def submit_approval(self, data):
        self.approval_data = data

    @workflow.query
    def get_status(self):
        return self.status
```
*Temporal's approval pattern in the Python SDK (from its design-pattern docs; type hints removed). wait_condition with a timeout is a durable wait.*

This is the code from Temporal's [approval pattern](https://docs.temporal.io/design-patterns/approval), and it shows the style: workflow state lives in ordinary instance variables, a signal handler mutates them, a query handler reads them, and the main function waits on a condition with a deadline.

Taken further, this gives **entity workflows**: one long-lived workflow per business entity (a customer, an account, a device), with the entity id as the workflow id, receiving signals and updates for its whole life. Temporal's docs describe the pattern and pair it with continue-as-new to keep the history bounded, which lesson 12 explains.

**Quiz:** A web page shows a progress bar for a running import workflow and refreshes it every second. Which message type should it use?
A. Signal
B. Update
C. A new activity
D. Query

*Answer:* D. Query. Queries are reads: they return current state, cannot block and never add events to the history. Polling with signals or updates once a second would write thousands of events and schedule a workflow task each time.

**Quiz:** A manager clicks Approve, and the page must show either 'accepted' or a validation error such as 'already approved by someone else'. Which message type fits?
A. Signal, because approvals are writes
B. Query, followed by a signal
C. Update, because the sender needs the result or error of the write
D. A Start-To-Close timeout

*Answer:* C. Update, because the sender needs the result or error of the write. An update is a synchronous, tracked write: the workflow can validate it before accepting it, and the caller waits for a result or an error. A signal is fire-and-forget, so the page would have to poll with a query afterwards to learn what happened.

## Lesson 10: Sagas as plain code: compensation stacks and pivot steps

The prerequisite course defined a **saga**: local transactions $T_1 \dots T_n$, each with a compensating transaction $C_i$, with the guarantee that either all of $T_1 \dots T_n$ run, or $T_1 \dots T_j$ run followed by $C_j \dots C_1$. It also showed the price, no isolation, and that the saga runner must never lose track of where it is.

Durable execution removes that last worry. The runner is just a function, and the engine makes the function survive crashes, including crashes in the middle of compensating. A saga becomes a `try` block plus a stack of compensations. Here it is on the toy engine, with a courier booking that fails permanently and a crash halfway through the compensations:

```
import os, sys
from durable import Engine, StepError

CRASH = os.environ.get("CRASH_IN")

def act(name, result=None, fail=None):
    def f(order):
        if CRASH == name:
            print(f"  ** process killed inside {name} **", flush=True)
            os._exit(1)
        if fail:
            raise StepError(fail)
        return result or f"{name} ok"
    return f

def checkout(ctx, order):
    undo = []                                   # compensation stack
    try:
        undo.append(("refund", act("refund")))  # registered BEFORE the step
        ctx.step("charge_card", act("charge_card", {"charge_id": "ch_1042"}), order)
        undo.append(("release_stock", act("release_stock")))
        ctx.step("reserve_stock", act("reserve_stock", {"reserved": 2}), order)
        ctx.step("book_courier", act("book_courier", fail="no courier for address"), order)
        return "shipped"
    except StepError as e:
        print("  saga failed:", e, "so compensating")
        for name, fn in reversed(undo):
            ctx.step(name, fn, order)
        return "cancelled and refunded"

if __name__ == "__main__":
    eng = Engine(sys.argv[1])
    print("result:", eng.run("order-1042", checkout, {"id": "1042"}))
```
*saga.py, on the lesson 3 engine. Each compensation is pushed onto the stack before its step runs.*

```
== run 1
  execute charge_card: {'charge_id': 'ch_1042'}
  execute reserve_stock: {'reserved': 2}
  execute book_courier: {'error': 'no courier for address'}
  saga failed: no courier for address so compensating
  execute release_stock: release_stock ok
  ** process killed inside refund **
exit=1
== run 2
  replay  charge_card: {'charge_id': 'ch_1042'}
  replay  reserve_stock: {'reserved': 2}
  replay  book_courier: {'error': 'no courier for address'}
  saga failed: no courier for address so compensating
  replay  release_stock: release_stock ok
  execute refund: refund ok
result: cancelled and refunded
```
*Real output: run 1 dies while refunding; run 2 replays everything, including the failure and the first compensation, then finishes the refund.*

Three details carry the design:

1. **The failure is logged.** Run 2 does not retry `book_courier`; it replays the recorded failure and takes the same `except` path. Otherwise a replay could succeed where the original failed and the run would diverge.
2. **Compensations are steps too.** `release_stock` was logged before the crash and is replayed; only `refund` runs for real. A crash during compensation cannot cause a release to happen twice or a refund to be skipped.
3. **Compensations are registered before their step runs.** Temporal's saga pattern docs recommend this as the safer default. A step that reports failure, or times out, may still have taken effect on the remote side, so its undo must already be on the stack. The consequence is that every compensation must be idempotent and must tolerate finding nothing to undo.

**Animation: An order saga with a pivot step**
1. The forward path. Reserving stock and authorizing the card are compensable: each has a defined undo.
2. Capture fails before the pivot completes: run the compensations for the steps done so far, newest first. Void the authorization, then release the stock.
3. Capture succeeds: the pivot is the point of no return. After it there is nothing to compensate; the remaining steps must eventually succeed.
4. So put irreversible or customer-visible steps (shipping, emails) after the pivot, and make them idempotent and retried until they succeed, never compensated.

That vocabulary comes from Microsoft's saga pattern guide. **Compensable** transactions can be undone by an opposite transaction. The **pivot** is the point of no return. The guide lets it be either the last step you can still undo or the first one you cannot. **Retryable** transactions follow the pivot; they are idempotent and help the saga reach its final state despite temporary failures. Ordering the steps so that the pivot comes as late as possible keeps the irreversible part small.

The 1987 paper names the two directions too. **Backward recovery** runs compensations; **forward recovery** continues the missing transactions from a save point. A durable execution engine gives you forward recovery after crashes for free, since resuming is what it does, and leaves backward recovery as business logic you write, as above.

What the engine does not give you back is **isolation**. Between $T_1$ and $C_1$ other requests can see the reserved stock or the authorized amount. Microsoft's guide lists the anomalies (lost updates, dirty reads, non-repeatable reads) and countermeasures you design in yourself: a **semantic lock** (a status such as "pending" that other operations respect), **commutative updates** that work in any order, **rereading values** before changing them, and a **pessimistic view** that reorders the saga so updates happen in retryable steps.

Finally, failing compensations. Temporal's sample logs the failure and keeps compensating the rest; Microsoft's guide warns that compensations might not always succeed. In practice compensations are retried like any activity, and one that can never succeed is an incident for a human, which the workflow can wait for with a signal.

> **tip:** Durable sagas are **orchestration**: one coordinator, the workflow, tells each service what to do and holds the state. The alternative is **choreography**, where services react to each other's events with no central controller. Microsoft's guide notes choreography suits simple flows but gets hard to follow and test as steps are added; orchestration keeps the whole flow in one place at the cost of a coordinator.

**Quiz:** In Temporal's saga sample, the compensation `disconnect_bank_accounts` is pushed onto the stack *before* `add_bank_account` runs. Why?
A. To make the workflow run faster
B. Because add_bank_account may have taken effect even if it reported a failure or timed out, so its undo must run anyway
C. Because compensations must run in the order they were registered
D. Because activities cannot be called after a failure

*Answer:* B. Because add_bank_account may have taken effect even if it reported a failure or timed out, so its undo must run anyway. A failure or timeout reported to the workflow does not prove the remote side did nothing. Registering the compensation first guarantees it runs whenever the step might have had an effect. That is also why compensations must be idempotent and handle the case where there is nothing to undo.

**Quiz:** A travel saga: hold a seat (refundable), charge the card, issue the e-ticket (cannot be revoked), send a confirmation email. Which step should be the pivot, so that nothing irreversible happens before it?
A. Hold the seat
B. Send the confirmation email
C. Charge the card, with ticketing and email as retryable steps after it
D. Issue the e-ticket before charging, so the customer is not charged for nothing

*Answer:* C. Charge the card, with ticketing and email as retryable steps after it. Everything before the pivot must be compensable and everything after it must be retryable. Holding a seat is easily undone, so it goes first. Once the charge succeeds, issuing the ticket and sending the email must simply be retried until they succeed. Issuing an irrevocable ticket before charging puts an uncompensable step in the compensable zone. The charge is the last step you can still undo, which the guide allows as the pivot.

## Lesson 11: Changing code under running workflows: patches and worker versions

Workflows outlive deploys. An order workflow waiting 30 days for a return window was started by code you have since changed twice. When its timer fires, a worker running **today's** code replays **last month's** history. If today's code asks for different steps in a different order, replay fails exactly as in lesson 4, only now the cause is your deploy rather than a stray clock read.

Garcia-Molina and Salem saw this in 1987: forward recovery needs "a reliable copy of the code" for the transactions still to run, and they suggested managing saga code the way a database manages its own system code. Temporal's docs give the modern example. A workflow starts a timer, then runs an activity. While the timer is pending you swap the two lines. When the timer fires, the replaying code emits ScheduleActivityTask where the history holds TimerStarted, and the task fails with a non-determinism error.

Not every change is dangerous. Replay compares *which* commands are produced and in what order, not every detail. Temporal's docs list changes that are safe for running executions:

- the arguments, return values, timeouts and retry policy of activities and child workflows (but not their types or ids);
- the duration of a timer, except changing it to or from 0 in Java, Python and Go;
- adding a signal handler for a signal type the execution has not received;
- adding or removing workflow API calls that produce no commands.

An argument change applies only to activities scheduled after the deploy: a completed activity's result comes from the history, and an activity already scheduled, even one that is retrying, keeps the arguments recorded when it was scheduled.

For changes that do alter the command sequence, the main tool is a **patch**: a feature flag whose value is decided by the history. The toy version below adds a `patched()` method to the lesson 3 engine with Temporal's semantics. Running live, it writes a marker into the log and returns true. Replaying, it returns true only if the log holds that marker at this position, and false for histories written before the patch existed.

```
import sys
from durable import Engine, Ctx, NonDeterminism

def patched(self, patch_id):
    tag = "patch:" + patch_id
    if self.seq < len(self.rows):           # replaying old history
        if self.rows[self.seq][0] == tag:   # this run already took the new path
            self.seq += 1
            return True
        return False                        # history predates the patch
    self.step(tag, lambda: True)            # live: leave a marker, take new path
    return True
Ctx.patched = patched

ok = lambda name: (lambda: name + " ok")

def v1(ctx):
    ctx.step("charge_card", ok("charge"))
    return ctx.step("ship", ok("ship"))

def v2_unsafe(ctx):
    ctx.step("fraud_check", ok("fraud"))    # new first step, no guard
    ctx.step("charge_card", ok("charge"))
    return ctx.step("ship", ok("ship"))

def v2_patched(ctx):
    if ctx.patched("fraud-check"):
        ctx.step("fraud_check", ok("fraud"))
    ctx.step("charge_card", ok("charge"))
    return ctx.step("ship", ok("ship"))

eng = Engine(":memory:")
with eng.db:   # order-1 started on v1 and has charged; v1 workers then went away
    eng.db.execute("INSERT INTO journal VALUES('order-1',0,'charge_card','\"charge ok\"')")
for name, fn in [("v2_unsafe", v2_unsafe), ("v2_patched", v2_patched)]:
    print(f"== order-1 resumes on {name}")
    try:
        print("result:", eng.run("order-1", fn))
    except NonDeterminism as e:
        print("NonDeterminism:", e)
print("== order-2 starts fresh on v2_patched")
print("result:", eng.run("order-2", v2_patched))
```
*versioning.py: order-1 was started by v1 and has already charged; v2 adds a fraud check before the charge.*

```
== order-1 resumes on v2_unsafe
NonDeterminism: step 0: journal has charge_card, code asked for fraud_check
== order-1 resumes on v2_patched
  replay  charge_card: charge ok
  execute ship: ship ok
result: ship ok
== order-2 starts fresh on v2_patched
  execute patch:fraud-check: True
  execute fraud_check: fraud ok
  execute charge_card: charge ok
  execute ship: ship ok
result: ship ok
```
*Real output.*

**Animation: Two histories, one patched code path**
1. order-1 began under v1 and logged a charge. Its history has no patch marker at position 0.
2. Unguarded v2 asks for fraud_check at position 0, but the log says charge: non-determinism error, the workflow is stuck until the code changes.
3. Patched v2 replays order-1: no marker at position 0, so patched() is false, the old path replays the charge, then ship runs live.
4. order-2 starts under patched v2: patched() writes a marker and takes the new path, so its history begins with the marker and the fraud check.

Temporal's Python SDK calls it `workflow.patched("my-patch")`, with a **three-step** process: (1) deploy code with `if workflow.patched(...)` around the new path and the old path in `else`; (2) once the executions started on the old code have closed and left retention, remove the old path and leave `workflow.deprecate_patch(...)`, which writes a marker but does not fail replay when the code does not produce it; (3) once no open executions of the previous version remain, remove that call too.

The other tool is **worker versioning**: run old and new code side by side and route each execution to code that matches its history. Workers report a **Worker Deployment Version** (a deployment name plus a Build ID). A **Pinned** workflow type always finishes on the version it started on, so old workers keep running until their executions drain; an **Auto-Upgrade** workflow moves to the current version and must stay replay-safe with patches. New versions can take a **ramping** percentage of new workflows first.

> **key:** Test before you deploy. Temporal recommends downloading the histories of a representative set of recent open and closed workflows and replaying them against the new code in CI, failing the build on any error; the Python SDK's `Replayer` does this ([testing docs](https://docs.temporal.io/develop/python/best-practices/testing-suite)). Periodic continue-as-new (lesson 12) also limits how many old versions are still alive.

**Quiz:** A running workflow's code calls activity A, then sleeps 1 hour. Which change is safe to deploy without a patch?
A. Calling activity B before activity A
B. Changing the sleep from 1 hour to 0
C. Renaming activity A's type
D. Passing a different argument to activity A and raising its retry limit

*Answer:* D. Passing a different argument to activity A and raising its retry limit. Replay matches the activity by type and id, not by arguments or options, so new arguments and retry settings are safe and apply to activities scheduled after the deploy. A new first command, a timer changed to 0 in the Python SDK, and a new activity type all change the command sequence replay expects.

**Quiz:** Your code has two patches. Which branch do brand-new executions take?

```
if workflow.patched("v2"):
    ...
elif workflow.patched("v3"):
    ...
else:
    ...
```
A. The v3 branch, because it is newer
B. The v2 branch, because patched() returns true when not replaying, so the first test wins
C. The else branch
D. It raises a non-determinism error

*Answer:* B. The v2 branch, because patched() returns true when not replaying, so the first test wins. For a new execution, patched("v2") writes its marker and returns true, so v3 is never reached. Temporal's docs show this exact mistake and recommend putting the newest patch at the top of the chain.

## Lesson 12: When histories grow: limits, continue-as-new and entity workflows

Every step appends events, and a workflow that loops forever, such as an entity workflow handling a customer's actions for years, would grow its history forever. That is a problem twice over: storage, and recovery time, because a worker that misses its cache must replay the **whole** history before it can do anything.

So Temporal caps it. The event history of one execution is limited to **51,200 events or 50 MB**, with a warning after **10,240 events or 10 MB**. There is also a limit on unfinished operations per execution: by default at most 2,000 pending activities, and separately 2,000 pending child workflows, signals sent, and cancellation requests, because each one is an entry in the execution's mutable state. AWS Step Functions has a similar cap: 25,000 events per Standard execution history, and the execution fails if it reaches it.

$$
\text{events}(n) \approx 4 + 6n + 1
$$
*Simplified model from lesson 6: a start (4 events), then 6 per sequential activity (3 activity events plus the next workflow task's 3), then completion. Retries add none; signals, timers and parallel activities change the count.*

**Animation: How many loop iterations fit in one history**
1. With 6 events per sequential activity, the warning arrives during iteration 1,706 and the hard limit during iteration 8,533.
2. A loop iteration that also waits on a timer adds 5 more events (TimerStarted, TimerFired and a workflow task), so about 11 per iteration: the limit comes after about 4,650.

The way out is **continue-as-new**. The workflow passes its essential state (say, the account balance and the last processed id) as arguments to a fresh run of itself, and the current run closes with status *Continued-As-New*. The new run has the **same workflow id**, a **new run id**, and an empty history that starts with that state as input. Repeating this as often as needed means a workflow can run forever with a bounded history, which is how entity workflows are built.

Temporal tells you when: in Python, `workflow.info().is_continue_as_new_suggested()` returns true as the history approaches its limits, and the workflow checks it at points where its state is easy to hand over. The docs give a second reason to do it periodically, tied to lesson 11: a workflow that continues as new regularly only ever runs on a recent version of your code, so fewer old versions need to be kept replay-compatible.

**Animation: An entity workflow that continues as new every 1,000 actions (model)**
1. Run 1 handles actions at 6 events each: 3,004 events after 500 actions.
2. At 1,000 actions (6,005 events), well under the 10,240 warning, it continues as new and closes. Its history is now fixed.
3. Run 2 starts from the handed-over state with an empty history, so a cache miss replays at most about 6,000 events, never years of them.
4. The chain continues indefinitely. Every run shares the workflow id, so clients that signal the entity by id reach whichever run is current.

Some sizing rules follow from the same limits:

- **Keep payloads small.** Activity inputs and results are stored in the history, and payloads are limited to 2 MB by default. Store large data elsewhere (object storage, your database) and pass a reference. DBOS gives the same advice for its checkpoints.
- **Fan out with child workflows.** A child workflow has its own history, so processing 100,000 items as children of a parent spreads the events out; the parent still records each child it starts, so batches or a tree of children keep it bounded.
- **One execution is not a throughput engine.** Temporal's docs say a single execution has limits on size and throughput while an application scales to millions of executions. Model each order, user or job as its own workflow rather than one workflow processing everything.

> **warn:** Continue-as-new carries over only what you pass. Local variables of the old run are gone, so design the workflow's input to accept the current state (the original caller passes none). Temporal's Python docs add: do not call continue-as-new from inside signal or update handlers; let the handlers finish in the main workflow first ([Python continue-as-new docs](https://docs.temporal.io/develop/python/workflows/continue-as-new)).

**Quiz:** An entity workflow uses about 6 events per customer action, and a busy customer performs 300 actions a day. Roughly when does its history hit the 10,240-event warning if it never continues as new?
A. After about 6 days
B. After about 28 days
C. After about 34 days
D. Never, because signals do not count as events

*Answer:* A. After about 6 days. (10,240 minus 5) / 6 is about 1,706 actions, and at 300 a day that is about 5.7 days. 28 days is when it hits the 51,200 hard limit. Every signal and the workflow task that handles it are events, so busy entities need continue-as-new early, not as a last resort.

**Quiz:** After a workflow continues as new, what is the same and what is different?
A. Same run id, new workflow id
B. Same workflow id, new run id and a fresh history
C. Same history, new workflow id
D. Everything is the same; only the history is truncated

*Answer:* B. Same workflow id, new run id and a fresh history. The new run keeps the workflow id, so signals and queries by id still reach the entity, but it gets a new run id and starts its own empty event history, with the handed-over state as its input.

## Lesson 13: Other designs: Durable Functions, Step Functions, DBOS and Restate

Temporal is one point in a small design space. Every engine answers three questions: **where does the log live**, **who replays it**, and **is the workflow written as code or as data**. Most of the differences you will read about follow from those answers.

One vendor can offer both answers. Besides Step Functions (data), AWS now has **Lambda durable functions** (code): an ordinary Lambda function checkpoints each step, and after a wait or an interruption it is replayed from the beginning, skipping completed checkpoints, for executions of up to one year ([Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)).

**Animation: Same idea, different homes for the log**
1. Temporal: a separate service owns the event history; your workers poll it, replay workflow code on a cache miss, and run activities.
2. Azure Durable Functions: the Durable Task Framework records an orchestration's actions in an append-only store and re-executes the orchestrator from the start when new work arrives.
3. DBOS: a library inside your own process checkpoints workflow inputs and step outputs into Postgres. There is no separate orchestration server.
4. Restate: a server journals every step and replays the journal to the handler; nodes of a Restate cluster agree on the log by consensus.
5. AWS Step Functions: the workflow is a JSON state machine the service interprets itself. There is no user orchestration code to replay, so no determinism rules for it.

**Azure Durable Functions** is the closest relative of Temporal. Its docs say orchestrator functions use the event-sourcing pattern: the Durable Task Framework records the full series of actions in an append-only store, and when the orchestrator has more work (a message arrives, a durable timer expires) it re-executes the entire function from the start, using the history to skip completed work. The constraints match lesson 4: `CurrentUtcDateTime` instead of `DateTime.Now`, no random GUIDs, and replay-safe logging to avoid duplicate log lines ([orchestrator code constraints](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-code-constraints)).

**AWS Step Functions** takes the other branch: the workflow is data, written in the Amazon States Language, and the service interprets it, so there is no orchestration code to replay. It offers two types, chosen at creation and immutable:

- **Standard**: up to one year per execution, priced per state transition, and an **exactly-once** execution model in which tasks and states are never run more than once unless you specify Retry in the definition. The docs recommend it for non-idempotent actions such as payments. Execution history is capped at 25,000 events.
- **Express**: up to five minutes, priced by executions, duration and memory. Asynchronous Express runs are **at-least-once** and synchronous ones **at-most-once**, so they suit idempotent actions such as high-volume data transformation.

That claim covers the service's own states. If a task's call to your API commits but the reply is lost, you are back in lesson 8's gap.

**DBOS** is a library, not a service. Annotated workflows and steps run in your process; every workflow input and step output is checkpointed to a Postgres system database. Recovery calls the interrupted workflow again with its checkpointed inputs and, before each step, returns the checkpointed output if there is one, exactly the lesson 3 toy. Its docs state the same two requirements: the workflow function must be deterministic, and steps should be idempotent because the step that was running at the crash is retried. The overhead is one database write per step plus two per workflow, and DBOS gives a rule of thumb of about 1,000 workflows or steps per second per Postgres vCPU.

**Restate** runs a server that records every step of a handler in a journal, together with the step's result, and replays the journal after a failure, skipping completed steps. Its cluster accepts new log entries by consensus, so it keeps working while a majority of nodes can communicate (the *Raft and Paxos consensus* course explains why majorities). It can also suspend handlers running on function-as-a-service platforms while they wait for an external event.

> **key:** Code-first engines (Temporal, Durable Functions, DBOS, Restate) all replay your code against a log of results, so all of them impose determinism on workflow code and at-least-once on steps. Definition-first engines (Step Functions) avoid replaying user code, at the cost of writing the flow in a JSON-based language instead of your programming language.

**Quiz:** A team on AWS orchestrates refunds that call a non-idempotent banking API, with waits of up to 30 days for customer replies. Which Step Functions type matches the docs' guidance?
A. Standard: it runs up to a year and has an exactly-once execution model suited to non-idempotent actions
B. Express, because it is cheaper per execution
C. Synchronous Express, because at-most-once avoids duplicates
D. Either; the type can be switched later

*Answer:* A. Standard: it runs up to a year and has an exactly-once execution model suited to non-idempotent actions. Express executions last at most five minutes, so 30-day waits rule them out, and asynchronous Express is at-least-once. Standard executions run up to a year and do not re-run tasks unless a Retry is configured. The type is immutable after creation.

**Quiz:** Which of these engines does NOT require the orchestration logic itself to be deterministic code?
A. Temporal
B. Azure Durable Functions
C. DBOS
D. AWS Step Functions

*Answer:* D. AWS Step Functions. Step Functions interprets a JSON state machine itself and never replays user code to rebuild state. The other three re-execute your workflow function against a log of results, so that function must make the same calls in the same order each time.

## Lesson 14: Lab: crash 1,000 checkouts and count the double charges

The claim of lesson 8 was: replay makes the workflow effectively once, steps stay at-least-once, and an idempotency key turns that into exactly-once effects. This lab measures it. It reuses `durable.py` from lesson 3 (put both files in one folder; Python 3 standard library only).

The setup: a fake bank is a SQLite table of charges. Each checkout charges, then ships. Each crash point fires with probability 0.2 (charge has two, ship has one), and the second one in charge is in the worst possible place: **after** the bank committed but **before** the journal records the result. After each crash the workflow is simply run again from its journal, until it completes. The same random seed drives both runs, so the only difference between them is whether the bank sees a stable key.

**Animation: crashloop.py**
1. A Crash exception stands in for a kill: the engine does not catch it, so nothing after it runs and nothing is journaled.
2. The bank's key column is UNIQUE and the insert is INSERT OR IGNORE, so a repeated key is silently dropped. Without a key the value is NULL, and NULLs never collide in SQLite.
3. The two crash points inside charge. Line 15 is the at-least-once gap: the bank has the charge, the journal does not.
4. The key is built from the workflow id and the step's position, both identical on every rerun.
5. The recovery loop: run the workflow from its journal until it completes, counting crashes. Completed steps replay; the rest run for real.
6. Count charge rows per order. More than one row means the customer paid twice.

Before trusting the numbers, check them against a model. Per attempt of the charge step: it survives the first crash point with probability 0.8 and the second with 0.8, so it succeeds with probability 0.64; it inserts and then dies with probability 0.8 x 0.2 = 0.16. An order is double-charged if an insert-then-die attempt happens before the first success: probability 0.16 / (0.16 + 0.64) = 0.2, so about 200 of 1,000 orders. Expected inserts per order are 0.8 / 0.64 = 1.25, so about 250 extra charges. Expected crashes are 0.5625 per order in charge plus 0.25 in ship, about 812.

**Animation: Model versus measurement for 1,000 orders**
1. What the probability model predicts without a key: about 200 orders charged more than once, 250 extra charges and 812 crashes.
2. Measured without a key: 203, 237 and 849, within the run-to-run noise of a 1,000-order sample. Replay alone does not stop duplicates.
3. Measured with the key: the same 849 crashes, and zero duplicates. The bank absorbed every repeated charge.

**Predict:** Change line 14 so the key is `str(uuid.uuid4())` generated inside `charge`, instead of the key passed in. Same seed. How many orders are double-charged now?

*Answer:* **203 again**, exactly the no-key result. Running that variant prints `double-charged orders=203  extra charges=237` for both runs. A key made inside the step is new on every attempt, so the bank sees unrelated requests. The key has to come from something recorded: the workflow id and step identity, or a replay-safe value generated in workflow code and passed as an argument.

Exercises, roughly in order of difficulty:

1. Set `p = 0.5`. Predict the double-charge rate from the model before running it, then check.
2. Add a retry loop with exponential backoff inside the runner and a total time budget, mirroring a Schedule-To-Close timeout. What happens to orders whose budget runs out after the bank committed?
3. Add the `patched()` method from lesson 11 and change `checkout` to send a receipt step. Show that journals written by the old version still complete.
4. Run two runners against the same on-disk journal at once (two processes). Which error does the second one hit, and why does Temporal route each workflow to a single history shard?
5. Make `ship` fail permanently for 10% of orders and add a refund compensation. Verify that every failed order ends with exactly one charge and one refund, under crashes.

> **tip:** The same experiment against a real engine is worth doing once. With Temporal's development server and the Python SDK, kill your worker process in the middle of an activity and watch the activity time out on Start-To-Close and retry on another worker, then compare the history in the web UI with the events in lesson 6.

**Quiz:** In this lab, which single change would make duplicates appear again even with keys enabled?
A. Raising p to 0.5
B. Building the key from `time.time()` inside `checkout`
C. Running 10,000 orders instead of 1,000
D. Removing the crash in `ship`

*Answer:* B. Building the key from `time.time()` inside `checkout`. Workflow code reruns after every crash, so time.time() gives a different value on each rerun and the bank sees a new key. More crashes or more orders only create more retries, which stable keys still deduplicate. This is lesson 4's determinism rule showing up as a money bug.

## Sources

- [Temporal docs: Workflow Execution (replay, commands, state transitions, workflow cache)](https://docs.temporal.io/workflow-execution)
- [Temporal docs: Workflow Definition (determinism, safe changes, versioning)](https://docs.temporal.io/workflow-definition)
- [Temporal docs: Event History walkthrough with the Python SDK](https://docs.temporal.io/encyclopedia/event-history/event-history-python)
- [Temporal docs: Tasks (workflow tasks, task failures)](https://docs.temporal.io/tasks)
- [Temporal docs: Temporal Server (services, history shards)](https://docs.temporal.io/temporal-service/temporal-server)
- [Temporal docs: Retry Policies](https://docs.temporal.io/encyclopedia/retry-policies)
- [Temporal docs: Detecting Activity failures (timeouts, heartbeats)](https://docs.temporal.io/encyclopedia/detecting-activity-failures)
- [Temporal docs: Workflow message passing (signals, queries, updates)](https://docs.temporal.io/encyclopedia/workflow-message-passing)
- [Temporal docs: Timers and Start Delays](https://docs.temporal.io/workflow-execution/timers-delays)
- [Temporal docs: Workflow Id and Run Id (reuse and conflict policies)](https://docs.temporal.io/workflow-execution/workflowid-runid)
- [Temporal docs: Workflow Execution limits](https://docs.temporal.io/workflow-execution/limits)
- [Temporal docs: Continue-As-New](https://docs.temporal.io/workflow-execution/continue-as-new)
- [Temporal docs: Python SDK workflow basics (determinism rules, replay-safe APIs)](https://docs.temporal.io/develop/python/workflows/basics)
- [Temporal docs: Python SDK versioning (patched, deprecate_patch)](https://docs.temporal.io/develop/python/workflows/versioning)
- [Temporal docs: Worker Versioning](https://docs.temporal.io/worker-versioning)
- [Temporal docs: Saga Pattern](https://docs.temporal.io/design-patterns/saga-pattern)
- [Garcia-Molina and Salem: Sagas (SIGMOD 1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [Martin Fowler: Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Microsoft Azure Architecture Center: Saga distributed transactions pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)
- [Microsoft Learn: Durable orchestrations (Azure Durable Functions)](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-orchestrations)
- [AWS Step Functions: Choosing workflow type (Standard vs Express)](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)
- [AWS Step Functions: Service quotas](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html)
- [DBOS docs: Architecture (checkpoints, recovery, scaling)](https://docs.dbos.dev/architecture)
- [Restate docs: Key concepts (durable execution journal)](https://docs.restate.dev/foundations/key-concepts)
