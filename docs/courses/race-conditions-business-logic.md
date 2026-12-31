# Race conditions and business logic flaws

How attackers abuse workflows, prices, coupons and refunds. Then web race conditions, from the race window to the single-packet attack. Cases: Starbucks, Flexcoin and GitLab, with real database fixes.

Security · Core · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/race-conditions-business-logic

Why it matters: OWASP Top 10 2025 A06 Insecure Design, BSCP exam topics, bug bounty high payouts; no existing course.

Prerequisites: [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md)

## What you will learn

- Explain what a business logic flaw is, and why scanners and input validation miss it
- Validate prices, quantities and amounts for business meaning, and recompute value on the server
- Enforce multi-step workflows as server-side state machines that refuse skipped or repeated steps
- Explain race conditions, TOCTOU and limit overrun, and why fast code and rate limits do not fix them
- Fix check-then-act races with conditional updates, row locks, unique constraints or SERIALIZABLE retries
- Use idempotency keys for safe retries, and explain why they do not enforce limits
- Explain the single-packet attack and hidden sub-states, with the Starbucks, Flexcoin and GitLab cases
- Test invariants with abuse cases and concurrency tests, and detect abuse with burst rules and reconciliation

## Lesson 1: Business logic flaws: when correct code does the wrong thing

A shop runs a promotion: **10% off orders of 1000 or more**. Ana fills a cart to 1275 and enters the code. The cart shows a discount of 127. Then Ana removes an item that costs 300.

The cart is now 975, below the threshold, but the discount stays. Ana pays 848 for goods that should cost 975 under the rule.

Nothing in that story is a classic bug. No input broke a query. No script ran in a page. Nobody guessed a password. Every request was one that the shop's own interface offers.

The flaw is in the **rules**. The code checked the threshold once, when Ana entered the code, and never again. PortSwigger is the company that makes the Burp Suite testing tool. Its free training, the Web Security Academy, uses this exact pattern as its example of a discount flaw.

Some words for the whole course:

- **Business logic** is "the set of rules that define how the application operates", in PortSwigger's definition. It covers prices, limits, and who may do what in which order. The rules do not need to be about a business. So people also call the bugs **application logic vulnerabilities** or **logic flaws**.
- A **business logic vulnerability** is a flaw in the design or implementation of those rules "that allow[s] an attacker to elicit unintended behavior". Usually the attacker does something the designers did not expect: an odd value, an odd order, or many requests at once.
- An **invariant** is a rule that must hold at every moment, whatever users do. Two examples: "a coupon is used at most once per customer" and "a balance is never negative". OWASP is the Open Worldwide Application Security Project. Its Business Logic Security Cheat Sheet asks teams to write down their invariants in plain English. Then the team names the exact code that enforces each one.

**Animation: Four assumptions the server never checks, and the bugs they cause**
1. Each lesson group in this course starts from one assumption that designers make without noticing. The server's rules (centre) only hold if every one of these is checked.
2. Users only send what the interface lets them send. False: a proxy edits any field. Result: tampered prices, negative quantities (lesson 2).
3. A rule checked once stays true. False: the cart changes after the discount is granted. Result: discounts, refunds and rewards claimed wrongly (lesson 3).
4. Users walk through the steps in order. False: any request can be sent at any time. Result: skipped payment, skipped two-factor (2FA) login (lesson 4).
5. Requests arrive one at a time. False: servers run many at once. Result: race conditions, where one coupon or one balance is spent many times (lessons 5 to 12).

**Where this sits in the standards.** The access control course introduced the OWASP Top 10. The 2025 edition has an item called **A06 Insecure Design**. A06 covers "flaws in the business logic of an application, e.g. the lack of defining unwanted or unexpected state changes inside an application".

A06 maps 39 CWEs. A CWE is a Common Weakness Enumeration entry, from the weakness catalogue that MITRE runs. MITRE is a US nonprofit. The 39 entries include CWE-362 (the race condition entry) and CWE-841 (Improper Enforcement of Behavioral Workflow). MITRE groups the family as **CWE-840 Business Logic Errors**.

The A06 page draws a useful line between two kinds of fault. An implementation defect is a control that someone built wrongly. An insecure design is a control that nobody designed. The page says: "An insecure design cannot be fixed by a perfect implementation as needed security controls were never created to defend against specific attacks."

The page gives an example. A cinema chain allows group bookings of up to fifteen people without a deposit. Nobody asked what happens when someone books six hundred seats in a few requests.

**Why scanners miss these bugs.** The OWASP cheat sheet puts it this way: "The code does what the developer told it to do, but what the developer told it to do doesn't match what the business actually needs."

The cheat sheet's example is a checkout. Every input passes validation: the product id exists, the quantity is a positive integer, and the coupon matches a pattern. But the server computes the total from a price that the client sent. So someone pays one cent for a television. The request is syntactically perfect, so no scanner payload and no input filter notices the problem.

PortSwigger adds that finding these flaws "often requires a certain amount of human knowledge, such as an understanding of the business domain". For that reason, logic flaws are a favourite target of manual testers and bug bounty hunters.

> **key:** A logic flaw is an assumption that the server never checks. To find one, list what the design assumes about users: what they send, in what order, how fast, and with how many accounts. Then ask which assumption would pay them to break.

> **warn:** Misconception: "we validate all input, so we are safe". Format checks ask whether a value is an integer or a known product. They do not test meaning.
> 
> Is this quantity possible? Does the workflow permit this step now? Has the customer already used this coupon? Logic flaws live in the meaning.

**Defender view.**

- *Prevent*: write the invariants for every feature that moves money, grants access or changes state. Point to the server code that enforces each invariant.
- *Detect*: log value-changing events (orders, discounts, credits, refunds). Include enough context to rebuild what happened (lesson 14).
- *Respond*: when someone breaks a rule, fix the rule, not only the one request that broke it. Then check the logs for everyone else who found the flaw.

**Quiz:** Which of these is a business logic flaw, not an injection or configuration bug?
A. A search box passes its input into an SQL query, so a quote character causes a database error
B. A shop grants a threshold discount when the user enters the code, and keeps it after the user removes items
C. A server still accepts TLS 1.0 connections
D. A comment field renders HTML tags from other users

*Answer:* B. A shop grants a threshold discount when the user enters the code, and keeps it after the user removes items. The discount bug breaks no technical rule. Each request is valid, and the code does what the developer told it to do. The shop checked the rule (discount only while the cart is 1000 or more) at the wrong time. The other options are injection, protocol configuration and cross-site scripting.

**Quiz:** OWASP says that a perfect implementation cannot fix an insecure design. Which situation shows that?
A. A booking API correctly validates every field, but nobody defined a limit on how many seats one customer may hold
B. A login form compares passwords with a fast hash instead of bcrypt
C. A developer forgot to escape output in one template
D. A dependency has a known CVE

*Answer:* A. A booking API correctly validates every field, but nobody defined a limit on how many seats one customer may hold. A team can implement the booking API flawlessly, and the API can still let one person reserve a whole cinema. The reason: the control (a per-customer limit) was never part of the design. The other three options are implementation defects in controls that someone designed.

## Lesson 2: Prices, quantities and negative numbers: validating what input means

Start with a bank transfer. PortSwigger's example is a funds transfer that checks `if (transferAmount <= currentBalance)` and then moves the money. Now send an amount of **minus 1000**. Minus 1000 is less than any balance, so the check passes. Moving minus 1000 from Ana to Ben moves 1000 from Ben to Ana. The check was real, but it never asked whether the number made sense.

The access control course showed one rule: the server must never let client fields decide *whether* the server allows something. The examples were mass assignment and hidden `user_id` fields. This lesson applies the same rule to *values*: prices, quantities, amounts and dates.

Every field in a request is input. That includes hidden fields, disabled fields and fields that JavaScript sets. An intercepting proxy such as Burp Suite can change any of these fields after the browser sends them.

A shop cart makes the rule concrete. Prices are in cents, as real systems store money (whole numbers avoid rounding errors). The vulnerable version trusts the `price` and `qty` that arrive with each cart line. The fixed version accepts only a product id and a quantity. It reads the price from its own table. Then it checks the quantity against a range that makes business sense: at least 1, at most the amount in stock.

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
*Real output. In v1, a jacket worth 1337 plus minus 267 pairs of socks costs 2.00. When the client edits the price field, the jacket costs one cent.*

**Animation: How total_v1 adds a negative line**
1. total_v1 multiplies the client's price by the client's quantity for each line, with no questions asked.
2. First line: one jacket at 133,700 cents. So far the total is honest.
3. Second line: 500 cents times minus 267 is minus 133,500. The sum accepts a negative line like any other.
4. The order totals 200 cents. Nothing in v1 says a quantity must be positive, so the socks pay for the jacket.
5. total_v2 checks the meaning: the quantity must be an int from 1 to the stock level. Minus 267 fails, and the price field is never read at all.

Why the fix works: the server derives every value that decides money from data that the client cannot write. That data is the server's price table and its stock levels. The server also checks quantities against the business range, not only the type.

The cheat sheet's table gives a simple guide. The client sends a product id and quantity, a coupon *code* and a shipping *choice*. The server computes the price, the discount, the shipping cost and any tax exemption itself.

The `type(qty) is not int` test matters too. A JSON body can carry `"qty": "2"`, `2.5`, `true` or a list. Some languages quietly convert these values. Reject anything that is not exactly the type you expect.

**Numbers that wrap around.** Range checks also protect against overflow. PortSwigger has a lab called "Low-level logic flaw". In that lab, the shop stores the cart total as a 32-bit signed integer. The largest value of that type is 2,147,483,647.

The jacket costs 133,700 cents. So 16,061 jackets total 2,147,355,700, which still fits. But 16,062 jackets total 2,147,489,400, which does not fit. In a language that wraps silently, the total jumps to the most negative values and starts counting up from there:

$$
16062 \times 133700 = 2{,}147{,}489{,}400 \quad\text{wraps to}\quad 2{,}147{,}489{,}400 - 2^{32} = -2{,}147{,}477{,}896
$$
*32-bit wraparound: a value past the maximum loses 2 to the power 32 and becomes hugely negative. We computed the result with Python's ctypes.c_int32.*

Three controls close this path:

- a cap on the quantity per line
- a 64-bit or decimal money type
- a final check that the order total is positive and below a sane ceiling

PortSwigger lists other unconventional inputs to handle on purpose: very large and very small numbers, very long strings, unexpected types, and **missing** parameters. A request that leaves out a parameter entirely can make the server run a code path meant for a different case. So the server must also require each required field itself. The cheat sheet adds a **currency switch** in the middle of a transaction. The amount stays the same, but the currency changes to a much weaker unit.

> **key:** If a value influences price, access, ownership or state, assume the client made it up. Recompute the value from server data. Validate every remaining input for business meaning: range, type, and how it combines with the other fields.

**Defender view.**

- *Prevent*: compute prices and totals on the server. Set explicit ranges per field. Reject unknown fields and wrong types. Validate combinations, for example a check-out date after the check-in date.
- *Detect*: log and alert on orders with a zero or negative total, and on negative line quantities. Also alert on a client-sent price that differs from the catalogue. If you still receive a client price, compare it and log the mismatch.
- *Respond*: hold the affected orders before they ship. Then search the order history for the same pattern.

**Quiz:** A transfer endpoint checks `amount <= balance` and then moves the money. Which input breaks the endpoint, and why?
A. A very long account number, because it overflows the database column
B. An amount of 0.001, because it rounds to zero
C. A negative amount, because it passes the check and moves money in the opposite direction
D. An amount equal to the balance, because the check uses <= instead of <

*Answer:* C. A negative amount, because it passes the check and moves money in the opposite direction. A negative amount is always less than the balance, so the check passes. Subtracting a negative amount moves money from the receiver to the sender. The fix is to require amount > 0 (and below a limit) before the balance check. Transfers equal to the balance are legitimate.

**Quiz:** A developer adds `min="1"` to the HTML quantity input. They say the attribute fixes the negative-quantity bug. What is the right response?
A. Agreed, browsers enforce min on every request
B. Not fixed: the field should be a dropdown instead
C. Agreed, as long as the form also uses HTTPS
D. Not fixed: the browser check helps honest users, but the server must reject quantities outside 1 to stock itself

*Answer:* D. Not fixed: the browser check helps honest users, but the server must reject quantities outside 1 to stock itself. HTML attributes only shape what the browser offers. A request that someone edits in a proxy, or sends with curl, never meets that check. Only a server-side range check enforces the rule.

## Lesson 3: Discounts, refunds and rewards: value that a user can claim twice

Some features hand out value: discounts, refunds, loyalty points, referral credits, sign-up bonuses and free trials. The OWASP cheat sheet calls them "abuse magnets". Each one rewards a user for an action, so each one is worth abusing. They fail in a few repeating ways:

- **Checked at the wrong time**: a rule is true when the shop grants the reward, and false by the time the customer pays. Lesson 1's threshold discount is an example.
- **Checked against the wrong total**: the code compares each refund with the original charge, not with the amount left to refund.
- **Granted before the action is final**: the shop adds points when a purchase starts, and does not remove them when the customer cancels the purchase. The OWASP Web Security Testing Guide (WSTG) uses exactly this loyalty-points case in test WSTG-BUSL-06.
- **Granted per account, when one person can make many accounts**: self-referral and sign-up bonus farming.

Back to the threshold discount, now as code. Version 1 decides the discount when the user enters the code, and stores the discount as a fixed amount. Version 2 stores only the code and re-checks the rule at checkout, every time. The cart starts at 1275: a 950 TV, a 25 cable and a 300 speaker. Then the user removes the speaker.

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
*Vulnerable (v1) and fixed (v2) discount handling in Python, in whole currency units for clarity.*

**Predict:** After the user removes the speaker, the cart is worth 975. What do v1 and v2 charge?

*Answer:* v1 charges **848** and v2 charges **975** (real output of the script).

v1 computed 10% of 1275, which is 127, and stored that amount. Without the speaker, the subtotal is 975, and v1 still subtracts 127. v2 recomputes: 975 is below 1000, so no discount applies. The server enforces the rule only if it evaluates the rule against the final state of the order, at the moment the money moves.

**Animation: The same cart under v1 and v2 (currency units)**
1. Three items, subtotal 1275. Both versions grant the 10% code: the discount is 127 and the price to pay would be 1148.
2. The speaker (300) is removed. The subtotal drops to 975, below the 1000 threshold.
3. v1 still subtracts the stored 127 and charges 848. v2 re-checks the threshold at checkout and charges the full 975.

Refunds fail the same way. The shop captured (collected) a charge of 120. Version 1 approves any refund up to the original charge, so two refunds of 100 both pass. Version 2 compares each request with the amount left to refund.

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
*Refund checks in Python: v1 compares each refund with the original charge, v2 with the remaining refundable amount.*

```
100 ok ok
100 ok refused
-50 refused refused
refunded v1: 200  v2: 100
```
*Real output. v1 refunds 200 on a charge of 120. Both versions reject the negative amount.*

> **warn:** v2 is right for requests that arrive one at a time. v2 is still wrong when two refunds arrive at the same instant. Both requests can read "120 left to refund" before the server records either one, and both pay out 100. Every check of the form "read a total, decide, write" is also a race condition. Lessons 5 to 9 make the check atomic (one indivisible step).

**Limits on how often a user may use a function.** WSTG-BUSL-05 tests exactly this limit. Its example: "an eCommerce site may only allow a users apply a discount once per transaction". The test asks whether a user can go back to the discount page, apply a second code, or apply the same code again.

The remediation is to enforce the limit where nobody can bypass it. Mark the coupon used "on the database level", or keep "a counter limit per user on the back end or database level".

**Rewards and many accounts.** The OWASP API Security Top 10 (2023) has a whole item for this problem: **API6 Unrestricted Access to Sensitive Business Flows**. One of its scenarios is a ride-sharing app that gives credit for each friend who joins. An attacker scripts the sign-up flow, so every fake friend credits the attacker's wallet.

The flaw is not a bug in any one request. The flaw is that a value-dispensing flow has no limit that a script cannot meet.

The cheat sheet lists controls for value-dispensing features. All of them run on the server:

- **Caps at every layer**: one per action (one bonus per account), one per account (lifetime promo value), one per source (per payment card or device).
- **Stacking rules**: stacking means applying several promotions to one order. Decide explicitly which promotions combine. If the coupon engine stacks by default, "it's probably a bug".
- **Identity signals stronger than an email address** for one-per-person rewards, such as payment-method fingerprints and verified phone numbers. Email addresses are cheap to create in bulk.
- **Audit trails**: log every credit, promo and bonus with the triggering user, the target user, the IP address and the time.
- **Asymmetric cost**: make claiming value slightly harder than ordinary actions, with a short wait or a CAPTCHA. A CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart) is a challenge meant to tell people from bots. The extra step costs a real user one click, and it costs a script a lot.

> **key:** Evaluate every reward rule against the final state of the transaction, at the moment value moves. Record each grant so that nobody can claim it again. A rule that you checked earlier can become out of date.

**Defender view.**

- *Prevent*: recompute discounts at payment time. Cap refunds by the remaining refundable amount. Grant points only on final settlement, and reverse them on cancellation. Enforce one-per-user rules with a database constraint (lesson 9).
- *Detect*: look for orders whose discount no longer matches the rule, and for refund totals above the captured amount. Also look for many accounts that share a device or payment card. Watch for referral chains where the referrer and the referee look like the same person.
- *Respond*: void the value or reclaim it, and close the gap. Then search for every other account that used the gap.

**Quiz:** A shop adds loyalty points when a customer places an order. The shop never removes the points when the customer cancels the order. What is the correct fix?
A. Add a CAPTCHA to the cancel button
B. Show the points balance only after delivery
C. Limit each account to five cancellations a month
D. Grant points only when payment settles, and reverse them on cancellation or refund

*Answer:* D. Grant points only when payment settles, and reverse them on cancellation or refund. The flaw is that the shop grants value before the action is final. Tie the grant to settlement, and reverse the grant on cancellation. Then the points always equal what the customer truly bought. A cancellation limit only slows the abuse. Hiding the balance changes nothing.

**Quiz:** Why does API6 (unrestricted access to sensitive business flows) often survive even when every endpoint has correct authentication and authorization?
A. Because the server permits each request; the harm comes from the volume or automation of a legitimate flow, which no per-request check measures
B. Because API6 bugs are always injection bugs in disguise
C. Because API6 only affects GraphQL APIs
D. Because API keys cannot be rate limited

*Answer:* A. Because the server permits each request; the harm comes from the volume or automation of a legitimate flow, which no per-request check measures. In the referral scenario, every sign-up is a valid request by an authenticated client. The damage comes from repeating the sign-up thousands of times with fake accounts. So the defence must target the flow (caps, identity signals, anti-automation), not one request.

## Lesson 4: Workflows as state machines: skipping, repeating and reordering steps

A checkout has steps: fill the cart, pay, confirm, ship. The browser walks the user through the steps in order. The server, though, receives separate HTTP requests. A sender can send any of them at any time, in any order, as many times as they like.

PortSwigger's "Insufficient workflow validation" lab shows the cost. The shop's order-confirmation request completes whatever is in the cart. It does not check that the customer paid for this cart. So an item that the customer adds after payment ships unpaid.

MITRE names the weakness **CWE-841 Improper Enforcement of Behavioral Workflow**. With this weakness, the product "does not properly ensure that the actor performs the behaviors in the required sequence or timeframe". The OWASP testing guide tests for the weakness in **WSTG-BUSL-06**, Testing for the Circumvention of Work Flows.

A **workflow** is a sequence of steps that only makes sense in order. A **state machine** is the tool that makes the order enforceable. The object (an order, a login, a password reset) is always in exactly one named **state**. A table lists the allowed **transitions**. A transition is an action that moves the object from one state to another. The server refuses anything that is not in the table.

The idea comes from computing theory, but for a web app it is simple. Store the current state on the server. On every request, check that the current state allows the requested action. The OWASP cheat sheet gives a minimal pattern:

1. When the workflow starts, create a record with the initial state.
2. Each step checks the current state, acts, and moves to the next state.
3. The server rejects a request that does not match the current state.
4. Terminal actions (submit order, transfer funds) run only from exactly the right state.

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
*Real output. In both scenarios, v1 ships a jacket that nobody paid for. The fixed v2 refuses the late add and the skipped payment, and ships only what the customer paid for.*

Why v2 works: the state lives in server storage that the client cannot write. The server checks every action against that state. Also, v2 ships `paid_for`, which is the cart as it was at the moment of payment. v2 does not ship whatever the cart holds later. The cheat sheet's other rules for workflows:

- **Do not use hidden form fields as state**. A hidden `step=3` or a readable cookie is input that the client can set to anything.
- **Reject replays of completed steps**, especially one-time steps such as applying a sign-up bonus or redeeming a voucher.
- **Expire partial states**. A half-finished verification or transfer left open for weeks is an inconsistency that someone can find later.

**The same bug in logins.** Two-factor authentication (2FA) is a workflow: password, then code, then the account. PortSwigger has a "2FA simple bypass" lab. The tester logs in with a known password and then requests the account page directly, skipping the code page. The server had already treated the session as logged in.

The authentication course covered how multi-factor authentication (MFA) works. This lab shows how MFA fails when only a redirect enforces the second step.

James Kettle is Director of Research at PortSwigger. Kettle describes a worse case that Kettle found by accident. After login, the application showed a role selection page. The application **initialised every session with administrator privileges**.

The application overwrote those privileges only when the browser fetched the role page. So anyone who skipped that page kept super-admin rights. Kettle's lesson: the mistake had been to assume that a GET request did not change state.

> **key:** Enforce workflows as explicit state machines on the server. For every request, ask one question: does the object's current state allow this action? If only the user interface enforces the order, then the server does not enforce the order at all.

**Defender view.**

- *Prevent*: keep state on the server, with a transition table. Start sessions with **no** privileges, and grant privileges only after each step completes. The principle is fail safe, which the access control course called deny by default. Make terminal actions re-check everything they depend on.
- *Detect*: look for requests for step N with no step N-1 in the same session, and for confirmations without a matching payment event. Also watch the 409 responses from the state check.
- *Respond*: find orders or accounts that reached a final state without the required events, and reverse them.

**Quiz:** A password reset has three steps: request, enter emailed code, set new password. The set-password endpoint only checks that a `reset_user` value exists in the session. What can go wrong?
A. Nothing, because the session is server-side
B. An attacker can brute force the emailed code faster
C. An attacker can skip the code step: after step 1, a request straight to step 3 sets the password without the code
D. The new password might be too short

*Answer:* C. An attacker can skip the code step: after step 1, a request straight to step 3 sets the password without the code. Step 1 put reset_user in the session. So step 3 accepts the request, even though step 2 (proving control of the email) never happened. Step 3 must check that the session's reset is in the code-verified state, not only that the reset exists.

**Quiz:** In Kettle's role-selection case, which design choice would have made the skipped page harmless?
A. Hiding the application links until the user chooses a role
B. Starting each session with no privileges and granting the chosen role only when the role request succeeds
C. Redirecting to /role with a 302 instead of a 301
D. Using POST instead of GET for the role page

*Answer:* B. Starting each session with no privileges and granting the chosen role only when the role request succeeds. The bug was a fail-open default: sessions began as admin, and the application downgraded them later. Start with nothing, and add privileges as each step completes. Then a skipped step leaves the user with less access, not more.

## Lesson 5: Race conditions from zero: concurrency, the race window and TOCTOU

Emin Gün Sirer is a Cornell computer science professor who works on distributed systems. Sirer explained the next bug class with cash machines. Copy your bank card and give the copy to a friend. Synchronise watches. Then you both withdraw 100 at two ATMs at the same moment. Both machines read your balance of 1000, both compute 900, and both write 900.

Both machines hand out 100. The account says 900, but you hold 200 in notes. A real bank's systems prevent this attack. Sirer's point was that plenty of web applications do not.

Sirer's story shows a **race condition**: the result depends on the timing of two operations that run at the same time. The program behaves correctly when requests arrive one by one, and wrongly when they overlap.

MITRE's entry is **CWE-362 Concurrent Execution using Shared Resource with Improper Synchronization**. The entry describes code that needs "temporary, exclusive access to a shared resource". But "a timing window exists in which the shared resource can be modified by another code sequence operating concurrently".

Why do requests overlap at all? A web server does not finish one request before it starts the next. Depending on the stack, it runs one of these:

- many **threads** (parallel lines of execution inside one process)
- many **processes**
- many servers behind a load balancer
- an **event loop** that switches between requests whenever one request waits for the database. Node.js, the runtime that runs JavaScript on servers, works this way.

Kettle summarises the usual setup: "multiple threads, all reading and writing from a single, shared database". Whatever the mechanism, two requests for the same account can be in progress at once.

The data that the two requests touch is the **shared resource**: a balance row, a coupon record, a session. The code between the read and the write-back is a **critical section**. A critical section is only safe if it runs as if nobody else exists. CWE-362 names the two properties that it needs:

- **Exclusivity**: nobody else can modify the resource until the sequence finishes.
- **Atomicity**: the sequence behaves as one indivisible step.

Most web races have one shape, **check then act**:

1. Read some state (balance is 100, coupon unused).
2. Decide based on the state (100 is enough, so allow).
3. Write a change (subtract 100, mark coupon used).

The state you checked can change between steps 1 and 3. MITRE's name for this case is **CWE-367 Time-of-check Time-of-use (TOCTOU) Race Condition**. In MITRE's words, the product "checks the state of a resource before using that resource". But "the resource's state can change between the check and the use in a way that invalidates the results of the check".

People read the acronym as "time of check to time of use" (also written TOCTTOU). The **race window** is the stretch of time in which a second request can get in. In James Kettle's research (introduced in lesson 4), such windows last "often around 1ms" ([Smashing the state machine](https://portswigger.net/research/smashing-the-state-machine)). 1 ms is a thousandth of a second, for example the time between two queries to the database.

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
*Five threads withdraw 100 from a shared balance of 100. The sleep takes the place of a database round trip. It widens the window so that the demo is repeatable.*

**Predict:** Five withdrawals of 100 start at the same moment against a balance of 100. In withdraw_unsafe, how many succeed, and what is the final balance?

*Answer:* All five succeed: **paid out 500, balance -400**. With the lock, exactly one succeeds: **paid out 100, balance 0** (real output, the same on every run).

Each unsafe thread checked `balance >= amount` while the balance was still 100. Then the thread slept, and then it subtracted. By the time of the first subtraction, all five threads had already passed the check. The lock makes check and subtract one step. The second thread cannot even read the balance until the first thread has finished its write.

**Animation: Two requests, one balance of 100: where the window is**
1. Request A checks the balance (100, enough) and starts its database round trip. The race window opens: A has decided but not yet written.
2. Request B arrives inside the window. It also reads 100 and passes the same check. Both have now decided to pay.
3. A writes: balance 0. Too late to matter, because B's decision was based on the old value.
4. B writes: balance -100, and 200 has been paid from 100. With a lock, B would have waited at its check until A finished, then read 0 and refused.

The damage takes two forms, depending on how the code does the write:

- If each request writes `balance = balance - 100`, the balance goes **negative**, as here. At least the books show that something is wrong.
- If each request writes the value it computed earlier (`balance = 0`), the later write overwrites the earlier one. The result is a **lost update**. The balance reads a plausible 0, while the system has paid out 500. Nothing looks wrong until someone reconciles the payouts. Lesson 9 runs both forms against a real database.

The `time.sleep(0.01)` call makes the window 10 ms, so the demo is repeatable. Real windows are often around 1 ms. A 1 ms window sounds safe, and it is not (lesson 11).

TOCTOU also exists in file systems: a program checks a file, then someone swaps the file before the program opens it. The separate course "OS security, privilege and isolation" covers that side. This course stays with web applications and databases.

> **key:** Check-then-act on shared state is safe only if the check and the act happen as one atomic step. Making the code "fast" shrinks the window, but it does not close the window.

**Defender view.**

- *Prevent*: find every check-then-act on shared state (balances, counters, one-time flags, sessions). Make each one atomic where the state lives.
- *Detect*: watch invariants that should never break but do, such as a negative balance or a one-time action recorded twice. A broken invariant is the clearest signal that a race happened.
- *Respond*: treat a broken invariant as an incident, not a data glitch. Find the requests that overlapped, and fix the code path, not only the row.

> **warn:** A lock inside one process (threading.Lock here) protects only the threads in that process. A web app with several worker processes or servers needs the lock where the state lives, usually in the database (lesson 9).

**Quiz:** Which code shape is a TOCTOU race in a web application?
A. Reading a product description and rendering it
B. Hashing a password with bcrypt before storing it
C. Reading whether a gift card is unredeemed, then in a later statement marking it redeemed and crediting the user
D. Sending a confirmation email after the database commits an order

*Answer:* C. Reading whether a gift card is unredeemed, then in a later statement marking it redeemed and crediting the user. The gift card code checks a state (unredeemed) and later acts on it (mark and credit) in separate steps. So two requests can both pass the check. Reading for display and hashing do not decide anything. Sending an email after a commit acts on state that is already final.

**Quiz:** In the lost-update variant, five withdrawals of 100 succeed, and the final balance reads 0. Why is this result worse than ending at -400?
A. The balance looks valid, so nothing flags the 400 paid out without funds until someone reconciles the payouts
B. It is not worse, both lose the same amount
C. Because the database cannot store 0
D. Because the user can withdraw again

*Answer:* A. The balance looks valid, so nothing flags the 400 paid out without funds until someone reconciles the payouts. With -400, the system visibly breaks an obvious invariant (balance never negative). With 0, the account looks normal. The loss hides in the difference between recorded payouts and the balance, and only reconciliation finds it.

## Lesson 6: Limit overrun: one coupon, one balance, many parallel requests

The most common web race is the **limit overrun**. A rule says "at most N", and parallel requests get past the rule. Kettle's paper ([Smashing the state machine](https://portswigger.net/research/smashing-the-state-machine)) gives the classic example. Two threads "simultaneously query a database and confirm that the TOP10 discount code hasn't been applied to the cart, then both attempt to apply the discount". Step by step, the server does three things:

1. It checks that this code has not been applied yet.
2. It applies the discount to the order total.
3. It records in the database that the code has been used.

Send the request twice in a row, and the second request stops at step 1. Send the request twice at almost the same instant, and both requests pass step 1 before either reaches step 3. Kettle calls the moment between steps 1 and 3 a **sub-state**: "a short-lived state that an application transitions through while processing a single request, and exits before the request completes". Here the sub-state is "code checked but not yet recorded".

Kettle's paper lists typical targets that have the same shape:

- redeeming a gift card more than once,
- applying one discount code repeatedly,
- rating a product many times,
- withdrawing or transferring more money than the balance,
- reusing one CAPTCHA solution,
- getting around an anti-brute-force **rate limit** (the limit's own counter is a check-then-act).

Node.js shows the problem even without threads. Node runs your JavaScript on one thread. But every `await` returns control to the event loop. The event loop then runs code from other requests until the awaited database call returns. Kettle notes that single-threaded systems like Node are "slightly less exposed, but can still end up vulnerable". In the example below, the fake database takes 5 ms per call, like a network round trip.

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
*A one-time coupon in Node.js: a check, then an await, then the update. Promise.all starts five calls at once and waits for all of them. Save the code as an .mjs file (an ES module), because it uses await at the top level.*

```
applied, applied, applied, applied, applied
cart total: 50
```
*Real output (node 22). The code redeems a one-time 10-off coupon five times. The cart drops from 100 to 50.*

**Animation: Five coupon requests, one event loop, one database**
1. Five POST /coupon requests arrive together. Each handler starts and immediately awaits the database: has user 7 used TEN-OFF?
2. The database answers all five reads before any write happens: not used, not used, not used...
3. Each handler, resuming in turn, subtracts 10 and records the redemption. The record arrives too late to stop anyone.
4. Five success responses. Sent one after another, the same requests give one success and four 'already used'.

The first fix to try in Node is to **claim before awaiting**. Check and mark in the same synchronous step, then do the slow work. No other JavaScript runs between two lines that have no `await` between them. So five parallel requests now give one success.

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
*Real output. The claim-first version gives the right answer in parallel, inside one Node process.*

> **warn:** Claim-first works only because the Set lives in this one process. Suppose you run two Node processes or two servers, or you keep the state in a real database. Then the check and the claim are separate network calls again. The durable fix puts the claim where the state is: a unique constraint or a conditional update in the database (lesson 9).

Two measures do **not** fix a limit overrun. Egor Homakov, a security researcher, named both in the write-up of the next lesson's case: "limiting number of requests per IP/account/action" and "making a random delay".

A rate limit counts requests. If 20 requests arrive in the same millisecond, the limit can count all of them before it refuses any. Also, the rate-limit counter itself is a check-then-act. A random delay only moves the race window. Homakov's own conclusion was that "the only right way" is a pessimistic lock (a lock that makes other requests wait before they can check). Lesson 9 shows the pessimistic lock alongside the other database tools.

**Defender view.**

- *Prevent*: make every limit an atomic operation on the shared state (lesson 9). Give one-time actions a uniqueness rule that the database enforces.
- *Detect*: watch for a one-time action that succeeded more than once for the same user and object. Also watch for several identical requests from one user within a few milliseconds. A third sign is a mix of successes and "already used" responses for the same code in the same instant.
- *Respond*: reverse the duplicate grants. Then fix the endpoint and test it again with parallel requests, not sequential ones.

**Quiz:** A team protects a gift-card redemption endpoint with a rate limit of 5 requests per second per account. Does this rate limit stop a limit-overrun race?
A. Yes, five requests are too few to race
B. Yes, rate limits make requests sequential
C. No, because rate limits only apply to login endpoints
D. No: up to five redemptions can still land in the same window, and simultaneous requests can overrun the rate-limit counter itself

*Answer:* D. No: up to five redemptions can still land in the same window, and simultaneous requests can overrun the rate-limit counter itself. Two requests are enough for a race. A rate limit decides how many requests the server processes, not whether the check and the redemption are atomic. Kettle's paper even lists anti-brute-force rate limits as a limit-overrun target.

**Quiz:** Why did the claim-first Node version give the right result with five parallel requests?
A. Because Promise.all runs promises one at a time
B. Because the check and the claim run with no await between them, so no other request's code can run in between, in this single process
C. Because Sets are thread-safe in every language
D. Because the fake database became faster

*Answer:* B. Because the check and the claim run with no await between them, so no other request's code can run in between, in this single process. Node switches to code from other requests only at an await. One synchronous step for the check and the claim makes them atomic inside one process. That guarantee disappears as soon as the state lives in a database that several processes share.

## Lesson 7: Case: Starbucks gift cards and two browser sessions (2015)

On 21 May 2015, Egor Homakov published "Hacking Starbucks for unlimited coffee". Homakov is a security researcher, and they wrote the post on the blog of the security firm Sakurity. Starbucks.com let customers register gift cards to an account and check balances. Customers could also **move money between their own cards**. Homakov bought three cards worth 5 dollars each to test the transfer feature.

The transfer was a two-step workflow:

1. The first request, `POST /step1?amount=...&from=wallet1&to=wallet2`, saved the transfer details in the user's **session**. The session is the server-side record tied to the session cookie, from the web security model course.
2. The second request, `POST /step2?confirm`, performed the transfer and cleared the session.

So a second confirmation in the same session failed, because the details were gone.

The session-clearing step looks like protection against a second transfer. But the step does not protect the balance, because the balance does not live in the session. Homakov's bypass used **the same account from two browsers**, which means two different session cookies:

1. In session 1, prepare a transfer from card 1 to card 2.
2. In session 2, prepare the same transfer.
3. Send both confirmations at the same moment.

Each confirmation saw a valid prepared transfer and a card balance that covered the transfer. The first five attempts failed. The sixth attempt produced **two transfers of 5 dollars from a card holding 5 dollars**. The three cards, worth 15 in total, were now worth 20.

**Animation: Two sessions, one card balance**
1. Session 1 prepares a transfer of 5 from card 1 to card 2. The details go into session 1's server-side record.
2. Session 2, the same account in another browser, prepares the same transfer. Its own session record is separate, so nothing conflicts yet.
3. Both confirmations are sent at once. Each handler reads card 1's balance (5), finds it sufficient, and moves on before the other has debited.
4. Both transfers are written. Card 2 gains 10 from a card that held 5. Clearing each session afterwards protected nothing, because the shared balance was never locked.

Homakov then proved that the credit was real. At a Starbucks on Market Street, they spent 16.70 dollars with cards that had held only 15 dollars before the race. (The most expensive item on offer was a sandwich.) Then they deposited 10 dollars from a credit card. As they put it, they did not want the US justice system to jail them over 1.70.

The disclosure was harder than the bug. Homakov emailed Starbucks' information security address on **23 March** and got an answer only on **29 April**. Homakov writes about "trying really hard to find anyone who cares". After that effort, Starbucks fixed the bug in about ten days. Homakov also writes that a Starbucks employee called them and mentioned "fraud" and "malicious actions" rather than thanks.

Homakov also estimated the impact. Someone could silently generate credit on cards bought around the world and sell the credit at a discount. Homakov said that this plan "would easily make me a couple of millions of dollars". They call the figure a guess that depended on whether Starbucks tracked gift card balances.

**What went wrong, in this course's terms.**

- The transfer was a **check-then-act** on card 1's balance with no lock. That is a limit overrun (lesson 6).
- The defence used the **wrong storage layer**. Clearing the session stops a second confirmation *in that session*. But the resource being spent is the card balance, and every session of the account shares that balance. Kettle's defence list says so directly: "Don't attempt to use one data storage layer to secure another. For example, sessions aren't suitable for preventing limit-overrun attacks on databases."
- The site enforced the state machine (prepare, then confirm) per session. But the invariant (card balance never below zero) was about the card.

Homakov recommended a **pessimistic lock** as the fix. Lock card 1's row while you check and debit it (`SELECT ... FOR UPDATE`, lesson 9). Then a second confirmation waits, sees 0 and refuses.

> **key:** Protect the resource being spent, not the path to it. A one-time flag in the session, a disabled button or a cleared form each guard one route to the balance. A lock or an atomic update on the balance itself guards every route.

> **tip:** The legal line from the security basics course applies even to small sums. Homakov tested only their own cards and paid the difference back. They still got a call about fraud. Test only systems that you own or have written permission to test. Prefer companies with a published disclosure policy.

**Defender view.**

- *Prevent*: debit and credit in one database transaction, with the source row locked or a conditional debit (`WHERE balance >= amount`). Add a constraint so that balances cannot go negative. Make the confirmation idempotent, so that a replay does nothing.
- *Detect*: watch for two confirmations for the same source card within milliseconds, from different sessions of one account. Also watch for card balances that do not equal the sum of their ledger entries (lesson 14).
- *Respond*: freeze the cards involved and reverse the excess transfers. Publish a security contact, so that the next researcher does not need five weeks to find you.

**Quiz:** Starbucks cleared the session after each confirmed transfer. Why did that step not stop Homakov's race?
A. Because the session cookie was not marked HttpOnly
B. Because the race used two different sessions of the same account, and the balance being spent is shared across sessions
C. Because the confirmation used GET instead of POST
D. Because gift card numbers were guessable

*Answer:* B. Because the race used two different sessions of the same account, and the balance being spent is shared across sessions. Clearing session 1 affects only session 1. The card balance lives in the database, and every session of the account can reach it. So two sessions can each run one confirmation at the same moment. The control protected the path, not the resource.

**Quiz:** Which change would have fixed the Starbucks transfer most directly?
A. Requiring a CAPTCHA on step 1
B. Adding a random delay before step 2
C. Limiting each account to one browser
D. Debiting card 1 with a conditional or locked update in the same transaction as the credit, so a second transfer sees the new balance

*Answer:* D. Debiting card 1 with a conditional or locked update in the same transaction as the credit, so a second transfer sees the new balance. The bug is an unlocked check of a shared balance. A locked or conditional debit makes the check and the act one step, whatever path the requests take. CAPTCHAs and delays change only the timing. A limit of one browser per account cannot be enforced, and it does not matter for a second session.

## Lesson 8: Case: Flexcoin and Poloniex, the bitcoin banks that raced (2014)

Flexcoin called itself "the bitcoin bank". Customers kept bitcoin in accounts and could move it to other Flexcoin users. They could also withdraw it to the bitcoin network. Two terms matter here:

- A **hot wallet** holds coins whose keys sit on an internet-connected server, so the service can pay withdrawals automatically.
- **Cold storage** keeps coins on devices that are not connected to the internet, as The Guardian described it. So no web request can reach those coins.

On **3 March 2014**, Flexcoin's home page announced that it was shutting down: "On March 2nd 2014 Flexcoin was attacked and robbed of all coins in the hot wallet." The attacker took **896 BTC**. (BTC is the usual abbreviation for bitcoin as a unit.) The Guardian valued the coins at about GBP 365,000. The statement went on: "As Flexcoin does not have the resources, assets, or otherwise to come back from this loss, we are closing our doors immediately."

Flexcoin promised coins back only to users who had asked for cold storage. Per The Guardian, those users paid a 0.5% fee for cold storage.

On **4 March**, Flexcoin explained how the attack happened. The attacker logged in under a newly created username and deposited coins to it. Then the attacker waited for 6 **confirmations**. Per bitcoin.org, a transaction gets a confirmation when a block includes it, and one more for each later block. More confirmations make a reversal unlikely. Then:

"The attacker then successfully exploited a flaw in the code which allows transfers between flexcoin users. By sending thousands of simultaneous requests, the attacker was able to 'move' coins from one user account to another until the sending account was overdrawn, before balances were updated."

"This was then repeated through multiple accounts, snowballing the amount, until the attacker withdrew the coins."

The attack is lesson 6's limit overrun on an internal transfer. Each request checked the sender's balance before any of the parallel debits landed. The internal transfer looked harmless, because no coins left Flexcoin. But the withdrawal system pays out against internal balances. So the inflated internal balances inflated what the attacker could withdraw from the hot wallet.

**Animation: Snowballing, in a toy model (not Flexcoin's real figures)**
1. Simplified model: the attacker starts with 1 coin, and in each round 4 parallel transfers of the full balance succeed before any debit lands.
2. Round 1: four transfers of 1 coin each reach a second account. It now holds 4; the first account is overdrawn to -3.
3. Round 2: the 4 coins are raced onward in the same way. The next account holds 16.
4. Rounds 3 and 4: 64, then 256. Growth is multiplied by the number of parallel successes each round, until the total is withdrawn from the hot wallet.

**Poloniex, the same week.** The Guardian reported news from Poloniex, a bitcoin exchange, on the day that Flexcoin explained its loss. Poloniex admitted that thieves had stolen **12.3% of its reserves**. Poloniex said it would run as a fractional reserve (holding less than it owed customers) until it repaid the loss. Sirer wrote about both cases in an April 2014 post on the blog Hacking, Distributed. The post said that Poloniex "suffered from the exact same bug", and that unlike Flexcoin, Poloniex stayed in business.

Sirer's diagnosis went beyond one bug. Sirer argued that the attackers "did not do anything they were not allowed to do". Authentication was fine (the exchanges used two-factor login), and authorization was fine too. In Sirer's words, "the hackers simply got it to do what it was programmed to do, a lot faster than normal".

The post blamed what it called first-generation NoSQL data stores (non-relational databases), and it named MongoDB. In Sirer's view, these data stores did not give the code the transactions and atomic operations it needed. The post also said that typical security audits "may not uncover these flaws". Treat the database part as Sirer's analysis. Flexcoin's statement names the flaw but not the database.

**Animation: Flexcoin and Poloniex, March 2014**
1. 2 March: the attack. Thousands of simultaneous internal transfers, then a withdrawal of 896 BTC from the hot wallet.
2. 3 March: Flexcoin posts that it was robbed of all coins in the hot wallet and closes immediately. Cold storage coins are safe.
3. 4 March: Flexcoin explains the race in internal transfers. The Guardian reports the same day that Poloniex lost 12.3% of its reserves.
4. Afterwards: Poloniex keeps operating on a fractional reserve; Flexcoin stays closed. Sirer's April 2014 post links both to the same class of bug.

> **key:** Internal balances are money. A transfer between two users of the same service can drain the service if the debit is not atomic. The reason is that every later withdrawal trusts those balances.

**Lessons for defenders.**

- **Atomic debits**: put the check and the debit in one statement or one locked transaction (lesson 9). Add a constraint so that a balance cannot go below zero. Then a missed race fails with a visible error instead of overdrawing the account.
- **Limit what an attack can reach**: keep most funds in cold storage. Keep in the hot wallet only what daily withdrawals need. Flexcoin's cold storage was the only part that survived.
- **Reconcile**: compare the sum of customer balances with the coins that the service holds. Also compare each balance with the sum of its ledger entries. Do both checks often enough to catch a gap before withdrawal (lesson 14).
- **Delay new money**: new accounts, fresh deposits and sudden chains of internal transfers followed by a withdrawal deserve delays or review before coins leave.

*Detect*: watch for thousands of transfer requests from one account within seconds, any negative balance, and a ledger that disagrees with a balance. *Respond*: halt withdrawals first, because withdrawal is the step that turns an internal error into a real loss. Then reconcile and reverse.

**Quiz:** Flexcoin's flaw was in transfers between its own users. Why did that let the attacker take coins from the hot wallet?
A. Because internal transfers sent coins on the bitcoin network
B. Because the hot wallet keys were stored in user accounts
C. Because withdrawals pay out against internal balances, so inflated balances became real withdrawals
D. Because cold storage was empty

*Answer:* C. Because withdrawals pay out against internal balances, so inflated balances became real withdrawals. Internal transfers change only numbers in Flexcoin's database. But those numbers decide how much each user may withdraw. The attacker overdrew the sender while crediting the receiver, so the new balances were backed by nothing. The withdrawal system then paid out those balances from the hot wallet.

**Quiz:** Sirer argued that the Flexcoin attackers "did not do anything they were not allowed to do". What does that claim mean for testing?
A. A test must send the allowed requests concurrently and check the invariant (no overdraft); per-request permission checks cannot see this bug
B. Authorization tests alone would have found the bug
C. Only code review can find race conditions
D. Two-factor authentication prevents race conditions

*Answer:* A. A test must send the allowed requests concurrently and check the invariant (no overdraft); per-request permission checks cannot see this bug. Each transfer was permitted for that user, so any test that checks one request at a time passes. The bug appears only when the same allowed request runs many times at once. A concurrency test does exactly that (lesson 13).

## Lesson 9: Fixing races in the database: atomic updates, locks, constraints

Every case so far kept its shared state in a database, so the fix belongs in the database. This lesson runs the withdrawal race against PostgreSQL 17, a widely used open-source relational database. Five connections start at the same instant. Then the lesson fixes the race in four ways.

First, a term. A **transaction** is a group of statements that the database treats as one unit. PostgreSQL's glossary lists the **ACID** properties (Atomicity, Consistency, Isolation, and Durability) that transactions aim for. **Atomicity** means "either all its operations complete as a single unit or none do".

Here is the trap: atomicity is about failure, not about other users. An **isolation level** is the rule for what one transaction can see of other transactions. PostgreSQL's default isolation level is Read Committed, where each statement "sees a snapshot of the database as of the instant the query begins to run". So a `SELECT` followed later by an `UPDATE` leaves a race window, even inside one transaction. In that window, another transaction can read the same old value. For exactly this reason, Homakov listed "using DB transactions in a wrong way" among the false fixes.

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
*The test harness, saved as common.py (psycopg is the PostgreSQL driver for Python). It creates a fresh table that holds one account with balance 100. A barrier then releases five connections together.*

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
*Two vulnerable withdrawals (vuln.py). The check happens in Python, and the write happens in a later statement.*

```
read_then_debit        ['paid', 'paid', 'paid', 'paid', 'paid'] balance=-400
read_then_overwrite    ['paid', 'paid', 'paid', 'paid', 'paid'] balance=0
```
*Real output (PostgreSQL 17.11). Both versions pay five times. The second version hides the overpayment as a lost update.*

Both versions open a transaction, and both fail. Every connection reads 100 before any write, so all five pass the Python `if`. Then `read_then_debit` subtracts 100 five times, and the balance ends at -400. `read_then_overwrite` writes its computed value (0) five times. So the books balance at 0, while the code has paid out 500. The result is the lost update from lesson 5, now in a real database.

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
*Fix 1 is a conditional UPDATE. Fix 2 is SELECT ... FOR UPDATE (fix_a.py).*

```
conditional_update     ['paid', 'refused', 'refused', 'refused', 'refused'] balance=0
for_update             ['paid', 'refused', 'refused', 'refused', 'refused'] balance=0
```
*Real output. Both fixes allow exactly one withdrawal.*

**Fix 1, the conditional update**, moves the check into the write: `UPDATE ... WHERE id = 1 AND balance >= 100`. PostgreSQL's documentation explains why the conditional update is safe at Read Committed. A second updater that finds the row being changed "will wait for the first updating transaction to commit or roll back". Then "the search condition of the command (the WHERE clause) is re-evaluated to see if the updated version of the row still matches".

After the first debit, the balance is 0, so the condition fails and the row count is 0. The application must check that count.

**Fix 2, the row lock**, uses `SELECT ... FOR UPDATE`. The statement "causes the rows retrieved by the SELECT statement to be locked as though for update". Other transactions that try to lock or update those rows "will be blocked until the current transaction ends". After that, they see the new value.

The row lock is the **pessimistic lock** that Homakov recommended. It is pessimistic because it assumes a conflict and blocks first. Use a row lock when the decision needs logic that one UPDATE cannot express.

**Animation: SELECT ... FOR UPDATE: the second transaction waits, then sees 0**
1. T1 locks the account row with SELECT ... FOR UPDATE and reads 100. It now holds the row until it commits.
2. T2 asks for the same lock and is blocked. Unlike the vulnerable version, it has not read anything yet, so it cannot decide on a stale value.
3. T1 debits and commits at 10 ms. The lock is released and the row now holds 0.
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
*Fix 3 is a UNIQUE constraint for one-per-user actions. Fix 4 is SERIALIZABLE isolation.*

```
unique_redeem          ['applied', 'duplicate', 'duplicate', 'duplicate', 'duplicate'] balance=100
serializable           ['paid', 'retry', 'retry', 'retry', 'retry'] balance=0
```
*Real output. In the first run the balance stays 100, because redeeming does not touch the balance.*

**Fix 3, a uniqueness constraint**, turns "has this user redeemed this code?" into a rule that the database enforces on insert: `UNIQUE (user_id, code)`. Only one of five parallel inserts can create the row. The other inserts fail with a unique violation, and the app reports them as already used. Grant the discount only after the insert succeeds.

**Fix 4, SERIALIZABLE isolation**, keeps the vulnerable code shape. But it asks the database to make concurrent transactions behave as if they ran one at a time. PostgreSQL gets this result by aborting the losing transactions with a serialization failure, SQLSTATE `40001` (SQLSTATE is the standard SQL error code). The documentation is explicit that applications "must be prepared to retry transactions due to serialization failures". Applications should also "retry the whole transaction from the beginning". Here a retry would read 0 and refuse.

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

The OWASP cheat sheet has a table of patterns. Here is that table, plus what this lesson ran:

- Read-modify-write on one row: `SELECT ... FOR UPDATE` then `UPDATE`, in one transaction.
- Conditional decrement: `UPDATE ... WHERE value >= amount`, then check the affected row count.
- One-per-user bonus: a unique constraint on (user_id, bonus_type).
- Consistency across several rows: a serializable transaction with retry logic.
- Whole-row edit without a lock: **optimistic locking** (a check at write time that nobody changed the row since you read it). The statement is `UPDATE ... SET version = version + 1 WHERE id = 1 AND version = <version read>`. A result of 0 rows means someone else won, so read the row again and retry. Many ORMs (object-relational mappers: libraries that map database rows to objects) offer optimistic locking as a version column.

Kettle's defence list adds these design rules:

- Make sensitive state changes atomic "by using the datastore's concurrency features".
- Use integrity features like uniqueness constraints as defence in depth.
- Never use one storage layer (the session) to secure another (the database).
- Remember that an ORM that hides transactions takes on full responsibility for them.

> **key:** Put the check inside the write, or lock before you read, or let a constraint say no. Then make the database refuse the bad end state too, with CHECK and UNIQUE. A race that you missed then fails with a visible error instead of a payout.

> **warn:** "It is in a transaction" is not a race fix by itself. At Read Committed, a SELECT then an UPDATE in one transaction still race. You need a lock, a conditional write, a constraint, or SERIALIZABLE with retries.

**Defender view.**

- *Prevent*: use one of the four patterns on every check-then-act that guards value or access. Add CHECK and UNIQUE constraints as backstops.
- *Detect*: constraint violations and serialization failures in the database log are a useful signal. For example, a burst of unique violations on the redemptions table means someone is racing the coupon.
- *Respond*: if someone has raced an endpoint, query for rows that break the invariant, before and after the fix. Such rows include duplicate grants and negative or mismatched balances (lesson 14).

**Quiz:** At PostgreSQL's default isolation level, which statement correctly stops five parallel withdrawals of 100 from a balance of 100?
A. SELECT balance in one statement, check it in Python, then UPDATE balance = balance - 100, all in one transaction
B. UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100, then check the affected row count
C. UPDATE accounts SET balance = :computed_value WHERE id = 1, with the value computed in Python
D. Running the SELECT twice to make sure the balance is still 100

*Answer:* B. UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100, then check the affected row count. The conditional UPDATE re-evaluates its WHERE clause after it waits for a concurrent updater, so only one debit matches. A check in Python followed by a debit is the vulnerable read_then_debit. A write of a value computed in Python is the lost update. A second read does not close the race window.

**Quiz:** An app uses SERIALIZABLE isolation and logs SQLSTATE 40001 errors but returns them to users as "transfer failed". What is missing?
A. Nothing, a failed transfer is the safe outcome
B. A switch back to Read Committed
C. A retry of the whole transaction from the beginning, as PostgreSQL's documentation requires
D. A FOR UPDATE on every SELECT

*Answer:* C. A retry of the whole transaction from the beginning, as PostgreSQL's documentation requires. Serialization failures are expected under SERIALIZABLE: the database aborted one transaction to keep the result consistent. A retry of the whole transaction gives honest users their transfer, and it gives a racing duplicate a correct refusal. Returning the error is safe, but it makes ordinary concurrent use fail.

## Lesson 10: Idempotency keys: safe retries, and what they do not stop

Not every duplicate request is an attack. A user double-clicks Pay. A phone loses signal after it sends a request, and the app sends the request again. A background job times out, and the system retries the job.

The IETF (Internet Engineering Task Force, which writes internet standards) has a draft on idempotency keys. The draft describes the problem. After a timed-out POST, "the client is left uncertain about the status of the resource". The client also "does not know if it can safely retry the request".

**Idempotent** means having the same effect however many times it is applied. The word comes from Latin *idem*, "same", plus *potent*, "having power". [Wiktionary](https://en.wiktionary.org/wiki/idempotent) traces the term to Benjamin Peirce, a mathematician, in 1870.

HTTP defines the term in the standard RFC 9110 (RFC: Request for Comments, the IETF's numbered series). A method is idempotent "if the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request". PUT, DELETE and the safe methods (GET, HEAD, OPTIONS and TRACE) are idempotent. POST and PATCH are not. A payment is usually a POST.

An **idempotency key** makes one POST safe to repeat. The client generates a unique value for each intended operation and sends the value in an `Idempotency-Key` header. The draft recommends a UUID (a universally unique identifier, usually random). The server remembers each key and what happened:

- **First time** the server sees the key: do the work, and store the result with the key.
- **Retry after completion**: do not repeat the work. Return the stored result.
- **Retry while the first request is still running**: reply **409 Conflict** (the draft's choice).
- **Same key, different request body**: reply **422 Unprocessable Content**, because the client is misusing the key.

Stripe, the payments company, documents the same contract for its v1 API:

- Every POST request can carry a key: "all POST requests accept idempotency keys".
- Keys are "up to 255 characters long".
- Stripe "compares incoming parameters to those of the original request and errors if they're not the same".
- Stripe may prune stored keys once they are at least 24 hours old. After that, a reused key counts as new.

The header is still an Internet-Draft (version 08, October 2026), not an RFC.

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
*A minimal idempotency layer in Python and PostgreSQL (idem_core.py). The primary key of the key table is (user_id, key).*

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
*The scenario runner. It sends two copies at once, then a late retry, then a reused key with a new body, then two fresh keys.*

```
double click: ['201 created: charge 1', '409 original still in progress']
retry later: 200 replayed: charge 1
same key, new body: 422 key reused with a different body
new key each time: 201 created: charge 2 | 201 created: charge 3
charges made: 3
```
*Real output. The first three lines are the honest-retry cases, and they make one charge. The fourth line shows the weakness.*

The layer works because step 1 **claims the key before it does any work**. Step 1 uses an `INSERT ... ON CONFLICT DO NOTHING` against a primary key. So the database guarantees that only one request can own a key (lesson 9's uniqueness pattern again). The body hash binds the key to one exact request.

The code scopes keys by `user_id`, which the OWASP cheat sheet also requires. The cheat sheet says to scope keys "to the authenticated caller and operation" and to bind them to the parameters. It also says to "authorize the request before returning a cached result; possession of a key is not authorization". Without these rules, one user could guess a key and replay another user's stored response.

A production version must close two more gaps. Both come from the cheat sheet:

- Decide what happens if the server crashes after charging but before marking the key done. A row stuck in 'started' needs recovery. As the cheat sheet says, "A local database transaction alone cannot make an external side effect atomic with saving its result".
- Set a retention window. After the window ends, delete old keys, and reconcile outcomes before any resubmission.

> **warn:** Look at line four of the output. The client chooses the idempotency key. So an attacker who races a coupon or a withdrawal sends a different key with each request. Keys make honest retries safe, but they do nothing for limits. The limit itself still needs lesson 9's atomic check.

> **key:** Use idempotency keys so that retries and double clicks cause one effect. Use atomic database checks so that many different requests cannot exceed a limit. The two tools solve different problems, and a payment flow needs both.

**Defender view.**

- *Prevent*: require keys on POSTs that move money. Store the keys per user with a body hash, and claim each key before you act. When you call payment providers, send them your own key, so that your retries are safe too.
- *Detect*: log 422 responses (a key reused with a different body), because they are rare for honest clients. Many distinct keys for the same operation in one millisecond mean that someone is racing, not retrying.
- *Respond*: use the key table as evidence. The table records which requests were duplicates and which were new operations.

**Quiz:** A coupon endpoint requires an Idempotency-Key header and stores keys per user. Does this stop a limit-overrun race on the coupon?
A. Yes, because each request must carry a key
B. Yes, because keys are stored in the database
C. Only if keys are UUIDs
D. No, because the attacker can send a different key with each parallel request, and each is treated as a new operation

*Answer:* D. No, because the attacker can send a different key with each parallel request, and each is treated as a new operation. The key removes repeats of one intended operation. An attacker who wants five redemptions sends five keys, and the endpoint sees five distinct operations. An atomic check or a unique constraint on the redemption itself must enforce the one-redemption rule.

**Quiz:** Why does the idempotency layer reply 422 when a known key arrives with a different request body?
A. To hide whether the key exists
B. Because reusing a key for a different request is a client bug or misuse, and replaying the old response would answer a question that was not asked
C. Because 422 means the request was too large
D. Because HTTP forbids reusing headers

*Answer:* B. Because reusing a key for a different request is a client bug or misuse, and replaying the old response would answer a question that was not asked. The key promises "this is the same operation as before". If the body differs, either the client generated keys wrongly or someone is probing. A replay of the stored result would silently ignore the new request. The draft and Stripe both reject the request instead.

## Lesson 11: Why "too fast to exploit" fails: jitter and the single-packet attack

A common defence of code with a race condition goes like this: "the window is a millisecond; nobody can hit that from across the internet". This lesson shows why that defence was partly true. It also shows why the defence stopped being true in 2023, and what that change means for defenders. The lesson explains the mechanism only. The method is in Kettle's paper, and PortSwigger's labs are the place to try it.

A **race window** is often tiny. Kettle writes that the temporary sub-states behind many web races last "often around 1ms". To exploit one, the server must start to process two requests within that millisecond. The obstacle is **network jitter**: the variation in how long packets take to cross the network. Queues in routers and in the operating systems on both ends cause jitter. Two requests sent at the same instant from far away can arrive several milliseconds apart, so they mostly miss a 1 ms window.

**Last-byte sync** was the older answer, for HTTP/1.1. A server starts to process a request only when it has the whole request. So the tester follows these steps:

1. Open several connections.
2. Send each request except its final byte.
3. Wait.
4. Send all the final bytes together.

Most of each request has already arrived, so only the tiny final pieces have to race. Kettle implemented last-byte sync in **Turbo Intruder**, an open-source extension for Burp Suite. Turbo Intruder is an add-on, scripted in Python, that sends large or precisely timed batches of requests. Last-byte sync helps, but the final bytes still travel in separate packets. Each of those packets has its own jitter.

**The single-packet attack** removes network jitter instead of reducing it. Kettle presented the attack at the Black Hat USA security conference in 2023, in the paper "Smashing the state machine". The attack relies on **HTTP/2** (RFC 9113), the version of HTTP that carries many requests over one TCP connection at once. Each request is a **stream** made of **frames**. The last frame of a request carries an `END_STREAM` flag. RFC 9113 says that this flag "indicates that this frame is the last that the endpoint will send for the identified stream".



The idea has three steps:

1. Send the bulk of 20 to 30 requests on one connection.
2. Withhold the final frame of each request.
3. Send all the withheld frames together, so they arrive **in one TCP packet**.

Jitter cannot split one packet, so every request becomes complete at the same instant. Kettle used **Nagle's algorithm** to get those final frames into one packet. Nagle's algorithm (RFC 896, 1984, by John Nagle, then at Ford Aerospace) is a TCP rule. It holds back small writes while earlier data is unacknowledged, which batches them.

A 2020 paper inspired the approach: [Timeless Timing Attacks](https://www.usenix.org/conference/usenixsecurity20/presentation/van-goethem) by Tom Van Goethem, Christina Pöpper, Wouter Joosen and Mathy Vanhoef. The paper appeared at the USENIX Security Symposium, which USENIX, a computing systems association, runs. The paper put two whole HTTP/2 requests in one packet to compare server processing times.

**Animation: Kettle's benchmark: 20 requests, Melbourne to Dublin (17,000 km)**
1. Last-byte sync: the gap between the first and last request starting to execute had a median of 4 ms and a standard deviation of 3 ms. A 1 ms window is usually missed.
2. Single-packet attack: median spread 1 ms, standard deviation 0.3 ms. Kettle calls it 4 to 10 times more effective by these measures.
3. On one real vulnerability, the single-packet attack succeeded after about 30 seconds, where last-byte sync took over two hours.

A smaller spread matters a lot, and a simplified model shows why. Suppose the server starts two requests at independent, uniformly random moments within a spread of $s$ milliseconds. The two requests collide if their start times are less than the window $w$ apart. The chance of a collision is:

$$
P(\text{collide}) = 1 - \left(1 - \frac{w}{s}\right)^{2} \quad (w \le s), \qquad P = 1 \quad (w > s)
$$
*Simplified: real arrival times are not uniform. Also, one attempt can carry 20 to 30 requests, which raises the odds further.*

**Animation: Chance two requests hit a window of w ms, by arrival spread**
1. Window 1 ms. With last-byte sync's median spread of 4 ms, a pair collides about 44% of the time; at the single-packet median of 1 ms, every time.
2. A tighter window of 0.5 ms: about 23% at 4 ms of spread, 75% at 1 ms. Shrinking the spread matters more than shrinking the window.
3. A sloppy endpoint with a 5 ms window collides every time at both marked spreads (1 and 4 ms), and still 44% of the time at 20 ms. Slow code is the easiest to race, whatever the network.

**Tools, and what they show.** Burp Suite 2023.9 added a way to send a **group of requests in parallel** from Burp Repeater, Burp's tool to edit and resend requests. The feature uses last-byte sync for HTTP/1 and the single-packet technique for HTTP/2. Turbo Intruder offers the same with scripting.

Both tools output a set of responses with timings. The clear sign of a race is a mix that should be impossible when you send the same requests one by one. An example is five "applied" results for a one-time code. Use these tools only on your own systems, on systems you have written permission to test, or in PortSwigger's free race condition labs. PortSwigger built those labs so that the windows are realistic.

**Defender view.** *What it looks like*: a burst of 20 to 30 requests to one endpoint on a single HTTP/2 connection. All the requests start within about a millisecond, often with identical bodies. Server logs show this pattern if they record connection ids and request start times with millisecond precision.

*What it means*: you cannot rely on timing to protect a check-then-act. The OWASP cheat sheet's rule is "If the window exists at all, assume it's exploitable". If you turn off HTTP/2, you do not fix the bug either: you remove the best tool, not the bug. Last-byte sync still works over HTTP/1.1.

*Prevent*: use the atomic patterns of lesson 9. *Detect*: look for the burst shape above, plus any one-time action that succeeded twice.

> **key:** The single-packet attack made network distance irrelevant. A tester far away can now hit a 1 ms window about as reliably as a tester on the same network. Treat every check-then-act as reachable. Fix each one with atomicity, not with speed.

**Quiz:** Why does putting the final frames of 20 HTTP/2 requests into one TCP packet defeat network jitter?
A. Because HTTP/2 encrypts the frames
B. Because TCP packets travel faster than HTTP/1.1 packets
C. Because a single packet arrives as a unit, so all 20 requests become complete at the same instant, whatever the delay variation on the path
D. Because the server processes HTTP/2 requests in a single thread

*Answer:* C. Because a single packet arrives as a unit, so all 20 requests become complete at the same instant, whatever the delay variation on the path. Jitter changes when each packet arrives. If one packet holds the bytes that complete every request, those bytes all arrive together. So the server sees 20 complete requests at once. Encryption and speed are irrelevant, and HTTP/2 servers still process streams concurrently.

**Quiz:** A team says: "our race window is under a millisecond, so we will fix it later". What is the best reply, based on the simplified model?
A. Disagree: with a 1 ms arrival spread, a pair of requests hits a 1 ms window every time. One attempt can also carry 20 to 30 requests
B. Agreed, a 1 ms window cannot be hit remotely
C. Agreed, as long as HTTP/2 is disabled
D. Disagree, because the model says windows below 1 ms are always hit by last-byte sync

*Answer:* A. Disagree: with a 1 ms arrival spread, a pair of requests hits a 1 ms window every time. One attempt can also carry 20 to 30 requests. In the model, P = 1 when the spread is no larger than the window. The single-packet attack's median spread was 1 ms. If you disable HTTP/2, last-byte sync remains. Its 4 ms median spread still gives about 44% per pair.

## Lesson 12: Hidden sub-states: Kettle's GitLab email race (CVE-2022-4037)

Limit overruns are the obvious races. Kettle's 2023 research started from a race that was not obvious. In 2016 Josip Franjković, a security researcher, wrote of having "somehow succeeded to confirm a random email address" on Facebook. Neither Franjković nor Facebook could explain the result for two months.

The trigger was a change of an account's email to two different addresses at the same moment. That change could produce one email that carried two confirmation codes. Seven years later, Kettle set out to understand the bug.

Kettle's summary: "with race conditions, everything is multi-step". A single HTTP request may move the application through several short-lived **sub-states** (the term from lesson 6) before the request finishes. A second request can touch the same data while the first request is in one of those sub-states. Then the result can be a state that no designer drew: not "one too many" but "the wrong thing entirely".

The methodology targets these collisions. The paper's case studies were mostly about email, because email verification is a security decision that many sites trust.

**GitLab, the first clue.** GitLab, a code hosting and build platform, lets you invite people to a project by email. Kettle sent six identical invitation requests.

- One after another, the requests gave six success responses and one email.
- All at once, with the single-packet attack, they gave one success, five "The member's email address has already been taken" errors, and **two emails**.

Two emails from requests that mostly failed meant a hidden sub-state. On its own, the sub-state gave only a low-severity bug: a dummy invitation that masks an admin invitation. But the clue pointed at deeper problems.

**The real bug.** An account email change took 220 ms. That time is fast for an operation that sends mail, which hinted that another thread sent the mail. So Kettle asked GitLab to change the address to two different addresses at the same moment.

Sometimes the message sent to one address contained the confirmation link for the other address. The token in that link was often valid. Kettle paired their own address with `albinowaxed@gitlab.com`. Kettle then received a working link for the GitLab address and ended up with that address as a **verified** email on the profile.

**Animation: Two email changes, one misrouted token (simplified model)**
1. Request 1 changes the email to the tester's own address. The handler stores it as unconfirmed with token t1 and queues a mail to that address.
2. Request 2, in the race window, changes the same account's email to the target address. It overwrites the stored address and token.
3. The mail worker builds the first message. The recipient came with the job, but the body is rendered from the database, which now holds the target address and t2.
4. The tester receives a link that confirms admin@victim.test with a valid token. Clicking it marks an address they do not own as verified.

**Why a verified email matters.** On GitLab, a verified address can claim pending project invitations sent to that address. GitLab also acts as an identity provider for other sites: its users can sign in elsewhere with their GitLab account. So an attacker could take over accounts on any site that trusts GitLab's word that an address is verified.

The NVD (National Vulnerability Database) entry for **CVE-2022-4037** states the risk directly: "A race condition can lead to verified email forgery and takeover of third-party accounts when using GitLab as an OAuth provider". OAuth is the standard protocol behind "sign in with" buttons. The bug affects GitLab's Community and Enterprise Editions before 15.5.7, 15.6 before 15.6.4 and 15.7 before 15.7.2. GitLab fixed the bug in 15.7.2 on 4 January 2023, per Kettle. The entry classes the bug as CWE-362.

GitLab rated the bug medium (6.4 on CVSS 3.1, the Common Vulnerability Scoring System). NVD's own score is 8.5 (high). Kettle wrote that they would rate it high because of the invitation hijack.

**The root cause was in Devise**, a widely used authentication library for Ruby on Rails, a Ruby web framework. NCC Group, a security consultancy, called Devise "far and away the most popular authentication system for Rails". Devise passed the recipient address to the mailer as an argument. But a template rendered the email body, including the confirmation link, at a later time. That template read the token and the unconfirmed address back from the database. Between those two moments, another request could change the database.

For 200 days, Kettle tried to report the bug to Devise through three security contacts, without success. Devise finally fixed the bug in version 5.0.3 in March 2026 ([GHSA-57hq-95w6-v4fc](https://github.com/heartcombo/devise/security/advisories/GHSA-57hq-95w6-v4fc), CVE-2026-32700) and credited Kettle as a reporter. Upgrade any Devise app.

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
*A simplified model of the bug: the recipient travels with the job, but the worker reads the body back from shared state later.*

```
to me@attacker.test: confirm admin@victim.test with t2
to admin@victim.test: confirm admin@victim.test with t2
valid token: t2 for admin@victim.test
```
*Real output. The first message goes to the attacker but carries the valid token for the victim address. Simplified: the real exploit also needed Devise's resend-existing-token path.*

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
*The fix in the model: the handler decides the address and the token once, and both travel together in the job.*

```
to me@attacker.test: confirm me@attacker.test with t1
to admin@victim.test: confirm admin@victim.test with t2
valid token: t2 for admin@victim.test
```
*Real output. Each recipient gets a token for their own address only, so t2 never reaches the attacker.*

**Other sub-state families** from Kettle's paper, in short:

- **Multi-endpoint**: an order request validates payment and then confirms the order. A parallel add-to-cart request lands between the two steps, so the order confirms an item that nobody paid for. This family is lesson 4's workflow bug, inside one request.
- **Session-based**: a password reset stores the username and token in the session. Two parallel resets in one session, for two usernames, can leave the session with the victim's username. The token in the session, however, went to the attacker by email.
- **Partial construction**: one statement inserts a user row, and a second statement sets its password. In between, the password is null. The app may accept an input that matches that empty value.
- **Deferred**: batch jobs that run later create the collision themselves. Kettle found one case where the two conflicting email changes could be 20 minutes apart.

Testers should know one detail about PHP, a server-side web language. Its default session handler runs one request per session at a time. That session lock can hide a race that two sessions expose (Homakov's two browsers).

**Defences, from Kettle's paper**:

- Avoid mixing data from different sources. Devise read the token from the database but the address from an argument; one source would have been safe.
- Make sensitive state changes atomic with the concurrency features of the datastore.
- Use uniqueness constraints as defence in depth.
- Never use one storage layer to secure another.
- Keep sessions internally consistent: write a request's session changes as one batch, not variable by variable.
- Remember that an ORM which hides transactions is responsible for them.

Some designs avoid server-side state and keep the state client-side in a signed token. That design has its own risks.

**Defender view.** *Prevent*: use the defences above, and treat "verified" flags as security decisions. Set a verified flag only from a token that was generated for, stored with and sent to the same address.

*Detect*: look for several email-change or reset requests for one account within milliseconds. Also look for mail jobs whose recipient differs from the address named in the message, so log both values.

*Respond*: revoke verifications completed in a suspicious window, and re-verify affected addresses. Tell relying sites that trust your verified emails.

> **key:** Every request is a sequence of steps, so every endpoint that edits shared state has sub-states. Decide each security-relevant value once, and carry the value with the work. Make the state change atomic. Do not write a value early and read it back later.

**Quiz:** In the Devise bug, which change removes the race window without adding any lock?
A. Sending the email before saving the token
B. Passing the token and the address together to the mailer, so the body never reads shared state that another request can change
C. Making the token longer
D. Rendering the email in the same thread as the request

*Answer:* B. Passing the token and the address together to the mailer, so the body never reads shared state that another request can change. The window existed because the recipient and the body came from different sources at different times. If the code decides both once and passes them together, a concurrent change cannot mix them. A longer token does not help. Same-thread rendering narrows the window, but the body would still read back from the database.

**Quiz:** Kettle sent the GitLab invitation probe in parallel and got one success, five "already taken" errors and two emails. One by one, the probe gave six successes and one email. What does this difference tell a tester?
A. Nothing, error responses under load are normal
B. The server is rate limiting the tester
C. The deviation from the sequential baseline is a clue to a hidden sub-state worth investigating, even though no exploit is visible yet
D. Invitations are processed by PHP's session lock

*Answer:* C. The deviation from the sequential baseline is a clue to a hidden sub-state worth investigating, even though no exploit is visible yet. Kettle's method is to benchmark sequential behaviour first. Then any deviation under parallel load counts as a clue: different responses, extra emails or odd timing. Two emails from mostly failed requests means that some step ran twice. Without the baseline, the five errors would have looked normal.

## Lesson 13: Testing logic: invariants, abuse cases and concurrency tests

Ordinary tests check that a feature works: add an item, pay, receive the order. Logic flaws survive those tests, because nobody tests that the feature cannot be misused.

The OWASP cheat sheet proposes **the dishonest user exercise**. You sit with the specification. Then you "imagine a user whose only goal is to extract maximum value while staying within the letter of the system's rules". That user sends no malicious payloads. They use the app "exactly as designed, just in an order or volume the designer didn't anticipate".

Ask the exercise's questions early, for every feature:

- Can the user skip a step, repeat one, or do the steps out of order?
- Can two users act on the same object at the same time?
- Can one user act from two directions at once (two tabs, two devices)?
- What does this feature produce that has value?
- For each invariant: what enforces it, and "is that enforcement atomic?"

**Abuse cases** turn those answers into backlog items. An abuse case (a close cousin of the misuse case) describes how someone could use a feature against its owner. The team writes each abuse case next to the normal user stories, so the team estimates, builds and tests it. The OWASP Abuse Case Cheat Sheet describes a workshop process for abuse cases. OWASP has since archived that cheat sheet. It noted that reviewers found abuse cases "rarely used in practice" and the framework heavyweight.

A lighter version works well for logic: for each invariant, write one abuse case and one test.

- Invariant: a coupon is used at most once per user. Abuse case: redeem it from 20 parallel requests. Test: race 20 redemptions, expect exactly one success.
- Invariant: an order ships only what was paid for. Abuse case: add an item after payment. Test: pay, add, confirm, expect 409.
- Invariant: refunds never exceed the captured amount. Abuse case: two partial refunds, sequential and parallel. Test: both orders of events.

**Animation: Which kind of test can reveal which broken invariant (1 = can)**
1. Rows are invariants from this course; columns are kinds of test. A 1 means that test can expose a violation of that invariant.
2. One-by-one tests catch simple reuse and stale rules, but never a race: in sequence, check-then-act code behaves correctly.
3. Edited values (negative, huge, missing) and skipped or reordered steps catch lessons 2 and 4. Each covers only part of the table.
4. Only the parallel column covers every row: each invariant here is a check-then-act somewhere, so each needs at least one concurrency test.

**Manual testing, in the OWASP and PortSwigger checklists.** The OWASP Web Security Testing Guide has a business logic chapter. Its tests include:

- Test Business Logic Data Validation
- Test Ability to Forge Requests
- Test Integrity Checks
- Test for Process Timing
- Test Number of Times a Function Can Be Used Limits (WSTG-BUSL-05)
- Testing for the Circumvention of Work Flows (WSTG-BUSL-06)

PortSwigger gives practical advice for each request:

- Remove each parameter in turn, one at a time. Remove both the value and the whole parameter.
- Try values far outside the normal range, and values of the wrong type.
- Follow multi-step processes to the end, to see what a change in one step does later.

For workflows, use forced browsing: skip steps, repeat them, go back, and send a later step first.

**Testing for races**, on systems you are authorised to test. Kettle's method has three steps:

1. **Predict collisions.** Pick security-critical objects (users, sessions, orders, balances) and the endpoints that write them. A collision needs two operations on the *same record*. A reset token stored per user id cannot collide across two users, but a token stored in the session can.
2. **Probe for clues.** First, record a **baseline**: send a group of requests one by one. Then send the same group in parallel, with the single-packet attack or with last-byte sync over HTTP/1.1. Look for any deviation: different responses, extra or odd emails, unexpected timing. Kettle regards "spotting anomalies as the single most important skill for finding race conditions".
3. **Prove the concept.** Understand what happened, and cut down to the fewest requests (usually two). Repeat until the result is reliable, then report.

Kettle also warns that, in their experience, race conditions are "extremely challenging" to identify through pure code analysis alone. So black-box testing is worth doing even when you have the source.

For developers, the strongest test is an automated one. It races the real code against a real database on every build. The cheat sheet says: "If two requests can race, write a test that races them". The test should assert the end state ("balance is never negative, coupon is redeemed exactly once").

The test below uses pytest, a Python test framework. It releases 20 connections at once through a barrier, a sync point that holds each thread until all of them arrive. The test states the invariant as two assertions, and it runs against both lesson 9 functions.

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
*A concurrency test in pytest (a Python test framework). The test is parametrised over the vulnerable and the fixed withdrawal from lesson 9.*

```
test_race.py:20: AssertionError: assert 20 == 1
FAILED test_race.py::test_balance_never_overdrawn[read_then_debit] - Assertio...
1 failed, 1 passed in 0.23s
```
*Real output (excerpt, --tb=line): the vulnerable function paid all 20 withdrawals. The conditional update passes.*

> **key:** Write the invariant first. Then write a test that tries to break the invariant in every way this course showed: odd values, odd order, and many at once. A test suite with no parallel test cannot fail on a race.

> **warn:** A concurrency test that passes once proves little, because races are probabilistic. Use many parallel workers, and a barrier so they start together. Use a real database, not a mock. Run the test on every build, so it catches a later refactor that reopens the window.

**Quiz:** A team's test applies a coupon twice in a row and checks that the server refuses the second attempt. Which bug can this test never find?
A. A coupon redeemed twice by two requests that arrive at the same moment
B. A coupon accepted after its expiry date
C. A coupon applied to a product it was not meant for
D. A coupon code that is case-insensitive

*Answer:* A. A coupon redeemed twice by two requests that arrive at the same moment. In sequence, the second request always sees the first redemption, so check-then-act code passes. Only a test that sends the redemptions concurrently can reveal the race. The other bugs are visible one request at a time.

**Quiz:** Kettle's predict step compares two password resets. One stores the token in the users table, keyed by user id. The other stores the token in the session. Why is the first a poor race target, while the second is a good one?
A. Session storage is always slower
B. Users tables cannot be locked
C. Session tokens are shorter
D. Two resets for two different users write two different rows, so they never collide; two resets in one session write the same session record

*Answer:* D. Two resets for two different users write two different rows, so they never collide; two resets in one session write the same session record. A collision needs two operations on the same record. With the token keyed by user id, parallel resets for two users touch two rows. With the token keyed by session, both requests overwrite the same session's username and token. That overwrite can leave the username and the token mismatched.

## Lesson 14: Detecting and responding to logic and race abuse

Even a well-designed feature will meet a creative abuser. Teams find many logic flaws in production first. Detection for this bug class differs from detection for injection. There is no malicious payload to match. There are only **legitimate requests in an impossible pattern** and **account books whose totals do not match**.

The OWASP cheat sheet says **what to log** for every operation that dispenses value, changes permissions or moves money:

- the authenticated user
- the target resource
- the action
- the outcome
- request context to reconstruct the event (IP, user agent, correlation ID)
- business context to audit the event (the price computed, the coupon applied, the new state)

The cheat sheet adds that these logs "should be tamper-evident and separate from general application logs".

**What to alert on**, from the same cheat sheet:

- sign-ups from one IP, device fingerprint or payment instrument
- repeated failed password resets from one source
- unusually high rates of promo redemptions, referral completions or credit issuance
- bursts of requests to one endpoint from one user
- workflows that "complete in substantially less time than a human would need"

Its advice: "You don't need sophisticated machine learning for this. Simple thresholds on per-user, per-IP, and per-device rates catch most automated abuse."

Lesson 3 covered automated abuse of business flows. For that abuse, item API6 of the OWASP API Security Top 10 lists these measures:

- device fingerprinting
- human detection (CAPTCHA or behavioural signals)
- non-human patterns, such as an add to cart and a completed purchase in under a second
- blocks on Tor exit nodes and known proxies, as an option to consider. A Tor exit node is where traffic from the Tor anonymity network leaves that network.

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
*A burst rule over the value-event log. The rule fires when the same user hits the same endpoint at least 3 times within 10 ms.*

```
ALERT u7 POST /coupon: 4 requests within 10 ms, 3 succeeded
```
*Real output. u9's two redemptions, 3.9 s apart, do not fire the rule, and u3's transfers do not fire it either. Three successes on a one-time coupon are a confirmed race, not only a suspicious burst.*

Bursts catch an attack while the attack happens. **Reconciliation** catches what bursts miss, including lost updates that leave a plausible balance. Keep an append-only **ledger** (one row per credit or debit) next to each balance. Then check the invariant regularly: each balance equals the sum of its ledger entries.

Other useful invariant queries:

- one-time grants per user (`GROUP BY user_id, code HAVING count(*) > 1`)
- refunds above captured amounts
- negative balances
- total customer balances against the funds actually held (Flexcoin's hot wallet)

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
*Real output from psql, PostgreSQL's command-line client (PostgreSQL 17). Wallet 1 looks fine at 0, but its ledger records five payouts from a 100 deposit. The gap is the lost update from lessons 5 and 9, found after the fact.*

**Animation: From signal to fix: the response loop for logic abuse**
1. Two detection paths feed one queue: real-time burst rules over the value-event log, and scheduled invariant queries over the ledger.
2. Contain first: switch the endpoint off with a feature flag (a switch that turns code on or off without a deploy) or freeze the affected codes, cards or accounts, and halt withdrawals or shipping, the step that turns a bad number into a real loss.
3. Scope and recover: query the logs and ledger for every account that used the flaw, then void orders, reverse credits and claw back value.
4. Fix and verify: make the check atomic (lesson 9), then re-test with parallel requests. Kettle saw two companies' first fixes fail under retest.
5. Close the loop: add the concurrency test to the build and a detection rule for the pattern. "A detection that doesn't lead to a prevention is a detection you'll be making again next month."

**Responding.** The order matters: contain, scope, recover, fix, verify, prevent. Kettle also gives an important warning about fixes. After Kettle's deferred-collision report, "the initial fix attempt made the misrouted token invalid most of the time, but not always". Another company's first fix was also incomplete, so "race condition patches definitely deserve scrutiny". Retest every fix with the same parallel method that found the bug, not with a single request.

Finally, handle reporters well. Homakov needed five weeks to reach anyone at Starbucks, and then got a call about fraud. A published security contact and a disclosure policy make the next report arrive sooner and kinder. The security basics course covered disclosure.

> **key:** Log every value-changing event with business context. Alert on impossible patterns: one-time actions that succeed twice, bursts within milliseconds, and flows faster than a human. Reconcile balances against ledgers. Then contain before you investigate, and retest fixes in parallel.

**Practise legally.** Work only on systems you own or are authorised to test.

- PortSwigger's free Web Security Academy has interactive labs for [business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws) and [race conditions](https://portswigger.net/web-security/all-labs#race-conditions). The logic labs include the excessive trust, negative quantity, integer overflow and workflow labs that this course described. The race labs cover limit overrun, multi-endpoint, single-endpoint and partial construction. PortSwigger built them with realistic windows.
- OWASP Juice Shop is a deliberately insecure web shop that you run yourself. It has a race challenge, "Multiple Likes": like one review three times as one user. Its [Broken Anti Automation](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-anti-automation.html) chapter describes the challenge.
- Run this course's lesson 9 scripts against your own local PostgreSQL, and break them. Then write the concurrency test that catches each break.

**Quiz:** A wallet balance reads 0 and no alert fired, but its ledger sums to -400. Which detection caught the problem, and what kind of race left it?
A. A burst rule; a limit overrun with a negative balance
B. A web application firewall (WAF) signature; SQL injection
C. Reconciliation of balance against ledger; a lost update, where later writes overwrote earlier ones
D. A rate limit; credential stuffing

*Answer:* C. Reconciliation of balance against ledger; a lost update, where later writes overwrote earlier ones. The balance itself looks valid, so only a comparison with the ledger reveals the gap. A lost update (a write of a value computed from a stale read) produces exactly this result: five recorded payouts, one visible debit.

**Quiz:** A team fixes a coupon race and verifies the fix by applying the coupon twice in a row. What should they do instead?
A. Nothing more, two sequential attempts prove the fix
B. Retest with many parallel requests, ideally the same method that found the bug, and add a concurrency test to the build
C. Ask the reporter to stop testing
D. Add a CAPTCHA and close the ticket

*Answer:* B. Retest with many parallel requests, ideally the same method that found the bug, and add a concurrency test to the build. A sequential retest passes even on vulnerable code. Kettle saw incomplete race fixes at two companies. Only a parallel retest shows whether the window is closed, and a concurrency test keeps it closed.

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
