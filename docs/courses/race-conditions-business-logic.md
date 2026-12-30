# Race conditions and business logic flaws

Workflow abuse, tampered prices, coupon and refund tricks, and web race conditions from the race window to the single-packet attack, with Starbucks, Flexcoin and GitLab cases and real database fixes.

Security · Core · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/race-conditions-business-logic

Why it matters: OWASP Top 10 2025 A06 Insecure Design, BSCP exam topics, bug bounty high payouts; no existing course.

Prerequisites: [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md)

## What you will learn

- Explain what a business logic flaw is and why scanners and input validation miss it
- Validate prices, quantities and amounts for business meaning, and recompute value server side
- Enforce multi-step workflows as server-side state machines that refuse skipped or repeated steps
- Explain race conditions, TOCTOU and limit overrun, and why fast code and rate limits do not fix them
- Fix check-then-act races with conditional updates, row locks, unique constraints or SERIALIZABLE retries
- Use idempotency keys for safe retries and explain why they do not enforce limits
- Explain the single-packet attack and hidden sub-states, using the Starbucks, Flexcoin and GitLab cases
- Test invariants with abuse cases and concurrency tests, and detect abuse with burst rules and reconciliation

## Lesson 1: Business logic flaws: when correct code does the wrong thing

A shop runs a promotion: **10% off orders of 1000 or more**. Ana fills a cart to 1275, enters the code, and the cart shows a discount of 127. Then Ana removes a 300 item. The cart is now 975, below the threshold, but the discount is still there. Ana pays 848 for goods the rule says should cost 975.

Nothing in that story is a classic bug. No input broke a query, no script ran in a page, no password was guessed. Every request was one the shop's own interface offers. The flaw is in the **rules**: the code checked the threshold once, when the code was entered, and never again. PortSwigger's Web Security Academy (free training from PortSwigger, the company that makes the Burp Suite testing tool) uses the same pattern as its example of a discount flaw.

Some words for the whole course:

- **Business logic** is "the set of rules that define how the application operates", in PortSwigger's definition: prices, limits, who may do what in which order. The rules need not be about a business, so the bugs are also called **application logic vulnerabilities** or just **logic flaws**.
- A **business logic vulnerability** is a flaw in the design or implementation of those rules "that allow[s] an attacker to elicit unintended behavior", usually by doing something the designers did not expect: an odd value, an odd order, or many requests at once.
- An **invariant** is a rule that must hold at every moment, whatever users do: "a coupon is used at most once per customer", "a balance is never negative". The OWASP (Open Worldwide Application Security Project) Business Logic Security Cheat Sheet asks teams to write these down in plain English and then name the exact code that enforces each one.

**Animation: Four assumptions the server never checks, and the bugs they cause**
1. Each lesson group in this course starts from one assumption that designers make without noticing. The server's rules (centre) only hold if every one of these is checked.
2. Users only send what the interface lets them send. False: a proxy edits any field. Result: tampered prices, negative quantities (lesson 2).
3. A rule checked once stays true. False: the cart changes after the discount is granted. Result: discounts, refunds and rewards claimed wrongly (lesson 3).
4. Users walk through the steps in order. False: any request can be sent at any time. Result: skipped payment, skipped two-factor (2FA) login (lesson 4).
5. Requests arrive one at a time. False: servers run many at once. Result: race conditions, where one coupon or one balance is spent many times (lessons 5 to 12).

**Where this sits in the standards.** The access control course introduced the OWASP Top 10. In the 2025 edition, **A06 Insecure Design** covers "flaws in the business logic of an application, e.g. the lack of defining unwanted or unexpected state changes inside an application". It maps 39 CWEs (Common Weakness Enumeration entries, the weakness catalogue run by MITRE, a US nonprofit), among them CWE-362 (the race condition entry) and CWE-841 (Improper Enforcement of Behavioral Workflow); MITRE groups the family as **CWE-840 Business Logic Errors**.

The A06 page draws a useful line: an implementation defect is a control built wrongly, while an insecure design is a control that was never designed. In its words, "An insecure design cannot be fixed by a perfect implementation as needed security controls were never created to defend against specific attacks." Its example: a cinema chain allows group bookings of up to fifteen people without a deposit, and nobody asked what happens when someone books six hundred seats in a few requests.

**Why scanners miss these bugs.** The OWASP cheat sheet puts it simply: "The code does what the developer told it to do, but what the developer told it to do doesn't match what the business actually needs." Its example is a checkout where every input passes validation (the product id exists, the quantity is a positive integer, the coupon matches a pattern) but the total is computed from a price the client sent, so someone pays one cent for a television. The request is syntactically perfect, so no scanner payload and no input filter notices.

PortSwigger adds that finding these flaws "often requires a certain amount of human knowledge, such as an understanding of the business domain", which is why they are a favourite target of manual testers and bug bounty hunters.

> **key:** A logic flaw is an assumption the server never checks. To find one, list what the design assumes about users (what they send, in what order, how fast, how many accounts) and ask which assumption would pay them to break.

> **warn:** Misconception: "we validate all input, so we are safe". Format checks (is it an integer, is it a known product) do not test meaning (is this quantity possible, is this step allowed now, has this coupon been used). Logic flaws live in the meaning.

**Defender view.** *Prevent*: write the invariants for every feature that moves money, grants access or changes state, and point to the server code that enforces each. *Detect*: log value-changing events (orders, discounts, credits, refunds) with enough context to rebuild what happened (lesson 14). *Respond*: when a rule is broken, fix the rule, not just the one request that broke it, and check the logs for everyone else who found it.

**Quiz:** Which of these is a business logic flaw rather than an injection or configuration bug?
A. A search box passes its input into an SQL query, so a quote character causes a database error
B. A shop grants a threshold discount when the code is entered and keeps it after items are removed
C. A server still accepts TLS 1.0 connections
D. A comment field renders HTML tags from other users

*Answer:* B. A shop grants a threshold discount when the code is entered and keeps it after items are removed. The discount bug breaks no technical rule: each request is valid and the code does what it was told. The rule (discount only while the cart is 1000 or more) was checked at the wrong time. The others are injection, protocol configuration and cross-site scripting.

**Quiz:** OWASP says an insecure design cannot be fixed by a perfect implementation. Which situation shows that?
A. A booking API correctly validates every field, but nobody defined a limit on how many seats one customer may hold
B. A login form compares passwords with a fast hash instead of bcrypt
C. A developer forgot to escape output in one template
D. A dependency has a known CVE

*Answer:* A. A booking API correctly validates every field, but nobody defined a limit on how many seats one customer may hold. The booking API can be implemented flawlessly and still let one person reserve a whole cinema, because the control (a per-customer limit) was never part of the design. The other three are implementation defects in controls that were designed.

## Lesson 2: Prices, quantities and negative numbers: validating what input means

Start with a bank transfer. PortSwigger's example shows a funds transfer that checks `if (transferAmount <= currentBalance)` and then moves the money. Now send an amount of **minus 1000**. Minus 1000 is less than any balance, so the check passes, and moving minus 1000 from Ana to Ben moves 1000 from Ben to Ana. The check was real; it just never asked whether the number made sense.

The access control course showed the server must never let client fields decide *whether* something is allowed (mass assignment, hidden `user_id` fields). This lesson is the same rule applied to *values*: prices, quantities, amounts and dates. Every field in a request is input, including hidden fields, disabled fields and fields set by JavaScript, because an intercepting proxy such as Burp Suite can change any of them after the browser sends them.

A shop cart makes it concrete. Prices are in cents, as real systems store money (whole numbers avoid rounding errors). The vulnerable version trusts the `price` and `qty` that arrive with each cart line. The fixed version accepts only a product id and a quantity, looks the price up in its own table, and checks the quantity against a range that makes business sense: at least 1, at most what is in stock.

```
PRICES = {"jacket": 1337_00, "socks": 5_00}     # cents, from our database

# Vulnerable: trusts price and quantity exactly as the client sent them
def total_v1(lines):
    return sum(l["price"] * l["qty"] for l in lines)

# Fixed: client sends product ids and quantities only; server validates both
def total_v2(lines, stock={"jacket": 3, "socks": 500}):
    total = 0
    for l in lines:
        sku, qty = l["sku"], l["qty"]
        if sku not in PRICES:
            raise ValueError(f"unknown product {sku!r}")
        if type(qty) is not int or not 1 <= qty <= stock[sku]:
            raise ValueError(f"bad quantity {qty!r} for {sku}")
        total += PRICES[sku] * qty
    return total

cart = [{"sku": "jacket", "price": 1337_00, "qty": 1},
        {"sku": "socks",  "price": 5_00,    "qty": -267}]
print("v1 total:", total_v1(cart) / 100)
try:
    total_v2(cart)
except ValueError as e:
    print("v2 refused:", e)
print("v1 with price edited:", total_v1([{"sku": "jacket", "price": 1, "qty": 1}]) / 100)
print("v2 ignores the price field:", total_v2([{"sku": "jacket", "price": 1, "qty": 1}]) / 100)
```
*Vulnerable (total_v1) and fixed (total_v2) cart totals in Python. Each line of the cart is what one HTTP request added.*

```
v1 total: 2.0
v2 refused: bad quantity -267 for socks
v1 with price edited: 0.01
v2 ignores the price field: 1337.0
```
*Real output. A jacket worth 1337 plus minus 267 pairs of socks costs 2.00 in v1. Editing the price field makes the jacket cost one cent.*

**Animation: How total_v1 adds a negative line**
1. total_v1 multiplies the client's price by the client's quantity for each line, with no questions asked.
2. First line: one jacket at 133,700 cents. So far the total is honest.
3. Second line: 500 cents times minus 267 is minus 133,500. The sum accepts a negative line like any other.
4. The order totals 200 cents. Nothing in v1 says a quantity must be positive, so the socks pay for the jacket.
5. total_v2 checks the meaning: the quantity must be an int from 1 to the stock level. Minus 267 fails, and the price field is never read at all.

Why the fix works: the server derives every value that decides money from data the client cannot write (its price table and stock levels), and it checks quantities against the business range, not just the type. The cheat sheet's table is a good rule of thumb: the client sends a product id and quantity, a coupon *code*, a shipping *choice*; the server computes the price, the discount, the shipping cost and any tax exemption itself.

The `type(qty) is not int` test matters too. A JSON body can carry `"qty": "2"`, `2.5`, `true` or a list, and some languages quietly convert these. Reject anything that is not exactly the type you expect.

**Numbers that wrap around.** Range checks also protect against overflow. In PortSwigger's "Low-level logic flaw" lab the cart total is stored as a 32-bit signed integer, whose largest value is 2,147,483,647. The jacket costs 133,700 cents, so 16,061 jackets total 2,147,355,700, which still fits, but 16,062 jackets total 2,147,489,400, which does not. In a language that wraps silently, the total jumps to the most negative values and starts counting up from there:

$$
16062 \times 133700 = 2{,}147{,}489{,}400 \quad\text{wraps to}\quad 2{,}147{,}489{,}400 - 2^{32} = -2{,}147{,}477{,}896
$$
*32-bit wraparound: a value past the maximum loses 2 to the power 32 and turns hugely negative. Computed with Python's ctypes.c_int32.*

A cap on quantity per line, a 64-bit or decimal money type, and a final check that the order total is positive and below a sane ceiling close this path. Other unconventional inputs worth handling on purpose, from PortSwigger's list: very large and very small numbers, very long strings, unexpected types, and **missing** parameters. Removing a parameter entirely can send the server down a code path meant for a different case, so a required field must be required on the server too. The cheat sheet adds a **currency switch** mid-transaction, where the amount stays the same but the currency changes to a much weaker unit.

> **key:** If a value influences price, access, ownership or state, assume the client made it up. Recompute it from server data, and validate every remaining input for business meaning: range, type, and how it combines with the other fields.

**Defender view.** *Prevent*: server-side prices and totals, explicit ranges per field, rejection of unknown fields and wrong types, and validation of combinations (a check-out date after the check-in date). *Detect*: log and alert on orders with a zero or negative total, negative line quantities, or a client-sent price that differs from the catalogue (if you still receive one, compare it and log the mismatch). *Respond*: hold the affected orders before shipping, then search the order history for the same pattern.

**Quiz:** A transfer endpoint checks `amount <= balance` and then moves the money. Which input breaks it, and why?
A. A very long account number, because it overflows the database column
B. An amount of 0.001, because it rounds to zero
C. A negative amount, because it passes the check and moves money in the opposite direction
D. An amount equal to the balance, because the check uses <= instead of <

*Answer:* C. A negative amount, because it passes the check and moves money in the opposite direction. A negative amount is always less than the balance, so the check passes, and subtracting a negative moves money from the receiver to the sender. The fix is to require amount > 0 (and below a limit) before the balance check. Equal-to-balance transfers are legitimate.

**Quiz:** A developer adds `min="1"` to the HTML quantity input and says the negative-quantity bug is fixed. What is the right response?
A. Agreed, browsers enforce min on every request
B. Not fixed: the field should be a dropdown instead
C. Agreed, as long as the form also uses HTTPS
D. Not fixed: the browser check helps honest users, but the server must reject quantities outside 1 to stock itself

*Answer:* D. Not fixed: the browser check helps honest users, but the server must reject quantities outside 1 to stock itself. HTML attributes only shape what the browser offers. A request edited in a proxy, or sent with curl, never meets that check. Only a server-side range check enforces the rule.

## Lesson 3: Discounts, refunds and rewards: value that can be claimed twice

Some features hand out value: discounts, refunds, loyalty points, referral credits, sign-up bonuses, free trials. The OWASP cheat sheet calls them "abuse magnets" because each one rewards a user for an action, so each one is worth gaming. They fail in a few repeating ways:

- **Checked at the wrong time**: a rule is true when the reward is granted and false by the time the order is paid (lesson 1's threshold discount).
- **Checked against the wrong total**: each refund is compared with the original charge instead of with what is left to refund.
- **Granted before the action is final**: points are added when a purchase starts and not removed when it is cancelled. The OWASP Web Security Testing Guide (WSTG) uses exactly this loyalty-points case in test WSTG-BUSL-06.
- **Granted per account, when one person can make many accounts**: self-referral and sign-up bonus farming.

Back to the threshold discount, as code. Version 1 decides the discount when the code is entered and stores it as a fixed amount. Version 2 stores only the code and re-checks the rule at checkout, every time. The cart starts at 1275 (a 950 TV, a 25 cable and a 300 speaker); then the speaker is removed.

```
# "10% off orders of 1000 or more" (amounts in whole units for clarity)
def subtotal(cart):
    return sum(price * qty for price, qty in cart.values())

# Vulnerable: the discount is decided once, when the code is entered,
# and stored as a fixed amount on the cart
def apply_code_v1(cart, state):
    if subtotal(cart) >= 1000:
        state["discount"] = subtotal(cart) // 10

def checkout_v1(cart, state):
    return subtotal(cart) - state.get("discount", 0)

# Fixed: store only the code; re-check the rule at checkout, every time
def checkout_v2(cart, state):
    s = subtotal(cart)
    if state.get("code") == "TENPCT" and s >= 1000:
        s -= s // 10
    return s

cart = {"tv": (950, 1), "cable": (25, 1), "speaker": (300, 1)}   # 1275
state = {"code": "TENPCT"}
apply_code_v1(cart, state)                 # discount fixed at 127
del cart["speaker"]                        # now 975, below the threshold
print("v1 pays", checkout_v1(cart, state))
print("v2 pays", checkout_v2(cart, state))
```
*Vulnerable (v1) and fixed (v2) discount handling in Python, whole currency units for clarity.*

**Predict:** After the speaker is removed the cart is worth 975. What do v1 and v2 charge?

*Answer:* v1 charges **848** and v2 charges **975** (real output of the script).

v1 computed 10% of 1275, which is 127, and stored it. Removing the speaker makes the subtotal 975, and v1 still subtracts 127. v2 recomputes: 975 is below 1000, so no discount applies. The rule is only enforced if it is evaluated against the final state of the order, at the moment the money moves.

**Animation: The same cart under v1 and v2 (currency units)**
1. Three items, subtotal 1275. Both versions grant the 10% code: the discount is 127 and the price to pay would be 1148.
2. The speaker (300) is removed. The subtotal drops to 975, below the 1000 threshold.
3. v1 still subtracts the stored 127 and charges 848. v2 re-checks the threshold at checkout and charges the full 975.

Refunds fail the same way. A charge of 120 was captured. Version 1 approves any refund up to the original charge, so two refunds of 100 both pass. Version 2 compares each request with what is left to refund.

```
# Refunds: each request is checked alone (v1), or against the running total (v2)
captured = 120
refunds_v1, refunds_v2 = [], []

def refund_v1(amount):
    if 0 < amount <= captured:              # compares with the original charge
        refunds_v1.append(amount); return "ok"
    return "refused"

def refund_v2(amount):
    if 0 < amount <= captured - sum(refunds_v2):   # what is left to refund
        refunds_v2.append(amount); return "ok"
    return "refused"

for amt in (100, 100, -50):
    print(amt, refund_v1(amt), refund_v2(amt))
print("refunded v1:", sum(refunds_v1), " v2:", sum(refunds_v2))
```
*Refund checks in Python: v1 compares with the original charge, v2 with the remaining refundable amount.*

```
100 ok ok
100 ok refused
-50 refused refused
refunded v1: 200  v2: 100
```
*Real output. v1 refunds 200 on a 120 charge. Both reject the negative amount.*

> **warn:** v2 is right for requests that arrive one at a time, and still wrong when two refunds arrive at the same instant: both can read "120 left to refund" before either is recorded, and both pay out 100. Every check of the form "read a total, decide, write" is also a race condition. Lessons 5 to 9 make it atomic.

**Limits on how often a function may be used.** WSTG-BUSL-05 tests exactly this: "an eCommerce site may only allow a users apply a discount once per transaction", and asks whether a user can go back to the discount page, apply a second code, or apply the same one again. Its remediation is to enforce the limit where it cannot be bypassed: mark the coupon used "on the database level", or keep "a counter limit per user on the back end or database level".

**Rewards and many accounts.** The OWASP API Security Top 10 (2023) has a whole item for this, **API6 Unrestricted Access to Sensitive Business Flows**. One of its scenarios is a ride-sharing app that gives credit for each friend who joins; an attacker scripts the sign-up flow so every fake friend credits the attacker's wallet. The flaw is not a bug in any one request; it is that a value-dispensing flow has no limit that a script cannot meet.

The cheat sheet's controls for value-dispensing features, all server side:

- **Caps at every layer**: one per action (one bonus per account), one per account (lifetime promo value), one per source (per payment card or device).
- **Stacking rules**: decide explicitly which promotions combine; if the coupon engine stacks by default, "it's probably a bug".
- **Identity signals stronger than an email address** for one-per-person rewards (payment-method fingerprints, verified phone numbers), because email addresses are cheap to create in bulk.
- **Audit trails**: every credit, promo and bonus logged with the triggering user, the target user, IP address and time.
- **Asymmetric cost**: make claiming value slightly harder than ordinary actions (a short wait or a CAPTCHA: Completely Automated Public Turing test to tell Computers and Humans Apart, a challenge meant to tell people from bots), which costs a real user one click and a script a lot.

> **key:** Evaluate every reward rule against the final state of the transaction, at the moment value moves, and record each grant so it cannot be granted again. A rule checked earlier is a rule that can go stale.

**Defender view.** *Prevent*: recompute discounts at payment time; cap refunds by the remaining refundable amount; grant points only on final settlement and reverse them on cancellation; enforce one-per-user rules with a database constraint (lesson 9). *Detect*: orders whose discount no longer matches the rule, refund totals above the captured amount, many accounts sharing a device or payment card, referral chains where referrer and referee look like the same person. *Respond*: void or claw back the value, close the gap, and search for every other account that used it.

**Quiz:** A shop adds loyalty points when an order is placed and never removes them when the order is cancelled. What is the correct fix?
A. Add a CAPTCHA to the cancel button
B. Show the points balance only after delivery
C. Limit each account to five cancellations a month
D. Grant points only when payment settles, and reverse them if the order is cancelled or refunded

*Answer:* D. Grant points only when payment settles, and reverse them if the order is cancelled or refunded. The flaw is granting value before the action is final. Tying the grant to settlement, and reversing it on cancellation, keeps points equal to what was really bought. A cancellation limit only slows the abuse; hiding the balance changes nothing.

**Quiz:** Why does API6 (unrestricted access to sensitive business flows) often survive even when every endpoint has correct authentication and authorization?
A. Because each request is allowed; the harm comes from the volume or automation of a legitimate flow, which no per-request check measures
B. Because API6 bugs are always injection bugs in disguise
C. Because API6 only affects GraphQL APIs
D. Because API keys cannot be rate limited

*Answer:* A. Because each request is allowed; the harm comes from the volume or automation of a legitimate flow, which no per-request check measures. In the referral scenario every sign-up is a valid request by an authenticated client. The damage comes from doing it thousands of times with fake accounts, so the defence has to be designed around the flow (caps, identity signals, anti-automation), not around one request.

## Lesson 4: Workflows as state machines: skipping, repeating and reordering steps

A checkout has steps: fill the cart, pay, confirm, ship. The browser walks the user through them in order. The server, though, receives separate HTTP requests and can be sent any of them at any time, in any order, as many times as the sender likes. PortSwigger's "Insufficient workflow validation" lab shows the cost: the shop's order-confirmation request completes whatever is in the cart without checking that this cart was paid for, so an item added after payment ships unpaid.

MITRE names the weakness **CWE-841 Improper Enforcement of Behavioral Workflow**: the product "does not properly ensure that the actor performs the behaviors in the required sequence or timeframe". The OWASP testing guide's test for it is **WSTG-BUSL-06**, Testing for the Circumvention of Work Flows.

A **workflow** is a sequence of steps that only makes sense in order. A **state machine** is the tool for making that order enforceable: the object (an order, a login, a password reset) is always in exactly one named **state**, and a table lists which **transitions** (action from state to state) are allowed. Anything not in the table is refused.

The idea comes from computing theory, but for a web app it is simple: store the current state on the server, and on every request check that the requested action is allowed from that state. The OWASP cheat sheet's minimal pattern: create a record with the initial state when the workflow starts; each step checks the current state, acts, and moves to the next state; a request that does not match the current state is rejected; terminal actions (submit order, transfer funds) run only from exactly the right state.

**Animation: An order as a state machine, and the requests that break it**
1. The designed path: items are added in cart, payment moves the order to paid, confirmation moves it to confirmed, and only then does it ship.
2. Attack 1, skipping a step: send the confirm request while still in cart. A server that does not check the state ships an unpaid order.
3. Attack 2, changing data after a step: pay for socks, then add a jacket while the order is paid, then confirm. Payment covered the old cart, not the new one.
4. Attack 3, repeating a step: replay confirm, or a one-time step such as claiming a bonus. Completed steps must refuse to run twice.
5. The fix: one transition table on the server. cart to paid on pay, paid to confirmed on confirm; adding items only in cart; everything else gets 409 Conflict.

```
# One order, three endpoints: add item, pay, confirm (ship).
# v1 trusts the UI to call them in order. v2 checks a transition table.
NEXT = {("cart", "pay"): "paid", ("paid", "confirm"): "confirmed"}

def v1(order, action, item=None):
    if action == "add":
        order["items"].append(item)
    elif action == "pay":
        order["paid_for"] = list(order["items"])
        order["state"] = "paid"
    elif action == "confirm":
        order["state"] = "confirmed"
        return "ship " + "+".join(order["items"])
    return "ok"

def v2(order, action, item=None):
    if action == "add":
        if order["state"] != "cart":
            return "409 cart locked"
        order["items"].append(item)
        return "ok"
    nxt = NEXT.get((order["state"], action))
    if nxt is None:
        return f"409 no {action} from {order['state']}"
    if action == "pay":
        order["paid_for"] = list(order["items"])
    order["state"] = nxt
    if action == "confirm":
        return "ship " + "+".join(order["paid_for"])
    return "ok"

script = [("add", "socks"), ("pay", None), ("add", "jacket"), ("confirm", None)]
for handler in (v1, v2):
    order = {"state": "cart", "items": [], "paid_for": []}
    print(handler.__name__, [handler(order, a, i) for a, i in script])
skip = {"state": "cart", "items": ["jacket"], "paid_for": []}
print("v1 skip pay:", v1(dict(skip, items=["jacket"]), "confirm"))
print("v2 skip pay:", v2(skip, "confirm"))
```
*The same four requests against v1 (trusts the order of calls) and v2 (checks a transition table), in Python.*

```
v1 ['ok', 'ok', 'ok', 'ship socks+jacket']
v2 ['ok', 'ok', '409 cart locked', 'ship socks']
v1 skip pay: ship jacket
v2 skip pay: 409 no confirm from cart
```
*Real output. v1 ships a jacket nobody paid for in both scenarios. v2 refuses the late add and the skipped payment, and ships only what was paid for.*

Why v2 works: the state lives in server storage the client cannot write, every action is checked against it, and v2 ships `paid_for` (the cart as it was when payment was taken), not whatever the cart holds later. The cheat sheet's other rules for workflows:

- **Don't use hidden form fields as state**. A hidden `step=3` or a readable cookie is input the client can set to anything.
- **Reject replays of completed steps**, especially one-time ones (applying a sign-up bonus, redeeming a voucher).
- **Expire partial states**. A half-finished verification or transfer left open for weeks is an inconsistency waiting to be found.

**The same bug in logins.** Two-factor authentication (2FA) is a workflow: password, then code, then the account. PortSwigger's "2FA simple bypass" lab logs in with a known password and then simply requests the account page, skipping the code page; the server had already treated the session as logged in. The authentication course covered how multi-factor authentication (MFA) works; this is how it fails when the second step is enforced only by a redirect.

James Kettle, Director of Research at PortSwigger, describes a worse case Kettle found by accident: after login, the application showed a role selection page. It **initialised every session with administrator privileges** and only overwrote them when the browser fetched the role page, so anyone who skipped that page kept super-admin rights. Kettle's lesson: the mistake had been to assume a GET request did not change state.

> **key:** Enforce workflows as explicit state machines on the server. For every request ask: is this action allowed from the state this object is in right now? If the only thing enforcing the order is the user interface, the order is not enforced.

**Defender view.** *Prevent*: server-side state with a transition table; sessions that start with **no** privileges and gain them only after each step completes (fail safe, the access control course's deny by default); terminal actions that re-check everything they depend on. *Detect*: requests for step N with no step N-1 in the same session, confirmations without a matching payment event, 409 responses from the state check. *Respond*: find orders or accounts that reached a final state without the required events, and reverse them.

**Quiz:** A password reset has three steps: request, enter emailed code, set new password. The set-password endpoint only checks that a `reset_user` value exists in the session. What can go wrong?
A. Nothing, because the session is server-side
B. The emailed code can be brute forced faster
C. The code step can be skipped: after step 1, a request straight to step 3 sets the password without the code
D. The new password might be too short

*Answer:* C. The code step can be skipped: after step 1, a request straight to step 3 sets the password without the code. Step 1 put reset_user in the session, so step 3 accepts the request even though step 2 (proving control of the email) never happened. Step 3 must check that the session's reset is in the code-verified state, not just that it exists.

**Quiz:** In Kettle's role-selection case, which design choice would have made the skipped page harmless?
A. Hiding the application links until a role is chosen
B. Starting each session with no privileges and granting the chosen role only when the role request succeeds
C. Redirecting to /role with a 302 instead of a 301
D. Using POST instead of GET for the role page

*Answer:* B. Starting each session with no privileges and granting the chosen role only when the role request succeeds. The bug was a fail-open default: sessions began as admin and were downgraded later. Starting with nothing and adding privileges as each step completes means a skipped step leaves the user with less access, not more.

## Lesson 5: Race conditions from zero: concurrency, the race window and TOCTOU

Emin Gün Sirer, a Cornell computer science professor who works on distributed systems, explained the next bug class with cash machines. Copy your bank card, give the copy to a friend, synchronise watches, and withdraw 100 at two ATMs at the same moment. Both machines read your balance of 1000, both compute 900, both write 900, and both hand out 100. The account says 900; you hold 200 in notes. A real bank's systems prevent this; Sirer's point was that plenty of web applications do not.

That is a **race condition**: the result depends on the timing of two operations that run at the same time, so the program behaves correctly when requests arrive one by one and wrongly when they overlap. MITRE's entry is **CWE-362 Concurrent Execution using Shared Resource with Improper Synchronization**: code that needs "temporary, exclusive access to a shared resource, but a timing window exists in which the shared resource can be modified by another code sequence operating concurrently".

Why requests overlap at all. A web server does not finish one request before starting the next. Depending on the stack it runs many **threads** (parallel lines of execution inside one process), many **processes**, many servers behind a load balancer, or an **event loop** that switches between requests whenever one waits for the database (Node.js, the runtime that runs JavaScript on servers, works this way). Kettle summarises the usual setup: "multiple threads, all reading and writing from a single, shared database". Whatever the mechanism, two requests for the same account can be in progress at once.

The data they touch is the **shared resource**: a balance row, a coupon record, a session. The code between reading it and writing it back is a **critical section**, and it is only safe if it runs as if nobody else exists. CWE-362 calls the two needed properties **exclusivity** (nobody else can modify the resource until the sequence finishes) and **atomicity** (the sequence behaves as one indivisible step).

Most web races have one shape, **check then act**:

1. Read some state (balance is 100, coupon unused).
2. Decide based on it (100 is enough, so allow).
3. Write a change (subtract 100, mark coupon used).

Between steps 1 and 3 the state you checked can change. MITRE's name for this is **CWE-367 Time-of-check Time-of-use (TOCTOU) Race Condition**: the product "checks the state of a resource before using that resource, but the resource's state can change between the check and the use in a way that invalidates the results of the check". The acronym is read as "time of check to time of use" (also written TOCTTOU). The stretch of time in which a second request can slip in is the **race window**; In James Kettle's research (introduced in lesson 4) such windows last "often around 1ms" ([Smashing the state machine](https://portswigger.net/research/smashing-the-state-machine)): a thousandth of a second, for example between two queries to the database.

```
import threading, time

balance = 100            # shared state: one gift card worth 100
paid_out = 0
lock = threading.Lock()

def withdraw_unsafe(amount):
    global balance, paid_out
    if balance >= amount:            # time of check
        time.sleep(0.01)             # stand-in for a database round trip
        balance -= amount            # time of use
        paid_out += amount

def withdraw_safe(amount):
    global balance, paid_out
    with lock:                       # check and act as one step
        if balance >= amount:
            time.sleep(0.01)
            balance -= amount
            paid_out += amount

for fn in (withdraw_unsafe, withdraw_safe):
    balance, paid_out = 100, 0
    threads = [threading.Thread(target=fn, args=(100,)) for _ in range(5)]
    for t in threads: t.start()
    for t in threads: t.join()
    print(f"{fn.__name__}: paid out {paid_out}, balance {balance}")
```
*Five threads withdraw 100 from a shared balance of 100. The sleep stands in for a database round trip and widens the window so the demo is repeatable.*

**Predict:** Five withdrawals of 100 start at the same moment against a balance of 100. How many succeed in withdraw_unsafe, and what is the final balance?

*Answer:* All five succeed: **paid out 500, balance -400**. With the lock, exactly one succeeds: **paid out 100, balance 0** (real output, the same on every run).

Each unsafe thread checked `balance >= amount` while the balance was still 100, then slept, then subtracted. By the time the first subtraction happened, all five had already passed the check. The lock makes check and subtract one step: the second thread cannot even read the balance until the first has finished writing.

**Animation: Two requests, one balance of 100: where the window is**
1. Request A checks the balance (100, enough) and starts its database round trip. The race window opens: A has decided but not yet written.
2. Request B arrives inside the window. It also reads 100 and passes the same check. Both have now decided to pay.
3. A writes: balance 0. Too late to matter, because B's decision was based on the old value.
4. B writes: balance -100, and 200 has been paid from 100. With a lock, B would have waited at its check until A finished, then read 0 and refused.

Two variants of the damage, depending on how the write is done:

- If each request writes `balance = balance - 100`, the balance goes **negative**, as here. At least the books show something is wrong.
- If each request writes the value it computed earlier (`balance = 0`), the later write overwrites the earlier one. This is a **lost update**: the balance reads a plausible 0 while 500 has been paid out, and nothing looks wrong until someone reconciles the payouts. Lesson 9 runs both against a real database.

The `time.sleep(0.01)` makes the window 10 ms so the demo is repeatable. Real windows are often around 1 ms, which sounds safe and is not (lesson 11). TOCTOU also exists in file systems (a file is checked, then swapped before it is opened); the separate course "OS security, privilege and isolation" covers that side. This course stays with web applications and databases.

> **key:** Check-then-act on shared state is only safe if the check and the act happen as one atomic step. Making it "fast" shrinks the window; it does not close it.

**Defender view.** *Prevent*: find every check-then-act on shared state (balances, counters, one-time flags, sessions) and make it atomic where the state lives. *Detect*: invariants that should never break but do (a negative balance, a one-time action recorded twice) are the clearest signal that a race happened. *Respond*: treat a broken invariant as an incident, not a data glitch: find the requests that overlapped and fix the code path, not just the row.

> **warn:** A lock inside one process (threading.Lock here) protects only threads in that process. A web app with several worker processes or servers needs the lock where the state lives, usually in the database (lesson 9).

**Quiz:** Which code shape is a TOCTOU race in a web application?
A. Reading a product description and rendering it
B. Hashing a password with bcrypt before storing it
C. Reading whether a gift card is unredeemed, then in a later statement marking it redeemed and crediting the user
D. Sending a confirmation email after an order has been committed

*Answer:* C. Reading whether a gift card is unredeemed, then in a later statement marking it redeemed and crediting the user. The gift card code checks a state (unredeemed) and later acts on it (mark and credit) in separate steps, so two requests can both pass the check. Reading for display and hashing do not decide anything; sending an email after a commit acts on state that is already final.

**Quiz:** In the lost-update variant, five withdrawals of 100 succeed and the final balance reads 0. Why is this worse than ending at -400?
A. The balance looks valid, so nothing flags the 400 paid out without funds until payouts are reconciled
B. It is not worse, both lose the same amount
C. Because 0 cannot be stored in the database
D. Because the user can withdraw again

*Answer:* A. The balance looks valid, so nothing flags the 400 paid out without funds until payouts are reconciled. With -400, an obvious invariant (balance never negative) is visibly broken. With 0, the account looks normal and the loss hides in the difference between recorded payouts and the balance, which only reconciliation finds.

## Lesson 6: Limit overrun: one coupon, one balance, many parallel requests

The most common web race is the **limit overrun**: a rule says "at most N", and parallel requests get past it. Kettle's paper ([Smashing the state machine](https://portswigger.net/research/smashing-the-state-machine)) gives the classic example: two threads "simultaneously query a database and confirm that the TOP10 discount code hasn't been applied to the cart, then both attempt to apply the discount". Spelled out, the server:

1. checks that this code has not been applied yet,
2. applies the discount to the order total,
3. records in the database that the code has been used.

Send the request twice in a row and the second one stops at step 1. Send it twice at almost the same instant and both pass step 1 before either reaches step 3. Kettle calls the moment between steps 1 and 3 a **sub-state**: "a short-lived state that an application transitions through while processing a single request, and exits before the request completes", here "code checked but not yet recorded".

The same shape, from the list of typical targets in Kettle's paper:

- redeeming a gift card more than once,
- applying one discount code repeatedly,
- rating a product many times,
- withdrawing or transferring more money than the balance,
- reusing one CAPTCHA solution,
- getting around an anti-brute-force **rate limit** (the limit's own counter is a check-then-act).

Node.js shows the problem even without threads. Node runs your JavaScript on one thread, but every `await` hands control back to the event loop, which then runs other requests' code until the awaited database call returns. Kettle notes that single-threaded systems like Node are "slightly less exposed, but can still end up vulnerable". Here the fake database takes 5 ms per call, like a network round trip.

```
// A fake async database: every call takes 5 ms, like a network round trip.
const wait = (ms) => new Promise((r) => setTimeout(r, ms))
const db = { used: new Set(), cartTotal: 100 }
const query = async (fn) => { await wait(5); return fn() }

// Vulnerable: check, then (after an await) act
async function applyCoupon(userId, code) {
  const alreadyUsed = await query(() => db.used.has(`${userId}:${code}`))
  if (alreadyUsed) return 'already used'
  await query(() => { db.cartTotal -= 10 })        // 10 off
  await query(() => db.used.add(`${userId}:${code}`))
  return 'applied'
}

const results = await Promise.all(
  Array.from({ length: 5 }, () => applyCoupon(7, 'TEN-OFF')))
console.log(results.join(', '))
console.log('cart total:', db.cartTotal)
```
*A one-time coupon in Node.js with a check, then an await, then the update. Promise.all starts five calls at once and waits for all of them. Save as an .mjs file (an ES module), since it uses await at the top level.*

```
applied, applied, applied, applied, applied
cart total: 50
```
*Real output (node 22). Five redemptions of a one-time 10-off coupon: the cart drops from 100 to 50.*

**Animation: Five coupon requests, one event loop, one database**
1. Five POST /coupon requests arrive together. Each handler starts and immediately awaits the database: has user 7 used TEN-OFF?
2. The database answers all five reads before any write happens: not used, not used, not used...
3. Each handler, resuming in turn, subtracts 10 and records the redemption. The record arrives too late to stop anyone.
4. Five success responses. Sent one after another, the same requests give one success and four 'already used'.

The first fix to try in Node is to **claim before awaiting**: check and mark in the same synchronous step, then do the slow work. Because no other JavaScript runs between two lines that have no `await` between them, five parallel requests now give one success.

```
const wait = (ms) => new Promise((r) => setTimeout(r, ms))
const db = { used: new Set(), cartTotal: 100 }
const query = async (fn) => { await wait(5); return fn() }

// Sequential baseline: the same five requests, one after another
async function applyCoupon(userId, code) {
  const alreadyUsed = await query(() => db.used.has(`${userId}:${code}`))
  if (alreadyUsed) return 'already used'
  await query(() => { db.cartTotal -= 10 })
  await query(() => db.used.add(`${userId}:${code}`))
  return 'applied'
}
const seq = []
for (let i = 0; i < 5; i++) seq.push(await applyCoupon(7, 'TEN-OFF'))
console.log('sequential:', seq.join(', '), '| total', db.cartTotal)

// Claim first, with no await between check and claim
db.used.clear(); db.cartTotal = 100
async function applyCouponClaimFirst(userId, code) {
  const k = `${userId}:${code}`
  if (db.used.has(k)) return 'already used'
  db.used.add(k)                       // same tick as the check
  await query(() => { db.cartTotal -= 10 })
  return 'applied'
}
const par = await Promise.all(
  Array.from({ length: 5 }, () => applyCouponClaimFirst(7, 'TEN-OFF')))
console.log('parallel, claim first:', par.join(', '), '| total', db.cartTotal)
```
*The sequential baseline, then the claim-first version run in parallel.*

```
sequential: applied, already used, already used, already used, already used | total 90
parallel, claim first: applied, already used, already used, already used, already used | total 90
```
*Real output. Claim-first gives the right answer in parallel, inside one Node process.*

> **warn:** Claim-first works only because the Set lives in this one process. Run two Node processes, or two servers, or keep the state in a real database, and the check and the claim are separate network calls again. The durable fix puts the claim where the state is: a unique constraint or a conditional update in the database (lesson 9).

Two things that do **not** fix a limit overrun, both named by Egor Homakov, a security researcher, in the write-up of the next lesson's case: "limiting number of requests per IP/account/action" and "making a random delay". A rate limit counts requests; if 20 arrive in the same millisecond, they can all be counted before any is refused, and the counter itself is a check-then-act. A random delay just moves the window. Homakov's own conclusion was that "the only right way" is a pessimistic lock, which lesson 9 shows alongside the other database tools.

**Defender view.** *Prevent*: make every limit an atomic operation on the shared state (lesson 9), and give one-time actions a uniqueness rule the database enforces. *Detect*: a one-time action that succeeded more than once for the same user and object; several identical requests from one user within a few milliseconds; a response mix of successes and "already used" for the same code in the same instant. *Respond*: reverse the duplicate grants, then fix and re-test the endpoint with parallel requests, not sequential ones.

**Quiz:** A team protects a gift-card redemption endpoint with a rate limit of 5 requests per second per account. Does this stop a limit-overrun race?
A. Yes, five requests are too few to race
B. Yes, rate limits make requests sequential
C. No, because rate limits only apply to login endpoints
D. No: up to five redemptions can still land in the same window, and the rate-limit counter can itself be overrun by simultaneous requests

*Answer:* D. No: up to five redemptions can still land in the same window, and the rate-limit counter can itself be overrun by simultaneous requests. Two requests are enough for a race, and a rate limit decides how many requests are processed, not whether the check and the redemption are atomic. Kettle's paper even lists anti-brute-force rate limits as a limit-overrun target.

**Quiz:** Why did the claim-first Node version give the right result with five parallel requests?
A. Because Promise.all runs promises one at a time
B. Because the check and the claim run with no await between them, so no other request's code can run in between, in this single process
C. Because Sets are thread-safe in every language
D. Because the fake database became faster

*Answer:* B. Because the check and the claim run with no await between them, so no other request's code can run in between, in this single process. Node only switches to other requests' code at an await. Putting the check and the claim in one synchronous step makes them atomic inside one process. That guarantee disappears as soon as the state lives in a database shared by several processes.

## Lesson 7: Case: Starbucks gift cards and two browser sessions (2015)

On 21 May 2015 Egor Homakov, a security researcher writing on the blog of the security firm Sakurity, published "Hacking Starbucks for unlimited coffee". Starbucks.com let customers register gift cards to an account, check balances and **move money between their own cards**. Homakov bought three cards worth 5 dollars each to test it.

The transfer was a two-step workflow. The first request, `POST /step1?amount=...&from=wallet1&to=wallet2`, saved the transfer details in the user's **session** (the server-side record tied to the session cookie, from the web security model course). The second request, `POST /step2?confirm`, performed the transfer and cleared the session. So a second confirmation in the same session failed: the details were gone.

That session-clearing step looks like protection against doing the transfer twice. It is not, because the balance does not live in the session. Homakov's bypass was to use **the same account from two browsers**, which means two different session cookies:

1. In session 1, prepare a transfer from card 1 to card 2.
2. In session 2, prepare the same transfer.
3. Send both confirmations at the same moment.

Each session's confirmation saw a valid prepared transfer and a card balance that covered it. The first five attempts failed; the sixth produced **two transfers of 5 dollars from a card holding 5 dollars**. The three cards, worth 15 in total, were now worth 20.

**Animation: Two sessions, one card balance**
1. Session 1 prepares a transfer of 5 from card 1 to card 2. The details go into session 1's server-side record.
2. Session 2, the same account in another browser, prepares the same transfer. Its own session record is separate, so nothing conflicts yet.
3. Both confirmations are sent at once. Each handler reads card 1's balance (5), finds it sufficient, and moves on before the other has debited.
4. Both transfers are written. Card 2 gains 10 from a card that held 5. Clearing each session afterwards protected nothing, because the shared balance was never locked.

Homakov then proved the credit was real: at a Starbucks on Market Street they spent 16.70 dollars (on a sandwich, by their account) with cards that had held only 15 dollars before the race, then deposited 10 dollars from a credit card so that, as they put it, the US justice system would not jail them over 1.70. The disclosure was harder than the bug. An email to Starbucks' information security address on **23 March** was answered only on **29 April**; after "trying really hard to find anyone who cares", the bug was fixed in about ten days. Homakov also writes that a Starbucks employee called mentioning "fraud" and "malicious actions" rather than thanks.

Their estimate of the impact: silently generating credit on cards bought around the world and selling it at a discount "would easily make me a couple of millions of dollars", which they call a guess that depended on whether Starbucks tracked gift card balances.

**What went wrong, in this course's terms.**

- The transfer was a **check-then-act** on card 1's balance with no lock: a limit overrun (lesson 6).
- The defence used the **wrong storage layer**. Clearing the session stops a second confirmation *in that session*, but the resource being spent is the card balance, which is shared by every session of the account. Kettle's defence list says it directly: "Don't attempt to use one data storage layer to secure another. For example, sessions aren't suitable for preventing limit-overrun attacks on databases."
- The state machine (prepare, then confirm) was enforced per session, while the invariant (card balance never below zero) was about the card.

Homakov's recommended fix was a **pessimistic lock**: lock card 1's row while checking and debiting it (`SELECT ... FOR UPDATE`, lesson 9), so a second confirmation waits, then sees 0 and refuses.

> **key:** Protect the resource being spent, not the path to it. A one-time flag in the session, a disabled button or a cleared form all guard one route to the balance; a lock or atomic update on the balance itself guards every route.

> **tip:** The legal line from the security basics course applies even to small sums. Homakov tested only their own cards and paid the difference back, and still got a call about fraud. Test only systems you own or have written permission to test, and prefer companies with a published disclosure policy.

**Defender view.** *Prevent*: debit and credit in one database transaction with the source row locked or a conditional debit (`WHERE balance >= amount`); a constraint that balances cannot go negative; idempotent confirmation so a replay does nothing. *Detect*: two confirmations for the same source card within milliseconds from different sessions of one account; card balances that do not equal the sum of their ledger entries (lesson 14). *Respond*: freeze the cards involved, reverse the excess transfers, and publish a security contact so the next researcher does not need five weeks to find you.

**Quiz:** Starbucks cleared the session after each confirmed transfer. Why did that not stop Homakov's race?
A. Because the session cookie was not marked HttpOnly
B. Because the race used two different sessions of the same account, and the balance being spent is shared across sessions
C. Because the confirmation used GET instead of POST
D. Because gift card numbers were guessable

*Answer:* B. Because the race used two different sessions of the same account, and the balance being spent is shared across sessions. Clearing session 1 only affects session 1. The card balance lives in the database and is reachable from every session of the account, so two sessions can each run one confirmation at the same moment. The control protected the path, not the resource.

**Quiz:** Which change would have fixed the Starbucks transfer most directly?
A. Requiring a CAPTCHA on step 1
B. Adding a random delay before step 2
C. Limiting each account to one browser
D. Debiting card 1 with a conditional or locked update in the same transaction as the credit, so a second transfer sees the new balance

*Answer:* D. Debiting card 1 with a conditional or locked update in the same transaction as the credit, so a second transfer sees the new balance. The bug is an unlocked check of a shared balance. A locked or conditional debit makes check and act one step, whatever path the requests take. CAPTCHAs and delays only change timing, and limiting browsers is neither enforceable nor relevant to a second session.

## Lesson 8: Case: Flexcoin and Poloniex, the bitcoin banks that raced (2014)

Flexcoin called itself "the bitcoin bank": customers kept bitcoin in accounts, could move it to other Flexcoin users, and could withdraw it to the bitcoin network. Two terms matter here:

- A **hot wallet** holds coins whose keys sit on an internet-connected server, so withdrawals can be paid automatically.
- **Cold storage** keeps coins on devices not connected to the internet, as The Guardian described it, so no web request can reach them.

On **3 March 2014** Flexcoin's home page announced it was shutting down: "On March 2nd 2014 Flexcoin was attacked and robbed of all coins in the hot wallet." The attacker took **896 BTC** (BTC is the usual abbreviation for bitcoin as a unit); The Guardian valued them at about GBP 365,000. "As Flexcoin does not have the resources, assets, or otherwise to come back from this loss, we are closing our doors immediately." Only users who had asked for cold storage (paying a 0.5% fee, per The Guardian) were promised their coins back.

On **4 March** Flexcoin added how it happened. The attacker logged in under a newly created username and deposited coins to it, then waited for 6 **confirmations** (bitcoin.org: a transaction gets a confirmation when it is included in a block and one more for each later block; more confirmations make reversal unlikely). Then:

"The attacker then successfully exploited a flaw in the code which allows transfers between flexcoin users. By sending thousands of simultaneous requests, the attacker was able to 'move' coins from one user account to another until the sending account was overdrawn, before balances were updated."

"This was then repeated through multiple accounts, snowballing the amount, until the attacker withdrew the coins."

That is lesson 6's limit overrun on an internal transfer: each request checked the sender's balance before any of the parallel debits landed. The internal transfer looked harmless because no coins left Flexcoin; but internal balances are what the withdrawal system pays out against, so inflating them inflated what could be withdrawn from the hot wallet.

**Animation: Snowballing, in a toy model (not Flexcoin's real figures)**
1. Simplified model: the attacker starts with 1 coin, and in each round 4 parallel transfers of the full balance succeed before any debit lands.
2. Round 1: four transfers of 1 coin each reach a second account. It now holds 4; the first account is overdrawn to -3.
3. Round 2: the 4 coins are raced onward in the same way. The next account holds 16.
4. Rounds 3 and 4: 64, then 256. Growth is multiplied by the number of parallel successes each round, until the total is withdrawn from the hot wallet.

**Poloniex, the same week.** The Guardian reported that on the day Flexcoin explained its loss, Poloniex, a bitcoin exchange, admitted that **12.3% of its reserves** had been stolen, and that it would run as a fractional reserve (holding less than it owed customers) until it repaid the loss. Sirer, in an April 2014 post on the blog Hacking, Distributed, said Poloniex "suffered from the exact same bug", and that unlike Flexcoin it stayed in business.

Sirer's diagnosis went beyond one bug. Sirer argued the attackers "did not do anything they were not allowed to do": authentication (the exchanges used two-factor login) and authorization were fine, and "the hackers simply got it to do what it was programmed to do, a lot faster than normal". The post blamed what it called first-generation NoSQL data stores (non-relational databases), naming MongoDB, for not giving the code the transactions and atomic operations it needed, and said typical security audits "may not uncover these flaws". Treat the database part as Sirer's analysis; Flexcoin's statement names the flaw but not the database, and the conditional write of lesson 9 fixes it in any database.

**Animation: Flexcoin and Poloniex, March 2014**
1. 2 March: the attack. Thousands of simultaneous internal transfers, then a withdrawal of 896 BTC from the hot wallet.
2. 3 March: Flexcoin posts that it was robbed of all coins in the hot wallet and closes immediately. Cold storage coins are safe.
3. 4 March: Flexcoin explains the race in internal transfers. The Guardian reports the same day that Poloniex lost 12.3% of its reserves.
4. Afterwards: Poloniex keeps operating on a fractional reserve; Flexcoin stays closed. Sirer's April 2014 post links both to the same class of bug.

> **key:** Internal balances are money. A transfer between two users of the same service can drain the service if the debit is not atomic, because every later withdrawal trusts those balances.

**Lessons for defenders.**

- **Atomic debits**: the check and the debit in one statement or one locked transaction (lesson 9), plus a constraint that a balance cannot go below zero, so a missed race fails loudly instead of overdrawing.
- **Limit the blast radius**: keep most funds in cold storage and only what daily withdrawals need in the hot wallet. Flexcoin's cold storage was the only part that survived.
- **Reconcile**: compare the sum of customer balances with the coins actually held, and each balance with the sum of its ledger entries, often enough to catch a gap before withdrawal (lesson 14).
- **Slow down new money**: new accounts, fresh deposits and sudden chains of internal transfers followed by a withdrawal deserve delays or review before coins leave.

*Detect*: thousands of transfer requests from one account within seconds, any negative balance, ledger and balance disagreeing. *Respond*: halt withdrawals first (the step that turns an internal error into a real loss), then reconcile and reverse.

**Quiz:** Flexcoin's flaw was in transfers between its own users. Why did that let the attacker take coins from the hot wallet?
A. Because internal transfers sent coins on the bitcoin network
B. Because the hot wallet keys were stored in user accounts
C. Because withdrawals pay out against internal balances, so inflated balances became real withdrawals
D. Because cold storage was empty

*Answer:* C. Because withdrawals pay out against internal balances, so inflated balances became real withdrawals. Internal transfers only change numbers in Flexcoin's database, but those numbers decide how much each user may withdraw. Overdrawing the sender while crediting the receiver created balances backed by nothing, which the withdrawal system then paid out of the hot wallet.

**Quiz:** Sirer argued the Flexcoin attackers "did not do anything they were not allowed to do". What does that imply for testing?
A. A test must send the allowed requests concurrently and check the invariant (no overdraft); per-request permission checks cannot see this bug
B. Authorization tests alone would have found the bug
C. Only code review can find race conditions
D. Two-factor authentication prevents race conditions

*Answer:* A. A test must send the allowed requests concurrently and check the invariant (no overdraft); per-request permission checks cannot see this bug. Each transfer was permitted for that user, so any test that checks one request at a time passes. The bug only appears when the same allowed request runs many times at once, which is what a concurrency test does (lesson 13).

## Lesson 9: Fixing races in the database: atomic updates, locks, constraints

Every case so far kept its shared state in a database, so that is where the fix belongs. This lesson runs the withdrawal race against PostgreSQL 17 (a widely used open-source relational database) with five connections released at the same instant, then fixes it four ways.

First, a term. A **transaction** is a group of statements the database treats as one unit. PostgreSQL's glossary lists the **ACID** properties (Atomicity, Consistency, Isolation, and Durability) that transactions aim for; **atomicity** means "either all its operations complete as a single unit or none do". The trap is that atomicity is about failure, not about other users: at PostgreSQL's default **isolation level**, Read Committed, each statement "sees a snapshot of the database as of the instant the query begins to run". A `SELECT` followed later by an `UPDATE`, even inside one transaction, leaves a window in which another transaction can read the same old value. Homakov listed "using DB transactions in a wrong way" among the false fixes for exactly this reason.

```
import threading, psycopg
DSN = "host=127.0.0.1 port=55439 user=postgres dbname=postgres"

def reset():
    with psycopg.connect(DSN, autocommit=True) as c:
        c.execute("DROP TABLE IF EXISTS accounts, redemptions")
        c.execute("CREATE TABLE accounts (id int PRIMARY KEY, balance int NOT NULL)")
        c.execute("INSERT INTO accounts VALUES (1, 100)")
        c.execute("CREATE TABLE redemptions (user_id int, code text, UNIQUE (user_id, code))")

def race(fn, n=5):
    """Run fn on n separate connections, released at the same instant."""
    reset()
    conns = [psycopg.connect(DSN, autocommit=True) for _ in range(n)]
    gate, out = threading.Barrier(n), [None] * n
    def run(i):
        gate.wait()
        out[i] = fn(conns[i])
    ts = [threading.Thread(target=run, args=(i,)) for i in range(n)]
    for t in ts: t.start()
    for t in ts: t.join()
    with psycopg.connect(DSN) as c:
        bal = c.execute("SELECT balance FROM accounts").fetchone()[0]
    print(f"{fn.__name__:22} {sorted(out)} balance={bal}")
```
*The test harness, saved as common.py (psycopg is the PostgreSQL driver for Python): a fresh table holding one account with balance 100, and five connections released together by a barrier.*

```
import time
from common import race

def read_then_debit(conn):              # check in the app, debit later
    with conn.transaction():
        (bal,) = conn.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()
        if bal < 100:
            return "refused"
        time.sleep(0.05)                # the race window, widened for the demo
        conn.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
        return "paid"

def read_then_overwrite(conn):          # same, but writes the value it computed
    with conn.transaction():
        (bal,) = conn.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()
        if bal < 100:
            return "refused"
        time.sleep(0.05)
        conn.execute("UPDATE accounts SET balance = %s WHERE id = 1", (bal - 100,))
        return "paid"

if __name__ == "__main__":
    race(read_then_debit)
    race(read_then_overwrite)
```
*Two vulnerable withdrawals (vuln.py): the check happens in Python, the write in a later statement.*

```
read_then_debit        ['paid', 'paid', 'paid', 'paid', 'paid'] balance=-400
read_then_overwrite    ['paid', 'paid', 'paid', 'paid', 'paid'] balance=0
```
*Real output (PostgreSQL 17.11). Both pay five times; the second hides it as a lost update.*

Both versions open a transaction, and both fail. Every connection reads 100 before any write, so all five pass the Python `if`. `read_then_debit` then subtracts 100 five times (balance -400). `read_then_overwrite` writes the value it computed (0) five times, so the books balance at 0 while 500 has been paid: the lost update from lesson 5, now in a real database.

```
import time
from common import race

def conditional_update(conn):           # one statement: check and act together
    cur = conn.execute("""UPDATE accounts SET balance = balance - 100
                          WHERE id = 1 AND balance >= 100""")
    return "paid" if cur.rowcount == 1 else "refused"

def for_update(conn):                   # lock the row, then check and act
    with conn.transaction():
        (bal,) = conn.execute(
            "SELECT balance FROM accounts WHERE id = 1 FOR UPDATE").fetchone()
        if bal < 100:
            return "refused"
        time.sleep(0.05)
        conn.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
        return "paid"

if __name__ == "__main__":
    race(conditional_update)
    race(for_update)
```
*Fix 1, a conditional UPDATE; fix 2, SELECT ... FOR UPDATE (fix_a.py).*

```
conditional_update     ['paid', 'refused', 'refused', 'refused', 'refused'] balance=0
for_update             ['paid', 'refused', 'refused', 'refused', 'refused'] balance=0
```
*Real output. Exactly one withdrawal in both.*

**Fix 1, the conditional update**, moves the check into the write: `UPDATE ... WHERE id = 1 AND balance >= 100`. PostgreSQL's documentation explains why this is safe at Read Committed: a second updater that finds the row being changed "will wait for the first updating transaction to commit or roll back", then "the search condition of the command (the WHERE clause) is re-evaluated to see if the updated version of the row still matches". After the first debit the balance is 0, so the condition fails and the row count is 0. The application must check that count.

**Fix 2, the row lock**: `SELECT ... FOR UPDATE` "causes the rows retrieved by the SELECT statement to be locked as though for update", so other transactions that try to lock or update them "will be blocked until the current transaction ends", then see the new value. This is the **pessimistic lock** Homakov recommended: pessimistic because it assumes a conflict and blocks first. Use it when the decision needs logic that one UPDATE cannot express.

**Animation: SELECT ... FOR UPDATE: the second transaction waits, then sees 0**
1. T1 locks the account row with SELECT ... FOR UPDATE and reads 100. It now holds the row until it commits.
2. T2 asks for the same lock and is blocked. Unlike the vulnerable version, it has not read anything yet, so it cannot decide on a stale value.
3. T1 debits and commits. The lock is released and the row now holds 0.
4. T2 gets the lock, reads the committed 0, fails the check and refuses. One payout, balance 0, which is what the real run printed.

```
import time
from psycopg import errors
from common import race

def unique_redeem(conn):                # the constraint is the check
    try:
        conn.execute("INSERT INTO redemptions VALUES (7, 'TEN-OFF')")
        return "applied"
    except errors.UniqueViolation:
        return "duplicate"

def serializable(conn):                 # the database detects the conflict
    try:
        with conn.transaction():
            conn.execute("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")
            (bal,) = conn.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()
            if bal < 100:
                return "refused"
            time.sleep(0.05)
            conn.execute("UPDATE accounts SET balance = %s WHERE id = 1", (bal - 100,))
            return "paid"
    except errors.SerializationFailure:  # SQLSTATE 40001: retry from the start
        return "retry"

if __name__ == "__main__":
    race(unique_redeem)
    race(serializable)
```
*Fix 3, a UNIQUE constraint for one-per-user actions; fix 4, SERIALIZABLE isolation.*

```
unique_redeem          ['applied', 'duplicate', 'duplicate', 'duplicate', 'duplicate'] balance=100
serializable           ['paid', 'retry', 'retry', 'retry', 'retry'] balance=0
```
*Real output. The balance stays 100 in the first run because redeeming does not touch it.*

**Fix 3, a uniqueness constraint**, turns "has this user redeemed this code?" into a rule the database enforces on insert: `UNIQUE (user_id, code)`. Only one of five parallel inserts can create the row; the others fail with a unique violation, which the app reports as already used. Grant the discount only after the insert succeeds.

**Fix 4, SERIALIZABLE isolation**, keeps the vulnerable code shape but asks the database to make concurrent transactions behave as if they ran one at a time. PostgreSQL does this by aborting the losers with a serialization failure, SQLSTATE (the standard SQL error code) `40001`. Its documentation is explicit that applications "must be prepared to retry transactions due to serialization failures" and should "retry the whole transaction from the beginning". Here a retry would read 0 and refuse.

```
import psycopg
from psycopg import errors
import common
from vuln import read_then_debit

def reset_with_check():                 # same tables, plus a CHECK constraint
    with psycopg.connect(common.DSN, autocommit=True) as c:
        c.execute("DROP TABLE IF EXISTS accounts, redemptions")
        c.execute("""CREATE TABLE accounts (id int PRIMARY KEY,
                     balance int NOT NULL CHECK (balance >= 0))""")
        c.execute("INSERT INTO accounts VALUES (1, 100)")
common.reset = reset_with_check

def debit_with_check(conn):
    try:
        return read_then_debit(conn)
    except errors.CheckViolation:
        return "rejected"

if __name__ == "__main__":
    common.race(debit_with_check)
```
*Defence in depth: the vulnerable read_then_debit again, now with CHECK (balance >= 0) on the column.*

```
debit_with_check       ['paid', 'rejected', 'rejected', 'rejected', 'rejected'] balance=0
```
*Real output. The vulnerable code still races, but the database refuses every debit that would go below zero.*

The OWASP cheat sheet's pattern table, plus what this lesson ran:

- Read-modify-write on one row: `SELECT ... FOR UPDATE` then `UPDATE`, in one transaction.
- Conditional decrement: `UPDATE ... WHERE value >= amount` and check the affected row count.
- One-per-user bonus: a unique constraint on (user_id, bonus_type).
- Consistency across several rows: a serializable transaction with retry logic.
- Whole-row edit without a lock: **optimistic locking**, `UPDATE ... SET version = version + 1 WHERE id = 1 AND version = <version read>`; 0 rows means someone else won, so re-read and retry. Many ORMs offer it as a version column.

Kettle's defence list adds the design rules: make sensitive state changes atomic "by using the datastore's concurrency features", use integrity features like uniqueness constraints as defence in depth, never use one storage layer (the session) to secure another (the database), and remember that an ORM (object-relational mapper, a library that maps database rows to objects) that hides transactions takes on full responsibility for them.

> **key:** Put the check inside the write, or lock before you read, or let a constraint say no. Then make the database refuse the bad end state too (CHECK, UNIQUE), so a race you missed fails loudly instead of paying out.

> **warn:** "It is in a transaction" is not a race fix by itself. At Read Committed, a SELECT then an UPDATE in one transaction still race. You need a lock, a conditional write, a constraint, or SERIALIZABLE with retries.

**Defender view.** *Prevent*: one of the four patterns on every check-then-act that guards value or access, plus CHECK and UNIQUE constraints as backstops. *Detect*: constraint violations and serialization failures in the database log are a useful signal: a burst of unique violations on the redemptions table means someone is racing the coupon. *Respond*: if an endpoint has been raced, query for rows that break the invariant (duplicate grants, negative or mismatched balances, lesson 14) before and after the fix.

**Quiz:** Which statement correctly stops five parallel withdrawals of 100 from a balance of 100 at PostgreSQL's default isolation level?
A. SELECT balance in one statement, check it in Python, then UPDATE balance = balance - 100, all in one transaction
B. UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100, then check the affected row count
C. UPDATE accounts SET balance = :computed_value WHERE id = 1, with the value computed in Python
D. Running the SELECT twice to make sure the balance is still 100

*Answer:* B. UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100, then check the affected row count. The conditional UPDATE re-evaluates its WHERE clause after waiting for a concurrent updater, so only one debit matches. Checking in Python and then debiting is the vulnerable read_then_debit; writing a value computed in Python is the lost update; reading twice does not close the window.

**Quiz:** An app uses SERIALIZABLE isolation and logs SQLSTATE 40001 errors but returns them to users as "transfer failed". What is missing?
A. Nothing, a failed transfer is the safe outcome
B. A switch back to Read Committed
C. A retry of the whole transaction from the beginning, as PostgreSQL's documentation requires
D. A FOR UPDATE on every SELECT

*Answer:* C. A retry of the whole transaction from the beginning, as PostgreSQL's documentation requires. Serialization failures are expected under SERIALIZABLE; the database aborted one transaction to keep the result consistent. Retrying the whole transaction gives honest users their transfer (and a racing duplicate a correct refusal). Returning the error is safe but makes ordinary concurrent use fail.

## Lesson 10: Idempotency keys: safe retries, and what they do not stop

Not every duplicate request is an attack. A user double-clicks Pay; a phone loses signal after sending a request and the app sends it again; a background job times out and is retried. The IETF (Internet Engineering Task Force, which writes internet standards) draft on idempotency keys describes the problem: after a timed-out POST "the client is left uncertain about the status of the resource" and "does not know if it can safely retry the request".

**Idempotent** comes from Latin *idem*, "same", plus *potent*, "having power": having the same effect however many times it is applied, a term [Wiktionary](https://en.wiktionary.org/wiki/idempotent) traces to Benjamin Peirce, a mathematician, in 1870. HTTP's definition, in the standard RFC 9110 (RFC: Request for Comments, the IETF's numbered series): a method is idempotent "if the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request". PUT, DELETE and the safe methods (GET, HEAD, OPTIONS and TRACE) are; POST and PATCH are not. A payment is usually a POST.

An **idempotency key** makes one POST safe to repeat. The client generates a unique value per intended operation (the draft recommends a UUID, a universally unique identifier, usually random) and sends it in an `Idempotency-Key` header. The server remembers each key and what happened:

- **First time** it sees the key: do the work, store the result with the key.
- **Retry after completion**: do not repeat the work; return the stored result.
- **Retry while the first is still running**: reply **409 Conflict** (the draft's choice).
- **Same key, different request body**: reply **422 Unprocessable Content**, because the key is being misused.

Stripe, the payments company, documents the same contract for its v1 API: "all POST requests accept idempotency keys", keys are "up to 255 characters long", it "compares incoming parameters to those of the original request and errors if they're not the same", and stored keys may be pruned once at least 24 hours old, after which a reused key counts as new. The header is still an Internet-Draft, not an RFC.

**Animation: One payment, a double click and a late retry**
1. The browser sends POST /charge with Idempotency-Key k-1. The server inserts (user 7, k-1) into its key table: the insert succeeds, so this request owns the key.
2. A double click sends the same request again while the first is still charging. Its insert hits the primary key, the stored status is 'started', so it gets 409.
3. The first request finishes: one charge row is written, the key is marked done with its response, and the client gets 201.
4. Later the app retries after a timeout. The key is done and the body hash matches, so the stored response is replayed. Still one charge.

```
import hashlib, json, time

def charge(conn, user_id, key, body):
    h = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
    # 1. Claim the key. The primary key (user_id, key) lets only one insert win.
    won = conn.execute("""INSERT INTO idem_keys VALUES (%s, %s, %s, 'started', NULL)
                          ON CONFLICT DO NOTHING RETURNING key""",
                       (user_id, key, h)).fetchone()
    if won is None:                           # 2. Seen before: compare and reply
        old_h, status, resp = conn.execute(
            "SELECT body_hash, status, response FROM idem_keys "
            "WHERE user_id = %s AND key = %s", (user_id, key)).fetchone()
        if old_h != h:
            return "422 key reused with a different body"
        if status == "started":
            return "409 original still in progress"
        return "200 replayed: " + resp
    time.sleep(0.05)                          # 3. First time: do the work once
    (cid,) = conn.execute("INSERT INTO charges (user_id, amount) VALUES (%s, %s) "
                          "RETURNING id", (user_id, body["amount"])).fetchone()
    conn.execute("UPDATE idem_keys SET status = 'done', response = %s "
                 "WHERE user_id = %s AND key = %s", (f"charge {cid}", user_id, key))
    return f"201 created: charge {cid}"
```
*A minimal idempotency layer in Python and PostgreSQL (idem_core.py). The key table's primary key is (user_id, key).*

```
import threading, psycopg
from common import DSN
from idem_core import charge

with psycopg.connect(DSN, autocommit=True) as c:
    c.execute("DROP TABLE IF EXISTS idem_keys, charges")
    c.execute("""CREATE TABLE idem_keys (user_id int, key text, body_hash text,
                 status text, response text, PRIMARY KEY (user_id, key))""")
    c.execute("CREATE TABLE charges (id serial, user_id int, amount int)")

conns = [psycopg.connect(DSN, autocommit=True) for _ in range(2)]
body, out = {"amount": 500}, [None, None]
def click(i):
    out[i] = charge(conns[i], 7, "k-1", body)
ts = [threading.Thread(target=click, args=(i,)) for i in range(2)]
for t in ts: t.start()
for t in ts: t.join()
print("double click:", sorted(out))
print("retry later:", charge(conns[0], 7, "k-1", body))
print("same key, new body:", charge(conns[0], 7, "k-1", {"amount": 900}))
print("new key each time:", charge(conns[0], 7, "k-2", body), "|",
      charge(conns[0], 7, "k-3", body))
print("charges made:", conns[0].execute("SELECT count(*) FROM charges").fetchone()[0])
```
*The scenario runner: two copies at once, a late retry, a reused key with a new body, then two fresh keys.*

```
double click: ['201 created: charge 1', '409 original still in progress']
retry later: 200 replayed: charge 1
same key, new body: 422 key reused with a different body
new key each time: 201 created: charge 2 | 201 created: charge 3
charges made: 3
```
*Real output. The first three lines are the honest-retry cases: one charge. The fourth line is the catch.*

Why it works: step 1 **claims the key before doing any work**, with an `INSERT ... ON CONFLICT DO NOTHING` against a primary key, so the database guarantees only one request can own a key (lesson 9's uniqueness pattern again). The body hash binds the key to one exact request. Keys are scoped by `user_id`, which the OWASP cheat sheet also requires: scope keys "to the authenticated caller and operation", bind them to the parameters, and "authorize the request before returning a cached result; possession of a key is not authorization", or one user could replay another user's stored response by guessing a key.

Two gaps a production version must close, both from the cheat sheet: decide what happens if the server crashes after charging but before marking the key done (a row stuck in 'started' needs recovery, and "A local database transaction alone cannot make an external side effect atomic with saving its result"), and set a retention window after which old keys are deleted and outcomes are reconciled before any resubmission.

> **warn:** Look at line four of the output. Idempotency keys are chosen by the client, so an attacker racing a coupon or a withdrawal simply sends a different key with each request. Keys make honest retries safe; they do nothing for limits. The limit itself still needs lesson 9's atomic check.

> **key:** Use idempotency keys so that retries and double clicks cause one effect, and atomic database checks so that many different requests cannot exceed a limit. They solve different problems, and a payment flow needs both.

**Defender view.** *Prevent*: require keys on money-moving POSTs, store them per user with a body hash, claim before acting, and pass your own key on to payment providers when you call them so your retries are safe too. *Detect*: 422 responses (a key reused with a different body) are rare for honest clients and worth logging; many distinct keys for the same operation in one millisecond means someone is racing, not retrying. *Respond*: use the key table as evidence: it records which requests were duplicates and which were new operations.

**Quiz:** A coupon endpoint requires an Idempotency-Key header and stores keys per user. Does this stop a limit-overrun race on the coupon?
A. Yes, because each request must carry a key
B. Yes, because keys are stored in the database
C. Only if keys are UUIDs
D. No, because the attacker can send a different key with each parallel request, and each is treated as a new operation

*Answer:* D. No, because the attacker can send a different key with each parallel request, and each is treated as a new operation. The key deduplicates repeats of one intended operation. An attacker who wants five redemptions sends five keys, and the endpoint sees five distinct operations. The one-redemption rule must be enforced by an atomic check or a unique constraint on the redemption itself.

**Quiz:** Why does the idempotency layer reply 422 when a known key arrives with a different request body?
A. To hide whether the key exists
B. Because reusing a key for a different request is a client bug or misuse, and replaying the old response would answer a question that was not asked
C. Because 422 means the request was too large
D. Because HTTP forbids reusing headers

*Answer:* B. Because reusing a key for a different request is a client bug or misuse, and replaying the old response would answer a question that was not asked. The key promises "this is the same operation as before". If the body differs, either the client generated keys wrongly or someone is probing. Replaying the stored result would silently ignore the new request; the draft and Stripe both reject it instead.

## Lesson 11: Why "too fast to exploit" fails: jitter and the single-packet attack

A common defence of racy code is: "the window is a millisecond; nobody can hit that from across the internet". This lesson shows why that was partly true, why it stopped being true in 2023, and what that means for defenders. It explains the mechanism only; the method is in Kettle's paper, and the place to try it is PortSwigger's labs.

A **race window** is often tiny. Kettle writes that the temporary sub-states behind many web races last "often around 1ms". To exploit one, two requests must start being processed within that millisecond. The obstacle is **network jitter**: the variation in how long packets take to cross the network, caused by queues in routers and the operating systems on both ends. Two requests sent at the same instant from far away can arrive several milliseconds apart, so a 1 ms window is mostly missed.

**Last-byte sync** was the older answer, for HTTP/1.1. A server only starts processing a request once it has the whole request. So the tester opens several connections, sends each request except its final byte, waits, then sends all the final bytes together. Most of each request has already arrived; only the tiny final pieces have to race. Kettle implemented this in **Turbo Intruder**, an open-source extension for Burp Suite (an add-on scripted in Python for sending large or precisely timed batches of requests). It helps, but the final bytes still travel in separate packets, each with its own jitter.

**The single-packet attack**, which Kettle presented at the Black Hat USA security conference in 2023 in the paper "Smashing the state machine", removes network jitter instead of reducing it. It relies on **HTTP/2** (RFC 9113), the version of HTTP that carries many requests over one TCP connection at once. Each request is a **stream** made of **frames**, and the last frame of a request carries an `END_STREAM` flag, which "indicates that this frame is the last that the endpoint will send for the identified stream".



The idea: send the bulk of 20 to 30 requests on one connection, withhold the final frame of each, then send all the withheld frames together so they arrive **in one TCP packet**. One packet cannot be split by jitter, so every request becomes complete at the same instant. Kettle used **Nagle's algorithm** (RFC 896, 1984, by John Nagle, then at Ford Aerospace: a TCP rule that holds back small writes while earlier data is unacknowledged, which batches them) to get those final frames into one packet. The approach was inspired by the 2020 USENIX Security paper (USENIX, a computing systems association, runs the USENIX Security Symposium) [Timeless Timing Attacks](https://www.usenix.org/conference/usenixsecurity20/presentation/van-goethem) by Tom Van Goethem, Christina Pöpper, Wouter Joosen and Mathy Vanhoef, which put two whole HTTP/2 requests in one packet to compare server processing times.

**Animation: Kettle's benchmark: 20 requests, Melbourne to Dublin (17,000 km)**
1. Last-byte sync: the gap between the first and last request starting to execute had a median of 4 ms and a standard deviation of 3 ms. A 1 ms window is usually missed.
2. Single-packet attack: median spread 1 ms, standard deviation 0.3 ms. Kettle calls it 4 to 10 times more effective by these measures.
3. On one real vulnerability, the single-packet attack succeeded after about 30 seconds, where last-byte sync took over two hours.

Why a smaller spread matters so much, in a simplified model. Suppose two requests start processing at independent, uniformly random moments within a spread of $s$ milliseconds, and they collide if their start times are less than the window $w$ apart. The chance of a collision is:

$$
P(\text{collide}) = 1 - \left(1 - \frac{w}{s}\right)^{2} \quad (w \le s), \qquad P = 1 \quad (w > s)
$$
*Simplified: real arrival times are not uniform, and one attempt can carry 20 to 30 requests, which raises the odds further.*

**Animation: Chance two requests hit a window of w ms, by arrival spread**
1. Window 1 ms. With last-byte sync's median spread of 4 ms, a pair collides about 44% of the time; at the single-packet median of 1 ms, every time in this model.
2. A tighter window of 0.5 ms: about 23% at 4 ms of spread, 75% at 1 ms. Shrinking the spread matters more than shrinking the window.
3. A sloppy endpoint with a 5 ms window collides every time at both marked spreads (1 and 4 ms), and still 44% of the time at 20 ms. Slow code is the easiest to race, whatever the network.

**Tools, and what they show.** Burp Suite 2023.9 added sending a **group of requests in parallel** to Burp Repeater (Burp's tool for editing and resending requests): it uses last-byte sync for HTTP/1 and the single-packet technique for HTTP/2. Turbo Intruder offers the same with scripting. Their output is a set of responses with timings; the tell-tale result is a mix that should be impossible when the same requests are sent one by one (five "applied" for a one-time code). Use them only on your own systems, on systems you have written permission to test, or in PortSwigger's free race condition labs, which were built so that the windows are realistic.

**Defender view.** *What it looks like*: a burst of 20 to 30 requests to one endpoint on a single HTTP/2 connection, all starting within about a millisecond, often with identical bodies. That is visible in server logs that record connection ids and request start times with millisecond precision. *What it means*: you cannot rely on timing to protect a check-then-act. The OWASP cheat sheet's rule is "If the window exists at all, assume it's exploitable". Turning off HTTP/2 is not a fix either: it removes the best tool, not the bug, and last-byte sync still works over HTTP/1.1. *Prevent*: the atomic patterns of lesson 9. *Detect*: the burst shape above, plus any one-time action that succeeded twice.

> **key:** The single-packet attack made network distance largely irrelevant: a tester far away can now hit a 1 ms window about as reliably as one on the same network. Treat every check-then-act as reachable, and fix it with atomicity, not with speed.

**Quiz:** Why does putting the final frames of 20 HTTP/2 requests into one TCP packet defeat network jitter?
A. Because HTTP/2 encrypts the frames
B. Because TCP packets travel faster than HTTP/1.1 packets
C. Because a single packet arrives as a unit, so all 20 requests become complete at the same instant regardless of the path's delay variation
D. Because the server processes HTTP/2 requests in a single thread

*Answer:* C. Because a single packet arrives as a unit, so all 20 requests become complete at the same instant regardless of the path's delay variation. Jitter changes when each packet arrives. If the bytes that complete every request are in one packet, they all arrive together, so the server sees 20 complete requests at once. Encryption and speed are irrelevant, and HTTP/2 servers still process streams concurrently.

**Quiz:** A team says: "our race window is about a millisecond, so we will fix it later". Using the simplified model, what is the best reply?
A. Disagree: in the model, a pair at a 1 ms arrival spread always hits a 1 ms window, and one attempt can carry 20 to 30 requests
B. Agreed, a 1 ms window cannot be hit remotely
C. Agreed, as long as HTTP/2 is disabled
D. Disagree, because the model says windows below 1 ms are always hit by last-byte sync

*Answer:* A. Disagree: in the model, a pair at a 1 ms arrival spread always hits a 1 ms window, and one attempt can carry 20 to 30 requests. In the model, P = 1 when the spread is no larger than the window, and the single-packet attack's median spread was 1 ms. Disabling HTTP/2 leaves last-byte sync, and last-byte sync's 4 ms median spread still gives about 44% per pair.

## Lesson 12: Hidden sub-states: Kettle's GitLab email race (CVE-2022-4037)

Limit overruns are the obvious races. Kettle's 2023 research started from one that was not. In 2016 Josip Franjković, a security researcher, wrote of having "somehow succeeded to confirm a random email address" on Facebook, and neither Franjković nor Facebook could explain it for two months: changing an account's email to two different addresses at the same moment could produce one email carrying two confirmation codes. Seven years later Kettle set out to understand it.

Kettle's summary: "with race conditions, everything is multi-step". A single HTTP request may move the application through several short-lived **sub-states** (the term from lesson 6) before it finishes. If a second request touches the same data while the first is in one of them, the result can be a state no designer drew: not "one too many" but "the wrong thing entirely". The methodology targets these collisions, and the paper's case studies were mostly about email, because email verification is a security decision many sites trust.

**GitLab, the first clue.** GitLab (a code hosting and build platform) lets you invite people to a project by email. Kettle sent six identical invitation requests. One after another: six success responses and one email. All at once with the single-packet attack: one success, five "The member's email address has already been taken", and **two emails**. Two emails from requests that mostly failed meant a hidden sub-state. On its own that gave only a low-severity bug (a dummy invitation masking an admin one), but it pointed at deeper problems.

**The real bug.** Changing the account email took 220 ms, fast for an operation that sends mail, which hinted the mail was sent from another thread. So Kettle asked GitLab to change the address to two different addresses at the same moment. Sometimes the message sent to one address contained the confirmation link for the other, and the token in it was often valid. By pairing Kettle's own address with `albinowaxed@gitlab.com`, Kettle received a working link for the GitLab address and ended up with it as a **verified** email on the profile.

**Animation: Two email changes, one misrouted token (simplified model)**
1. Request 1 changes the email to the tester's own address. The handler stores it as unconfirmed with token t1 and queues a mail to that address.
2. Request 2, in the race window, changes the same account's email to the target address. It overwrites the stored address and token.
3. The mail worker builds the first message. The recipient came with the job, but the body is rendered from the database, which now holds the target address and t2.
4. The tester receives a link that confirms admin@victim.test with a valid token. Clicking it marks an address they do not own as verified.

**Why a verified email matters.** On GitLab, a verified address can claim pending project invitations sent to it. And GitLab acts as an identity provider for other sites (its users can sign in elsewhere with their GitLab account), so any site that trusts GitLab's word that an address is verified could be taken over. The NVD (National Vulnerability Database) entry for **CVE-2022-4037** says it plainly: "A race condition can lead to verified email forgery and takeover of third-party accounts when using GitLab as an OAuth provider" (OAuth is the standard protocol behaviour behind "sign in with" buttons), affecting GitLab's Community and Enterprise Editions before 15.5.7, 15.6 before 15.6.4 and 15.7 before 15.7.2 (fixed in 15.7.2, released 9 January 2023), classed as CWE-362. GitLab rated it medium (6.4 on CVSS 3.1, the Common Vulnerability Scoring System), while NVD's own score is 8.5 (high); Kettle wrote that they would rate it high because of the invitation hijack.

**The root cause was in Devise**, a widely used authentication library for Ruby on Rails, a Ruby web framework (NCC Group, a security consultancy, called it "far and away the most popular authentication system for Rails"). Devise passed the recipient address to the mailer as an argument, but the email body, including the confirmation link, was rendered later by a template that read the token and unconfirmed address back from the database. Between those two moments, another request could change the database. Kettle tried for 200 days to report it to Devise through three security contacts without success. Devise finally fixed it in version 5.0.3 in March 2026 ([GHSA-57hq-95w6-v4fc](https://github.com/heartcombo/devise/security/advisories/GHSA-57hq-95w6-v4fc), CVE-2026-32700), crediting Kettle as a reporter: upgrade any Devise app that uses Confirmable to 5.0.3 or later.

```
# Simplified model of the GitLab/Devise email race (not their real code)
from itertools import count
tokens = (f"t{n}" for n in count(1))
db = {"unconfirmed": None, "token": None}
queue, outbox = [], []

def change_email(new):                  # web request handler
    db["unconfirmed"] = new
    db["token"] = next(tokens)
    queue.append(new)                   # recipient: from the argument

def mail_worker():                      # runs later, on another thread
    to = queue.pop(0)                   # body: read back from the database
    outbox.append(f"to {to}: confirm {db['unconfirmed']} with {db['token']}")

change_email("me@attacker.test")        # request 1
change_email("admin@victim.test")       # request 2 lands in the race window
mail_worker(); mail_worker()
print(*outbox, sep="\n")
print("valid token:", db["token"], "for", db["unconfirmed"])
```
*A simplified model of the bug: the recipient travels with the job, the body is read back from shared state later.*

```
to me@attacker.test: confirm admin@victim.test with t2
to admin@victim.test: confirm admin@victim.test with t2
valid token: t2 for admin@victim.test
```
*Real output. The first message goes to the attacker but carries the victim address's valid token. Simplified: the real exploit also needed Devise's resend-existing-token path.*

```
from itertools import count
tokens = (f"t{n}" for n in count(1))
db = {"unconfirmed": None, "token": None}
queue, outbox = [], []

def change_email(new):
    token = next(tokens)
    db["unconfirmed"], db["token"] = new, token
    queue.append((new, token))          # address and token travel together

def mail_worker():
    to, token = queue.pop(0)
    outbox.append(f"to {to}: confirm {to} with {token}")

change_email("me@attacker.test")
change_email("admin@victim.test")
mail_worker(); mail_worker()
print(*outbox, sep="\n")
print("valid token:", db["token"], "for", db["unconfirmed"])
```
*The fix in the model: the address and the token are decided once and travel together in the job.*

```
to me@attacker.test: confirm me@attacker.test with t1
to admin@victim.test: confirm admin@victim.test with t2
valid token: t2 for admin@victim.test
```
*Real output. Each recipient gets a token for their own address only, so t2 never reaches the attacker.*

**Other sub-state families** from Kettle's paper, in one line each:

- **Multi-endpoint**: an order request validates payment and then confirms; a parallel add-to-cart lands between the two, so an item is confirmed but never paid for (lesson 4's workflow bug, inside one request).
- **Session-based**: a password reset that stores the username and token in the session; two parallel resets in one session for two usernames can leave the session holding the victim's username with a token that was emailed to the attacker.
- **Partial construction**: a user row is inserted and its password set by a second statement; in between the password is null, and an input that matches that empty value may be accepted.
- **Deferred**: batch jobs that run later create the collision themselves; Kettle found one where the two conflicting email changes could be 20 minutes apart.

Testers should know that the default session handler of PHP (a server-side web language) runs one request per session at a time, which can hide a race that two sessions expose (Homakov's two browsers).

**Defences, from Kettle's paper**: avoid mixing data from different sources (Devise read the token from the database but the address from an argument; one source would have been safe); make sensitive state changes atomic using the datastore's concurrency features; use uniqueness constraints as defence in depth; never use one storage layer to secure another; keep sessions internally consistent (write a request's session changes as one batch, not variable by variable); and remember that an ORM which hides transactions is responsible for them. Some designs avoid server-side state by keeping it client-side in a signed token, which has its own risks.

**Defender view.** *Prevent*: the defences above, and treat "verified" flags as security decisions: set them only from a token that was generated for, stored with and sent to the same address. *Detect*: several email-change or reset requests for one account within milliseconds; mail jobs whose recipient differs from the address named in the message (log both). *Respond*: revoke verifications completed in a suspicious window, re-verify affected addresses, and tell relying sites that trust your verified emails.

> **key:** Every request is a sequence of steps, so every endpoint that edits shared state has sub-states. Decide each security-relevant value once, carry it with the work, and make the state change atomic, rather than writing a value early and reading it back later.

**Quiz:** In the Devise bug, which change removes the race window without adding any lock?
A. Sending the email before saving the token
B. Passing the token and the address together to the mailer, so the body never reads shared state that another request can change
C. Making the token longer
D. Rendering the email in the same thread as the request

*Answer:* B. Passing the token and the address together to the mailer, so the body never reads shared state that another request can change. The window existed because the recipient and the body came from different sources at different times. Deciding both once and passing them together means a concurrent change cannot mix them. A longer token does not help; same-thread rendering narrows the window but the body would still read back from the database.

**Quiz:** Kettle's GitLab invitation probe returned one success, five "already taken" errors and two emails when sent in parallel, but six successes and one email when sent one by one. What does this tell a tester?
A. Nothing, error responses under load are normal
B. The server is rate limiting the tester
C. The deviation from the sequential baseline is a clue to a hidden sub-state worth investigating, even though no exploit is visible yet
D. Invitations are processed by PHP's session lock

*Answer:* C. The deviation from the sequential baseline is a clue to a hidden sub-state worth investigating, even though no exploit is visible yet. Kettle's method is to benchmark sequential behaviour first and treat any deviation under parallel load (different responses, extra emails, odd timing) as a clue. Two emails from mostly failed requests means some step ran twice. Without the baseline, the five errors would have looked normal.

## Lesson 13: Testing logic: invariants, abuse cases and concurrency tests

Logic flaws survive ordinary tests because ordinary tests check that the feature works: add an item, pay, receive the order. Nobody tests that the feature cannot be bent. The OWASP cheat sheet proposes **the dishonest user exercise**: sit with the specification and "imagine a user whose only goal is to extract maximum value while staying within the letter of the system's rules". That user sends no malicious payloads; they use the app "exactly as designed, just in an order or volume the designer didn't anticipate".

Its questions to ask early, for every feature: Can the user skip a step, repeat one, or do them out of order? Can two users act on the same object at the same time? Can one user act from two directions at once (two tabs, two devices)? What does this feature produce that has value? And for each invariant: what enforces it, and "is that enforcement atomic?"

**Abuse cases** turn those answers into backlog items. An abuse case (a close cousin of the misuse case) describes how a feature could be used against its owner, written next to the normal user stories so it gets estimated, built and tested. The OWASP Abuse Case Cheat Sheet describes a workshop process for this, though OWASP has since archived it, noting that reviewers found abuse cases "rarely used in practice" and the framework heavyweight. A lighter version works well for logic: for each invariant, write one abuse case and one test.

- Invariant: a coupon is used at most once per user. Abuse case: redeem it from 20 parallel requests. Test: race 20 redemptions, expect exactly one success.
- Invariant: an order ships only what was paid for. Abuse case: add an item after payment. Test: pay, add, confirm, expect 409.
- Invariant: refunds never exceed the captured amount. Abuse case: two partial refunds, sequential and parallel. Test: both orders of events.

**Animation: Which kind of test can reveal which broken invariant (1 = can)**
1. Rows are invariants from this course; columns are kinds of test. A 1 means that test can expose a violation of that invariant.
2. One-by-one tests catch simple reuse and stale rules, but never a race: in sequence, check-then-act code behaves correctly.
3. Edited values (negative, huge, missing) and skipped or reordered steps catch lessons 2 and 4. Each covers only part of the table.
4. Only the parallel column covers every row: each invariant here is a check-then-act somewhere, so each needs at least one concurrency test.

**Manual testing, in the OWASP and PortSwigger checklists.** The OWASP Web Security Testing Guide has a business logic chapter whose tests include Test Business Logic Data Validation, Test Ability to Forge Requests, Test Integrity Checks, Test for Process Timing, Test Number of Times a Function Can Be Used Limits (WSTG-BUSL-05) and Testing for the Circumvention of Work Flows (WSTG-BUSL-06). PortSwigger's practical advice for each request: remove each parameter in turn (both the value and the whole parameter, one at a time), try values far outside the normal range and of the wrong type, and follow multi-step processes to the end to see what a change in one step does later. For workflows, use forced browsing: skip steps, repeat them, go back, and send a later step first.

**Testing for races**, on systems you are authorised to test. Kettle's method has three steps:

1. **Predict collisions.** Pick security-critical objects (users, sessions, orders, balances) and the endpoints that write them. A collision needs two operations on the *same record*: a reset token stored per user id cannot collide across two users, but one stored in the session can.
2. **Probe for clues.** First record a **baseline** by sending a group of requests one by one; then send the same group in parallel (single-packet attack, or last-byte sync over HTTP/1.1) and look for any deviation: different responses, extra or odd emails, unexpected timing. Kettle calls spotting anomalies "the single most important skill for finding race conditions".
3. **Prove the concept.** Understand what happened, cut down to the fewest requests (usually two), and repeat until it is reliable, then report.

Kettle also warns that, in their experience, race conditions are "extremely challenging" to identify through pure code analysis alone, so black-box testing is worth doing even with the source.

For developers, the strongest test is an automated one that races the real code against a real database on every build. The cheat sheet: "If two requests can race, write a test that races them", and assert the end state ("balance is never negative, coupon is redeemed exactly once"). This pytest test releases 20 connections at once through a barrier and states the invariant as two assertions. It runs against both lesson 9 functions.

```
import threading, psycopg, pytest
from common import DSN, reset
from vuln import read_then_debit
from fix_a import conditional_update

@pytest.mark.parametrize("withdraw", [read_then_debit, conditional_update])
def test_balance_never_overdrawn(withdraw):
    reset()                                   # one account holding 100
    n = 20
    conns = [psycopg.connect(DSN, autocommit=True) for _ in range(n)]
    gate, results = threading.Barrier(n), []
    def worker(c):
        gate.wait()                           # release all 20 together
        results.append(withdraw(c))
    threads = [threading.Thread(target=worker, args=(c,)) for c in conns]
    for t in threads: t.start()
    for t in threads: t.join()
    with psycopg.connect(DSN) as c:
        balance = c.execute("SELECT balance FROM accounts").fetchone()[0]
    assert results.count("paid") == 1         # the invariant, as a test
    assert balance == 0
```
*A concurrency test in pytest (a Python test framework), parametrised over the vulnerable and fixed withdrawal from lesson 9.*

```
test_race.py:20: AssertionError: assert 20 == 1
FAILED test_race.py::test_balance_never_overdrawn[read_then_debit] - Assertio...
1 failed, 1 passed in 0.23s
```
*Real output (excerpt, --tb=line): all 20 vulnerable withdrawals were paid; the conditional update passes.*

> **key:** Write the invariant first, then a test that tries to break it in every way this course showed: odd values, odd order, and many at once. A test suite with no parallel test cannot fail on a race.

> **warn:** A concurrency test that passes once proves little: races are probabilistic. Use many parallel workers, a barrier so they start together, a real database rather than a mock, and run it on every build so a later refactor that reopens the window is caught.

**Quiz:** A team's test applies a coupon twice in a row and checks the second is refused. Which bug can this test never find?
A. A coupon redeemed twice by two requests that arrive at the same moment
B. A coupon accepted after its expiry date
C. A coupon applied to a product it was not meant for
D. A coupon code that is case-insensitive

*Answer:* A. A coupon redeemed twice by two requests that arrive at the same moment. Sequentially, the second request always sees the first redemption, so check-then-act code passes. Only a test that sends the redemptions concurrently can reveal the race. The other bugs are visible one request at a time.

**Quiz:** In Kettle's predict step, why is a password reset that stores the token in the users table (keyed by user id) a poor race target, while one that stores it in the session is a good one?
A. Session storage is always slower
B. Users tables cannot be locked
C. Session tokens are shorter
D. Two resets for two different users write two different rows, so they never collide; two resets in one session write the same session record

*Answer:* D. Two resets for two different users write two different rows, so they never collide; two resets in one session write the same session record. A collision needs two operations on the same record. Keyed by user id, parallel resets for two users touch two rows. Keyed by session, both requests overwrite the same session's username and token, which can leave them mismatched.

## Lesson 14: Detecting and responding to logic and race abuse

Even a well-designed feature will meet a creative abuser, and many logic flaws are found in production first. Detection for this bug class looks different from detection for injection: there is no malicious payload to match, only **legitimate requests in an impossible pattern** and **books that do not add up**.

The OWASP cheat sheet's **what to log**, for every operation that dispenses value, changes permissions or moves money: the authenticated user, the target resource, the action, the outcome, request context to reconstruct it (IP, user agent, correlation ID), and business context to audit it (the price computed, the coupon applied, the new state). It adds that these logs "should be tamper-evident and separate from general application logs".

**What to alert on**, from the same cheat sheet: sign-ups from one IP, device fingerprint or payment instrument; repeated failed password resets from one source; unusually high rates of promo redemptions, referral completions or credit issuance; bursts of requests to one endpoint from one user; and workflows that "complete in substantially less time than a human would need". Its advice: "You don't need sophisticated machine learning for this. Simple thresholds on per-user, per-IP, and per-device rates catch most automated abuse."

For automated abuse of business flows (lesson 3), the OWASP API Security Top 10's API6 lists device fingerprinting, human detection (CAPTCHA or behavioural signals), non-human patterns such as adding to cart and completing the purchase in under a second, and considering blocks on Tor exit nodes (where traffic from the Tor anonymity network leaves it) and known proxies.

```
from collections import defaultdict

# (time in ms, user, endpoint, status) from the app's value-event log
log = [
    (1000, "u7", "POST /coupon", 200), (1001, "u7", "POST /coupon", 200),
    (1001, "u7", "POST /coupon", 200), (1002, "u7", "POST /coupon", 409),
    (5200, "u9", "POST /coupon", 200), (9100, "u9", "POST /coupon", 409),
    (7000, "u3", "POST /transfer", 200), (7400, "u3", "POST /transfer", 200),
]

def bursts(events, window_ms=10, min_hits=3):
    by_key = defaultdict(list)
    for t, user, ep, status in events:
        by_key[(user, ep)].append((t, status))
    for key, hits in by_key.items():
        hits.sort()
        for i in range(len(hits)):
            near = [h for h in hits[i:] if h[0] - hits[i][0] <= window_ms]
            if len(near) >= min_hits:
                ok = sum(1 for _, s in near if s == 200)
                yield key, len(near), ok
                break

for (user, ep), n, ok in bursts(log):
    print(f"ALERT {user} {ep}: {n} requests within 10 ms, {ok} succeeded")
```
*A burst rule over the value-event log: the same user hitting the same endpoint at least 3 times within 10 ms.*

```
ALERT u7 POST /coupon: 4 requests within 10 ms, 3 succeeded
```
*Real output. u9's two redemptions, 3.9 s apart, and u3's transfers do not fire. Three successes on a one-time coupon is a confirmed race, not just a suspicious burst.*

Bursts catch an attack while it happens. **Reconciliation** catches what bursts miss, including lost updates that leave a plausible balance. The idea: keep an append-only **ledger** (one row per credit or debit) next to each balance, and regularly check the invariant that each balance equals the sum of its ledger entries. Other useful invariant queries: one-time grants per user (`GROUP BY user_id, code HAVING count(*) > 1`), refunds above captured amounts, negative balances, and total customer balances against the funds actually held (Flexcoin's hot wallet).

```
DROP TABLE IF EXISTS ledger, wallets;
CREATE TABLE wallets (id int PRIMARY KEY, balance int NOT NULL);
CREATE TABLE ledger  (wallet_id int, amount int, note text);
-- wallet 1 got 100, then five 100 payouts raced; the balance write was lost
INSERT INTO wallets VALUES (1, 0), (2, 40);
INSERT INTO ledger VALUES (1, 100, 'deposit'),
  (1, -100, 'payout'), (1, -100, 'payout'), (1, -100, 'payout'),
  (1, -100, 'payout'), (1, -100, 'payout'),
  (2, 50, 'deposit'), (2, -10, 'payout');
-- Invariant: a wallet's balance equals the sum of its ledger entries
SELECT w.id, w.balance, sum(l.amount) AS ledger_sum
FROM wallets w JOIN ledger l ON l.wallet_id = w.id
GROUP BY w.id, w.balance
HAVING w.balance <> sum(l.amount);
```
*Reconciliation in SQL: balances that disagree with their ledgers.*

```
 id | balance | ledger_sum
----+---------+------------
  1 |       0 |       -400
(1 row)
```
*Real output from psql, PostgreSQL's command-line client (PostgreSQL 17). Wallet 1 looks fine at 0, but its ledger records five payouts from a 100 deposit: the lost update from lessons 5 and 9, found after the fact.*

**Animation: From signal to fix: the response loop for logic abuse**
1. Two detection paths feed one queue: real-time burst rules over the value-event log, and scheduled invariant queries over the ledger.
2. Contain first: switch the endpoint off with a feature flag (a switch that turns code on or off without a deploy) or freeze the affected codes, cards or accounts, and halt withdrawals or shipping, the step that turns a bad number into a real loss.
3. Scope and recover: query the logs and ledger for every account that used the flaw, then void orders, reverse credits and claw back value.
4. Fix and verify: make the check atomic (lesson 9), then re-test with parallel requests. Kettle saw two companies' first fixes fail under retest.
5. Close the loop: add the concurrency test to the build and a detection rule for the pattern. "A detection that doesn't lead to a prevention is a detection you'll be making again next month."

**Responding.** The order matters: contain, scope, recover, fix, verify, prevent. Kettle's warning about fixes deserves its own line: after Kettle's deferred-collision report, "the initial fix attempt made the misrouted token invalid most of the time, but not always", and another company's first fix was also incomplete, so "race condition patches definitely deserve scrutiny". Retest every fix with the same parallel method that found the bug, not with a single request.

Finally, handle reporters well. Homakov needed five weeks to reach anyone at Starbucks and then got a call about fraud. A published security contact and a disclosure policy (the security basics course covered disclosure) make the next report arrive sooner and kinder.

> **key:** Log every value-changing event with business context, alert on impossible patterns (one-time actions that succeed twice, bursts within milliseconds, flows faster than a human), and reconcile balances against ledgers. Then contain before you investigate, and retest fixes in parallel.

**Practise legally.** Work only on systems you own or are authorised to test.

- PortSwigger's free Web Security Academy has interactive labs for [business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws) (including the excessive trust, negative quantity, integer overflow and workflow labs this course described) and [race conditions](https://portswigger.net/web-security/all-labs#race-conditions) (limit overrun, multi-endpoint, single-endpoint and partial construction labs, built with realistic windows).
- OWASP Juice Shop, a deliberately insecure web shop you run yourself, has a race challenge, "Multiple Likes" (like one review three times as one user), described in its [Broken Anti Automation](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-anti-automation.html) chapter.
- Run this course's lesson 9 scripts against your own local PostgreSQL, break them, and then write the concurrency test that catches each break.

**Quiz:** A wallet balance reads 0 and no alert fired, but its ledger sums to -400. Which detection caught the problem, and what kind of race left it?
A. A burst rule; a limit overrun with a negative balance
B. A web application firewall (WAF) signature; SQL injection
C. Reconciliation of balance against ledger; a lost update, where later writes overwrote earlier ones
D. A rate limit; credential stuffing

*Answer:* C. Reconciliation of balance against ledger; a lost update, where later writes overwrote earlier ones. The balance itself looks valid, so only comparing it with the ledger reveals the gap. A lost update (writing a value computed from a stale read) produces exactly this: five recorded payouts, one visible debit.

**Quiz:** A team fixes a coupon race and verifies the fix by applying the coupon twice in a row. What should they do instead?
A. Nothing more, two sequential attempts prove the fix
B. Retest with many parallel requests, ideally the same method that found the bug, and add a concurrency test to the build
C. Ask the reporter to stop testing
D. Add a CAPTCHA and close the ticket

*Answer:* B. Retest with many parallel requests, ideally the same method that found the bug, and add a concurrency test to the build. A sequential retest passes even on vulnerable code. Kettle saw incomplete race fixes at two companies; only a parallel retest shows whether the window is closed, and a concurrency test keeps it closed.

## Sources

- [PortSwigger Web Security Academy: Business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws)
- [PortSwigger: Examples of business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws/examples)
- [PortSwigger: Burp Suite 2023.9 release notes (Repeater send group in parallel)](https://portswigger.net/burp/releases/professional-community-2023-9)
- [James Kettle: Smashing the state machine, the true potential of web race conditions (2023)](https://portswigger.net/research/smashing-the-state-machine)
- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/)
- [OWASP Business Logic Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html)
- [OWASP API Security Top 10 2023: API6 Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)
- [OWASP WSTG-BUSL-05: Test Number of Times a Function Can Be Used Limits](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/10-Business_Logic_Testing/05-Test_Number_of_Times_a_Function_Can_Be_Used_Limits)
- [OWASP WSTG-BUSL-06: Testing for the Circumvention of Work Flows](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/10-Business_Logic_Testing/06-Testing_for_the_Circumvention_of_Work_Flows)
- [OWASP Abuse Case Cheat Sheet (archived)](https://cheatsheetseries.owasp.org/cheatsheets/Abuse_Case_Cheat_Sheet.html)
- [MITRE CWE-362: Race Condition](https://cwe.mitre.org/data/definitions/362.html)
- [MITRE CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition](https://cwe.mitre.org/data/definitions/367.html)
- [MITRE CWE-841: Improper Enforcement of Behavioral Workflow](https://cwe.mitre.org/data/definitions/841.html)
- [Egor Homakov (Sakurity): Hacking Starbucks for unlimited coffee (2015)](https://sakurity.com/blog/2015/05/21/starbucks.html)
- [Flexcoin shutdown statement and 4 March 2014 update (Internet Archive)](https://web.archive.org/web/20140307202121/http://flexcoin.com/)
- [The Guardian: Bitcoin bank Flexcoin closes after hack attack (2014)](https://www.theguardian.com/technology/2014/mar/04/bitcoin-bank-flexcoin-closes-after-hack-attack)
- [Emin Gün Sirer: NoSQL Meets Bitcoin and Brings Down Two Exchanges (Internet Archive)](https://web.archive.org/web/20241205172404/https://hackingdistributed.com/2014/04/06/another-one-bites-the-dust-flexcoin/)
- [NVD: CVE-2022-4037 (GitLab email verification race)](https://nvd.nist.gov/vuln/detail/CVE-2022-4037)
- [PostgreSQL documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL documentation: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [RFC 9110: HTTP Semantics (idempotent methods)](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Stripe API reference: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
