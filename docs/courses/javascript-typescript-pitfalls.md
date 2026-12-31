# JavaScript and TypeScript pitfalls: coercion, this, async, erasure

Spot the JS and TS bugs that pass a glance: coercion, doubles, sort, this, object identity, ASI, races at await, fetch and streams, Express, erased and optimistic types, lib vs runtime.

Systems foundations · Core · 24 lessons · about 345 minutes · https://devdump.katkode.com/courses/javascript-typescript-pitfalls

Why it matters: Coercion rules, this binding, microtask ordering, unhandled promises, default sort order and TypeScript's erased, deliberately unsound types produce code that compiles and passes a glance but misbehaves at runtime.

Prerequisites: [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Trace == and + through the spec's coercion steps and explain why form input concatenates instead of adding
- Explain why 64-bit IDs, money and 0.1 + 0.2 go wrong in IEEE 754 doubles and choose a safe representation
- Predict this, closure captures, sort order, object identity and ASI from the rule that decides them
- Order nextTick, promise, timer and setImmediate callbacks in CommonJS and ES modules
- Find missing awaits, unhandled rejections, lost updates across await and race-based timeouts that cancel nothing
- Find Node.js I/O and server bugs: unchecked fetch status, pipe without pipeline, split UTF-8, double responses, exit
- Show where TypeScript checking ends: erased casts, deliberate unsoundness, optimistic narrowing, lib vs runtime
- Review a JS or TS diff with a checklist covering config, boundaries, values, functions, async, I/O and tests

## Lesson 1: Coercion: what == and + really do with mixed types

Start with two lines that differ by one character: `"5" + 1` is the string `"51"`, while `"5" - 1` is the number `4`. JavaScript did not crash on either. It **coerced** a value, meaning it silently converted it to another type because the operator wanted one.

This matters in review because almost every value that enters a program from outside arrives as a string: form fields, query strings, environment variables, CSV cells, HTTP headers. Code written by an assistant usually *reads* as if those were already numbers or booleans. The bug survives because the code still runs and prints something plausible.

```
// The handler an assistant wrote: qty comes from a form field
function addItem(cart, qty) {
  cart.count = cart.count + qty;
  return cart;
}
console.log(addItem({ count: 2 }, "3"));
console.log(addItem({ count: 2 }, Number("3")));

$ node cart.js
{ count: '23' }
{ count: 5 }
```
*Run on Node.js 22. The first call stores the string "23" in count. Nothing throws, and the next addItem call keeps concatenating.*

The rule behind it is short. For `+`, the specification's [ApplyStringOrNumericBinaryOperator](https://tc39.es/ecma262/#sec-applystringornumericbinaryoperator) first converts both operands to primitives. Then: **if either primitive is a string, both become strings and are concatenated**. Only otherwise does it do arithmetic. Every other arithmetic operator (`-`, `*`, `/`, `%`) always converts to numbers, which is why `"5" - 1` works and hides the problem in tests that only subtract.

A **primitive** is a value that is not an object: a string, number, bigint, boolean, undefined, null or symbol.

How does an object become a primitive? Through [ToPrimitive](https://tc39.es/ecma262/#sec-toprimitive), which takes a *hint*: "string", "number" or none ("default"). For ordinary objects, the hint "string" tries `toString()` then `valueOf()`; the other hints try `valueOf()` first ([OrdinaryToPrimitive](https://tc39.es/ecma262/#sec-ordinarytoprimitive)). An object can override all of this with a `Symbol.toPrimitive` method, and the spec notes that Date does: it treats "default" like "string". So `date + 1` builds a string while `date - 1` is a number.

```
const price = {
  valueOf()  { console.log("  valueOf called");  return 42; },
  toString() { console.log("  toString called"); return "USD 42"; },
};
console.log(price + 1);       // + asks for a primitive with no hint
console.log(`${price}`);      // template literal asks for a string
console.log(price == 42);     // == also asks with no hint
const d = new Date(0);
console.log(typeof (d + 1), typeof (d - 1));   // Date prefers string for "default"

$ node toprim.js
  valueOf called
43
  toString called
USD 42
  valueOf called
true
string number
```
*Which method runs depends on the operator's hint, not on the object.*

Loose equality `==` has its own algorithm, [IsLooselyEqual](https://tc39.es/ecma262/#sec-islooselyequal). If both sides have the same type it behaves like `===`. Otherwise it applies a fixed list of conversions: `null` and `undefined` equal each other and nothing else; a number compared with a string converts the string to a number; a boolean on either side is converted to a number *first*; an object compared with a primitive is converted with ToPrimitive. The figure walks one famous case through those steps.

**Animation: Tracing [] == false through IsLooselyEqual**
1. Simplified from the spec (BigInt and legacy browser steps left out). We evaluate [] == false: an empty array against a boolean.
2. The types differ (object versus boolean), so == does not reduce to ===.
3. A boolean operand is converted to a number before the object is converted: ToNumber(false) is 0. Recurse with [] and 0.
4. Object against primitive: ToPrimitive([]). valueOf returns the array itself (not a primitive), so toString runs and gives the empty string.
5. String against number: ToNumber("") is 0, because an empty or all-whitespace string converts to zero.
6. Same type now, so the answer is 0 === 0: true. An empty array is truthy in an if, yet it loosely equals false.
7. A second case: null == 0. No rule matches null with a number, so the algorithm falls through to false.

```
console.log("0" == false, [] == false, [0] == false, "" == 0);
console.log(null == 0, null == undefined, null >= 0);
console.log("10" < "9", 10 < "9");
console.log([1, 2] + [3], {} + "x", 1 + true);

$ node loose.js
true true true true
false true true
true false
1,23 [object Object]x 2
```
*Each result follows from the steps above. null >= 0 is true because relational operators convert null to 0 with ToNumber; == never does.*

Two more lines in that output deserve attention. `"10" < "9"` is true because when *both* sides are strings, [IsLessThan](https://tc39.es/ecma262/#sec-islessthan) compares them code unit by code unit, so "1" beats "9" before length matters. Version strings and zero-padded IDs compared this way sort wrongly. And `[1, 2] + [3]` is `"1,23"`: both arrays become strings through toString, then concatenate.

> **warn:** Swapping every `==` for `===` (ESLint's [eqeqeq](https://eslint.org/docs/latest/rules/eqeqeq) rule) is good hygiene but does not fix the cart bug: `+` still concatenates. The fix is to convert **once, at the boundary**, with `Number(x)` plus a check such as `Number.isFinite`, and keep numbers as numbers afterwards.

> **key:** When you see an operator touch a value that came from outside, ask: what type is it *really* at runtime? `+` concatenates if either side is a string, and `==` runs a conversion algorithm whose results you should never have to remember.

**Quiz:** A generated filter keeps CSV rows where `row.qty == 0`. Every cell is a string. Which cell is kept even though it means "missing", not zero?
A. `""` (an empty cell)
B. `"0"`
C. `"zero"`
D. `null` from a missing column

*Answer:* A. `""` (an empty cell). ToNumber("") is 0, so "" == 0 is true and empty cells pass as zero. "0" is legitimately zero, "zero" becomes NaN (never equal), and null == 0 is false because null only loosely equals undefined.

**Quiz:** An object defines both valueOf (returns 42) and toString (returns "USD 42"). Why does `obj + 1` give 43 while a template literal gives "USD 42"?
A. Template literals ignore valueOf entirely
B. `+` always prefers numbers when one side is a number
C. `+` calls ToPrimitive with no hint, which tries valueOf first; a template literal converts with the string hint, which tries toString first
D. V8 caches the first conversion result

*Answer:* C. `+` calls ToPrimitive with no hint, which tries valueOf first; a template literal converts with the string hint, which tries toString first. OrdinaryToPrimitive tries valueOf then toString for the number and default hints, and toString then valueOf for the string hint. Date is the built-in exception: its Symbol.toPrimitive treats default as string.

## Lesson 2: Truthiness and defaults: ||, ??, ?. and the zero that vanished

Tiny example: `0 || 8080` is `8080`. If 0 was a real setting (port 0 asks the OS for any free port, a retry count of 0 means "do not retry"), the default just overwrote it.

The prerequisite course showed this bug in *Empty, missing and zero are three different things*; here is the JavaScript rule behind it. Every condition in JavaScript converts its value with [ToBoolean](https://tc39.es/ecma262/#sec-toboolean). The spec lists the values that become false, called **falsy**: `false` itself, `undefined`, `null`, `+0`, `-0`, `NaN`, `0n` (BigInt zero) and the empty string. Everything else, including every object and every non-empty string, is **truthy**.

```
const show = (v) => (Object.is(v, -0) ? "-0" : typeof v === "bigint" ? `${v}n`
  : typeof v === "string" ? JSON.stringify(v) : Array.isArray(v) ? "[]" : String(v));
const values = [false, 0, -0, 0n, "", null, undefined, NaN, "0", "false", " ", [], {}];
for (const v of values) console.log(show(v).padEnd(16), Boolean(v));

$ node falsy.js
false            false
0                false
-0               false
0n               false
""               false
null             false
undefined        false
NaN              false
"0"              true
"false"          true
" "              true
[]               true
[object Object]  true
```
*The strings "0", "false" and " " are truthy, and so are empty arrays and objects. Data from forms and query strings often uses exactly those strings.*

`a || b` does not return a boolean: it returns `a` if `a` is truthy, otherwise `b`. That made `x || default` the classic idiom for defaults, and it treats every falsy value as missing. The **nullish coalescing** operator `a ?? b` ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)) returns `b` only when `a` is `null` or `undefined`, so a deliberate 0, "" or false survives.

**Predict:** A generated config helper writes `port: opts.port || 8080, retries: opts.retries || 3, prefix: opts.prefix || "/api", verbose: opts.verbose || true`. The caller passes `{ port: 0, retries: 0, prefix: "", verbose: false }`. What comes back?

*Answer:* Every value is replaced by its default: `{ port: 8080, retries: 3, prefix: '/api', verbose: true }`. The caller explicitly turned verbose logging off and retries off, and both settings were silently ignored. `verbose: opts.verbose || true` can never be false at all.

```
function makeConfig(opts) {
  return {
    port:    opts.port    || 8080,
    retries: opts.retries || 3,
    prefix:  opts.prefix  || "/api",
    verbose: opts.verbose || true,
  };
}
console.log(makeConfig({ port: 0, retries: 0, prefix: "", verbose: false }));

function makeConfig2(opts) {
  return {
    port:    opts.port    ?? 8080,
    retries: opts.retries ?? 3,
    prefix:  opts.prefix  ?? "/api",
    verbose: opts.verbose ?? true,
  };
}
console.log(makeConfig2({ port: 0, retries: 0, prefix: "", verbose: false }));
console.log(makeConfig2({ port: null, retries: undefined }));

$ node defaults.js
{ port: 8080, retries: 3, prefix: '/api', verbose: true }
{ port: 0, retries: 0, prefix: '', verbose: false }
{ port: 8080, retries: 3, prefix: '/api', verbose: true }
```
*The same helper written with ?? keeps 0, "" and false, and still fills in defaults for null and undefined.*

**Animation: The same options through || and through ??**
1. Four explicit settings, every one of them falsy.
2. || asks "is the left side truthy?" All four are falsy, so all four defaults win. The caller's choices are gone.
3. ?? asks "is the left side null or undefined?" None are, so every explicit value is kept.

**Optional chaining** `a?.b` ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)) short-circuits: if `a` is null or undefined, the *whole* chain evaluates to `undefined` instead of throwing. That is convenient and also a way to hide bugs. `undefined > 0` is false, so `orders?.length > 0` quietly takes the "no orders" branch when orders failed to load. And `?.` only protects the access: `for (const o of x?.items)` still throws, because looping over `undefined` is an error.

```
const user = { profile: null, orders: undefined };
console.log(user.profile?.name.first);         // whole chain short-circuits
console.log(user.settings?.theme ?? "light");
console.log(user.orders?.length > 0 ? "has orders" : "no orders");
try {
  for (const o of user.orders?.items) console.log(o);   // ?. yields undefined
} catch (e) { console.log(`${e.name}: ${e.message}`); }

$ node optional.js
undefined
light
no orders
TypeError: undefined is not iterable (cannot read property Symbol(Symbol.iterator))
```

Mixing the operators without parentheses is not even allowed. MDN notes that `??` cannot be combined directly with `&&` or `||`; the parser rejects it, so the program never starts:

```
const port = null, fallback = 0;
console.log(port || fallback ?? 8080);

$ node mix.js
./mix.js:2
console.log(port || fallback ?? 8080);
                    ^^^^^^^^

SyntaxError: missing ) after argument list
```
*Real Node.js 22 output, first five lines (path shortened). Add parentheses to say which grouping you meant.*

> **warn:** `??` is not a blind replacement for every `||`. With `prefix ?? "/api"`, an empty prefix is now kept: is "" valid for your router? Decide what "missing" means for each field, then validate. Also watch conditions like `if (!user.age)`, which reject age 0, and `if (count)`, which skips a real count of 0.

> **key:** In review, every `x || fallback` and every bare `if (x)` is a question: can x legitimately be 0, "", false or NaN? If yes, it should be `??` or an explicit comparison such as `x === undefined`.

**Quiz:** `const timeoutMs = opts.timeoutMs || 30000;` The docs say "pass 0 to disable the timeout". A caller passes 0. What timeout is used?
A. 0, timeout disabled
B. 30000
C. undefined
D. It throws a TypeError

*Answer:* B. 30000. 0 is falsy, so || returns the right side. With ?? the caller's 0 would be kept. This exact shape is common in generated option parsing.

**Quiz:** What happens when Node.js loads a file containing `const p = a || b ?? 8080;`?
A. p is 8080 when a and b are both null
B. ?? binds tighter, so it is a || (b ?? 8080)
C. It works but logs a deprecation warning
D. SyntaxError before any code runs

*Answer:* D. SyntaxError before any code runs. The grammar forbids mixing ?? with || or && without parentheses, so parsing fails and the module never runs. A generated edit that introduces this breaks the whole file, not just one line.

## Lesson 3: Numbers: one double type, safe integers, NaN and BigInt

Tiny example: `0.1 + 0.2 === 0.3` is false. JavaScript has a single `number` type, and the specification defines it as the [IEEE 754-2019 binary64](https://tc39.es/ecma262/#sec-ecmascript-language-types-number-type) format: a 64-bit **double** with 1 sign bit, 11 exponent bits and 52 fraction bits. Integers and decimals share it.

Most decimal fractions have no exact binary form, the way 1/3 has no exact decimal form. So the literal `0.1` is stored as the nearest double, and arithmetic rounds again after each step.

**Animation: The bits behind 0.1 + 0.2**
1. 0.1 is stored as the nearest double: sign | exponent | 52 fraction bits. Its exact value is 0.1000000000000000055511151...
2. 0.2 has the same fraction bits with the exponent one higher (it is 2 x 0.1). It is slightly above 0.2 too.
3. The exact sum of the two stored values falls between two doubles and is rounded to the nearest one, which ends in ...0100.
4. The literal 0.3 rounds to a different neighbour, ending in ...0011. They are neighbouring doubles, one unit in the last place apart (the last three bits differ).
5. So === compares two different doubles and prints false. Nothing is broken; decimal money in doubles is the bug.

The 52 stored fraction bits plus an implicit leading 1 give 53 bits of precision. Every integer up to $2^{53}$ fits exactly; above it, the gap between neighbouring doubles is 2, then 4, and so on. The spec's note on [Number.MAX_SAFE_INTEGER](https://tc39.es/ecma262/#sec-number.max_safe_integer) gives the example directly: 9007199254740992 and 9007199254740993 evaluate to the same Number.

$$
2^{53} \le x < 2^{54} \;\Rightarrow\; \text{gap} = 2^{54-53} = 2
$$
*Each power-of-two band of doubles holds 2^52 evenly spaced values, so the spacing doubles with every band.*

```
console.log(0.1 + 0.2, 0.1 + 0.2 === 0.3);
console.log((0.1).toPrecision(21), (0.1 + 0.2).toPrecision(21));
console.log(Number.MAX_SAFE_INTEGER, 2 ** 53 + 1);
console.log(9007199254740993 === 9007199254740992);
const body = '{"orderId": 9007199254740993, "tweetId": 1234567890123456789}';
console.log(JSON.parse(body));
console.log(JSON.parse(body, (k, v, ctx) => (k === "orderId" ? BigInt(ctx.source) : v)));

$ node num.js
0.30000000000000004 false
0.100000000000000005551 0.300000000000000044409
9007199254740991 9007199254740992
true
{ orderId: 9007199254740992, tweetId: 1234567890123456800 }
{ orderId: 9007199254740993n, tweetId: 1234567890123456800 }
```
*Real output on Node.js 22. Both 64-bit IDs changed during JSON.parse, before any of your code could see them.*

That is the most expensive number bug in generated code (the prerequisite lesson *Integer limits and silent conversions* showed the symptom; this is the mechanism): a 64-bit database key (a PostgreSQL bigint, a snowflake ID, which packs a timestamp and counters into 64 bits) parsed with `JSON.parse` silently becomes a *different* key, and lookups hit the wrong row or nothing. Fixes: send such IDs as JSON strings, or rebuild them as BigInt. The current spec gives `JSON.parse` revivers a third [context argument](https://tc39.es/ecma262/#sec-json.parse) whose `source` property holds the original text of a primitive, which is what the last line uses; Node.js 22 supports it, as the output shows.

**Predict:** What do `(1.005).toFixed(2)`, `Math.round(-2.5)` and `parseInt(0.0000005)` return?

*Answer:* `"1.00"`, `-2` and `5`. 1.005 is stored as 1.00499999999999989..., so it rounds down. Math.round breaks ties toward positive infinity, so -2.5 goes to -2. parseInt first converts its argument to a string, and 0.0000005 prints as "5e-7", whose leading digits are "5".

```
console.log((1.005).toFixed(2), (1.005).toPrecision(20));
console.log(Math.round(2.5), Math.round(-2.5), Math.round(-0.4));
console.log(parseInt(0.0000005), parseInt("1e3"), Number("1e3"), parseInt("08"));
console.log(Number(""), Number(" "), Number(null), Number(undefined), Number("12px"));
console.log(NaN === NaN, [NaN].indexOf(NaN), [NaN].includes(NaN), Object.is(NaN, NaN));
console.log(0 === -0, Object.is(0, -0), 1 / -0);
try { console.log(10n + 1); } catch (e) { console.log(`${e.name}: ${e.message}`); }
console.log(7n / 2n, 2n ** 64n, 10n > 9, 10n == 10);

$ node num2.js
1.00 1.0049999999999998934
3 -2 -0
5 1 1000 8
0 0 0 NaN NaN
false -1 true true
true false -Infinity
TypeError: Cannot mix BigInt and other types, use explicit conversions
3n 18446744073709551616n true true
```

What each line shows:

- [toFixed](https://tc39.es/ecma262/#sec-number.prototype.tofixed) rounds the *stored* double, not the decimal you typed.
- [Math.round](https://tc39.es/ecma262/#sec-math.round) prefers the integer closer to positive infinity on ties, so it is not symmetric for negatives.
- `Number("")` and `Number(" ")` are 0, while `Number("12px")` is NaN; `parseInt` stops at the first bad character instead.
- NaN is not equal to itself. `indexOf` uses strict equality and misses it; `includes` uses [SameValueZero](https://tc39.es/ecma262/#sec-samevaluezero) and finds it.
- BigInt and Number do not mix in arithmetic (TypeError), though they compare fine.

```
const ms = 1700000000000;                   // a millisecond timestamp
console.log(ms | 0, ~~ms, Math.trunc(ms));  // "fast floor" with | 0 and ~~
console.log(2 ** 31 | 0, ~~3.9e9, ~~-3.7, Math.floor(-3.7));
const items = ["a", "b", "c"];
const i = 0;
const prev = (i - 1) % items.length;        // "wrap to the last item"
console.log(prev, items[prev]);
const mod = (n, m) => ((n % m) + m) % m;
console.log(mod(-1, 3), items[mod(-1, 3)]);
const px = new Uint8Array(2); px[0] = 256; px[1] = -1;
const cl = new Uint8ClampedArray(2); cl[0] = 256; cl[1] = -1;
console.log(px, cl);

$ node bits.js
-807049216 -807049216 1700000000000
-2147483648 -394967296 -3 -4
-1 undefined
2 c
Uint8Array(2) [ 0, 255 ] Uint8ClampedArray(2) [ 255, 0 ]
```
*Real output. A timestamp through | 0 becomes a negative number, % keeps the minus sign, and typed arrays wrap or clamp silently.*

Three more silent conversions:

- **Bitwise operators** (`|`, `&`, `^`, `~`, `<<`, `>>`) convert their operands to 32-bit integers. MDN's [bitwise OR](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_OR) page: the value "is coerced to a signed 32-bit integer or a BigInt". So `x | 0` and `~~x`, often generated as a fast `Math.trunc`, are wrong for anything above $2^{31} - 1$ (2,147,483,647): millisecond timestamps, file sizes, IDs. Use `Math.trunc` or `Math.floor`.
- **`%` is a remainder, not a modulo.** MDN's [remainder](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Remainder) page: "It always takes the sign of the dividend." So `(i - 1) % n` is -1 at `i = 0`, and `items[-1]` is undefined. Wrap with `((i % n) + n) % n`.
- **Typed arrays** store out-of-range values without an error. A `Uint8Array` keeps the low 8 bits (256 becomes 0, -1 becomes 255), while `Uint8ClampedArray` clamps to the range 0 to 255 ([MDN typed arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)).

> **warn:** `Math.abs(a - b) < Number.EPSILON` is a common generated "float equality" check. EPSILON is the gap between 1 and the next double, so the test is far too strict for large values and too loose near zero. For money, store integer minor units (cents) or BigInt and format with `Intl.NumberFormat`.

> **key:** Ask of every number: can it exceed $2^{53}$ (IDs, nanosecond timestamps, byte counters)? Is it money? Is it parsed from a string, and what does an empty string become? How does the code test for NaN? Is it squeezed through `| 0`, `~~` or a typed array? Can the left side of `%` be negative?

**Quiz:** An API returns `{"id": 9007199254740993}` and the client does `const { id } = await res.json()`. What does `id` hold?
A. 9007199254740993 exactly
B. A BigInt
C. 9007199254740992
D. A string, because the number is too large

*Answer:* C. 9007199254740992. JSON numbers become doubles. 9007199254740993 is not representable, so it rounds to the even neighbour 9007199254740992 and no error is raised.

**Quiz:** Generated validation reads `if (amount === NaN) throw new Error("bad amount")`. What does it do with `Number("abc")`?
A. Never throws: NaN is not equal to anything, itself included
B. Throws, as intended
C. Throws only in strict mode
D. Throws a TypeError for comparing NaN

*Answer:* A. Never throws: NaN is not equal to anything, itself included. NaN === NaN is false, so the check is dead code. Use Number.isNaN(amount), or better Number.isFinite(amount), which also rejects Infinity.

## Lesson 4: Sorting and array methods that look right but are not

Tiny example: `[10, 9, 1].sort()` returns `[1, 10, 9]`. With no comparator, [Array.prototype.sort](https://tc39.es/ecma262/#sec-array.prototype.sort) compares elements with [CompareArrayElements](https://tc39.es/ecma262/#sec-comparearrayelements): it converts both to strings and compares them code unit by code unit. `undefined` always sorts to the end. Numbers, dates and mixed values all get the string treatment.

**Animation: What the default sort actually compares**
1. Five latencies in milliseconds. The goal: find the slowest.
2. With no comparator, each value is turned into a string for comparison.
3. Strings compare by first code unit: "1" < "2" < "3" < "7". "100" is a prefix of "1000", so it comes first.
4. The array now holds numbers in string order, and the last element (7) is reported as the slowest.
5. With (a, b) => a - b the comparator returns a negative, zero or positive number and the order is numeric.

```
const latencies = [100, 25, 3, 1000, 7];
const sorted = latencies.sort();          // "sort the latencies"
console.log(sorted, sorted === latencies);
console.log([100, 25, 3, 1000, 7].sort((a, b) => a - b));
console.log([undefined, 3, null, 1].sort());
const prices = [3, 1, 2];
console.log(prices.toSorted((a, b) => b - a), prices);
const words = ["b", "a", "B", "\u00e9", "e"];
console.log(words.toSorted(), words.toSorted((x, y) => x.localeCompare(y, "en")));

$ node sort.js
[ 100, 1000, 25, 3, 7 ] true
[ 3, 7, 25, 100, 1000 ]
[ 1, 3, null, undefined ]
[ 3, 2, 1 ] [ 3, 1, 2 ]
[ 'B', 'a', 'b', 'e', 'é' ] [ 'a', 'b', 'B', 'e', 'é' ]
```
*sort also mutates in place and returns the same array (the true on line 1). toSorted returns a new array and leaves the original alone.*

Two more review points from that output. **sort mutates**: code that sorts a parameter or a shared cache changes it for every other caller; [toSorted](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted) (ES2023, available in Node.js 22) does not. And plain string order is not human order: uppercase sorts before lowercase and accented letters go last, so user-facing lists want `localeCompare` or `Intl.Collator`. The sort *is* stable: MDN notes the spec has required stability since ECMAScript 2019.

**Predict:** A generated comparator is `(a, b) => a > b`. It returns true or false. What happens when it sorts `[5, 1, 4, 2, 3, 9, 8, 7, 6, 0, 15, 11, 14, 12, 13]` on Node.js 22?

*Answer:* The array comes back **unchanged**. true and false convert to 1 and 0, never a negative number, so the sort is never told that a should come before b. In some small arrays it can happen to look right, which is why this passes quick tests.

```
const xs = [5, 1, 4, 2, 3, 9, 8, 7, 6, 0, 15, 11, 14, 12, 13];
console.log(xs.toSorted((a, b) => a > b).join(","));   // returns true/false
console.log(xs.toSorted((a, b) => a - b).join(","));   // returns a signed number

$ node boolcmp.js
5,1,4,2,3,9,8,7,6,0,15,11,14,12,13
0,1,2,3,4,5,6,7,8,9,11,12,13,14,15
```
*Node.js 22 (V8, the JavaScript engine inside Node.js and Chrome). Another engine may produce a different wrong order: the spec leaves the result implementation-defined.*

The spec states that if the comparator is not a **consistent comparator** (it must be reflexive, antisymmetric and transitive, as MDN's [sort page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) lists), the sort order is implementation-defined. A comparator that returns NaN is treated as returning 0. typescript-eslint has a [require-array-sort-compare](https://typescript-eslint.io/rules/require-array-sort-compare/) rule that flags sorts with no comparator.

```
console.log(["10", "10", "10"].map(parseInt));
console.log(["10", "10", "10"].map(Number));
const grid = new Array(3).fill([]);
grid[0].push("x");
console.log(grid);
const grid2 = Array.from({ length: 3 }, () => []);
grid2[0].push("x");
console.log(grid2);
console.log(new Array(3).map((_, i) => i), Array.from({ length: 3 }, (_, i) => i));
try { [].reduce((a, b) => a + b); } catch (e) { console.log(`${e.name}: ${e.message}`); }
const b = [2, 4, 6, 8];
b.forEach((x, i) => { if (x > 2) b.splice(i, 1); });   // remove everything above 2
console.log(b);
console.log([1, 2, 3].at(-1), [1, 2, 3][-1]);

$ node arr.js
[ 10, NaN, 2 ]
[ 10, 10, 10 ]
[ [ 'x' ], [ 'x' ], [ 'x' ] ]
[ [ 'x' ], [], [] ]
[ <3 empty items> ] [ 0, 1, 2 ]
TypeError: Reduce of empty array with no initial value
[ 2, 6 ]
3 undefined
```

Each of those lines is a pattern assistants produce:

- `map(parseInt)`: map passes `(element, index, array)`, so parseInt receives the index as its *radix*. Radix 0 means "decide", radix 1 is invalid (NaN), radix 2 reads "10" as 2. MDN's [map page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) shows the same trap with `["1", "2", "3"]`.
- `fill([])` evaluates `[]` once and puts the same array in every slot.
- `new Array(3)` has *holes*, not undefined values, and map skips holes.
- `reduce` with no initial value throws on an empty array.
- `splice` inside `forEach` shifts later elements under the moving index, so some are skipped (6 survived).
- `arr[-1]` is a property named "-1", not the last element; use `at(-1)`.
- `for (const i in arr)` walks property *names* as strings, including extra and inherited enumerable properties; use `for...of` or `arr.entries()`.

```
const roles = ["admin", "editor"];
console.log("admin" in roles, 1 in roles, roles.includes("admin"));
const auth = "Bearer abc123";
console.log(Boolean(auth.indexOf("Bearer ")), Boolean("Basic xyz".indexOf("Bearer ")));
const ids = [0, 7];
console.log(ids.find((x) => x === 0) ? "found" : "not found", ids.some((x) => x === 0));
function hasNegative(xs) {
  xs.forEach((x) => { if (x < 0) return true; });   // returns from the arrow only
  return false;
}
console.log(hasNegative([1, -2, 3]));
console.log([{ v: 5 }].reduce((a, b) => a.v + b.v), [{ v: 5 }].reduce((s, o) => s + o.v, 0));
console.log(Math.max(), Math.max(...new Array(100_000).fill(1)));
try { Math.max(...new Array(150_000).fill(1)); } catch (e) { console.log(`${e.name}: ${e.message}`); }

$ node membership.js
false true true
false true
not found true
false
{ v: 5 } 5
-Infinity 1
RangeError: Maximum call stack size exceeded
```
*Real output on Node.js 22. Every line runs without an error and answers a different question from the one it seems to ask.*

Six more that read like questions but answer something else:

- `x in array` tests *indexes*. MDN's [in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/in) page: `"bay" in trees` "returns false (you must specify the index number, not the value at that index)". Use `includes`.
- `indexOf` returns a position, so as a condition it is false at index 0 and true (-1) when missing. Use `includes`, `startsWith` or `!== -1`.
- `find` returns the element, which can be 0 or "". Use `some` for a yes or no question.
- `return` inside a `forEach` callback returns from the callback only. MDN's [forEach](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) page: "There is no way to stop or break a forEach() loop other than by throwing an exception." Use `some`, `every`, `find` or `for...of`.

Two more from the end of the output:

- `reduce` with no initial value on a one-element array returns that element without ever calling the callback: an object where a number was expected. Together with the empty-array TypeError above, that is the reason to always pass the initial value.
- `Math.max(...arr)` passes every element as a separate argument. MDN's [Math.max](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max) page warns that spread and apply "will either fail or return the wrong result if the array has too many elements"; here 100,000 worked and 150,000 threw (the limit depends on the engine and its stack size). With no arguments it returns -Infinity. `arr.push(...other)` has the same limit. Use a loop, or reduce with an initial value.

Lint help: typescript-eslint's [prefer-includes](https://typescript-eslint.io/rules/prefer-includes/) flags `indexOf` comparisons, and ESLint's [array-callback-return](https://eslint.org/docs/latest/rules/array-callback-return) with `checkForEach` reports values returned from forEach callbacks.

> **warn:** Watch for sorting that "works" in tests because test data is single-digit, already sorted, or all lowercase ASCII. Ask for a test with 10 and 9, with duplicates, and with mixed case.

**Quiz:** What does `["1", "2", "3"].map(parseInt)` return?
A. [1, 2, 3]
B. [NaN, NaN, NaN]
C. [1, 2, NaN]
D. [1, NaN, NaN]

*Answer:* D. [1, NaN, NaN]. Calls are parseInt("1", 0) = 1, parseInt("2", 1) = NaN (radix 1 is invalid) and parseInt("3", 2) = NaN (3 is not a binary digit). Use map(Number) or an arrow that passes the radix: s => parseInt(s, 10).

**Quiz:** `const rows = Array(3).fill({ total: 0 }); rows[0].total = 5;` What is `rows[2].total`?
A. 0
B. 5
C. undefined
D. TypeError

*Answer:* B. 5. fill stores the same object reference in every slot. Use Array.from({ length: 3 }, () => ({ total: 0 })) to create a fresh object per slot.

**Quiz:** `if ("admin" in user.roles) showAdminPanel();` where `user.roles` is `["admin", "editor"]`. What happens?
A. The panel never shows: `in` tests array indexes such as "0" and "1", not values
B. The panel shows, because "admin" is an element
C. TypeError: in needs a plain object
D. It shows only for the first element

*Answer:* A. The panel never shows: `in` tests array indexes such as "0" and "1", not values. On an array, in checks property names, which are the indexes (plus length and inherited names). Use user.roles.includes("admin"). TypeScript does not flag it, because a string on the left of in is allowed.

## Lesson 5: Objects as dictionaries, shallow copies and JSON round trips

Tiny example: `const seen = {}; seen[userA] = true;` does not store userA. Plain object keys can only be strings or symbols, so the object key is converted to a string first, and every plain object becomes the same string: `"[object Object]"`. A second user overwrites the first.

```
const seen = {};
const a = { id: 1 }, b = { id: 2 };
seen[a] = "first";
seen[b] = "second";
console.log(seen);
const m = new Map([[a, "first"], [b, "second"]]);
console.log(m.get(a), m.get({ id: 1 }), m.size);
const counts = {};
for (const k of [10, "10", 1.0, "1"]) counts[k] = (counts[k] ?? 0) + 1;
console.log(counts);
console.log(Object.keys({ b: 1, 2: "two", a: 2, 1: "one", "-1": "neg" }));
const wordCount = {};
for (const w of ["toString", "hello", "constructor"]) wordCount[w] = (wordCount[w] || 0) + 1;
console.log(wordCount);

$ node objkeys.js
{ '[object Object]': 'second' }
first undefined 2
{ '1': 2, '10': 2 }
[ '1', '2', 'b', 'a', '-1' ]
{
  toString: 'function toString() { [native code] }1',
  hello: 1,
  constructor: 'function Object() { [native code] }1'
}
```
*Real output. Numeric and string keys merge, integer-like keys jump to the front, and inherited methods leak into a word count.*

What happened, line by line:

- Keys go through a string conversion, so `10` and `"10"` (and `1.0` and `"1"`) are the same key. A [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) keeps the key's type and compares object keys by identity.
- Key order is not insertion order for every key. [OrdinaryOwnPropertyKeys](https://tc39.es/ecma262/#sec-ordinaryownpropertykeys) lists array-index keys first in ascending numeric order, then other strings in creation order. Data keyed by numeric IDs loses its order.
- Lookups follow the prototype chain, so `"toString"` and `"constructor"` already "exist" on `{}`. Use a Map, `Object.create(null)`, or `Object.hasOwn`. The attack built on this, prototype pollution, belongs to the course *JavaScript and Node.js security*.

**Animation: Spread copies one level, structuredClone copies all**
1. defaults holds a nested limits object. The variable stores a reference to it, not the object itself.
2. Spread creates a new outer object but copies each property value as is. The limits property is a reference, so both objects point at one limits.
3. mine.limits.rpm = 1000 writes through the shared reference, so defaults now says 1000 for every later user.
4. structuredClone walks the whole graph and creates new nested objects, so changes to deep stay in deep.

**Predict:** `const mine = { ...defaults }; mine.limits.rpm = 1000;` Later, `JSON.parse(JSON.stringify(event))` is used to deep-copy an event holding a Date, a Set, a Map, an undefined field and NaN. What survives?

*Answer:* defaults.limits.rpm is now 1000 (spread is shallow). After the JSON round trip the Date is a string, the Set and Map are empty objects, the undefined field is gone and NaN is null. JSON has no types for any of them.

```
const defaults = { theme: "dark", limits: { rpm: 60 } };
const mine = { ...defaults };
mine.limits.rpm = 1000;
console.log(defaults.limits.rpm);
const deep = structuredClone(defaults);
deep.limits.rpm = 5;
console.log(defaults.limits.rpm, deep.limits.rpm);
const event = { at: new Date(0), tags: new Set(["a"]), meta: new Map([["k", 1]]),
                note: undefined, score: NaN };
const back = JSON.parse(JSON.stringify(event));
console.log(back, typeof back.at);
console.log(JSON.stringify([undefined, () => 1, NaN, Infinity]));
try { JSON.stringify({ n: 1n }); } catch (e) { console.log(`${e.name}: ${e.message}`); }
try { structuredClone({ fn() {} }); } catch (e) { console.log(`${e.name}: ${e.message}`); }
console.log({ a: 1 } === { a: 1 }, [1, 2] === [1, 2]);

$ node copy.js
1000
1000 5
{ at: '1970-01-01T00:00:00.000Z', tags: {}, meta: {}, score: null } string
[null,null,null,null]
TypeError: Do not know how to serialize a BigInt
DataCloneError: fn() {} could not be cloned.
false false
```
*structuredClone handles Date, Map and Set but throws on functions. === on objects compares identity, never contents.*

MDN's [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) page lists the rules: undefined, functions and symbols are omitted in objects and become null in arrays; NaN and Infinity become null; BigInt throws a TypeError. The [structured clone algorithm](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) throws a DataCloneError for functions and does not walk the prototype chain, so a cloned class instance comes back as a plain object without its methods. Comparing objects, merging options over defaults and serialising errors have traps of their own; the next lesson covers them.

> **warn:** `JSON.parse(JSON.stringify(x))` as a "deep clone" is a generated-code favourite. It is only correct for data that is already pure JSON. Dates silently become strings, which then break `getTime()` calls far away from the clone.

> **key:** Ask three questions of every object used as a map: are the keys always strings? Can a key collide with an inherited name? Does anything depend on key order? If any answer is uncomfortable, it should be a Map.

**Quiz:** A memo cache does `cache[args] = result` where `args` is an options object such as `{ page: 2 }`. What happens with two different option objects?
A. Both map to the key "[object Object]", so the second call returns the first call's result
B. Each gets its own entry
C. TypeError: object keys are not allowed
D. The keys are JSON-encoded automatically

*Answer:* A. Both map to the key "[object Object]", so the second call returns the first call's result. Object keys are converted to strings, and every plain object stringifies to "[object Object]". Use a Map keyed by a stable string you build yourself (for example from sorted fields), or a Map keyed by identity if that is what you mean.

**Quiz:** `const copy = structuredClone(new Money(500));` where Money is a class with a `format()` method. What is `typeof copy.format`?
A. "function"
B. It throws DataCloneError
C. "undefined"
D. "object"

*Answer:* C. "undefined". Structured clone copies own data properties but not the prototype chain, so the copy is a plain object holding the instance's own data fields, with no methods. It throws only on values it cannot clone, such as functions.

## Lesson 6: Comparing, merging and serialising objects: {} checks and lost errors

Tiny example: `if (filters === {}) return cachedList;` reads like "if no filters were given". It is never true. The literal `{}` creates a brand new object at that moment, and MDN's [strict equality](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Strict_equality) page gives the rule: "If both operands are objects, return true only if they refer to the same object." No existing value can be the object that was just created.

A variable that holds an object holds a **reference**: an address that points at the object, not the object itself. `===` and `==` between two objects compare those addresses. The contents are never looked at. This lesson collects the bugs that come from that rule and from its cousins: merging objects, copying class instances and turning errors into JSON.

```
function search(filters = {}) {
  if (filters === {}) return "fast path: cached list";    // "no filters given"
  return "slow path: database query";
}
console.log(search());
const tags = [];
console.log(tags == [], tags.length === 0, [1] === [1]);
const users = [{ id: 1 }, { id: 1 }];
console.log(new Set(users).size, new Map(users.map((u) => [u.id, u])).size);
const a = new Date(2025, 0, 1), b = new Date(2025, 0, 1);
console.log(a == b, a === b, a <= b && a >= b, a.getTime() === b.getTime());
console.log(Object.keys({}).length === 0);

$ node identity.js
slow path: database query
false true false
2 1
false false true true
true
```
*Real output on Node.js 22. The fast path never runs, two equal users are both kept by the Set, and two Dates for the same instant are not equal but are both <= and >= each other.*

**Animation: === compares the arrows, not the boxes**
1. search() is called with no argument, so the default parameter creates an empty object and filters points at it.
2. Evaluating the condition creates a second empty object. Its contents are identical to the first.
3. === asks whether both arrows end at the same box. They do not, so the result is false every time, whatever the contents.
4. Asking about the contents needs code that reads them: count the keys. An empty object has 0 keys, so this check is true for the default.

The same rule explains the other lines of the output:

- `tags == []` is false for the same reason. Test emptiness with `tags.length === 0`.
- A Set (and `includes`, `indexOf`, Map keys) compares objects by identity, so two users with the same id are both kept. Deduplicate by a key you choose: `new Map(users.map((u) => [u.id, u]))`.
- Two Dates are objects, so `==` and `===` compare references. But `<`, `<=`, `>` and `>=` first convert both sides to primitives with the hint "number", which calls `valueOf()` and gives milliseconds. That is why `a <= b && a >= b` is true while `a === b` is false. Compare Dates with [getTime()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getTime).
- For real deep equality, Node.js has [util.isDeepStrictEqual](https://nodejs.org/docs/latest-v22.x/api/util.html#utilisdeepstrictequalval1-val2), and tests have `assert.deepStrictEqual`.

This is not a beginner-only mistake. The ESLint team's [case study](https://eslint.org/blog/2022/07/interesting-bugs-caught-by-no-constant-binary-expression/) of the rule no-constant-binary-expression lists real instances: Firefox had `hasData = hasData || data !== { };` (always true), and VS Code had `const newConfigValue = { ...configProfiles } ?? { };` (the fallback can never be used, because an object is never null). The post blames habits from languages "where structures are compared by value" and where "empty lists and dictionaries are falsy", which describes Python, a language assistants write a lot of. The rule [no-constant-binary-expression](https://eslint.org/docs/latest/rules/no-constant-binary-expression) is in ESLint's recommended set and reports every comparison against a newly created object.

**Predict:** `const DEFAULTS = { retries: 3, timeoutMs: 1000 };` and a request handler builds `{ ...DEFAULTS, ...{ retries: req.query.retries, timeoutMs: 50 } }`. The query string has no `retries`. What is `retries` in the result?

*Answer:* `undefined`, not 3. `req.query.retries` is undefined, but the key `retries` is still *present* in the second object, and spread copies every own enumerable property, including one whose value is undefined. The later object wins, so undefined overwrites the default.

```
const DEFAULTS = { retries: 3, timeoutMs: 1000 };
function connect(opts) { return { ...DEFAULTS, ...opts }; }
const query = { timeoutMs: "50" };                  // ?timeoutMs=50, no retries
console.log(connect({ retries: query.retries, timeoutMs: Number(query.timeoutMs) }));
console.log(Object.assign({}, DEFAULTS, { retries: undefined }));
const defined = (o) => Object.fromEntries(Object.entries(o).filter(([, v]) => v !== undefined));
console.log({ ...DEFAULTS, ...defined({ retries: query.retries, timeoutMs: 50 }) });
class Money {
  constructor(cents) { this.cents = cents; }
  get dollars() { return this.cents / 100; }
  format() { return "USD " + this.dollars.toFixed(2); }
}
const price = { ...new Money(500), currency: "USD" };
console.log(price, typeof price.format, price.dollars);

$ node merge.js
{ retries: undefined, timeoutMs: 50 }
{ retries: undefined, timeoutMs: 1000 }
{ retries: 3, timeoutMs: 50 }
{ cents: 500, currency: 'USD' } undefined undefined
```
*Spread and Object.assign both copy keys whose value is undefined. Dropping those keys first keeps the defaults. Spreading a class instance keeps only its own fields.*

**Animation: A spread merge, key by key**
1. The merge starts with an empty object. Two inputs: the defaults, and the options built from the request (retries was missing from the query).
2. ...DEFAULTS copies both keys first: retries 3 and timeoutMs 1000.
3. ...opts copies its keys next. retries is present with the value undefined, so it overwrites 3. timeoutMs 50 overwrites 1000 as intended.
4. Removing undefined-valued keys before merging (or using ?? per field) keeps the default where the caller gave nothing.

MDN's [spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) page defines object spread as copying the "own enumerable properties" of the object. A property that exists with the value undefined is still an own property, so it is copied. The `in` operator and `Object.keys` can tell the two cases apart; spreading cannot. The usual source is code that passes optional fields straight through: `{ retries: req.query.retries }`, `{ limit: body.limit }`. TypeScript does not save you here by default; the lesson *TypeScript's optimistic checks* shows a `Partial<T>` merge typed as complete and the flag that catches it.

The class instance lost its `format` method and its `dollars` getter because both live on the prototype, not on the instance, so spread does not copy them. typescript-eslint's [no-misused-spread](https://typescript-eslint.io/rules/no-misused-spread/) (in its strict-type-checked config) flags spreading class instances, Promises and other values whose properties are not meant to be enumerated.

```
const err = new Error("card declined", { cause: new Error("ECONNRESET") });
console.log(JSON.stringify({ msg: "charge failed", err }));
console.log(Object.keys(err), Object.getOwnPropertyNames(err));
const user = { id: 7 };
console.log(`user: ${user}`);
const toLog = (e) => ({ name: e.name, message: e.message, cause: e.cause && toLog(e.cause) });
console.log(JSON.stringify({ msg: "charge failed", err: toLog(err) }));
const { isDeepStrictEqual } = require("node:util");
const x = { a: 1, b: [2] }, y = { b: [2], a: 1 };
console.log(isDeepStrictEqual(x, y), JSON.stringify(x) === JSON.stringify(y));

$ node errors.js
{"msg":"charge failed","err":{}}
[] [ 'stack', 'message', 'cause' ]
user: [object Object]
{"msg":"charge failed","err":{"name":"Error","message":"card declined","cause":{"name":"Error","message":"ECONNRESET"}}}
true false
```
*An Error turns into {} in JSON. Interpolating an object gives [object Object]. A hand-written serialiser keeps the message and the cause. JSON string comparison depends on key order; isDeepStrictEqual does not.*

Why does the error vanish? MDN's [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) page: "Only enumerable own properties are visited." On an Error, `message`, `stack` and `cause` are own properties but not enumerable (`Object.keys(err)` printed `[]`), so `JSON.stringify({ err })` writes `"err":{}`. Structured logs, API error bodies and job queues that carry errors as JSON all lose the one field anyone needed. Serialise the fields you want explicitly, as `toLog` does, or use a logger that has an error serialiser.

Template literals and `+` call `toString()`, and a plain object's `toString` returns "[object Object]". typescript-eslint's [restrict-template-expressions](https://typescript-eslint.io/rules/restrict-template-expressions/) and [no-base-to-string](https://typescript-eslint.io/rules/no-base-to-string/) (both in recommended-type-checked) report it.

> **warn:** Generated catch blocks love `logger.error(JSON.stringify({ msg, err }))` and `res.status(500).json({ error: err })`. Both send `{}`. Ask to see one real log line or response body from a failing request before approving.

> **tip:** Tools: ESLint no-constant-binary-expression (recommended) for comparisons with `{}` and `[]`; typescript-eslint no-misused-spread, restrict-template-expressions and no-base-to-string; `util.isDeepStrictEqual` or `assert.deepStrictEqual` when you need equality of contents.

> **key:** Objects are compared, deduplicated and looked up by reference. Merges copy every present key, undefined included. JSON keeps only enumerable own data. Each time code compares, merges or serialises an object, ask which of those three rules applies.

**Quiz:** A catch block runs `logger.error(JSON.stringify({ msg: "charge failed", err }))`, where err is an Error with a message and a cause. What reaches the log?
A. The message, the stack and the cause
B. Only the message, because the stack is filtered
C. `{"msg":"charge failed","err":{}}`
D. A TypeError, because Errors cannot be serialised

*Answer:* C. `{"msg":"charge failed","err":{}}`. message, stack and cause are own properties of the Error but not enumerable, and JSON.stringify visits only enumerable own properties. Serialise name, message, stack and cause explicitly, or use a logger with an error serialiser.

**Quiz:** `if (a.updatedAt === b.updatedAt) skipSync();` where both are Date objects holding the same instant. What happens?
A. skipSync runs, because === compares the time values
B. skipSync never runs: === compares two different Date objects by reference
C. It throws a TypeError for comparing objects
D. It depends on the time zone

*Answer:* B. skipSync never runs: === compares two different Date objects by reference. Two Date objects are two references, so === is false even for the same instant. Relational operators convert to milliseconds, but equality does not. Compare a.updatedAt.getTime() === b.updatedAt.getTime().

## Lesson 7: this: decided by the call site, not by where the method lives

Tiny example: `const f = obj.method; f();` runs the same function as `obj.method()`, but inside it `this` is no longer `obj`. In JavaScript, `this` is an implicit argument chosen **when the function is called**: `a.b()` passes `a`, a plain call `b()` passes `undefined`.

What a function does with `undefined` depends on its mode. The spec's [OrdinaryCallBindThis](https://tc39.es/ecma262/#sec-ordinarycallbindthis) uses the value as is for **strict mode** functions; for old **sloppy mode** functions it substitutes the global object. Class bodies and ES modules are always strict, so in modern code a detached method gets `undefined`.

**Predict:** A Poller class has `tick() { this.ticks++ }` and `start()` calls `setInterval(this.tick, 10)`. After 55 ms it logs `this.ticks`. On Node.js 22, what is logged, and is there an error?

*Answer:* It logs `ticks: 0` and nothing throws. `this.tick` passes the bare function. Node's timer calls it with `this` set to the timer's own Timeout object, so `this.ticks++` turns a missing property into NaN on that object, five times, silently.

```
class Poller {
  ticks = 0;
  tick() { this.ticks++; }
  start() {
    const t = setInterval(this.tick, 10);      // passes the function, not the object
    setTimeout(() => { clearInterval(t); console.log("ticks:", this.ticks); }, 55);
  }
}
new Poller().start();

$ node poller.js
ticks: 0
```

```
class Poller {
  ticks = 0;
  tick() { console.log("this is", this?.constructor.name, "ticks =", ++this.ticks); }
}
const p = new Poller();
p.tick();                         // called as a method: this = p
setTimeout(p.tick, 0);            // Node's timer calls it with its Timeout object
const handler = p.tick;
try { handler(); } catch (e) { console.log(`${e.name}: ${e.message}`); }

$ node thiswho.js
this is Poller ticks = 1
TypeError: Cannot read properties of undefined (reading 'ticks')
this is Timeout ticks = NaN
```
*The same method under three call sites (Node.js 22). Called through a timer, this was the Timeout object; called bare, it was undefined and the access threw.*

**Animation: Who supplies this at each call site**
1. A member call: the object before the dot becomes this. This is the only form that matches what the code author meant.
2. Reading the method into a variable (or destructuring it) keeps the function and drops the object. Strict code gets undefined.
3. Passing it as a callback hands control to code you do not own. Node's timers pass their Timeout object; an event emitter passes itself.
4. An arrow function has no this of its own. Wrapping the call in an arrow keeps the outer this, which is the usual fix.

[Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) "don't have their own bindings to this" and MDN warns they should not be used as methods. That cuts both ways: an arrow *wrapping* a call is the fix for callbacks, but an arrow *as* an object method sees the surrounding module's `this`. In a CommonJS file that is `module.exports`, in an ES module it is `undefined`, and it is never the object.

```
class Logger {
  prefix = "[app]";
  log = (msg) => `${this.prefix} ${msg}`;  // arrow in a class field: one per instance
  logM(msg) { return `${this.prefix} ${msg}`; }
}
const lg = new Logger();
const { log, logM } = lg;                  // destructuring detaches both
console.log(log("ok"));
try { logM("x"); } catch (e) { console.log(`${e.name}: ${e.message}`); }
console.log(lg.logM.bind(lg)("bound"), [1].map(lg.logM, lg));
console.log(Object.hasOwn(lg, "log"), Object.hasOwn(lg, "logM"));
const counter = { n: 0, inc: () => this };   // arrow as an object method
console.log(counter.inc() === counter, counter.inc() === module.exports);

$ node thisfix.js
[app] ok
TypeError: Cannot read properties of undefined (reading 'prefix')
[app] bound [ '[app] 1' ]
true false
false true
```
*A class-field arrow survives destructuring because it is created per instance in the constructor (it is an own property, unlike the prototype method). bind and map's thisArg also fix the call.*

Each fix has a cost. `bind` or a wrapping arrow at the call site is cheap and explicit. A class-field arrow is convenient for event handlers, but MDN's [this page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) notes that every instance then carries its own copy of the function. And because it is an own property set in the constructor, a subclass method with the same name on the prototype is shadowed by it.

In a sloppy-mode script the failure is quieter still: a constructor called without `new` writes onto the global object.

```
function Counter() { this.count = 0; }
const c = Counter();               // forgot `new`; this file is not strict mode
console.log(c, globalThis.count);

$ node sloppy.js
undefined 0
```
*A CommonJS file without "use strict" is sloppy mode. this was globalThis, so count became a global variable.*

> **warn:** Generated code often passes methods straight into frameworks: `router.get("/", controller.list)`, `emitter.on("data", this.handle)`, `arr.map(this.format)`. If the method uses `this`, every one of those is a detached call.

> **key:** Look at the call site, not the definition. If a function that uses `this` is passed as a value rather than called with a dot, something must bind it: an arrow wrapper, `.bind(obj)`, or a class-field arrow.

**Quiz:** `app.get("/users", userController.list)` where `list(req, res) { return this.repo.findAll() }` is a class method. What happens on the first request?
A. It works because list was defined on the class
B. TypeError: Cannot read properties of undefined (reading 'repo'), because the framework calls the bare function
C. this is the Express app, so repo is found there
D. It works only in production builds

*Answer:* B. TypeError: Cannot read properties of undefined (reading 'repo'), because the framework calls the bare function. The router receives just the function and calls it without userController as this. Class methods are strict, so this is undefined. Pass (req, res) => userController.list(req, res) or bind it.

**Quiz:** `const counter = { n: 0, inc: () => ++this.n }` in an ES module. What does `counter.inc()` do?
A. Returns 1
B. Returns NaN
C. Increments a global n
D. Throws a TypeError, because the arrow's this is the module's this, which is undefined in an ES module

*Answer:* D. Throws a TypeError, because the arrow's this is the module's this, which is undefined in an ES module. Arrow functions capture this from where they are defined. At the top level of an ES module this is undefined, so ++this.n throws. In a CommonJS file it would silently write to module.exports instead.

## Lesson 8: Scope and closures: var in loops, the TDZ and stale captures

Tiny example: three callbacks created in a `for (var i = 0; i < 3; i++)` loop all report 3. A **closure** is a function together with the variables it could see when it was created ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)). It captures the *variable*, not a snapshot of its value. With `var` there is only one variable `i` for the whole function, so every callback reads its final value.

**Animation: One var binding versus one let binding per iteration**
1. With var, the loop creates one binding i in the function's scope. Each closure keeps a reference to that same binding.
2. The loop keeps incrementing i until the test fails at 3. When the callbacks finally run, all three read i = 3.
3. With let in the loop head, the spec copies the binding into a fresh environment for every iteration, so each closure has its own j.

```
const handlers = [];
for (var i = 0; i < 3; i++) handlers.push(() => i);
console.log(handlers.map((h) => h()));

const handlers2 = [];
for (let j = 0; j < 3; j++) handlers2.push(() => j);
console.log(handlers2.map((h) => h()));

const handlers3 = [];
let k = 0;
for (; k < 3; k++) handlers3.push(() => k);   // let, but declared outside the loop
console.log(handlers3.map((h) => h()));

$ node loopvar.js
[ 3, 3, 3 ]
[ 0, 1, 2 ]
[ 3, 3, 3 ]
```
*The third loop uses let, but declared outside the for head, so there is still only one binding.*

The fix works because of a specific rule. For a `for` statement whose head declares `let` variables, the spec runs [CreatePerIterationEnvironment](https://tc39.es/ecma262/#sec-createperiterationenvironment) before each iteration: it makes a new environment and copies the current values in. That only applies to bindings declared in the loop head, which is why `handlers3` still prints 3, 3, 3. ESLint's [no-loop-func](https://eslint.org/docs/latest/rules/no-loop-func) rule flags functions created in loops that capture such variables.

**Predict:** Inside one function: `console.log(typeof hoistedVar)` before `var hoistedVar = 1`, then `console.log(level)` before `let level = "info"`, then calling `greet()` and `shout()` before `function greet() {...}` and `var shout = function () {...}`. Which lines throw?

*Answer:* `typeof hoistedVar` prints undefined (var is hoisted and initialised to undefined). Reading `level` throws a ReferenceError (temporal dead zone). `greet()` works because function declarations are hoisted with their body. `shout()` throws a TypeError: the var exists but still holds undefined.

```
function report() {
  console.log(typeof undeclared, typeof hoistedVar);
  try { console.log(level); } catch (e) { console.log(e.constructor.name + ": " + e.message); }
  var hoistedVar = 1;
  let level = "info";
  console.log(greet());
  function greet() { return "hi from a hoisted declaration"; }
  try { shout(); } catch (e) { console.log(e.constructor.name + ": " + e.message); }
  var shout = function () { return "HI"; };
}
report();

$ node tdz.js
undefined undefined
ReferenceError: Cannot access 'level' before initialization
hi from a hoisted declaration
TypeError: shout is not a function
```

**Hoisting** means a declaration is processed when its scope is entered, before any line runs. All three kinds are hoisted, but differently. The spec's note on [let and const](https://tc39.es/ecma262/#sec-let-and-const-declarations) says the variables "are created when their containing Environment Record is instantiated but may not be accessed in any way until the variable's LexicalBinding is evaluated". The gap between those two moments is the **temporal dead zone** (TDZ). It also bites modules that import each other in a cycle, which a later lesson shows.

```
function makeRateLimiter(limit) {
  let count = 0;
  const snapshot = { count };          // copies the value 0 once
  return {
    hit() { count++; return count <= limit; },
    stats() { return snapshot; },     // stale: never updated
    live() { return { count }; },
  };
}
const rl = makeRateLimiter(2);
rl.hit(); rl.hit(); rl.hit();
console.log(rl.stats(), rl.live());

$ node stale.js
{ count: 0 } { count: 3 }
```
*snapshot copied the number 0 into a new object once; live() reads the variable every time.*

That last pattern is the general **stale capture**: a value is copied into an object, a default parameter or a callback's argument at one moment, and later code expects it to track changes. UI hooks, cached config and retry loops that captured an old token all show it. Shadowing is its sibling: an inner `const user = ...` hides an outer `user`, so the assignment the author intended never reaches the outer variable.

> **warn:** Reviewers sometimes "fix" a var loop by adding `let` somewhere else in the function. Only `let` or `const` in the loop head (or a `for...of` with `const`) gives one binding per iteration.

> **key:** A closure sees variables, not values. When a callback runs later, ask which binding it reads and what that binding holds at that later time.

**Quiz:** `for (var i = 0; i < urls.length; i++) fetch(urls[i]).then(r => results[i] = r);` What ends up in `results`?
A. One response per index, in order
B. A ReferenceError, because i is out of scope
C. Every response is written to results[urls.length], and the real indexes stay empty
D. Responses in completion order

*Answer:* C. Every response is written to results[urls.length], and the real indexes stay empty. All callbacks share one var i, which equals urls.length by the time any promise settles. Changing var to let in the loop head (or using Promise.all over urls.map) fixes it.

**Quiz:** Which line throws a ReferenceError?
A. `console.log(y); let y = 1;`
B. `console.log(typeof x); var x = 1;`
C. `f(); function f() {}`
D. `console.log(typeof notDeclaredAnywhere);`

*Answer:* A. `console.log(y); let y = 1;`. Reading a let binding before its declaration is evaluated is a TDZ error. var reads as undefined, function declarations are fully hoisted, and typeof on a name that was never declared returns "undefined".

## Lesson 9: Syntax that parses but means something else: ASI, finally, precedence

Tiny example: a function whose body is `return` on one line and `{ ok: true };` on the next returns undefined. The code is valid, it runs, and nothing warns at runtime. This lesson is about code like that: it parses, but into a different program from the one it seems to say. The language-independent version of this (precedence, conditions that are always true) is in *Reviewing AI-generated code*, lesson *Operator precedence and syntax that parses differently*; here are the JavaScript-specific forms.

```
function status() {
  return
    { ok: true };
}
console.log(status());
const load = () => ["a", "b", "c"];
const show = (x) => console.log("show", x);
try {
  const list = load()
  [0, 1].forEach(show)
} catch (e) { console.log(`${e.name}: ${e.message}`); }

$ node asi.js
undefined
TypeError: load(...)[(0 , 1)].forEach is not a function
```
*Both bugs come from line breaks. The first function returns undefined; the second statement indexes into load()'s result instead of starting a new statement.*

The mechanism is **automatic semicolon insertion** (ASI): when a line break separates tokens that would otherwise be a syntax error, the parser inserts a semicolon there. MDN's [lexical grammar](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar) page shows both directions:

- No line break is allowed right after `return`, `throw`, `break` or `continue`. So `return` followed by a line break becomes `return;`, and in MDN's example "the a + b becomes an unreachable statement". Our `{ ok: true }` is parsed as a block holding a label named `ok`.
- ASI does *not* fire when the next line can continue the statement. A line that starts with `(`, `[` or a backtick joins the line above: MDN shows `const b = 1` followed by `[1, 2, 3].forEach(...)` becoming `1[1, 2, 3]`, a property access with the comma expression as key.

ESLint's [no-unreachable](https://eslint.org/docs/latest/rules/no-unreachable) and [no-unexpected-multiline](https://eslint.org/docs/latest/rules/no-unexpected-multiline) catch these; a formatter such as Prettier exposes them.

**Animation: The tree the parser builds, not the one you read**
1. The author means 'key is not in cache'. But unary ! binds tighter than in, so the left operand of in is !key.
2. !"user99" is false, so the test is whether the key "false" is in cache. It is not, so the miss branch never runs. Write !(key in cache).
3. The VS Code bug from the ESLint case study: === binds tighter than ??, so the left side is a boolean, which is never null, and ?? true never applies.
4. A line break after return: ASI ends the statement there. The object literal on the next line becomes a separate, unreachable block.
5. A line starting with [ continues the previous one: load()[0, 1], where the comma operator yields 1, then .forEach on a string.

**Predict:** `save(doc)` awaits `write(doc)` in `try`, rethrows a wrapped error in `catch`, and in `finally` awaits `releaseLock()` and then does `return { saved: true }`. write rejects with "disk full". What does `save()` settle with?

*Answer:* It **resolves** with `{ saved: true }`. The catch block's throw is pending when finally runs, and a `return` inside finally replaces it. The failure is swallowed completely: the caller is told the document was saved.

```
const write = async () => { throw new Error("disk full"); };
const releaseLock = async () => console.log("lock released");
async function save(doc) {
  try {
    await write(doc);
  } catch (e) {
    throw new Error("save failed", { cause: e });
  } finally {
    await releaseLock();
    return { saved: true };                 // "always report back"
  }
}
save({ id: 1 }).then((r) => console.log("resolved:", r), (e) => console.log("rejected:", e.message));

$ node finally.js
lock released
resolved: { saved: true }
```
*The lock was released (good), then the return in finally discarded the thrown error (bad).*

ESLint's [no-unsafe-finally](https://eslint.org/docs/latest/rules/no-unsafe-finally) documentation states the rule: "when return, throw, break, or continue is used in finally, control flow statements inside try and catch are overwritten". MDN's [try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch) page warns about the same thing. The intent behind such code is usually reasonable (always clean up, always reply), but cleanup belongs in finally and the result belongs after the try statement. The rule is in ESLint's recommended set.

```
function shippingCost(tier) {
  let cost = 0;
  switch (tier) {
    case "express": cost += 15;              // no break
    case "standard": cost += 5; break;
    default: cost = 0;
  }
  return cost;
}
console.log(shippingCost("express"), shippingCost("standard"));
const name = "Ana";
console.log("Hello ${name}", `Hello ${name}`);
const cache = { user42: "cached" };
const key = "user99";
if (!key in cache) console.log("miss: load it"); else console.log("treated as a hit");
const theme = "light", saved = undefined;
console.log(theme === saved ?? "light", theme === (saved ?? "light"));
try { throw "not found"; } catch (e) { console.log(typeof e, e.stack); }

$ node misparse.js
20 5
Hello ${name} Hello Ana
treated as a hit
false true
string undefined
```
*Five more lines that run without an error: a missing break, template syntax in ordinary quotes, a negation that binds first, a precedence slip with ??, and a thrown string with no stack.*

What each line shows:

- **Fallthrough**: without `break`, execution continues into the next case, so "express" costs 15 + 5 = 20 ([MDN switch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch)). ESLint [no-fallthrough](https://eslint.org/docs/latest/rules/no-fallthrough) is recommended; TypeScript's `noFallthroughCasesInSwitch` is not part of strict.
- **`"Hello ${name}"` in plain quotes** prints the braces literally. Only backtick strings interpolate. ESLint [no-template-curly-in-string](https://eslint.org/docs/latest/rules/no-template-curly-in-string) catches it but is not in the recommended set.
- **`!key in cache`** and `!x instanceof Y` negate the left operand first. [no-unsafe-negation](https://eslint.org/docs/latest/rules/no-unsafe-negation) is recommended.
- **`a === b ?? c`** compares first, and a boolean is never nullish. The ESLint case study also found `!whitelist.has(name) == null` in Material UI. no-constant-binary-expression reports both.

The last line threw a string. JavaScript lets you throw any value, but only Error objects record a stack, so `throw "not found"` and `reject({ code: 404 })` arrive at the catch with no trace of where they came from (`e.stack` printed undefined). typescript-eslint's [only-throw-error](https://typescript-eslint.io/rules/only-throw-error/) and [prefer-promise-reject-errors](https://typescript-eslint.io/rules/prefer-promise-reject-errors/) (recommended-type-checked) flag them. When you catch and rethrow, keep the original as the [cause](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/cause): `throw new Error("save failed", { cause: e })`, as the save example did.

A related check, `err instanceof SomeError`, can be false for an error of that class when it was created in another realm (an iframe, a `vm` context) or by a second copy of the same package; the lesson *Runtime versions and packages* shows the package case.

> **tip:** ESLint's recommended config already includes no-unsafe-finally, no-fallthrough, no-unsafe-negation, no-unreachable, no-unexpected-multiline and no-constant-binary-expression. no-template-curly-in-string, only-throw-error and prefer-promise-reject-errors must be turned on. If a project has no ESLint config at all, none of these run.

> **warn:** These bugs survive review because the eye reads intent, not grammar. When a line mixes `!` with `in` or `instanceof`, `??` with a comparison, or starts with `(`, `[` or a backtick, add the parentheses or semicolon that make the parse explicit.

**Quiz:** `async function save(doc) { try { await db.write(doc); } catch (e) { throw new Error("save failed", { cause: e }); } finally { return { saved: true }; } }` and db.write rejects. What does `await save(doc)` do?
A. Rejects with "save failed"
B. Rejects with the original db error
C. Resolves with { saved: true }; the error is lost
D. Resolves with undefined

*Answer:* C. Resolves with { saved: true }; the error is lost. A return in finally overrides any pending throw or return from try and catch. ESLint's no-unsafe-finally reports it. Put cleanup in finally and the return after the try statement.

**Quiz:** `if (!user.role in PERMISSIONS) return deny();` where PERMISSIONS is an object keyed by role names. What does the condition test?
A. Whether user.role is missing from PERMISSIONS
B. Whether user.role is falsy
C. It throws a TypeError
D. Whether the key "false" (or "true") exists in PERMISSIONS

*Answer:* D. Whether the key "false" (or "true") exists in PERMISSIONS. ! binds tighter than in, so the left operand is the boolean !user.role, converted to the string "false" or "true". Write !(user.role in PERMISSIONS), or better Object.hasOwn(PERMISSIONS, user.role).

## Lesson 10: Strings and regular expressions: code units, $ patterns and lastIndex

Tiny example: a name that starts with the mathematical letter 𝒳 (U+1D4B3) followed by "avier" has `length` 7, not 6. The spec defines a [String](https://tc39.es/ecma262/#sec-ecmascript-language-types-string-type) as a sequence of 16-bit values, each treated as a **UTF-16 code unit**. Characters outside the Basic Multilingual Plane (the first 65,536 code points) take two code units, a **surrogate pair**: a high surrogate (D800 to DBFF) then a low one (DC00 to DFFF).

`length`, indexing, `slice` and `split("")` all count code units. Iterating with `for...of` or spreading `[...s]` walks **code points** instead.

**Animation: One letter, two code units**
1. The string as JavaScript stores it: seven 16-bit code units. The first letter is the surrogate pair d835 dcb3.
2. length counts code units, so it says 7. A database column limited to 6 characters may or may not agree, depending on how it counts.
3. slice(0, 1) cuts between the two halves. The result is a lone high surrogate: not valid text.
4. Spreading or for...of yields code points: the pair is one element (1d4b3), so there are 6 items.

```
const name = "\u{1D4B3}avier";             // starts with U+1D4B3, outside the BMP
console.log(name.length, [...name].length);
console.log(name.charCodeAt(0).toString(16), name.charCodeAt(1).toString(16),
            name.codePointAt(0).toString(16));
function truncate(s, n) { return s.length > n ? s.slice(0, n) + "..." : s; }
const cut = truncate("ab\u{1D4B3}cd", 3);
console.log(JSON.stringify(cut), cut.isWellFormed());
try { encodeURIComponent(cut); } catch (e) { console.log(`${e.name}: ${e.message}`); }
const cafe1 = "caf\u00e9", cafe2 = "cafe\u0301";      // same text, two spellings
console.log(cafe1 === cafe2, cafe1.length, cafe2.length,
            cafe1 === cafe2.normalize("NFC"));
const seg = new Intl.Segmenter("en", { granularity: "grapheme" });
console.log([...seg.segment(cafe2)].length, [...cafe2].length);

$ node units.js
7 6
d835 dcb3 1d4b3
"ab\ud835..." false
URIError: URI malformed
false 4 5 true
4 5
```
*A truncate helper that counts code units produced a broken string; encodeURIComponent then threw. Normalisation and graphemes are a separate layer on top.*

Three levels to keep apart (first met in the prerequisite lesson *Text is not an array of characters*): code units (`length`), code points (`[...s]`), and what a reader sees as one character, a **grapheme cluster** (`Intl.Segmenter`, [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter)). "café" can be spelled with one precomposed é or with e plus a combining accent; they look the same, compare unequal and have different lengths until normalised. The course *Encodings, parsers and Unicode attacks* owns normalisation forms and their security impact; here the review point is simpler: truncation, length limits and reversing strings must not count code units. [isWellFormed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/isWellFormed) detects lone surrogates.

```
const tpl = "Hello NAME, your code is NAME-42";
console.log(tpl.replace("NAME", "Ana"));
console.log(tpl.replaceAll("NAME", "Ana"));
const amount = "USD $&100";                       // text that contains "$&"
console.log("Total: AMOUNT".replace("AMOUNT", amount));
console.log("Total: AMOUNT".replace("AMOUNT", () => amount));
console.log("Stra\u00dfe".toUpperCase(), "I".toLowerCase(), "I".toLocaleLowerCase("tr"));

$ node replace.js
Hello Ana, your code is NAME-42
Hello Ana, your code is Ana-42
Total: USD AMOUNT100
Total: USD $&100
STRASSE i ı
```

Two traps in `replace`. With a string pattern, MDN's [replace page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace) says "only the first occurrence will be replaced"; use `replaceAll` or a regex with the g flag. And the replacement string is itself a small template language: sequences that begin with a dollar sign are special, for example `$&` inserts the matched text (spec: [GetSubstitution](https://tc39.es/ecma262/#sec-getsubstitution)). User data passed as the replacement can therefore rewrite itself. Passing a function as the replacement turns that off. Case mapping can also change length ("ß" uppercases to "SS") and depends on locale (Turkish dotless ı).

**Predict:** `const isId = /^[a-z]+\d+$/g;` then `["abc1", "abc2", "abc3", "abc4"].map(s => isId.test(s))`. All four strings match the pattern. What is printed?

*Answer:* `[ true, false, true, false ]`. With the g flag the regex object remembers `lastIndex` between calls. After a match at the end of "abc1", lastIndex is 4, so the next test starts at position 4 of "abc2", fails and resets lastIndex to 0.

**Animation: A global regex carries state between calls**
1. A regex literal with the g flag is one object, reused on every loop iteration. lastIndex starts at 0.
2. test("abc1") searches from index 0, matches all four characters, and stores lastIndex = 4 for next time.
3. test("abc2") starts searching at index 4, the end of the string. ^ cannot match there, so it fails and resets lastIndex to 0.
4. The next call starts fresh at 0 and succeeds. A validator built this way rejects every other valid input.

```
const isId = /^[a-z]+\d+$/g;              // a stray g flag
const ids = ["abc1", "abc2", "abc3", "abc4"];
console.log(ids.map((s) => isId.test(s)));
console.log(ids.filter((s) => /^[a-z]+\d+$/.test(s)).length);
console.log(/^line2$/.test("line1\nline2"), /^line2$/m.test("line1\nline2"));
console.log(/^a.c$/.test("a\nc"), /^a.c$/s.test("a\nc"));
console.log(new RegExp("1+1").test("1+1"), typeof RegExp.escape);

$ node regexg.js
[ true, false, true, false ]
4
false true
false true
false undefined
```
*Also shown: ^ and $ match only at string edges without the m flag, . skips newlines without the s flag, and RegExp.escape is missing on Node.js 22.*

The spec's [RegExpBuiltinExec](https://tc39.es/ecma262/#sec-regexpbuiltinexec) ignores `lastIndex` (it starts at 0) unless the g or y (sticky) flag is set, and MDN's [test page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test) calls such regexes stateful. A g flag on a regex used only for yes or no checks is always a bug. `new RegExp(userText)` treats the text as a pattern, so "1+1" means "one or more 1s, then 1". [RegExp.escape](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/escape) fixes that; MDN marks it Baseline 2025 in browsers, but the output shows it is not in Node.js 22. The [Node.js 24.0.0 release notes](https://nodejs.org/en/blog/release/v24.0.0) list it as new, so check which Node.js line a project targets before relying on it. Catastrophic backtracking (ReDoS) is covered in *JavaScript and Node.js security*.

> **key:** For strings ask: what unit does this limit count, and can a cut land inside a pair? For regexes ask: does it carry a g or y flag while being reused, which flags change ^, $ and dot, and is user text being used as a pattern or as a replacement template?

**Quiz:** A display-name check does `name.length <= 20` and then `name.slice(0, 20)` for previews. What can go wrong?
A. Nothing; length counts characters
B. slice throws on emoji
C. length counts bytes in UTF-8
D. Names with characters outside the BMP count double and a slice can split a surrogate pair, producing invalid text that throws in encodeURIComponent

*Answer:* D. Names with characters outside the BMP count double and a slice can split a surrogate pair, producing invalid text that throws in encodeURIComponent. length and slice work in UTF-16 code units. Count code points with [...name].length or graphemes with Intl.Segmenter, and cut on those boundaries.

**Quiz:** `const price = "USD $&5"; template.replace("{price}", price)` What is inserted?
A. USD $&5
B. USD {price}5
C. USD 5
D. It throws because of the $

*Answer:* B. USD {price}5. In a string replacement, the sequence dollar-ampersand means "the matched text", which is "{price}". Use template.replace("{price}", () => price) to insert the value literally.

## Lesson 11: Dates: UTC versus local parsing, zero-based months and DST days

Tiny example: in New York, `new Date("2025-03-01").getDate()` returns 28. A Date is a single number, milliseconds since 1 January 1970 UTC; getters such as `getDate` view that instant in the machine's local time zone. The spec's [Date Time String Format](https://tc39.es/ecma262/#sec-date-time-string-format) section adds the rule that causes the surprise: "When the UTC offset representation is absent, date-only forms are interpreted as a UTC time and date-time forms are interpreted as a local time." The prerequisite course showed the symptom; this lesson adds the rest of Date's traps.

```
const a = new Date("2025-03-01");          // date-only form
const b = new Date("2025-03-01T00:00");    // date-time form, no offset
console.log(a.toISOString(), a.getDate());
console.log(b.toISOString(), b.getDate());
console.log(new Date(2025, 1, 30).toDateString());   // month index 1, day 30
const d = new Date(2025, 0, 31);
d.setMonth(d.getMonth() + 1);                        // "one month later"
console.log(d.toDateString());
console.log(new Date("2025-02-30").toISOString());
console.log(new Date(2025, 0, 15).getDay(), new Date(2025, 0, 15).getDate());

$ TZ=America/New_York node dates.js
2025-03-01T00:00:00.000Z 28
2025-03-01T05:00:00.000Z 1
Sun Mar 02 2025
Mon Mar 03 2025
2025-03-02T00:00:00.000Z
3 15
$ TZ=Asia/Kolkata node dates.js
2025-03-01T00:00:00.000Z 1
2025-02-28T18:30:00.000Z 1
Sun Mar 02 2025
Mon Mar 03 2025
2025-03-02T00:00:00.000Z
3 15
```
*The same file run in two time zones. Only the getDate results and the local-time parse change; overflowing dates are accepted silently in both.*

**Animation: Two strings that look alike, two different instants**
1. A date-only string is read as midnight UTC. That instant is still 28 February in every zone west of UTC.
2. Local getters view the UTC instant in New York (UTC-5 in winter): 19:00 on the previous day. A birthday shows a day early.
3. Add a time without an offset and the rule flips: the string is read as local midnight, a different instant on every server.
4. On a Kolkata machine (UTC+5:30) that local midnight is 18:30 UTC the day before. Same code, different stored value.

The other lines in that output are everyday generated-code bugs:

- Months are zero-based in the numeric constructor and in `getMonth` ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)), so `new Date(2025, 1, 30)` asks for 30 February, which overflows to 2 March.
- "One month later" via `setMonth(getMonth() + 1)` from 31 January gives 3 March for the same reason.
- `"2025-02-30"` is accepted by V8 (Node.js 22): the format only defines the day as 01 to 31, so the date is built and rolls over instead of returning Invalid Date. Do not rely on other engines doing the same.
- `getDay()` is the weekday (3 = Wednesday), `getDate()` the day of the month.
- Strings outside the spec's format fall back to "implementation-specific heuristics" ([Date.parse](https://tc39.es/ecma262/#sec-date.parse)), so `"03/01/2025"` is not portable.

**Predict:** On a machine set to America/New_York, code adds one day with `new Date(start.getTime() + 24 * 60 * 60 * 1000)` where start is 8 March 2025 at 12:00 local. What local time comes out?

*Answer:* 13:00 on 9 March. Daylight saving time began that night, so 9 March in New York is only 23 hours long. Adding 24 hours of milliseconds overshoots by one hour. setDate(getDate() + 1) moves by one calendar day and keeps 12:00.

```
const start = new Date(2025, 2, 8, 12, 0);           // 8 March 2025, 12:00 local
const plus24h = new Date(start.getTime() + 24 * 60 * 60 * 1000);
console.log(plus24h.toString());
const nextDay = new Date(start);
nextDay.setDate(nextDay.getDate() + 1);
console.log(nextDay.toString());
console.log((new Date(2025, 2, 10) - new Date(2025, 2, 9)) / 86400000);
const fmt = new Intl.DateTimeFormat("en-GB", { timeZone: "Asia/Kolkata", dateStyle: "medium", timeStyle: "short" });
console.log(fmt.format(start));

$ TZ=America/New_York node dst.js
Sun Mar 09 2025 13:00:00 GMT-0400 (Eastern Daylight Time)
Sun Mar 09 2025 12:00:00 GMT-0400 (Eastern Daylight Time)
0.9583333333333334
8 Mar 2025, 22:30
```
*The day difference across the DST switch is 0.958 days, so Math.floor-based day counts are off by one. Intl.DateTimeFormat with timeZone formats an instant for a named zone.*

Review rules that follow from the model: store and compare instants (UTC milliseconds or ISO strings with `Z`); keep calendar dates such as birthdays as plain `YYYY-MM-DD` strings rather than Dates; do calendar arithmetic with calendar methods, not multiples of 86,400,000; and format for a user with `Intl.DateTimeFormat` and an explicit `timeZone`. The newer [Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal) API separates these concepts properly; MDN lists it as Baseline 2026 in browsers, but it is not available in Node.js 22 (`typeof Temporal` is `"undefined"` there). The [Node.js 26.0.0 release notes](https://nodejs.org/en/blog/release/v26.0.0) enable Temporal by default, and Node.js 26 became an LTS line in October 2026.

> **warn:** Date tests usually pass on the developer's laptop and fail in CI or production, which run in UTC or another zone. Ask for tests run with a fixed `TZ` west of UTC and across a DST change. Also check comparisons: two Dates are never `==` or `===` to each other, even for the same instant (the lesson on comparing objects explains why); compare `getTime()`.

**Quiz:** A form sends `"2025-07-04"` and the server (in UTC) stores `new Date(input)`. A browser in Los Angeles shows it with `toLocaleDateString()`. What date does the user see?
A. 7/3/2025
B. 7/4/2025
C. 7/5/2025
D. Invalid Date

*Answer:* A. 7/3/2025. The date-only string becomes midnight UTC on 4 July, which is 17:00 on 3 July in Los Angeles (UTC-7 in summer). Keep calendar dates as strings, or parse and display them in the same explicit zone.

**Quiz:** Which expression gives the number of calendar days from 9 March 2025 to 10 March 2025 correctly in every time zone?
A. `(new Date(2025, 2, 10) - new Date(2025, 2, 9)) / 86400000`
B. `new Date(2025, 2, 10).getDay() - new Date(2025, 2, 9).getDay()`
C. `Math.round((Date.UTC(2025, 2, 10) - Date.UTC(2025, 2, 9)) / 86400000)`
D. `Math.floor((new Date(2025, 2, 10) - new Date(2025, 2, 9)) / 86400000)`

*Answer:* C. `Math.round((Date.UTC(2025, 2, 10) - Date.UTC(2025, 2, 9)) / 86400000)`. UTC days are always 86,400,000 ms, so differencing Date.UTC values counts calendar days. Local midnights can be 23 or 25 hours apart, giving 0.958 (floor 0). getDay wraps every week.

## Lesson 12: The event loop: microtasks, nextTick, timers and setImmediate

Tiny example: `setTimeout(f, 0)` does not run `f` now, and a resolved promise's `.then` callback runs before it anyway. JavaScript runs one piece of code at a time on one thread. Work that should happen "later" waits in queues, and the order between queues is fixed by rules. The course *epoll and event loops: serving many sockets from one thread* covers libuv's loop and its phases (libuv is the C library that gives Node.js its event loop and asynchronous I/O); here we need the JavaScript-level queues on top of it.

Two kinds of queued work matter. A **task** (often called a macrotask) is something like a timer firing or an I/O callback. A **microtask** is a promise reaction or a `queueMicrotask` callback. MDN's [microtask guide](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide) states the key rule: after each task, microtasks run "until the microtask queue is empty", including ones added meanwhile.

**Predict:** A CommonJS file logs "1 script start", schedules setTimeout(0), setImmediate, Promise.then, queueMicrotask and process.nextTick, runs an async function that logs, awaits null and logs again, then logs "9 script end". Write the order.

*Answer:* Synchronous code first: 1, 7 (an async function body runs synchronously until its first await), 9. Then Node's nextTick queue: 6. Then microtasks in the order queued: 4, 5, 8 (the code after await resumes as a microtask). Last come the loop phases: the timer (2) and setImmediate (3), whose relative order is not fixed in the main module.

```
console.log("1 script start");
setTimeout(() => console.log("2 setTimeout 0"), 0);
setImmediate(() => console.log("3 setImmediate"));
Promise.resolve().then(() => console.log("4 promise.then"));
queueMicrotask(() => console.log("5 queueMicrotask"));
process.nextTick(() => console.log("6 nextTick"));
(async () => {
  console.log("7 async fn body runs synchronously");
  await null;
  console.log("8 after await");
})();
console.log("9 script end");

$ node order.js
1 script start
7 async fn body runs synchronously
9 script end
6 nextTick
4 promise.then
5 queueMicrotask
8 after await
3 setImmediate
2 setTimeout 0
$ node order.mjs   # same code as an ES module
1 script start
7 async fn body runs synchronously
9 script end
4 promise.then
5 queueMicrotask
8 after await
6 nextTick
3 setImmediate
2 setTimeout 0
```
*Real runs on Node.js 22. In our runs the last two lines appeared in both orders. As an ES module, nextTick moves after the promise callbacks.*

**Animation: Queues while the script runs (CommonJS)**
1. The whole file is one task. Line 1 prints immediately.
2. Lines 2 to 6 only queue work: a timer, a check-phase callback, two microtasks and a nextTick callback. Nothing prints.
3. The async function body runs synchronously and prints 7. At await it suspends and queues its continuation as a microtask.
4. The last synchronous line prints 9. The task is done; now the queues drain.
5. In CommonJS, Node drains the nextTick queue first, then the microtask queue.
6. Microtasks run in FIFO order until the queue is empty: both callbacks, then the code after await.
7. Only now does the event loop reach its phases. Whether the 0 ms timer is already due when the loop starts depends on timing, so 2 and 3 can come in either order.

Node.js documents each of these. The [event loop guide](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick#setimmediate-vs-settimeout) says that in the main module the order of a 0 ms timeout and an immediate "is non-deterministic", but inside an I/O callback the immediate always runs first. The [process docs](https://nodejs.org/docs/latest-v22.x/api/process.html#when-to-use-queuemicrotask-vs-processnexttick) explain the ES module difference: ES modules are evaluated as part of the microtask queue, so there `queueMicrotask` callbacks run before `process.nextTick` ones.

The phase names come from that guide. Each turn of the loop has a **timers** phase (due setTimeout and setInterval callbacks), a **poll** phase (wait for and run I/O callbacks) and a **check** phase (setImmediate callbacks), which runs right after poll. That is why an immediate scheduled from an I/O callback always beats a 0 ms timer.

```
const fs = require("node:fs");
fs.readFile(__filename, () => {
  setTimeout(() => console.log("timeout"), 0);
  setImmediate(() => console.log("immediate"));
});

$ node io.js
immediate
timeout
```
*Inside an I/O callback the poll phase is followed by the check phase, so setImmediate wins every time.*

Because microtasks run until the queue is empty, a microtask that keeps queueing microtasks never lets the loop move on. Timers, I/O and incoming requests all wait. Node's guide warns the same about recursive `process.nextTick`, which can "starve" I/O.

```
const start = Date.now();
setTimeout(() => console.log("timer due at 0 ms ran at", Date.now() - start, "ms"), 0);
let n = 0;
function spin() {                       // each step schedules the next as a microtask
  if (Date.now() - start < 200) { n++; Promise.resolve().then(spin); }
}
spin();
process.on("exit", () => console.log("microtasks run:", n > 100000 ? "over 100000" : n));

$ node starve.js
timer due at 0 ms ran at 200 ms
microtasks run: over 100000
```
*The timer was due at 0 ms but could only run after the 200 ms promise chain ended. A promise-based loop is not a yield.*

> **warn:** Generated code sometimes "yields" with `await Promise.resolve()` or `await null` inside a long loop, expecting other requests to get a turn. That only lets other microtasks run. To let timers and I/O in, yield to a task: `await new Promise(r => setImmediate(r))`, or move CPU work to a worker thread.

> **key:** If correctness depends on which callback runs first, the code is wrong even if it passes. Order should come from explicit chaining (await one, then the other), not from queue rules that change between CommonJS and ES modules or with timing.

**Quiz:** In an ES module (`.mjs`), which runs first: `process.nextTick(a)` or `Promise.resolve().then(b)`, both scheduled at top level?
A. a, because nextTick always runs before promises
B. b, because ES modules are evaluated as part of the microtask queue, so promise callbacks run before nextTick callbacks
C. Either, nondeterministically
D. Neither runs until the next timer phase

*Answer:* B. b, because ES modules are evaluated as part of the microtask queue, so promise callbacks run before nextTick callbacks. The Node.js process docs describe this: in CommonJS nextTick runs first, but in ES modules queueMicrotask and promise callbacks come first. Code moved from CJS to ESM can change order silently.

**Quiz:** A request handler processes 1,000,000 items with `for (...) { work(item); await Promise.resolve(); }`. Do other requests get served during the loop?
A. Yes, every await yields to the event loop
B. Only on multi-core machines
C. Yes, but only in ES modules
D. No: each await only queues a microtask, and microtasks run before the loop can reach timers or I/O

*Answer:* D. No: each await only queues a microtask, and microtasks run before the loop can reach timers or I/O. A resolved promise resumes the function as a microtask, which runs before the event loop proceeds to its next phase. The loop is still effectively synchronous with respect to I/O. Yield with setImmediate or move the work off the main thread.

## Lesson 13: Promises: the missing await, async forEach and unhandled rejections

Tiny example: an `async` function always returns a Promise, even when its body returns `false`. A Promise is an object, and every object is truthy. So `if (isAllowed(user))` without `await` is always true, and `if (!isAllowed(user))` is always false. The permission check below never denies anything, and it reads perfectly.

```
async function isAllowed(user) {
  // pretend this checks a database
  return user.role === "admin";
}
function deleteProject(user) {
  if (!isAllowed(user)) {          // missing await: a Promise is always truthy
    return "403 forbidden";
  }
  return "project deleted";
}
console.log(deleteProject({ role: "guest" }));
console.log(Boolean(isAllowed({ role: "guest" })), isAllowed({ role: "guest" }));

$ node forgot.js
project deleted
true Promise { false }
```
*The guest deleted the project. The value printed on line 2 shows why: a pending-or-fulfilled Promise object, not a boolean.*

**Animation: The check finishes after the decision was made**
1. deleteProject calls the async function. Its body runs synchronously to the end and computes false.
2. But the caller does not get false. It gets a Promise, and the fulfilment is delivered through the microtask queue later.
3. !promise is false because objects are truthy, so the guard is skipped and the delete runs.
4. The real answer, false, arrives after the function has already returned. Nobody reads it.

TypeScript catches part of this. With strict null checks it reports error TS2801 when a Promise is used directly as a condition. It does **not** report the negated form, which is the one a guard clause uses:

```
async function isAllowed(role: string): Promise<boolean> { return role === "admin"; }
function a(role: string) { if (isAllowed(role)) return "deleted"; return "403"; }
function b(role: string) { if (!isAllowed(role)) return "403"; return "deleted"; }
function c(role: string) { const ok = isAllowed(role); return ok ? "deleted" : "403"; }
function d(role: string) { return isAllowed(role) && "deleted"; }

$ tsc --strict --noEmit --target es2022 forgot.ts; echo "exit code $?"
forgot.ts(2,32): error TS2801: This condition will always return true since this 'Promise<boolean>' is always defined.
forgot.ts(4,63): error TS2801: This condition will always return true since this 'Promise<boolean>' is always defined.
forgot.ts(5,35): error TS2801: This condition will always return true since this 'Promise<boolean>' is always defined.
exit code 2
```
*TypeScript 5.9.3. Functions a, c and d are flagged; b, the guard clause with !, compiles cleanly.*

typescript-eslint's [no-misused-promises](https://typescript-eslint.io/rules/no-misused-promises/) rule (its `checksConditionals` option) covers conditions more broadly, and [no-floating-promises](https://typescript-eslint.io/rules/no-floating-promises/) flags promises that are created and never awaited or handled. Both need type information, so they run with the type checker.

**Predict:** `async function saveAll(rows) { const saved = []; rows.forEach(async (row) => { await db.write(row); saved.push(row); }); return saved; }` What does `await saveAll([1, 2, 3])` return?

*Answer:* An empty array. forEach calls each async callback, gets a Promise back and throws it away. saveAll returns immediately; the writes finish later, after the caller has already used the empty result, and any write error becomes an unhandled rejection.

```
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
async function saveAll(rows) {
  const saved = [];
  rows.forEach(async (row) => {
    await sleep(10);               // pretend: write to the database
    saved.push(row);
  });
  return saved;
}
saveAll([1, 2, 3]).then((s) => console.log("saved:", s));
async function saveAllFixed(rows) {
  const saved = [];
  for (const row of rows) { await sleep(10); saved.push(row); }
  return saved;
}
saveAllFixed([1, 2, 3]).then((s) => console.log("fixed saved:", s));

$ node foreach.js
saved: []
fixed saved: [ 1, 2, 3 ]
```
*MDN's forEach page says forEach expects a synchronous function and does not wait for promises. Use for...of with await, or Promise.all over map.*

What happens to a rejection nobody handles? Since Node.js 15 the default [unhandled-rejections mode](https://nodejs.org/docs/latest-v22.x/api/cli.html#--unhandled-rejectionsmode) is `throw`: Node emits `unhandledRejection` and, if no listener handles it, raises it as an uncaught exception, which ends the process. A fire-and-forget call that fails takes down the whole server, often minutes after the request that caused it.

```
async function sendEmail() { throw new Error("SMTP timeout"); }
function signup() {
  sendEmail();                       // fire and forget
  return "welcome!";
}
console.log(signup());
setTimeout(() => console.log("server still running?"), 50);

$ node unhandled.js; echo "exit code: $?"
welcome!
Error: SMTP timeout
Node.js v22.23.2
exit code: 1
```
*Output filtered to the key lines (the stack trace is omitted). The response was sent, then the process exited with code 1.*

One more subtle shape: `return promise` inside `try`. Without `await`, the function returns the pending promise and leaves the try block immediately; when the promise rejects later, the catch is no longer active. With `return await`, the rejection is thrown at the await, inside the try, and the fallback runs.

```
async function fetchUser() { throw new Error("db down"); }
async function getUserA() {
  try { return fetchUser(); }        // promise returned, not awaited
  catch (e) { return "fallback user"; }
}
async function getUserB() {
  try { return await fetchUser(); }  // rejection lands inside try
  catch (e) { return "fallback user"; }
}
getUserA().then(console.log, (e) => console.log("A rejected:", e.message));
getUserB().then(console.log, (e) => console.log("B rejected:", e.message));

$ node returnawait.js
fallback user
A rejected: db down
```

> **warn:** Watch for async callbacks passed where a synchronous result is used: `forEach`, `filter(async ...)` (every Promise is truthy, so nothing is filtered), `reduce(async ...)` (the accumulator becomes a Promise), `sort` comparators, event emitter listeners (the Node.js [events docs](https://nodejs.org/docs/latest-v22.x/api/events.html#capture-rejections-of-promises) call them problematic: a throw becomes an unhandled rejection unless `captureRejections` is set) and Express 4 handlers.

> **key:** Every call to an async function needs one of three things: `await`, a `return` of the promise to a caller who awaits it, or an explicit handler (`.catch`). Anything else is a floating promise.

**Quiz:** `const active = users.filter(async (u) => await isActive(u));` What does `active` contain?
A. Only active users
B. An empty array
C. Every user, because each callback returns a Promise and every Promise is truthy
D. A Promise of the filtered array

*Answer:* C. Every user, because each callback returns a Promise and every Promise is truthy. filter tests the callback's return value for truthiness. An async callback always returns a Promise object, which is truthy. Resolve first: const flags = await Promise.all(users.map(isActive)); then filter by index.

**Quiz:** `async function get() { try { return fetchUser(); } catch { return guest; } }` fetchUser rejects. What does `await get()` do?
A. Rejects with fetchUser's error, because the promise is returned without await and the try block has already exited
B. Returns guest
C. Returns undefined
D. Hangs forever

*Answer:* A. Rejects with fetchUser's error, because the promise is returned without await and the try block has already exited. The catch only covers errors thrown while the try block runs. Returning the promise ends the block; the later rejection passes straight to the caller. Write return await fetchUser() inside try.

## Lesson 14: Async concurrency: sequential awaits, Promise.all, race, cancelling

Tiny example: `for (const s of skus) prices.push(await fetchPrice(s));` is correct and slow. Each request starts only after the previous one finished, so five 100 ms calls take about 500 ms. Starting them all and then waiting, with `Promise.all(skus.map(fetchPrice))`, takes about 100 ms. Both are common in generated code; the bugs are in when each is wrong.

```
const sleep = (ms, v) => new Promise((r) => setTimeout(() => r(v), ms));
const fetchPrice = (sku) => sleep(100, sku.length);
async function sequential(skus) {
  const out = [];
  for (const s of skus) out.push(await fetchPrice(s));
  return out;
}
async function parallel(skus) {
  return Promise.all(skus.map(fetchPrice));
}
(async () => {
  let t = performance.now();
  await sequential(["a", "bb", "ccc", "dddd", "eeeee"]);
  console.log("sequential ms:", Math.round(performance.now() - t));
  t = performance.now();
  console.log(await parallel(["a", "bb", "ccc", "dddd", "eeeee"]));
  console.log("parallel ms:", Math.round(performance.now() - t));
})();

$ node seq.js
sequential ms: 511
[ 1, 2, 3, 4, 5 ]
parallel ms: 101
```
*Real timings from one run; the shape matters, not the exact milliseconds.*

**Animation: Sequential awaits versus Promise.all, and a failing all**
1. Sequential: each await waits for the previous request, so five independent 100 ms calls take 500 ms. Simplified model with equal latencies.
2. Promise.all: all five start at once and the result is ready when the slowest finishes, about 100 ms.
3. If request 2 rejects at 20 ms, Promise.all rejects at 20 ms too. Requests 3 to 5 keep running: nothing was cancelled, and their side effects still happen.

When is sequential right? When order matters, when each step needs the previous result, or when the other side cannot take the load. Unbounded `Promise.all` over 10,000 items opens 10,000 requests at once and meets rate limits and connection caps; the fix is a small concurrency limit (process in batches, or a pool of N workers pulling from a queue).

[Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all) "rejects when any of the input's promises rejects", with that first reason. The others are not stopped; their results and errors are simply ignored.

```
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const charge = async (id) => {
  await sleep(id * 10);
  if (id === 2) throw new Error(`card ${id} declined`);
  console.log(`charged ${id}`);
  return id;
};
(async () => {
  try { await Promise.all([1, 2, 3, 4].map(charge)); }
  catch (e) { console.log("Promise.all rejected:", e.message); }
  await sleep(60);
  const results = await Promise.allSettled([1, 2, 3].map(charge));
  console.log(results.map((r) => r.status + ":" + (r.value ?? r.reason.message)));
})();

$ node all.js
charged 1
Promise.all rejected: card 2 declined
charged 3
charged 4
charged 1
charged 3
[ 'fulfilled:1', 'rejected:card 2 declined', 'fulfilled:3' ]
```
*Cards 3 and 4 were charged after Promise.all had already reported failure. allSettled waits for everything and reports each outcome.*

Promises have no cancellation built in. `Promise.race([work, timeout])` settles with whichever finishes first, but the slow operation keeps running and keeps its socket, query or lock. Real cancellation needs the operation to accept a signal: `fetch` and many Node.js APIs take an `AbortSignal`, and [AbortSignal.timeout](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static) returns one that aborts with a TimeoutError DOMException. Without a signal, Node's fetch waits a long time: its undici client defaults to 300 seconds for the response headers and 300 seconds between body chunks ([undici Client docs](https://github.com/nodejs/undici/blob/main/docs/docs/api/Client.md)).

```
const http = require("node:http");
// a local server that accepts requests and never answers
const server = http.createServer(() => {}).listen(0, async () => {
  const url = `http://127.0.0.1:${server.address().port}/`;
  const slowQuery = () => new Promise((r) => setTimeout(() => { console.log("slow query finished anyway"); r("rows"); }, 300));
  const timeout = (ms) => new Promise((_, rej) => setTimeout(() => rej(new Error("timeout")), ms));
  try { await Promise.race([slowQuery(), timeout(100)]); }
  catch (e) { console.log("race:", e.message); }
  try { await fetch(url, { signal: AbortSignal.timeout(100) }); }
  catch (e) { console.log("fetch:", e.name, "-", e.message); }
  setTimeout(() => { server.closeAllConnections(); server.close(); }, 400);
});

$ node race.js
race: timeout
fetch: TimeoutError - The operation was aborted due to timeout
slow query finished anyway
```
*Against a local server that never answers: race reported a timeout while the slow query finished anyway; fetch with a signal actually aborted.*

**Predict:** `function loadConfig() { return new Promise(async (resolve) => { const text = await readText(); resolve(JSON.parse(text)); }); }` The file holds invalid JSON. What does the caller see?

*Answer:* A promise that never settles, plus an unhandledRejection. The executor is async, so the SyntaxError rejects the executor's *own* hidden promise, which the Promise constructor ignores. MDN notes the executor's return value is ignored; only a synchronous throw would reject the outer promise.

```
function loadConfig() {
  return new Promise(async (resolve, reject) => {
    const text = await Promise.resolve("{bad json");
    resolve(JSON.parse(text));      // throws inside an async executor
  });
}
process.on("unhandledRejection", (e) => console.log("unhandledRejection:", e.constructor.name));
loadConfig().then(() => console.log("loaded"), (e) => console.log("caught:", e.message));
setTimeout(() => console.log("loadConfig() never settled"), 50);

$ node exec.js
unhandledRejection: SyntaxError
loadConfig() never settled
```
*The caller's handlers never run. Write async function loadConfig() { return JSON.parse(await readText()); } instead.*

> **warn:** Retry and timeout helpers produced by assistants often wrap work in `Promise.race` with a timer and call it a timeout. Ask what happens to the losing operation, and whether the timer is cleared when the work wins (a leftover timer keeps the process alive and can fire later).

> **key:** For each group of async calls, decide: independent or dependent? Bounded or unbounded? Should one failure cancel the rest, or should every outcome be reported? Then check that the code (all, allSettled, a limited pool, AbortSignal) says exactly that.

**Quiz:** A checkout charges three cards with `await Promise.all(cards.map(charge))`. The second card is declined. What has happened by the time the catch block runs?
A. No card has been charged
B. The other charges are automatically cancelled
C. All three charges are retried
D. The other charges may already have gone through or may still complete; Promise.all does not stop or undo them

*Answer:* D. The other charges may already have gone through or may still complete; Promise.all does not stop or undo them. Promise.all only stops waiting. Operations already started keep running. Code that needs all-or-nothing must handle compensation explicitly, and allSettled shows which ones succeeded.

**Quiz:** Which code actually stops a slow HTTP request after 2 seconds?
A. `Promise.race([fetch(url), sleep(2000).then(() => { throw new Error("timeout") })])`
B. `fetch(url, { signal: AbortSignal.timeout(2000) })`
C. `setTimeout(() => { throw new Error("timeout") }, 2000); await fetch(url)`
D. `await Promise.any([fetch(url), sleep(2000)])`

*Answer:* B. `fetch(url, { signal: AbortSignal.timeout(2000) })`. Only the signal reaches the fetch implementation, which aborts the connection and rejects with a TimeoutError. race and any just stop waiting, and a throw inside a timer is an uncaught exception unrelated to the request.

## Lesson 15: Races without threads: interleaving at await, caches and timers

Tiny example: two withdrawals of 30 and 50 from a balance of 100, started together with `Promise.all`, leave a balance of 50 instead of 20. "JavaScript is single-threaded, so it has no race conditions" is a common belief and it is wrong. JavaScript runs one callback at a time, but every `await` ends the current piece of work and lets other queued work run before the function resumes. Anything read before an await may be stale after it. The generic form of this bug, check-then-act, is in *Reviewing AI-generated code*, lesson *Shared state: check-then-act and lost updates*; this lesson shows the JavaScript shapes.

**Predict:** `withdraw` reads the account, awaits a 5 ms fraud check, then writes `balance - amount`. Starting at 100, what is the balance after `await Promise.all([withdraw(1, 30), withdraw(1, 50)])`?

*Answer:* 50. Both calls read 100 before either one writes. The first write stores 70, the second stores 100 - 50 = 50 over it. The 30 withdrawal is lost, and no error is raised.

```
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const db = new Map([[1, { balance: 100 }]]);
async function withdraw(id, amount) {
  const acct = db.get(id);                       // read: balance 100
  await sleep(5);                                // fraud check, audit log...
  db.set(id, { balance: acct.balance - amount }); // write back
}
(async () => {
  await Promise.all([withdraw(1, 30), withdraw(1, 50)]);
  console.log("balance:", db.get(1).balance, "(expected 20)");
})();

$ node withdraw.js
balance: 50 (expected 20)
```
*Real output. One thread, no locks, and still a lost update.*

**Animation: One thread, two requests, interleaved at await**
1. Request A reads the balance (100), then reaches await. Its function is suspended and the thread is free.
2. Request B runs in that gap and reads the same balance, 100, then awaits too.
3. A resumes and writes 100 - 30 = 70.
4. B resumes with its stale 100 and writes 50 over the 70. A's withdrawal is gone.
5. Serialised per account, B starts only after A has written, reads 70 and writes 20. Simplified: real awaits vary in length, so which write wins also varies.

ESLint's [require-atomic-updates](https://eslint.org/docs/latest/rules/require-atomic-updates) rule documents the smallest version: `totalLength += await getPageLength(pageNum)` called twice through `Promise.all`. The `+=` reads `totalLength` before the await and writes after it, so "the final value of totalLength will only be the length of one of the two pages". The rule is not in the recommended set because it reports false positives, so it is something a reviewer has to look for: **a value read before an await and written back after it**.

The fixes, best first: let the store do the update atomically (`UPDATE accounts SET balance = balance - :amt WHERE id = :id AND balance >= :amt` in SQL, `INCRBY` in Redis; *SQL pitfalls* covers lost updates in the database itself); or keep a version number and retry on conflict; or, inside one process only, queue the operations per key.

```
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const db = new Map([[1, { balance: 100 }]]);
const tails = new Map();                         // key -> last queued operation
function withLock(key, fn) {
  const run = (tails.get(key) ?? Promise.resolve()).then(fn);
  tails.set(key, run.catch(() => {}));           // a failure must not block the queue
  return run;
}
const withdraw = (id, amount) => withLock(id, async () => {
  const acct = db.get(id);
  await sleep(5);
  db.set(id, { balance: acct.balance - amount });
});
(async () => {
  await Promise.all([withdraw(1, 30), withdraw(1, 50)]);
  console.log("balance:", db.get(1).balance);
})();

$ node lock.js
balance: 20
```
*A per-key queue: each operation on account 1 starts after the previous one settles. It only protects callers in this one process; two servers still need the database to serialise.*

**Quiz:** Which change fixes the lost update in `const a = await db.get(id); await audit(id); await db.put(id, { balance: a.balance - amount })` when the service runs on three servers?
A. Remove the await before audit() so the gap is shorter
B. Wrap the function body in try/catch
C. Use Promise.allSettled instead of Promise.all at the call site
D. Make the store do it atomically, for example UPDATE ... SET balance = balance - :amt WHERE balance >= :amt

*Answer:* D. Make the store do it atomically, for example UPDATE ... SET balance = balance - :amt WHERE balance >= :amt. Shortening the gap only makes the race rarer. An in-process lock does not cover other servers. Only an atomic update (or a version check with retry) in the shared store serialises every writer.

```
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
let loads = 0, failNext = false;
async function fetchUser(id) {
  loads++; await sleep(5);
  if (failNext) { failNext = false; throw new Error("blip"); }
  return { id };
}
const values = new Map();
async function getUserV(id) {                    // caches the value
  if (values.has(id)) return values.get(id);
  const u = await fetchUser(id);
  values.set(id, u);
  return u;
}
const promises = new Map();
function getUserP(id) {                          // caches the promise
  if (!promises.has(id)) promises.set(id, fetchUser(id));
  return promises.get(id);
}
function getUserFixed(id) {
  if (!promises.has(id)) {
    const p = fetchUser(id);
    p.catch(() => promises.delete(id));          // never keep a failure
    promises.set(id, p);
  }
  return promises.get(id);
}
const ten = (f) => Promise.all(Array.from({ length: 10 }, () => f(7)));
(async () => {
  await ten(getUserV); console.log("value cache, 10 callers: loads =", loads);
  loads = 0; await ten(getUserP); console.log("promise cache, 10 callers: loads =", loads);
  promises.clear(); failNext = true;
  for (let i = 0; i < 3; i++) console.log("promise cache:", await getUserP(7).catch((e) => e.message));
  promises.clear(); failNext = true;
  for (let i = 0; i < 3; i++) console.log("fixed:", await getUserFixed(7).catch((e) => e.message));
})();

$ node cache.js
value cache, 10 callers: loads = 10
promise cache, 10 callers: loads = 1
promise cache: blip
promise cache: blip
promise cache: blip
fixed: blip
fixed: { id: 7 }
fixed: { id: 7 }
```
*A cache of values does 10 loads for 10 concurrent callers. A cache of promises does 1, but then keeps a failure forever unless it deletes rejected entries.*

Two more shared-state bugs hide in the most common generated helper, a memoising cache. Caching the *value* only fills the cache after the first load finishes, so every caller that arrives during that load starts its own load: 10 callers, 10 database queries. Under load that is a **stampede**, which the course *Distributed caching* treats at scale. Caching the *promise* fixes it, because every caller awaits the same pending load.

But a promise that rejects stays in the map, and every later caller receives the same old rejection, even after the backend has recovered. The fixed version removes the entry when the promise rejects (`p.catch(() => cache.delete(id))`). A real cache also needs a TTL so successful entries expire.

```
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
let running = 0, peak = 0;
const id = setInterval(async () => {             // "sync every 10 ms"
  running++; peak = Math.max(peak, running);
  await sleep(35);                               // one sync takes 35 ms
  running--;
}, 10);
setTimeout(() => { clearInterval(id); console.log("peak concurrent syncs:", peak); }, 100);
const t0 = Date.now();
setTimeout(() => console.log("30-day reminder fired after", Date.now() - t0, "ms"),
  30 * 24 * 60 * 60 * 1000);
Promise.race([]).then(() => console.log("race([]) settled"));
Promise.all([]).then((v) => console.log("all([]) resolved:", v));
Promise.any([]).catch((e) => console.log("any([]) rejected:", e.name));
const query = { then(resolve) { console.log("then() called: the query runs"); resolve([{ id: 1 }]); } };
(async () => { const rows = await query; console.log("rows:", rows.length); })();

$ node timers.js
(node:PID) TimeoutOverflowWarning: 2592000000 does not fit into a 32-bit signed integer.
Timeout duration was set to 1.
(Use `node --trace-warnings ...` to show where the warning was created)
all([]) resolved: []
any([]) rejected: AggregateError
then() called: the query runs
rows: 1
30-day reminder fired after 4 ms
peak concurrent syncs: 4
```
*Output order is real. Node warns about the 30-day timer and fires it after a few milliseconds; the interval ran four syncs at once; race([]) never settled.*

Each line is a timer or combinator rule:

- **setInterval with async work** starts the next run on schedule whether or not the previous one has finished. MDN's [setInterval](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval) page recommends that you "recursively call a named function using setTimeout()" when the work might take longer than the interval: `async function tick() { await sync(); setTimeout(tick, 10_000); }`.
- **Long delays overflow.** Node's [timers docs](https://nodejs.org/docs/latest-v22.x/api/timers.html#settimeoutcallback-delay-args): "When delay is larger than 2147483647 or less than 1, the delay will be set to 1." 2147483647 ms is about 24.8 days. A 30-day reminder fires immediately. Persist due dates and use a scheduler or job queue instead.

Two rules for promises themselves:

- **Empty inputs.** MDN's [Promise.race](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race): "An empty iterable causes the returned promise to be forever pending." `Promise.all([])` resolves to `[]` and `Promise.any([])` rejects with AggregateError. A timeout helper built on `race(tasks)` hangs when tasks is empty.
- **Thenables.** `await` calls the `then` method of any object that has one. Mongoose's docs, [Queries are Not Promises](https://mongoosejs.com/docs/queries.html#queries-are-not-promises), say "calling a query's .then() executes the query", so awaiting the same query object a second time does not reuse the result: Mongoose throws "Query was already executed".

> **warn:** Generated code often stores request-scoped data in module-level variables (`let currentUser`), increments shared counters across awaits, or caches values instead of promises. In a server, every module-level variable is shared by all requests in flight. Ask who else can run between each read and its write.

> **key:** Every await is a point where other requests run. A value read before it may be stale after it. Look for read, await, write on shared state, and push the update into one atomic operation.

**Quiz:** A subscription service schedules `setTimeout(sendRenewalReminder, 30 * 24 * 60 * 60 * 1000)` in Node.js 22. When does the reminder go out?
A. In 30 days, if the process stays up
B. After about 1 ms, with a TimeoutOverflowWarning
C. Never: the timer is silently dropped
D. In about 24.8 days, the maximum delay

*Answer:* B. After about 1 ms, with a TimeoutOverflowWarning. 30 days is 2,592,000,000 ms, which does not fit in a signed 32-bit integer. Node sets the delay to 1 and prints TimeoutOverflowWarning. Long-term schedules need persisted due dates and a scheduler, which also survive restarts.

## Lesson 16: Node.js I/O that fails quietly: fetch, streams, Buffers, 'error'

Tiny example: `const user = await (await fetch(url)).json();` and the API answers 404 with `{"error":"not found"}`. Nothing throws. `user` is now the error object, and the code goes on to read `user.name` (undefined) or, worse, stores it. MDN's [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch) page is explicit: "A fetch() promise does not reject if the server responds with HTTP status codes that indicate errors (404, 504, etc.)". It rejects only when no response arrives at all (network failure, abort). Checking the status is the caller's job.

This lesson collects Node.js I/O bugs of that kind: the call succeeds, the data is wrong or the resource leaks, and nothing in the logs says so.

**Predict:** A local API returns status 404 with the body `{"error":"not found"}`. What do `res.ok`, `res.status` and `await res.json()` give? And what happens if the code then calls `await res.text()` to log the body?

*Answer:* `false`, `404` and the object `{ error: 'not found' }`: the error body parses as data. The later `res.text()` throws `TypeError: Body is unusable: Body has already been read`, because a response body is a stream that can be read once.

```
const http = require("node:http");
const server = http.createServer((req, res) => {   // a tiny local API
  res.statusCode = req.url === "/users/7" ? 200 : 404;
  res.end(res.statusCode === 200 ? '{"id":7,"name":"Ana"}' : '{"error":"not found"}');
}).listen(0, async () => {
  const API = `http://127.0.0.1:${server.address().port}`;
  const res = await fetch(`${API}/users/8`);
  const user = await res.json();                   // no status check
  console.log("ok:", res.ok, "status:", res.status, "user:", user);
  try { await res.text(); } catch (e) { console.log(`${e.name}: ${e.message}`); }
  async function getJson(url) {
    const r = await fetch(url, { signal: AbortSignal.timeout(5000) });
    const text = await r.text();                   // read the body once
    if (!r.ok) throw new Error(`HTTP ${r.status}: ${text.slice(0, 80)}`);
    return JSON.parse(text);
  }
  try { await getJson(`${API}/users/8`); } catch (e) { console.log(e.message); }
  console.log(await getJson(`${API}/users/7`));
  server.close();
});

$ node fetch.js
ok: false status: 404 user: { error: 'not found' }
TypeError: Body is unusable: Body has already been read
HTTP 404: {"error":"not found"}
{ id: 7, name: 'Ana' }
```
*Against a tiny local server. The unchecked call treats the 404 body as a user. getJson reads the body once as text, checks ok, then parses, and has a timeout.*

Three rules from that run:

- **Check `res.ok`** (true for status 200 to 299, per MDN's [Response.ok](https://developer.mozilla.org/en-US/docs/Web/API/Response/ok)) before using the body. Code ported from axios is especially prone to this, because axios rejects on non-2xx statuses by default ([axios docs](https://axios-http.com/docs/handling_errors)) and fetch does not.
- **Read the body once.** [Response.bodyUsed](https://developer.mozilla.org/en-US/docs/Web/API/Response/bodyUsed) becomes true after the first read. Read it as text, then `JSON.parse` it, so the same text is available for the error message.
- **Set a timeout.** Node's fetch is built on undici, whose [Client options](https://github.com/nodejs/undici/blob/main/docs/docs/api/Client.md) default `headersTimeout` and `bodyTimeout` to 300e3 ms: a stuck upstream holds your request for up to five minutes. `AbortSignal.timeout(ms)`, from the lesson on async concurrency, actually aborts it.

**Animation: One character, two chunks: decoding bytes too early**
1. "€uro" is 6 bytes in UTF-8: the euro sign takes three (E2 82 AC), each ASCII letter one.
2. The socket delivers them as two chunks, split after the second byte. Chunk boundaries follow the network, not the characters.
3. Decoding chunk 1 alone: E2 82 is an incomplete character, so it becomes U+FFFD. Chunk 2 starts with AC, a lone continuation byte: another U+FFFD.
4. A StringDecoder holds E2 82 back after chunk 1, completes the character with AC from chunk 2, and outputs the euro sign intact.

```
const { StringDecoder } = require("node:string_decoder");
const body = Buffer.from("€uro");
console.log(body);
const chunks = [body.subarray(0, 2), body.subarray(2)];   // how the socket split it
let naive = "";
for (const c of chunks) naive += c.toString();             // decodes each chunk alone
console.log(JSON.stringify(naive), naive.length);
const dec = new StringDecoder("utf8");
let good = "";
for (const c of chunks) good += dec.write(c);              // holds back partial bytes
console.log(JSON.stringify(good + dec.end()), Buffer.concat(chunks).toString("utf8"));
const orig = Buffer.from("hello");
const head = orig.slice(0, 1);                             // a view, not a copy
head[0] = 72;                                              // "H"
const copy = Buffer.from(orig.subarray(1, 2));             // a real copy
copy[0] = 69;
console.log(orig.toString());

$ node utf8.js
<Buffer e2 82 ac 75 72 6f>
"��uro" 5
"€uro" €uro
Hello
```
*Per-chunk decoding produced two replacement characters. The decoder and Buffer.concat both kept the euro sign. Buffer.slice changed the original buffer; the copy did not.*

The classic generated body reader is `req.on("data", (chunk) => { body += chunk.toString(); })`. It passes every test written with ASCII text and corrupts any multi-byte character that lands on a chunk boundary: accented names, emoji, CJK text. The [string_decoder docs](https://nodejs.org/docs/latest-v22.x/api/string_decoder.html) describe the fix's mechanism: incomplete multibyte characters are "held in the buffer until the next call to stringDecoder.write()". Use `req.setEncoding("utf8")` (which uses a decoder), collect Buffers and decode once with `Buffer.concat(chunks).toString("utf8")`, or a `TextDecoder` with `{ stream: true }`.

Buffers have one more trap. The [Buffer docs](https://nodejs.org/docs/latest-v22.x/api/buffer.html#bufslicestart-end) say `Buffer.prototype.slice()` "creates a view over the existing Buffer without copying", unlike `Uint8Array.prototype.slice()`, which copies; `subarray` also shares memory. Writing into a "slice" writes into the original. Copy with `Buffer.from(buf.subarray(a, b))` when you need independence.

**Quiz:** Which body reader is correct for a UTF-8 JSON upload in plain Node.js?
A. `let s = ""; req.on("data", (c) => { s += c.toString(); })`
B. `let s = ""; req.on("data", (c) => { s += String(c); })`
C. `const chunks = []; req.on("data", (c) => chunks.push(c)); req.on("end", () => JSON.parse(Buffer.concat(chunks).toString("utf8")))`
D. `let s = ""; req.on("data", (c) => { s += c.toString("latin1"); })`

*Answer:* C. `const chunks = []; req.on("data", (c) => chunks.push(c)); req.on("end", () => JSON.parse(Buffer.concat(chunks).toString("utf8")))`. Concatenating the raw Buffers first means every multi-byte character is complete when it is decoded. Decoding chunk by chunk (with toString or String) splits characters at chunk boundaries, and latin1 decodes UTF-8 wrongly everywhere.

```
const { Readable, PassThrough, Writable } = require("node:stream");
const { pipeline } = require("node:stream/promises");
function upload() {                              // fails on the third chunk
  let i = 0;
  return new Readable({ read() {
    if (++i === 3) this.destroy(new Error("upstream reset"));
    else this.push(`chunk${i}\n`);
  } });
}
const src1 = upload(), dest1 = new PassThrough();
src1.on("error", (e) => console.log("pipe: source error:", e.message));
src1.pipe(dest1);
setTimeout(() => console.log("pipe: destination destroyed?", dest1.destroyed), 50);
const dest2 = new PassThrough();
pipeline(upload(), dest2).catch((e) =>
  console.log("pipeline rejected:", e.message, "| destination destroyed?", dest2.destroyed));
dest2.resume();
const slow = new Writable({ highWaterMark: 16, write(c, enc, cb) { setTimeout(cb, 1); } });
let refused = 0;
for (let i = 0; i < 1000; i++) if (!slow.write("x".repeat(100))) refused++;
console.log("write() returned false", refused, "times; buffered bytes:", slow.writableLength);

$ node pipe.js
write() returned false 1000 times; buffered bytes: 100000
pipe: source error: upstream reset
pipeline rejected: upstream reset | destination destroyed? true
pipe: destination destroyed? false
```
*With pipe, the source failed but the destination stayed open. pipeline rejected and destroyed the destination. Ignoring write()'s return value left 100,000 bytes buffered in memory.*

**Animation: pipe() versus pipeline() when the source fails**
1. src.pipe(gzip).pipe(file) moves data along the chain. It looks complete.
2. The upload fails midway. pipe() does not forward the error and does not close the other streams: gzip and the file stay open, holding a file descriptor, and nothing reports the failure.
3. With await pipeline(src, gzip, file) from node:stream/promises, the same failure destroys every stream in the chain and rejects the promise, so your code sees the error.

The Node.js [stream docs](https://nodejs.org/docs/latest-v22.x/api/stream.html#readablepipedestination-options) warn about `readable.pipe()`: "if the Readable stream emits an error during processing, the Writable destination is not closed automatically. If an error occurs, it will be necessary to manually close each stream in order to prevent memory leaks." [stream.pipeline](https://nodejs.org/docs/latest-v22.x/api/stream.html#streampipelinesource-transforms-destination-callback) does that cleanup and reports the error.

**Backpressure** is the other half. `writable.write()` returns false when the stream's buffer is full; the docs say "further attempts to write data to the stream should stop until the 'drain' event is emitted", and that otherwise Node "will buffer all written chunks until maximum memory usage occurs, at which point it will abort unconditionally". A loop that writes a large export without checking is a memory leak waiting for a big customer. Use pipeline, or `if (!ws.write(x)) await once(ws, "drain")`.

```
const { EventEmitter } = require("node:events");
const db = new EventEmitter();
function handleRequest() {
  db.on("change", () => {});                    // one more listener per request
}
for (let i = 0; i < 11; i++) handleRequest();
const socket = new EventEmitter();
socket.on("data", (d) => console.log("data:", d)); // no 'error' listener
socket.emit("data", "hello");
setTimeout(() => {
  socket.emit("error", new Error("socket hang up"));
  console.log("never printed");
}, 10);

$ node events.js; echo "exit code $?"
data: hello
(node:PID) MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 change listeners added to [EventEmitter]. MaxListeners is 10. Use emitter.setMaxListeners() to increase limit
      throw er; // Unhandled 'error' event
Error: socket hang up
exit code 1
```
*Output filtered to the key lines. The eleventh listener triggers a leak warning; an 'error' with no listener ends the process with exit code 1.*

Sockets, streams, child processes, HTTP requests and most database clients are **EventEmitters**. The [events docs](https://nodejs.org/docs/latest-v22.x/api/events.html#error-events): "If an EventEmitter does not have at least one listener registered for the 'error' event, and an 'error' event is emitted, the error is thrown, a stack trace is printed, and the Node.js process exits." Generated code often attaches `data` and `end` handlers and forgets `error`, so one dropped connection kills the server.

By default "a maximum of 10 listeners can be registered for any single event" before Node prints a MaxListenersExceededWarning. That warning almost always means a listener is being added per request (`db.on("change", ...)` inside a handler) and never removed. Raising the limit with `setMaxListeners(0)` hides the leak instead of fixing it.

```
const { fileURLToPath } = require("node:url");
console.log(encodeURI("a b&c=d"), encodeURIComponent("a b&c=d"));
const u = new URL("https://api.example.com/search");
u.searchParams.set("q", "a b&c=d");
console.log(u.href);
console.log(decodeURIComponent("a+b"), new URLSearchParams("q=a+b").get("q"));
const file = "file:///srv/my app/data.json";
console.log(new URL(file).pathname, fileURLToPath(file));

$ node url.js
a%20b&c=d a%20b%26c%3Dd
https://api.example.com/search?q=a+b%26c%3Dd
a+b a b
/srv/my%20app/data.json /srv/my app/data.json
```
*encodeURI leaves & and = alone, so a query value can split into two parameters. URLSearchParams writes spaces as + and decodes + back to a space; decodeURIComponent does not. new URL keeps %20 in a file path; fileURLToPath decodes it.*

URLs built by string concatenation break on the first value with a space or an ampersand. `encodeURI` is meant for whole URLs and does not escape `&`, `=` or `?`, so it is wrong for query values; [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) encodes a space as `+`, which `decodeURIComponent` will not turn back into a space. Build URLs with `new URL()` and `url.searchParams.set()`, and read them with the same API.

For files, the Node.js [url docs](https://nodejs.org/docs/latest-v22.x/api/url.html#urlfileurltopathurl-options) list `new URL('file:///hello world').pathname` as "Incorrect: /hello%20world" (and Windows drive paths come out as `/C:/path/`). Use `fileURLToPath(import.meta.url)` or `import.meta.dirname`.

> **warn:** Generated Node.js I/O code is usually written for the happy path: a 200 response, ASCII text, a source that never fails, a reader that keeps up. Ask what the code does with a 404, a 5 MB body, a non-ASCII character on a chunk boundary and a connection reset halfway through.

> **key:** Check `res.ok` and set a timeout on every fetch; use `pipeline`, not `pipe`; decode bytes once, after joining them or with a decoder; give every emitter an `'error'` listener; build URLs with `URL` and `URLSearchParams`.

**Quiz:** `const user = await (await fetch(url)).json();` and the API returns status 500 with `{"error":"db"}`. What is `user`?
A. fetch rejects with an HTTP error
B. `{ error: "db" }`; nothing throws
C. `undefined`
D. `res.json()` throws because the status is not 2xx

*Answer:* B. `{ error: "db" }`; nothing throws. fetch resolves for any HTTP response, whatever the status, and json() parses whatever body arrived. Check res.ok (or res.status) before using the body, and throw an error that includes the status.

## Lesson 17: Node.js servers and processes: handlers, blocking, keep-alive, exit

Tiny example: the deploy sets `DRY_RUN=false`, and the code says `if (process.env.DRY_RUN) return;`. Every environment variable is a string, and `"false"` is a non-empty string, so it is truthy: the job never runs in production. The Node.js [process docs](https://nodejs.org/docs/latest-v22.x/api/process.html#processenv) add that even assigning a non-string converts it: "Assigning a property on process.env will implicitly convert the value to a string."

```
// the deploy config set DRY_RUN=false and PORT=3000
if (process.env.DRY_RUN) console.log("dry run: skipping charges");
const port = process.env.PORT || 8080;
console.log(port + 1, typeof port);
const flag = (s) => s === "true" || s === "1";
console.log(flag(process.env.DRY_RUN), Number(process.env.PORT) + 1);
process.env.FEATURE_X = false;
console.log(typeof process.env.FEATURE_X, process.env.FEATURE_X ? "enabled" : "disabled");

$ DRY_RUN=false PORT=3000 node env.js
dry run: skipping charges
30001 string
false 3001
string enabled
```
*"false" is truthy, PORT || 8080 keeps the string "3000" so + 1 concatenates, and assigning false stores the string "false".*

Parse the environment once, at startup, into a typed and validated config object: `flag === "true"`, `Number(port)` with a NaN check, and a hard failure if a required value is missing. Then pass that object around instead of reading `process.env` deep inside the code. The same string rule applies to query strings and headers, which the first lessons of this course covered.

The next bug depends on the Express version. Express 4 ignores the promise an async handler returns. If the handler throws or an awaited call rejects, Express never hears about it: the rejection is unhandled, and under Node's default since version 15 (see the lesson on promises) the process exits.

```
const express = require(process.argv[2]);        // "express4" or "express5"
const app = express();
app.get("/users/:id", async (req, res) => {
  const user = await Promise.reject(new Error("db down"));   // a failed query
  res.json(user);
});
app.use((err, req, res, next) => res.status(500).json({ error: err.message }));
const server = app.listen(0, async () => {
  const url = `http://127.0.0.1:${server.address().port}/users/1`;
  const r = await fetch(url, { signal: AbortSignal.timeout(500) });
  console.log(r.status, await r.text());
  server.close();
});

$ node app.js express4; echo "exit code $?"   # Express 4.22
Error: db down
Node.js v22.23.2
exit code 1
$ node app.js express5   # Express 5.3
500 {"error":"db down"}
```
*The same handler under both versions, Node.js 22. Express 4: the process crashed (output filtered to the key lines). Express 5: the error middleware answered with a 500.*

Express 5's [error-handling guide](https://expressjs.com/en/guide/error-handling.html) states the new rule: "Route handlers and middleware that return a Promise call next(value) automatically when they reject or throw an error". Express 5.0.0 was released on 9 September 2024 and became the default `latest` tag on npm with 5.1 on 31 March 2025 ([Express blog](https://expressjs.com/en/blog/2025-03-31-v5-1-latest-release)). Years of tutorials, and so much of what assistants learned from, are Express 4. Check `package.json` before deciding whether an async handler needs `try { ... } catch (err) { next(err) }`. Even in Express 5, an error thrown inside a `setTimeout` callback is not caught; the guide says to catch it there and pass it to `next`.

**Animation: A guard without return: two responses to one request**
1. POST /login arrives with an empty JSON body.
2. The guard sees no email and calls res.status(400).json(...). That writes the headers and the body and ends the response.
3. There is no return, so the handler keeps going: it awaits findUser and calls res.json(user).
4. Setting headers on a finished response throws ERR_HTTP_HEADERS_SENT. The client already has its 400; the server logs an error per request, or crashes if nothing catches it.

```
const express = require("express5");
const app = express();
const findUser = async (email) => ({ email });
app.post("/login", express.json(), async (req, res) => {
  if (!req.body.email) res.status(400).json({ error: "email required" });   // no return
  const user = await findUser(req.body.email);
  res.json(user);
});
app.use((err, req, res, next) => {
  console.log("server:", err.code, "-", err.message);
  if (res.headersSent) return next(err);       // Express: delegate once headers are sent
  res.status(500).json({ error: "internal" });
});
const server = app.listen(0, async () => {
  const r = await fetch(`http://127.0.0.1:${server.address().port}/login`, {
    method: "POST", headers: { "content-type": "application/json" }, body: "{}" });
  console.log("client:", r.status, await r.text());
  server.close();
});

$ node twice.js
server: ERR_HTTP_HEADERS_SENT - Cannot set headers after they are sent to the client
client: 400 {"error":"email required"}
```
*Express 5 routed the throw to the error middleware, which logged it and, as the Express guide requires once headers are sent, delegated to the default handler. Output filtered to the two log lines.*

Node's [errors reference](https://nodejs.org/docs/latest-v22.x/api/errors.html#err_http_headers_sent) defines the code: "An attempt was made to add more headers after the headers had already been sent." The review rule is `return res.status(...).json(...)` in every guard clause. The mirror image is a branch that never responds: a missing `else`, or a `catch` that only logs. That request hangs until a proxy or the client gives up, which looks like a timeout, not a bug. Test every early-exit branch and assert the status code.

```
const crypto = require("node:crypto");
const t0 = performance.now();
const ms = () => Math.round(performance.now() - t0);
setTimeout(() => console.log("timer due at 10 ms ran at", ms(), "ms"), 10);
crypto.pbkdf2Sync("hunter2", "salt", 600_000, 32, "sha256");   // inside a handler
console.log("pbkdf2Sync returned at", ms(), "ms");
crypto.pbkdf2("hunter2", "salt", 600_000, 32, "sha256", () =>
  console.log("async pbkdf2 finished at", ms(), "ms"));

$ node block.js
pbkdf2Sync returned at 73 ms
timer due at 10 ms ran at 76 ms
async pbkdf2 finished at 150 ms
```
*Timings from one run. While pbkdf2Sync ran, the 10 ms timer, and every other request, waited. The async version ran on libuv's thread pool and left the loop free.*

The official guide [Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) is direct: "In a server, you should not use the following synchronous APIs", listing `crypto.pbkdf2Sync`, `crypto.randomFillSync`, `zlib.inflateSync` and `zlib.deflateSync`, synchronous file system calls, and `execSync`/`spawnSync`. It warns that JSON.parse and JSON.stringify "can take surprisingly long" for large input: its 50 MB example took 0.7 s to stringify and 1.3 s to parse, and every other client waits for that long. Use the async APIs, cap request body sizes (`express.json({ limit })`), and move heavy CPU work to a worker thread. The guide's ReDoS section belongs to the course *JavaScript and Node.js security*.

**Animation: Keep-alive behind a load balancer: who closes first**
1. A response finishes at 0 s. The load balancer keeps the connection open to reuse it; its idle timeout is 60 s (the AWS ALB default).
2. Node's server.keepAliveTimeout defaults to 5 s. When it expires, Node starts closing its end of the idle connection.
3. A new request arrives at the load balancer just then. It still thinks the connection is usable and sends the request on it.
4. The request hits a closed socket and the client gets an intermittent 502. Fix: keep-alive on the server longer than the load balancer's idle timeout. Simplified timings.

The defaults behind that picture are official: Node's [http docs](https://nodejs.org/docs/latest-v22.x/api/http.html#serverkeepalivetimeout) give `server.keepAliveTimeout` a default of 5000 ms (Node 22.19 added a 1 s `keepAliveTimeoutBuffer` on top of it for the actual socket timeout), and the [AWS ALB documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html#connection-idle-timeout) sets the idle timeout to 60 seconds by default. Either way the server gives up first. The same AWS page gives the fix and the symptom: "configure the idle timeout of your application to be larger than the idle timeout configured for the load balancer", otherwise the load balancer can send a request on a closing connection and return a 502. So set `server.keepAliveTimeout` above the load balancer's idle timeout (for example 65 s) and, as practitioners add, `server.headersTimeout` above that. The symptom is a few 502s per thousand requests that no application log explains.

**Predict:** `report.js` prints a 200,001-byte line with `console.log` and then calls `process.exit(0)`. On macOS, what does `node report.js | wc -c` print?

*Answer:* Less than 200001: in our runs usually 65536, once 131072. Writes to a pipe are asynchronous on POSIX, and process.exit ends the process before the rest of stdout is flushed. Setting process.exitCode instead lets Node finish the write and exit on its own.

```
console.log("x".repeat(200_000));   // a 200 KB report
process.exit(0);

$ for i in 1 2 3; do node report.js | wc -c; done
   65536
   65536
   65536
$ cat report2.js; node report2.js | wc -c
console.log("x".repeat(200_000));   // a 200 KB report
process.exitCode = 0;               // let Node flush stdout, then exit
  200001
```
*macOS, Node.js 22. The cut-off point is not fixed: it depends on how much of the pipe was flushed when exit ran.*

The [process docs](https://nodejs.org/docs/latest-v22.x/api/process.html#processexitcode) say process.exit forces an exit "even if there are still asynchronous operations pending that have not yet completed fully, including I/O operations to process.stdout and process.stderr", and [A note on process I/O](https://nodejs.org/docs/latest-v22.x/api/process.html#a-note-on-process-io) explains why only some setups lose data: pipes are "synchronous on Windows, asynchronous on POSIX". It bites CLIs that print JSON for another program: the [apify/mcpc pull request #17](https://github.com/apify/mcpc/pull/17) describes JSON output piped to jq being "silently truncated at exactly 65,536 bytes". Set `process.exitCode` and return.

The same page has a warning for a popular generated "keep the server alive" snippet, `process.on("uncaughtException", (e) => console.error(e))`: "It is not safe to resume normal operation after 'uncaughtException'." The handler is for synchronous cleanup before exiting; a supervisor (systemd, Kubernetes, a process manager) should restart the process.

> **warn:** Generated server code tends to assume Express 5 semantics on Express 4, read `process.env` as booleans and numbers, and "fix" crashes by catching uncaughtException and carrying on. Each of these turns a loud failure into a quiet one.

> **key:** For server code, check: the Express major version; a `return` with every response; no synchronous crypto, zlib, fs or child_process calls in handlers; body size limits; keep-alive longer than the load balancer's; `process.exitCode` instead of `process.exit()`; crash and restart instead of resuming after uncaughtException.

**Quiz:** Express 4.x on Node.js 22 with default flags: `app.get("/x", async () => { throw new Error("boom"); })`. A request arrives. What happens?
A. Express's default error handler answers 500
B. The rejection is unhandled, so the process exits and the request is never answered
C. The request gets an empty 200
D. Express logs a warning and continues

*Answer:* B. The rejection is unhandled, so the process exits and the request is never answered. Express 4 ignores the promise an async handler returns, so the rejection is never passed to next(). Node 15 and later treat an unhandled rejection as an uncaught exception and exit. Express 5 forwards it to the error middleware instead.

**Quiz:** A job starts with `if (process.env.DRY_RUN) return;` and the deployment sets `DRY_RUN=false`. What happens?
A. The job runs, because DRY_RUN is false
B. Node.js throws, because env values must be "true" or "1"
C. It depends on whether the variable is exported
D. The job returns early: "false" is a non-empty string, so it is truthy

*Answer:* D. The job returns early: "false" is a non-empty string, so it is truthy. Environment variables are always strings. Only an empty string is falsy. Parse flags explicitly at startup (for example value === "true") into a validated config object.

## Lesson 18: TypeScript types are erased: casts, any and unvalidated JSON

Tiny example: `const port = JSON.parse(raw) as number;` compiles even when `raw` is `"\"8080\""` and `port` is a string at runtime. TypeScript checks your program, then removes the types. The handbook's section on [erased types](https://www.typescriptlang.org/docs/handbook/2/basic-types.html) says it plainly: "Type annotations never change the runtime behavior of your program." Every value that enters at runtime (JSON, environment variables, database rows, `postMessage`) arrives without any check unless you write one. The prerequisite lesson *Types that lie at the edges of a program* showed the `as User` cast; this lesson covers every escape hatch and what each compiler flag does and does not check.

**Animation: Where TypeScript's checking ends**
1. At compile time tsc checks code against declared types. This is where every TypeScript guarantee lives.
2. The emitted JavaScript has no types at all: annotations, interfaces and as casts are deleted.
3. Data enters at runtime, after checking is over. JSON.parse returns any, so whatever arrives is accepted as the declared type.
4. The only defence at that boundary is code that runs: a validator that checks each field before the value gets a type.

```
interface User { id: number; email: string; isAdmin: boolean }

function parseUser(body: string): User {
  return JSON.parse(body) as User;      // compiles: JSON.parse returns any
}

const u = parseUser('{"id": "42", "email": null}');
console.log(u.id + 1, typeof u.id);       // the type says number
console.log(u.isAdmin ? "admin" : "not admin");
try { console.log(u.email.toLowerCase()); } catch (e) { console.log((e as Error).message); }

$ tsc --strict --target es2022 --module commonjs erase.ts; echo "exit code $?"
exit code 0
$ node erase.js
421 string
not admin
Cannot read properties of null (reading 'toLowerCase')
```
*TypeScript 5.9.3, then Node.js 22. No compile error, and three runtime surprises: string concatenation (421), a missing boolean, and null where the type promised a string.*

Three escape hatches made that possible. `JSON.parse` (and `Response.json()`) return `any`, which turns off checking for everything it touches. A **type assertion** `as User` tells the compiler to believe you; the handbook's [everyday types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) page notes that assertions are "removed by the compiler" and that "there is no runtime checking associated with a type assertion". The same page describes the postfix `!` (non-null assertion) as an assertion that removes null and undefined "without doing any explicit checking".

```
const prices = new Map<string, number>([["apple", 3]]);
function priceOf(item: string): number {
  return prices.get(item)!;               // non-null assertion: "trust me"
}
const total = priceOf("apple") + priceOf("pear");
console.log(total);
const users: { name: string }[] = [];
const first = users[0];                   // type is { name: string } without noUncheckedIndexedAccess
try { console.log(first.name); } catch (e) { console.log((e as Error).message); }

$ tsc --strict --target es2022 --module commonjs bang.ts; echo "exit code $?"
exit code 0
$ tsc --strict --noUncheckedIndexedAccess --noEmit --target es2022 bang.ts; echo "exit code $?"
bang.ts(9,19): error TS18048: 'first' is possibly 'undefined'.
exit code 2
$ node bang.js
NaN
Cannot read properties of undefined (reading 'name')
```
*A Map lookup with ! and an array index both compile under --strict. Only --noUncheckedIndexedAccess (not part of strict) flags the index.*

A **type predicate** (`x is Order`, see [narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)) is another promise the compiler trusts. If the function body checks less than the predicate claims, every caller is narrowed to a type the value does not have.

```
interface Order { id: string; total: number }

// A type predicate is a promise the compiler believes without checking.
function isOrder(x: unknown): x is Order {
  return typeof x === "object" && x !== null && "id" in x;   // forgot total
}

const data: unknown = JSON.parse('{"id": "A1"}');
if (isOrder(data)) {
  console.log(data.total.toFixed(2));   // compiles; total is undefined at runtime
}

$ tsc --strict --target es2022 --module commonjs guard.ts; echo "exit code $?"
exit code 0
$ node guard.js
TypeError: Cannot read properties of undefined (reading 'toFixed')
```
*Compiles cleanly; at runtime total is missing. Node's output is filtered to the error line.*

The fix is to treat outside data as `unknown` and check it with code before giving it a type. Hand-written parsers work; schema validation libraries generate the same checks from one declaration. Either way, a parse function returns a typed value or throws.

Two details trip hand-written checks: `typeof null` and `typeof []` are both "object", so an object check needs `x !== null` and arrays need `Array.isArray`. For literals you write yourself, prefer [satisfies](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator) (TypeScript 4.9) to `as`: `{} as Cfg` compiles with a required field missing, while `{} satisfies Cfg` is error TS1360. The most common real case is a `Date` field filled from JSON, where the value is a string; the lesson *TypeScript's optimistic checks* shows it.

```
interface Order { id: string; total: number }

function parseOrder(x: unknown): Order {
  if (typeof x !== "object" || x === null) throw new TypeError("order: not an object");
  const o = x as Record<string, unknown>;
  if (typeof o.id !== "string") throw new TypeError("order.id: expected string");
  if (typeof o.total !== "number" || !Number.isFinite(o.total)) throw new TypeError("order.total: expected finite number");
  return { id: o.id, total: o.total };
}
for (const body of ['{"id":"A1","total":9.5}', '{"id":"A1"}', '{"id":"A1","total":"9.5"}']) {
  try { console.log(parseOrder(JSON.parse(body))); } catch (e) { console.log((e as Error).message); }
}

$ tsc --strict --target es2022 --module commonjs validate.ts; echo "exit code $?"
exit code 0
$ node validate.js
{ id: 'A1', total: 9.5 }
order.total: expected finite number
order.total: expected finite number
```

> **warn:** `as`, `!`, `any`, `// @ts-ignore` and hand-written `x is T` predicates are where generated TypeScript hides its guesses. Each one is a claim you must verify by reading the code that produced the value.

> **key:** Types describe what the code expects; only runtime checks describe what actually arrived. Find the boundary where data enters and check that something validates it there.

**Quiz:** `const user = (await res.json()) as User;` compiles under `--strict`. The API returns `{ "id": "7" }` while User says `id: number`. What does `user.id + 1` give?
A. "71"
B. 8
C. A compile error
D. A runtime TypeError from the cast

*Answer:* A. "71". The cast is erased and nothing checks the value. id is the string "7", so + concatenates. Validate the parsed JSON (typeof id === "number") before treating it as User.

**Quiz:** Which change makes TypeScript report `users[0].name` as possibly undefined?
A. Turning on --strict
B. Adding a type assertion users[0] as User
C. Turning on --noUncheckedIndexedAccess
D. Declaring users as readonly User[]

*Answer:* C. Turning on --noUncheckedIndexedAccess. Index access on arrays and index signatures is assumed to succeed even under --strict. noUncheckedIndexedAccess adds undefined to those reads, so callers must check.

## Lesson 19: Where TypeScript is unsound on purpose: variance, extra keys, enums

Even with no casts and no `any`, TypeScript accepts some programs that fail at runtime. The handbook says so in [A Note on Soundness](https://www.typescriptlang.org/docs/handbook/type-compatibility.html): "TypeScript's type system allows certain operations that can't be known at compile-time to be safe", and those places "were carefully considered". A type system is **sound** if every program it accepts is free of the type errors it claims to prevent. Knowing the deliberate holes tells you where to look.

Tiny example: a `Dog[]` can be assigned to an `Animal[]` variable, and then a `Cat` can be pushed into it.

```
class Animal { name = "animal" }
class Dog extends Animal { bark() { return "woof"; } }
class Cat extends Animal { meow() { return "meow"; } }

const dogs: Dog[] = [new Dog()];
const animals: Animal[] = dogs;          // allowed: arrays are covariant
animals.push(new Cat());                 // allowed: a Cat is an Animal
for (const d of dogs) {
  try { console.log(d.bark()); } catch (e) { console.log((e as Error).message); }
}

$ tsc --strict --target es2022 --module commonjs cov.ts; echo "exit code $?"
exit code 0
$ node cov.js
woof
d.bark is not a function
```
*No compile error. The array the dogs variable points to now holds a Cat.*

**Animation: Two variable types, one array**
1. dogs refers to an array holding one Dog.
2. animals = dogs copies the reference. TypeScript allows it because arrays are treated as covariant: a Dog[] counts as an Animal[].
3. animals.push(new Cat()) type-checks: a Cat is an Animal. But it writes into the one shared array.
4. Iterating dogs now yields a Cat typed as Dog, and d.bark() throws. Readers of a mutable array are fine with covariance; writers are not.

Function parameters have a similar hole. The handbook's section on function parameter bivariance calls accepting a function that wants a *narrower* parameter "unsound". The [strictFunctionTypes](https://www.typescriptlang.org/tsconfig/#strictFunctionTypes) flag (part of `strict`) closes it, but its documentation says it "only applies to functions written in function syntax, not to those in method syntax". So the same callback type is checked or not depending on how the interface spells it.

```
interface Handler {
  onEvent(e: string | number): void;            // method syntax: parameters checked bivariantly
}
interface HandlerProp {
  onEvent: (e: string | number) => void;       // property syntax: checked contravariantly under strict
}
const onlyStrings = (e: string) => console.log(e.toUpperCase());
const h: Handler = { onEvent: onlyStrings };     // accepted
try { h.onEvent(42); } catch (e) { console.log((e as Error).message); }
const h2: HandlerProp = { onEvent: onlyStrings }; // rejected

$ tsc --strict --target es2022 --module commonjs bivar.ts; echo "exit code $?"
bivar.ts(10,27): error TS2322: Type '(e: string) => void' is not assignable to type '(e: string | number) => void'.
  Types of parameters 'e' and 'e' are incompatible.
    Type 'string | number' is not assignable to type 'string'.
      Type 'number' is not assignable to type 'string'.
exit code 2
$ node bivar.js
e.toUpperCase is not a function
```
*The property form is rejected, the method form is accepted. Note also that tsc still wrote bivar.js despite the error, and node ran it: noEmitOnError is false by default.*

Objects are checked **structurally**: a value fits a type if it has at least the required properties. Extra properties are allowed, which has two consequences. First, the [excess property check](https://www.typescriptlang.org/docs/handbook/2/objects.html) that catches typos only runs on a *fresh* object literal written directly where the type is expected. Second, `Object.keys(p)` is typed `string[]`, not `(keyof Point)[]`, because a Point at runtime may carry more keys.

```
interface Options { retries?: number; timeoutMs?: number }
function connect(o: Options) { return o.retries ?? 3; }

// connect({ retry: 5 });                 // error: excess property check on a fresh literal
const opts = { retry: 5, timeoutMs: 100 }; // typo "retry"
console.log(connect(opts));                // compiles: not a fresh literal, typo is silently ignored

interface Point { x: number; y: number }
function sum(p: Point) {
  let s = 0;
  for (const k of Object.keys(p)) s += (p as any)[k];
  return s;
}
const p3 = { x: 1, y: 2, label: "A" };
console.log(sum(p3));                      // a Point value may carry more keys

$ tsc --strict --target es2022 --module commonjs excess.ts; echo "exit code $?"; node excess.js
exit code 0
3
3A
$ cat excess2.ts; tsc --strict --noEmit excess2.ts
interface Options { retries?: number; timeoutMs?: number }
function connect(o: Options) { return o.retries ?? 3; }
connect({ retry: 5 });
excess2.ts(3,11): error TS2353: Object literal may only specify known properties, and 'retry' does not exist in type 'Options'.
```
*The typo "retry" is ignored when it arrives through a variable and caught only in a literal. The sum included the label: 1 + 2 + "A" is "3A".*

Numeric **enums** add their own runtime surprises. The compiler emits an object with a reverse mapping (number to name as well as name to number), so `Object.keys` and `Object.values` return both halves. TypeScript 5.0's [enum overhaul](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html) made assigning an out-of-range *literal* an error, but any value of type `number` is still accepted.

A related check for enums and unions: a `switch` meant to handle every member needs an [exhaustiveness check](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking), `default: { const unreachable: never = x; }`. Adding a member then fails to compile (TS2322, not assignable to type 'never') instead of silently falling through. typescript-eslint's [switch-exhaustiveness-check](https://typescript-eslint.io/rules/switch-exhaustiveness-check/) reports the same gap without the hand-written default.

```
enum Status { Active, Suspended, Deleted }
console.log(Object.keys(Status));
console.log(Object.values(Status).length, Status[0], Status["Active"]);
const allowed = Object.values(Status);              // looks like [0, 1, 2]
console.log(allowed.includes("Deleted" as any));
function setStatus(s: Status) { return Status[s]; }
const fromDb: number = 7;
console.log(setStatus(fromDb));                     // any number variable is accepted
enum Color { Red = "RED", Green = "GREEN" }
console.log(Object.values(Color));

$ tsc --strict --target es2022 --module commonjs enum.ts; echo "exit code $?"
exit code 0
$ node enum.js
[ '0', '1', '2', 'Active', 'Suspended', 'Deleted' ]
6 Active 0
true
undefined
[ 'RED', 'GREEN' ]
```
*Six keys for a three-member enum, a name found in the value list, and 7 accepted as a Status because it came from a number variable (setStatus(7) written as a literal is rejected with TS2345).*

> **warn:** Generated validation often does `Object.values(Status).includes(x)` for a numeric enum. That list includes the member *names* too, so the string "Deleted" passes as a valid status.

> **key:** The compiler is generous in four places to watch: mutable arrays passed to wider types, method-syntax callbacks, objects with extra keys (and anything built from Object.keys), and numeric enums fed from plain numbers.

**Quiz:** `interface Options { retries?: number; timeoutMs?: number }` and `const o = { retires: 5, timeoutMs: 100 }; connect(o);` (note the typo). What does tsc --strict report?
A. Error: 'retires' does not exist in type 'Options'
B. Nothing: excess property checks only apply to fresh object literals, so the typo is silently ignored
C. Error: o is not assignable because retries is missing
D. A warning but it compiles

*Answer:* B. Nothing: excess property checks only apply to fresh object literals, so the typo is silently ignored. o is not a fresh literal at the call, so the excess property check does not run, and o shares timeoutMs with Options, so it is assignable. Written inline, connect({ retires: 5, timeoutMs: 100 }) is flagged (TS2561, with a 'Did you mean retries?' hint). Had o shared no property with this all-optional type, tsc would report TS2559 instead.

**Quiz:** An interface declares `onEvent(e: string | number): void` (method syntax). Assigning a handler typed `(e: string) => void` to it under --strict:
A. Is rejected by strictFunctionTypes
B. Is accepted, and TypeScript inserts a runtime check
C. Is rejected only with noImplicitAny
D. Is accepted, because strictFunctionTypes does not apply to method syntax; calling it with a number can crash

*Answer:* D. Is accepted, because strictFunctionTypes does not apply to method syntax; calling it with a number can crash. Methods keep bivariant parameter checking even under strict. Declaring the member as a property, onEvent: (e: string | number) => void, makes tsc reject the narrower handler.

## Lesson 20: TypeScript's optimistic checks: narrowing, Partial, fields, JSON dates

Tiny example: an interface says `dueAt: Date`, the object came from JSON, and `inv.dueAt.getTime()` throws "getTime is not a function". JSON has no date type, so the value is a string; the type annotation was never checked. The lesson on erased types showed the general rule (types are removed, `any` and casts are trusted). This lesson covers places where TypeScript, *without* any cast in sight, holds a belief about a value that the runtime does not share, and the flags and lint rules that close each gap.

```
interface Invoice { id: string; dueAt: Date }
function parseInvoice(body: string): Invoice {
  return JSON.parse(body);                 // any, so no error
}
const inv = parseInvoice('{"id":"inv-1","dueAt":"2025-01-31T00:00:00Z"}');
console.log(typeof inv.dueAt, inv.dueAt < new Date() ? "overdue" : "not overdue");
try { console.log(inv.dueAt.getTime()); } catch (e) { console.log((e as Error).message); }

$ tsc --strict ... dates.ts; echo "exit code $?"
exit code 0
$ node dates.js
string not overdue
inv.dueAt.getTime is not a function
```
*TypeScript 5.9. In this lesson ... stands for --module commonjs plus --target es2022 unless another target is shown (and --outDir for class fields). It compiles; at runtime dueAt is a string, the comparison turns it into NaN, so the invoice is never overdue, and getTime does not exist.*

Comparing a string with a Date converts both sides to numbers: the Date gives its milliseconds and the ISO string gives NaN, and every comparison with NaN is false. So the bug does not even throw on the comparison line; it silently picks the "not overdue" branch. ORMs and API clients often produce real Dates while `JSON.parse` and `res.json()` produce strings, so the same interface can be true in one code path and false in another. The fix is a parse step at the boundary: `new Date(s)` followed by an `isNaN(d.getTime())` check, or a schema library that transforms the field.

```
interface Job { state: "queued" | "running" | "done" }
function finish(j: Job) { j.state = "done"; }
function run(job: Job) {
  if (job.state === "queued") {
    finish(job);                           // changes job.state
    const s: "queued" = job.state;         // still narrowed: compiles
    console.log("type says queued, runtime value:", s);
  }
}
run({ state: "queued" });

$ tsc --strict ... narrow.ts; echo "exit code $?"
exit code 0
$ node narrow.js
type says queued, runtime value: done
```
*No cast, no any. The compiler kept job.state narrowed to "queued" across a call that changed it.*

**Animation: What the compiler believes versus what the runtime holds**
1. Line 3: run() receives a Job. The compiler knows only the union "queued" | "running" | "done"; the runtime value is "queued".
2. Line 5: inside if (job.state === "queued"), both agree. The check narrowed the type to "queued".
3. Line 6: finish(job) set state to "done", but the compiler assumes calls do not undo narrowing. Belief and value now differ, and const s: "queued" compiles.
4. The Partial<Opts> merge: the return type says retries is a number. At runtime the caller's undefined overwrote the default.
5. The class field: the type says string or undefined, so both outcomes type-check. With target ES2022 the field declaration resets the value set in the base constructor.

The narrowing behaviour is a deliberate trade-off, discussed in TypeScript [issue #9998](https://github.com/microsoft/TypeScript/issues/9998), "Trade-offs in Control Flow Analysis". Invalidating every narrowing after every function call would make ordinary code drown in errors, so the team chose, in Anders Hejlsberg's words there, "our optimistic assumption that type guards are unaffected by intervening function calls is the best compromise". The same holds across `await`: a property narrowed before an await stays narrowed after it, although other code (the races lesson) may have changed it. Re-read the property after the call, or copy it to a local `const` before narrowing when a snapshot is what you mean.

```
interface Opts { retries: number; timeoutMs: number }
const defaults: Opts = { retries: 3, timeoutMs: 1000 };
function make(o: Partial<Opts>): Opts {
  return { ...defaults, ...o };
}
const fromQuery: number | undefined = undefined;   // ?retries= was missing
const cfg = make({ retries: fromQuery });
console.log(cfg.retries, cfg.retries + 1);

$ tsc --strict ... partial.ts; echo "exit code $?"
exit code 0
$ node partial.js
undefined NaN
$ tsc --strict --exactOptionalPropertyTypes --noEmit ... partial.ts; echo "exit code $?"
partial.ts(7,18): error TS2379: Argument of type '{ retries: undefined; }' is not assignable to parameter of type 'Partial<Opts>' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the types of the target's properties.
  Types of property 'retries' are incompatible.
    Type 'undefined' is not assignable to type 'number'.
exit code 2
```
*--strict accepts the merge; the result is typed Opts, yet retries is undefined and retries + 1 is NaN. exactOptionalPropertyTypes rejects passing undefined for an optional property.*

This is the typed version of the spread bug from the lesson on comparing and merging objects. `Partial<Opts>` makes each property optional, and by default an optional property also accepts the value `undefined`. Spreading such an object over the defaults can therefore overwrite them with undefined, and the declared return type `Opts` hides it. The [exactOptionalPropertyTypes](https://www.typescriptlang.org/tsconfig/#exactOptionalPropertyTypes) flag, which is not part of `strict`, makes `retries?: number` mean "absent or a number", so the call is error TS2379. Under the flag, code that really means "may be undefined" says so with `retries?: number | undefined`.

**Predict:** `Base`'s constructor calls `this.init()`. `Derived` redeclares `label?: string;` with no initializer and sets `this.label` inside `init()`. Compiled with `--target es2020`, `new Derived().label` is "set in init". What is it with `--target es2022`?

*Answer:* `undefined`. From ES2022 on, TypeScript emits standard class fields. A field declaration defines the property on the instance right after `super()` returns, which is after the base constructor ran init(), so it overwrites "set in init" with undefined.

```
class Base {
  constructor() { this.init(); }
  init() {}
}
class Derived extends Base {
  label?: string;                          // redeclared field, no initializer
  init() { this.label = "set in init"; }
}
console.log("label:", new Derived().label);

$ tsc --strict --target es2020 ... && node es2020/fields.js
label: set in init
$ tsc --strict --target es2022 ... && node es2022/fields.js
label: undefined
```
*Same source, same flags except the target. Neither compile reports anything.*

The tsconfig reference for [useDefineForClassFields](https://www.typescriptlang.org/tsconfig/#useDefineForClassFields) explains: "TypeScript introduced class fields before they were standardized in TC39, and the standardized specification has different runtime behavior with the same syntax." The flag is on by default "for ES2022 and above, including ESNext". With it, a field declaration *defines* the property after `super()` returns. Lit's docs warn about the other consequence: "an instance property takes precedence over and effectively hides a prototype property", so class fields break accessor-based reactive properties ([Lit](https://lit.dev/docs/components/properties/#avoiding-issues-with-class-fields)). Use `declare label?: string;` for a type-only redeclaration, or set the value in the subclass constructor.

Why this matters now: [TypeScript 6.0](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/) made the default target the current ECMAScript year, so a project that never set `target` switches to define semantics when it upgrades.

```
class Repo {
  items = [1, 2];
  all() { return this.items; }
}
const repo = new Repo();
const all = repo.all;                      // detached method: compiles
try { all(); } catch (e) { console.log((e as Error).message); }

type Shape = { kind: "circle"; r: number } | { kind: "square"; s: number } | { kind: "tri"; b: number; h: number };
function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.r ** 2;
    case "square": return s.s ** 2;
  }
  return 0;                                // "tri" was added later
}
console.log(area({ kind: "tri", b: 2, h: 3 }));

$ tsc --strict ... misc.ts; echo "exit code $?"
exit code 0
$ node misc.js
Cannot read properties of undefined (reading 'items')
0
```
*A method passed without its object compiles and loses this. A switch that forgot a union member compiles and returns the fallback 0.*

Two gaps that lint rules close, because the compiler accepts both:

- typescript-eslint's [unbound-method](https://typescript-eslint.io/rules/unbound-method/) (recommended-type-checked) reports a method used as a value when the method uses `this`: the type-level partner of the lesson on `this`.
- [switch-exhaustiveness-check](https://typescript-eslint.io/rules/switch-exhaustiveness-check/) reports a `switch` over a union that misses members, without the hand-written `never` default from the lesson on deliberate unsoundness. It is not in a recommended config; turn it on.

```
function greet() {
  return "hi " + name;                     // forgot the parameter
}
console.log(greet());

$ tsc --strict --noEmit --target es2022 greet.ts; echo "exit code $?"
exit code 0
$ tsc --strict --noEmit --target es2022 --lib es2022 greet.ts; echo "exit code $?"
greet.ts(2,18): error TS2304: Cannot find name 'name'.
greet.ts(4,1): error TS2584: Cannot find name 'console'. Do you need to change your target library? Try changing the 'lib' compiler option to include 'dom'.
exit code 2
```
*With the default lib for this target, which includes the DOM types, the forgotten parameter compiles: lib.dom.d.ts declares a global name. Without dom it is an error (and console needs @types/node).*

The last run shows that types describe an *assumed* environment. The [lib](https://www.typescriptlang.org/tsconfig/#lib) option decides which built-in declarations exist, and the DOM library declares browser globals such as `name`, `location` and `event`. A Node.js project that leaves the DOM in its lib accepts code that reads them, and that code throws a ReferenceError on the server. Set `lib` explicitly and use `@types/node` for Node APIs. The lesson *Runtime versions and packages* continues this thought.

> **warn:** Generated TypeScript is often type-correct and runtime-wrong in exactly these places: interfaces with Date fields filled from JSON, `Partial<T>` merges returned as `T`, field redeclarations in subclasses, methods passed as callbacks. A clean `tsc` run does not clear any of them.

> **key:** TypeScript assumes calls do not undo narrowing, optional means undefined is fine, and the environment in `lib` is the one you run in. Turn on exactOptionalPropertyTypes, unbound-method and switch-exhaustiveness-check, parse dates at the boundary, and use `declare` for type-only field redeclarations.

**Quiz:** Which compiler option makes `make({ retries: undefined })` an error when make takes `Partial<Opts>` and Opts has `retries: number`?
A. strict
B. noUncheckedIndexedAccess
C. strictNullChecks
D. exactOptionalPropertyTypes

*Answer:* D. exactOptionalPropertyTypes. Optional properties accept undefined unless exactOptionalPropertyTypes is on. It is not part of strict. With it, the call is error TS2379, and the merge can no longer overwrite defaults with undefined.

**Quiz:** After upgrading TypeScript, a subclass that redeclares `label?: string` reads undefined where the base constructor's init() had set it. The tsconfig sets no target. Why?
A. A new default target of ES2022 or later turned on useDefineForClassFields, so the field is redefined after super() returns
B. TypeScript 6 removed support for optional fields
C. strict is now on, which resets optional fields
D. The base constructor no longer runs before the subclass

*Answer:* A. A new default target of ES2022 or later turned on useDefineForClassFields, so the field is redefined after super() returns. TypeScript 6.0 made the default target the current ECMAScript year. From ES2022 on, fields use define semantics and are initialised after super(), wiping values set during the base constructor. Write declare label?: string; or assign it in the subclass constructor.

## Lesson 21: Compiler settings and running TypeScript: what is actually checked

Tiny example: the same file can be clean or full of errors depending on flags. This course runs TypeScript 5.9, where `strict` is off unless you turn it on. The [tsconfig reference](https://www.typescriptlang.org/tsconfig/#strict) notes that since TypeScript 6.0 strict "is enabled by default". 6.0 shipped on 23 March 2026 and 7.0, the native port, on 8 July 2026, but many projects still pin 5.x or set `"strict": false` explicitly. Several useful checks are outside `strict` in every version. So the first review question for a TypeScript change is: what configuration checks this code?

```
function total(items) { return items.length; }
function upper(s: string | null) { return s.toUpperCase(); }
const list: string[] = [];
const first: string = list[0];
interface P { nick?: string }
const p: P = { nick: undefined };
try { JSON.parse("{"); } catch (e) { console.log(e.message); }

$ tsc --noEmit --target es2022 flags.ts; echo "exit code $?"
exit code 0
$ tsc --noEmit --target es2022 --strict flags.ts; echo "exit code $?"
flags.ts(1,16): error TS7006: Parameter 'items' implicitly has an 'any' type.
flags.ts(2,43): error TS18047: 's' is possibly 'null'.
flags.ts(7,50): error TS18046: 'e' is of type 'unknown'.
exit code 2
$ tsc --noEmit --target es2022 --strict --noUncheckedIndexedAccess --exactOptionalPropertyTypes flags.ts; echo "exit code $?"
flags.ts(1,16): error TS7006: Parameter 'items' implicitly has an 'any' type.
flags.ts(2,43): error TS18047: 's' is possibly 'null'.
flags.ts(4,7): error TS2322: Type 'string | undefined' is not assignable to type 'string'.
  Type 'undefined' is not assignable to type 'string'.
flags.ts(6,7): error TS2375: Type '{ nick: undefined; }' is not assignable to type 'P' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the types of the target's properties.
  Types of property 'nick' are incompatible.
    Type 'undefined' is not assignable to type 'string'.
flags.ts(7,50): error TS18046: 'e' is of type 'unknown'.
exit code 2
```
*One file, three configurations, TypeScript 5.9.3. With no flags 5.x reports nothing; from 6.0, where strict is the default, the bare run reports the strict errors unless a tsconfig sets strict to false.*

**Animation: Which configuration catches which bug (from the run above)**
1. Five bugs: an implicit any parameter, a possibly-null string, an unchecked array index, undefined in an optional field, and a catch variable used as Error. No flags: none reported.
2. --strict turns on noImplicitAny, strictNullChecks and useUnknownInCatchVariables, among others: three of five caught.
3. noUncheckedIndexedAccess and exactOptionalPropertyTypes are not in strict. Adding them catches the remaining two.

What those flags mean:

- [useUnknownInCatchVariables](https://www.typescriptlang.org/tsconfig/#useUnknownInCatchVariables) types `catch (e)` as `unknown`, because JavaScript can throw any value, not only Errors.
- [noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess) adds `undefined` to reads through an index.
- [exactOptionalPropertyTypes](https://www.typescriptlang.org/tsconfig/#exactOptionalPropertyTypes) separates "property absent" from "property present with value undefined"; the difference is visible at runtime through `in`, `Object.keys` and spreading.
- [noEmitOnError](https://www.typescriptlang.org/tsconfig/#noEmitOnError) defaults to false, so a build can emit JavaScript from code that has type errors.

**What TypeScript 6.0 changed by default.** The [6.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/) lists new defaults: `strict` is true, `module` is esnext, `target` is the current ECMAScript year (es2025 at release, a floating target) and `noUncheckedSideEffectImports` is true. Installed `@types` packages are no longer all included automatically, so Node projects set `"types": ["node"]`. The floating target also changes runtime behaviour: it turns on standard class-field semantics (see *TypeScript's optimistic checks*) and selects a lib that declares APIs your Node.js version may lack (see *Runtime versions and packages*). A tsconfig that relies on defaults means different things under 5.x and 6.x, so review it like code.

```
interface Profile { nickname?: string }
const a: Profile = {};
const b: Profile = { nickname: undefined };
console.log("nickname" in a, "nickname" in b, Object.keys(b));

$ tsc --strict --target es2022 --module commonjs opt.ts; echo "exit code $?"
exit code 0
$ tsc --strict --exactOptionalPropertyTypes --noEmit opt.ts; echo "exit code $?"
opt.ts(3,7): error TS2375: Type '{ nickname: undefined; }' is not assignable to type 'Profile' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the types of the target's properties.
  Types of property 'nickname' are incompatible.
    Type 'undefined' is not assignable to type 'string'.
exit code 2
$ node opt.js
false true [ 'nickname' ]
```
*Both objects satisfy Profile under --strict, yet they behave differently at runtime.*

```
interface Config { readonly limits: { rpm: number } }
const cfg: Config = { limits: { rpm: 60 } };
cfg.limits.rpm = 1_000_000;               // readonly is shallow
const frozen = Object.freeze({ limits: { rpm: 60 } });
frozen.limits.rpm = 5;                    // Object.freeze is shallow too
console.log(cfg.limits.rpm, frozen.limits.rpm);
try { JSON.parse("{"); } catch (err) {
  console.log(typeof err, err instanceof SyntaxError);
}

$ tsc --strict --target es2022 --module commonjs ro.ts; echo "exit code $?"
exit code 0
$ node ro.js
1000000 5
object true
```
*readonly is shallow and compile-time only (the handbook: it "won't change any behavior at runtime"); Object.freeze is runtime but also shallow.*

Increasingly, TypeScript runs without `tsc` at all. Node.js 22 can execute `.ts` files directly: its [TypeScript docs](https://nodejs.org/docs/latest-v22.x/api/typescript.html#type-stripping) list "Type stripping is enabled by default" from v22.18.0, and state that Node "will replace inline type annotations with whitespace, and no type checking is performed". Syntax that needs code generation, such as enums, is rejected unless you add `--experimental-transform-types`. TypeScript 5.8 added [erasableSyntaxOnly](https://www.typescriptlang.org/tsconfig/#erasableSyntaxOnly) to make tsc reject those constructs ahead of time.

```
$ node strip-erase.ts        # the erase.ts example from earlier, run directly
421 string
not admin
Cannot read properties of null (reading 'toLowerCase')
$ cat enum2.ts; node enum2.ts
enum Status { Active, Suspended }
function setStatus(s: Status) { return s; }
setStatus(7);
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
$ tsc --noEmit --erasableSyntaxOnly enum2.ts
enum2.ts(1,6): error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.
enum2.ts(3,11): error TS2345: Argument of type '7' is not assignable to parameter of type 'Status'.
```
*Node.js 22.23 ran the ill-typed file without complaint. The enum file is refused at load time (error line shown); tsc with erasableSyntaxOnly reports it at build time.*

> **warn:** "It's TypeScript, so it's type-safe" is only true if `tsc` (or an editor with the project config) actually checks the code in CI. A project that runs `node app.ts` or a bundler that strips types can ship code with type errors that nobody ever saw.

> **key:** Check the tsconfig and the CI pipeline before trusting a type: is strict on, are noUncheckedIndexedAccess and exactOptionalPropertyTypes on, does CI run tsc --noEmit, and does a type error fail the build?

**Quiz:** A project runs its service with `node src/server.ts` on Node.js 22.18 or later and has no CI step running tsc. A pull request introduces a type error. What happens?
A. Node refuses to start the file
B. Node prints a warning and runs it
C. Node strips the types and runs it; nothing reports the type error
D. Node runs it only with --experimental-strip-types

*Answer:* C. Node strips the types and runs it; nothing reports the type error. Type stripping replaces annotations with whitespace and performs no type checking. Only tsc (or an equivalent checker) in CI or the editor would have caught it.

**Quiz:** Under `--strict` in TypeScript 5.x, what is the type of `e` in `try { ... } catch (e) { ... }`?
A. unknown
B. any
C. Error
D. never

*Answer:* A. unknown. strict includes useUnknownInCatchVariables (TypeScript 4.4), so e is unknown and must be narrowed, for example with e instanceof Error, before reading e.message. Without strict it is any.

## Lesson 22: Modules in Node.js: ES modules, CommonJS and the interop seams

Tiny example: code that uses `__dirname` works in a `.cjs` file and throws a ReferenceError in a `.mjs` file. Node.js has two module systems. **CommonJS** (CJS) is the original: `require()` and `module.exports`, loaded synchronously. **ES modules** (ESM) are the standard: `import` and `export`, always strict mode, with bindings resolved before any code runs. Generated code often mixes idioms from both, and each mix fails in its own way.

```
try { console.log(__dirname); } catch (e) { console.log(e.constructor.name + ": " + e.message); }
console.log(typeof import.meta.dirname, typeof require);

$ node paths.mjs
ReferenceError: __dirname is not defined
string undefined
```
*The ESM docs list "No __filename or __dirname" among the differences; import.meta.dirname and import.meta.filename replace them.*

```
import cfg from "./config.json";
console.log(cfg.port);

$ node json-bad.mjs
TypeError [ERR_IMPORT_ATTRIBUTE_MISSING]: Module "file:///.../config.json" needs an import attribute of "type: json"
$ cat json-ok.mjs; node json-ok.mjs
import cfg from "./config.json" with { type: "json" };
console.log(cfg.port);
8080
```
*Error line only, path shortened. The Node.js docs: for JSON modules "the with { type: 'json' } syntax is mandatory", and only a default export is provided.*

Importing CommonJS from ESM is where most surprises live. The [ESM docs](https://nodejs.org/docs/latest-v22.x/api/esm.html#commonjs-namespaces) say `module.exports` is always the default export, and named exports "may be available, provided by static analysis as a convenience". Node finds names by scanning the CJS source for common patterns, and the docs warn the detection "does not always correctly detect named exports".

**Animation: What an ES module sees when it imports CommonJS**
1. Before linking, Node scans legacy.cjs for export patterns such as exports.x = ... or module.exports.x = ....
2. module.exports = { greet: () => "hi" } does not match a recognised pattern, so greet is not found. Linking fails with a SyntaxError before any code runs.
3. The reliable path: the CJS module runs and its module.exports object becomes the default export. import pkg from "./legacy.cjs" then pkg.greet() always works.

```
import { greet, later } from "./legacy.cjs";
import * as ns from "./legacy.cjs";
console.log(greet(), later, Object.keys(ns));

$ node use-legacy.mjs
SyntaxError: Named export 'greet' not found. The requested module './legacy.cjs' is a CommonJS module, which may not support all module.exports as named exports.
import pkg from './legacy.cjs';
const { greet, later } = pkg;
$ cat legacy.cjs; node use-legacy2.mjs
module.exports = { greet: () => "hi" };
module.exports.later = "x";
exports = { lost: true };     // reassigning `exports` breaks the link to module.exports
[ 'default', 'later' ] { greet: [Function: greet], later: 'x' }
$ cat legacy2.cjs; node use-legacy3.mjs
const greet = () => "hi";
module.exports = { greet };
hi
```
*Node.js 22, errors filtered. use-legacy2.mjs logs Object.keys(ns) and ns.default after import * as ns from legacy.cjs; use-legacy3.mjs imports { greet } from legacy2.cjs. Detected: module.exports.x and shorthand { greet }. Missed: the arrow in the literal. The reassigned exports vanished.*

The other direction changed recently. Since Node.js 22.12, `require()` can load a synchronous ES module without a flag ([docs](https://nodejs.org/docs/latest-v22.x/api/modules.html#loading-ecmascript-modules-using-require)); it returns the module namespace object, so a default export is at `.default`. ES modules that use top-level await still cannot be required.

```
const lib = require("./esm-lib.mjs");
console.log(typeof lib, typeof lib.default, lib.version);

$ node use-esm.cjs
object function 1
```
*The default export is a function at lib.default; lib itself is the namespace object.*

**Predict:** a.mjs imports b from b.mjs, and b.mjs imports a from a.mjs. Both export a const and log the other module's value at top level. Running `node a.mjs`, what happens?

*Answer:* b.mjs runs first (it is a's dependency) and touches a before a.mjs has evaluated its `export const a`. That binding is in its temporal dead zone, so b gets a ReferenceError. In CommonJS the same cycle would quietly see a partially filled exports object instead.

```
$ cat a.mjs b.mjs; node a.mjs
import { b } from "./b.mjs";
export const a = "A";
console.log("a sees", b);
import { a } from "./a.mjs";
export const b = "B";
try { console.log("b sees", a); } catch (e) { console.log("b:", e.constructor.name + ": " + e.message); }
b: ReferenceError: Cannot access 'a' before initialization
a sees B
```

> **warn:** Assistants trained on years of CommonJS examples write `require` in `.mjs` files, `__dirname` in ESM, `import { x } from "some-cjs-package"`, and `exports = {...}`. Each passes a syntax glance; check the file's module type (extension, or `"type"` in package.json) first. Relative ESM imports also need their file extension, and a package loaded both ways can exist twice in one process; the lesson *Runtime versions and packages* covers both.

**Quiz:** In an ES module, `import { parse } from "legacy-lib"` fails with "Named export 'parse' not found", although legacy-lib's module.exports has a parse function. What is the dependable fix?
A. Rename the file to .cjs
B. Add with { type: "commonjs" }
C. Use import * as lib and call lib.parse
D. `import lib from "legacy-lib"; const { parse } = lib;`, since module.exports is always the default export

*Answer:* D. `import lib from "legacy-lib"; const { parse } = lib;`, since module.exports is always the default export. Named exports from CJS come from a best-effort static scan; the default import is guaranteed to be module.exports. import * would give the namespace, whose parse may be missing for the same reason.

**Quiz:** Which line works in a Node.js 22 ES module to read a JSON config next to the file?
A. `import cfg from "./config.json";`
B. `import cfg from "./config.json" with { type: "json" };`
C. `const cfg = require("./config.json");`
D. `import { port } from "./config.json" with { type: "json" };`

*Answer:* B. `import cfg from "./config.json" with { type: "json" };`. JSON modules require the type attribute and expose only a default export. require is not defined in ESM (createRequire would be needed), and named imports from JSON are not supported.

## Lesson 23: Runtime versions and packages: lib vs Node, extensions, duplicates

Tiny example: `Object.groupBy(orders, (o) => o.status)` type-checks in a project whose `lib` includes ES2024, passes CI on Node.js 22, and throws "Object.groupBy is not a function" in production on Node.js 20. MDN's compatibility data for [Object.groupBy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/groupBy) lists Node.js 21.0.0 as the first version. TypeScript checked the code against the library you *declared*, not the runtime you *deployed*. This lesson is about the three layers that must agree: what the compiler believes, what the runtime provides, and which copy of a package actually loads.

**Predict:** A file uses `Object.groupBy` (ES2024) and `RegExp.escape` (ES2025). The project uses TypeScript 6.0 and its tsconfig sets neither `target` nor `lib`. Does `tsc` pass? What happens on Node.js 22?

*Answer:* tsc passes: TypeScript 6.0's default target is the current ECMAScript year (es2025 at release), whose lib declares both methods. On Node.js 22, groupBy works and RegExp.escape throws `TypeError: RegExp.escape is not a function`.

```
interface Order { id: number; status: "paid" | "open"; note: string }
const orders: Order[] = [{ id: 1, status: "paid", note: "a+b" }, { id: 2, status: "open", note: "c" }];
const byStatus = Object.groupBy(orders, (o) => o.status);          // ES2024
console.log(Object.keys(byStatus));
const pattern = new RegExp(RegExp.escape("a+b"));                    // ES2025
console.log(orders.filter((o) => pattern.test(o.note)).length);

$ tsc -v
Version 6.0.3
$ cat tsconfig.json
{ "compilerOptions": { "types": ["node"], "module": "commonjs", "outDir": "dist" } }
$ tsc; echo "exit code $?"
exit code 0
$ node dist/search.js
[ 'paid', 'open' ]
TypeError: RegExp.escape is not a function
Node.js v22.23.2
$ cat tsconfig.node22.json; tsc -p tsconfig.node22.json
{ "extends": "./tsconfig.json", "compilerOptions": { "lib": ["es2024"], "noEmit": true } }
search.ts(5,35): error TS2550: Property 'escape' does not exist on type 'RegExpConstructor'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2025' or later.
```
*TypeScript 6.0 with its defaults: clean compile, crash on Node.js 22 (output filtered). Pinning lib to what Node.js 22 has turns the crash into a compile error.*

The tsconfig reference separates two settings that are easy to conflate. [target](https://www.typescriptlang.org/tsconfig/#target) "changes which JS features are downleveled", meaning syntax gets rewritten for older engines. [lib](https://www.typescriptlang.org/tsconfig/#lib) only supplies type declarations for built-in APIs. Neither one adds a missing runtime function: `tsc` never polyfills `Object.groupBy` or `RegExp.escape`. So set `lib` (or `target`, which picks a default `lib`) to the oldest runtime you deploy to, not the newest one you develop on. The reference's own list puts `Object.groupBy` and `Promise.withResolvers` in ES2024, Set methods, `RegExp.escape` and `Promise.try` in ES2025, and `Error.isError` and `Math.sumPrecise` in ES2026.

```
const has = {
  "Object.groupBy (ES2024)": Object.groupBy,
  "Promise.withResolvers (ES2024)": Promise.withResolvers,
  "Set.prototype.union (ES2025)": Set.prototype.union,
  "Promise.try (ES2025)": Promise.try,
  "RegExp.escape (ES2025)": RegExp.escape,
  "Error.isError (ES2026)": Error.isError,
  "Math.sumPrecise (ES2026)": Math.sumPrecise,
  "Array.prototype.groupBy (not standard)": Array.prototype.groupBy,
};
console.log(process.version);
for (const [name, fn] of Object.entries(has)) console.log(name.padEnd(39), typeof fn);

$ node avail.js
v22.23.2
Object.groupBy (ES2024)                 function
Promise.withResolvers (ES2024)          function
Set.prototype.union (ES2025)            function
Promise.try (ES2025)                    undefined
RegExp.escape (ES2025)                  undefined
Error.isError (ES2026)                  undefined
Math.sumPrecise (ES2026)                undefined
Array.prototype.groupBy (not standard)  undefined
```
*What Node.js 22 actually has. Newer-edition APIs are missing even though a current TypeScript lib declares them; Array.prototype.groupBy does not exist at all.*

**Animation: One call, three layers that must agree**
1. The code calls RegExp.escape. The compiler checks it against the declarations selected by lib.
2. With an ES2025 lib the declaration exists, so tsc reports nothing. That says nothing yet about any runtime.
3. Deployed to a runtime that implements it, the call works.
4. Deployed to Node.js 22, the same JavaScript throws TypeError at the first call, possibly days later on a rare code path.
5. With lib matched to Node.js 22 (es2024) the same line fails at compile time instead: TS2550 suggests es2025. The mismatch is caught before deploy.

In review, check that `engines` in package.json matches what is deployed and that `lib` matches `engines`, and run a linter that knows Node versions: eslint-plugin-n's [no-unsupported-features/es-builtins](https://github.com/eslint-community/eslint-plugin-n/blob/master/docs/rules/no-unsupported-features/es-builtins.md) "reads the engines field of package.json" and reports built-ins the declared range lacks (a sibling rule covers Node's own modules).

Assistants also produce names that were never shipped. `array.groupBy(...)` is one: the [proposal's README](https://github.com/tc39/proposal-array-grouping) explains that `Array.prototype.groupBy` and then `Array.prototype.group` broke existing websites, so the committee chose static methods, `Object.groupBy` and `Map.groupBy`. In plain JavaScript such a call fails only when it runs; in TypeScript it fails only if `lib` is honest. *Reviewing AI-generated code* (lesson *Invented and misremembered APIs*) covers the general habit; invented npm package names, a supply-chain risk, belong to *JavaScript and Node.js security*.

The same mismatch exists between browser and server. Full-stack code that touches `window`, `document` or `localStorage` while rendering on the server throws a ReferenceError there, and code that uses `Buffer` or `process.env` in a browser bundle fails or leaks configuration. The types will not object if `lib` includes the DOM and `types` includes Node, as the lesson *TypeScript's optimistic checks* showed: types describe an environment you declare, not the one that runs the line.

```
$ head package.json src/util.ts src/main.ts
==> package.json <==
{"type":"module"}

==> src/util.ts <==
export const add = (a: number, b: number) => a + b;

==> src/main.ts <==
import { add } from "./util";
console.log(add(2, 3));
$ tsc --module esnext --moduleResolution bundler --outDir dist src/main.ts; echo "exit code $?"
exit code 0
$ node dist/main.js
Error [ERR_MODULE_NOT_FOUND]: Cannot find module './dist/util' imported from ./dist/main.js
$ tsc --module nodenext --noEmit src/main.ts; echo "exit code $?"
src/main.ts(1,21): error TS2835: Relative import paths need explicit file extensions in ECMAScript imports when '--moduleResolution' is 'node16' or 'nodenext'. Did you mean './util.js'?
exit code 2
```
*moduleResolution bundler accepts the extensionless import; plain Node.js cannot find the file (error line only). nodenext reports the problem at compile time.*

Node's [ESM docs](https://nodejs.org/docs/latest-v22.x/api/esm.html#mandatory-file-extensions) are unambiguous: "A file extension must be provided when using the import keyword to resolve relative or absolute specifiers. Directory indexes (e.g. './startup/index.js') must also be fully specified." Bundlers and some loaders resolve `./util` anyway, and TypeScript's `moduleResolution: "bundler"` mirrors them. That is right for code that a bundler will process and wrong for code that Node.js runs directly. The TypeScript [modules reference](https://www.typescriptlang.org/docs/handbook/modules/reference.html) says to pick the module settings that match the runtime; for Node.js that is `nodenext`, under which you write `./util.js` in the TypeScript source.

**Animation: Two copies of one package, two classes with one name**
1. The app depends on money ^2. billing depends on money ^1, so npm installs a second, nested copy for billing.
2. Each copy is a separate module with its own class Money. Same name, same code, different constructor objects.
3. billing returns a Money built by copy B. The app checks instanceof against copy A: false, although constructor.name says Money.

```
const { Money } = require("money");
const { invoiceTotal } = require("billing");
const total = invoiceTotal();
console.log(total.constructor.name, total instanceof Money);
console.log(require.resolve("money"));
console.log(require.resolve("money", { paths: [require.resolve("billing")] }));

$ node app.js
Money false
./node_modules/money/index.js
./node_modules/billing/node_modules/money/index.js
$ npm ls money
shop@1.0.0 ./dual
├─┬ billing@3.0.0
│ └── money@1.4.0
└── money@2.1.0
```
*Run in a small project with a nested copy of a package (paths shortened). npm ls shows both versions.*

The Node.js guide on [publishing a package](https://nodejs.org/en/learn/modules/publishing-a-package) describes the same failure for a single version loaded twice, once through `require` and once through `import` (the dual package hazard): "an instanceof comparison of instances created by the two copies returns false, and if the export is an object, properties added to one ... are not present on the other." Split state is the quieter half: two copies of a registry, cache or configuration singleton each hold their own data.

graphql-js detects this, except under NODE_ENV=production. Its [instanceOf helper](https://github.com/graphql/graphql-js/blob/v16.9.0/src/jsutils/instanceOf.ts) throws "Cannot use ... from another module or realm. Ensure that there is only one instance of "graphql" in the node_modules directory." Most libraries do not check. When `instanceof` fails for an object that is clearly the right kind, run `npm ls <package>`, deduplicate with overrides or resolutions, and prefer checks that do not depend on identity (`Array.isArray`, a `name` or brand field).

One more seam between source and output: TypeScript drops imports that are used only as types, so `import { Car } from "./car"` can disappear from the emitted JavaScript, along with any side effect of loading `./car`. [verbatimModuleSyntax](https://www.typescriptlang.org/tsconfig/#verbatimModuleSyntax) makes the rule explicit: imports written without `type` are kept, and `import type` is removed. Since 6.0, `noUncheckedSideEffectImports` is on by default, so a side-effect import such as `import "./polyfills"` that does not resolve is reported instead of silently ignored.

> **warn:** "It compiles and CI is green" proves the code runs on the CI image's Node version, with the CI install's dependency tree. Ask what Node version production runs, whether `engines` and `lib` say the same, and whether the lockfile has one copy of every package that is checked with instanceof.

> **key:** Match `lib`/`target` and `engines` to the oldest deployed runtime; lint built-ins with eslint-plugin-n; use `nodenext` and explicit `.js` extensions for code Node runs directly; check `npm ls` when instanceof or a singleton misbehaves.

**Quiz:** tsc passes, CI passes on Node.js 22, production runs Node.js 20. Which line can still throw a TypeError in production?
A. `const [first] = list;`
B. `items.includes(id)`
C. `const byStatus = Object.groupBy(orders, (o) => o.status)`
D. `await Promise.all(tasks)`

*Answer:* C. `const byStatus = Object.groupBy(orders, (o) => o.status)`. Object.groupBy first shipped in Node.js 21. TypeScript accepts it whenever lib includes ES2024, and tsc never polyfills it. Destructuring, includes and Promise.all are years older than Node.js 20.

**Quiz:** `err instanceof GraphQLError` is false, yet `err.name` is "GraphQLError" and the stack points into graphql. What is the most likely cause?
A. The error was thrown asynchronously
B. Two copies of the graphql package are loaded, so there are two GraphQLError classes; check npm ls graphql
C. instanceof does not work with classes that extend Error
D. TypeScript erased the class at compile time

*Answer:* B. Two copies of the graphql package are loaded, so there are two GraphQLError classes; check npm ls graphql. Each installed copy of a package defines its own classes, so an object from one copy is not an instance of the other copy's class. graphql-js even throws a dedicated 'another module or realm' error for this. Deduplicate the dependency.

## Lesson 24: A review checklist for AI-generated JavaScript and TypeScript

The previous lessons each traced one family of bugs to the rule that causes it. This lesson turns them into a pass you can run over any diff. The language-independent questions (does the API exist, are errors swallowed, do the tests test anything) live in *Reviewing AI-generated code: the bugs that look right*; what follows is the JavaScript and TypeScript layer on top. Security-specific checks (prototype pollution, ReDoS, eval, child processes) belong to *JavaScript and Node.js security* and *Secure code review: spot the bug in Python, Go, JS, C and Rust*.

**Animation: Order of a review pass: outside in**
1. Start with what checks the code: strict mode, extra flags, whether CI runs tsc, ESM or CJS. This decides how much the types can be trusted.
2. Then find every place data enters. Untyped data that reaches typed code without validation is the highest-yield finding.
3. Then follow the values: operators on strings, defaults with ||, large integers, money, parsing dates.
4. Then control flow and functions: detached methods, captured loop variables, comparators, mutation of shared objects.
5. Then every async call, and finally whether the tests would fail if any of these bugs were present.

**Configuration and boundaries**

1. Is `strict` on? Are `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` on? Does CI run `tsc --noEmit` and fail on errors, or does the code run through type stripping only?
2. Is the file ESM or CJS, and do `require`, `__dirname`, JSON imports and named imports from CJS packages match that?
3. Every `JSON.parse`, `res.json()`, `process.env`, query string and DB row: is it validated before it gets a type? Search the diff for `as`, `!`, `any`, `@ts-ignore` and `x is T`.

**Values**

4. Any `+` that can see a string? Any `==`? Conversion should happen once, at the boundary, with a NaN check.
5. Every `|| default` and bare `if (x)`: can x legitimately be 0, "", false? Prefer `??`.
6. Integers above $2^{53}$ (IDs, timestamps in nanoseconds)? Money in doubles? `=== NaN`? `toFixed` for rounding?
7. Object used as a map with non-string or user-controlled keys? Shallow spread copies of nested config? JSON round trips used as clones?
8. String length limits and truncation: code units or characters? `replace` with a string pattern or user-supplied replacement? A g flag on a reused regex?
9. Date-only strings parsed with `new Date`, zero-based months, `24 * 60 * 60 * 1000` day arithmetic, local getters on servers?

**Functions and async**

10. Methods passed as callbacks that use `this`; arrow functions used as object methods.
11. Closures created in loops over `var` or a `let` declared outside the loop head; values copied once and expected to stay current.
12. `sort()` with no comparator or a boolean comparator; sorting a shared array in place; `map(parseInt)`; `fill` with an object.
13. Every async call is awaited, returned or handled. No async callbacks in `forEach`, `filter` or `sort`. `return await` inside `try`.
14. `Promise.all` over unbounded input; side effects that continue after a rejection; timeouts built with `race` that cancel nothing; `new Promise(async ...)`.
15. Code that relies on ordering between nextTick, promises, timers and setImmediate, or "yields" with `await null`.
16. A `switch` over a union or enum with no `never` exhaustiveness check; `typeof x === "object"` checks that let null and arrays through; `for...in` over arrays.

**Objects, syntax and async state**

17. `in` on arrays, `indexOf` or `find` results used as booleans, `return` inside `forEach`, `reduce` without an initial value, `Math.max(...bigArray)`, `| 0` or `~~` on large numbers, `%` on negative values.
18. Comparisons with `{}`, `[]` or a new object; Dates compared with `===`; `{ ...defaults, ...opts }` where opts can carry undefined; `JSON.stringify` of an Error; objects interpolated into strings.
19. A line break after `return`; lines starting with `(`, `[` or a backtick; `return` or `throw` in `finally`; `switch` without `break`; template syntax in plain quotes; `!a in b` and `a === b ?? c`; thrown strings.
20. Shared state read before an await and written after it; caches that store values instead of promises, or keep rejected promises; `setInterval` around async work; timers longer than 24.8 days.

**Node.js, types and runtime**

21. Every `fetch` checks `res.ok`, reads the body once and has a timeout. `pipeline`, not `pipe`; `write()` returning false respected; bytes decoded once or with a decoder; an `'error'` listener on every emitter; URLs built with `URL`.
22. The Express major version, and a `return` with every response. `process.env` parsed once at startup; no synchronous crypto, zlib, fs or child_process calls in handlers; keep-alive longer than the load balancer's idle timeout; `process.exitCode` instead of `process.exit()`; no resuming after uncaughtException.
23. Type beliefs the runtime does not share: Date fields filled from JSON, narrowing across calls and awaits, `Partial<T>` merges returned as `T`, subclass field redeclarations, detached methods.
24. `lib`/`target` and `engines` match the oldest deployed Node.js; relative ESM imports carry extensions; one copy of each package whose classes are checked with instanceof.

> **tip:** Tools that catch part of this list automatically: `tsc --strict --noUncheckedIndexedAccess --exactOptionalPropertyTypes`; typescript-eslint's no-floating-promises, no-misused-promises and require-array-sort-compare; ESLint's eqeqeq and no-loop-func; and running the test suite with `TZ` set to a zone west of UTC. Node's default `--unhandled-rejections=throw` turns missed rejections into crashes you will notice in tests.

> **tip:** Tools for the later lessons: ESLint no-constant-binary-expression, no-unsafe-finally, no-unsafe-negation and no-unexpected-multiline (recommended), plus no-template-curly-in-string, array-callback-return (checkForEach) and require-atomic-updates (opt-in); typescript-eslint unbound-method, only-throw-error and restrict-template-expressions (recommended-type-checked), no-misused-spread (strict) and switch-exhaustiveness-check (opt-in); eslint-plugin-n no-unsupported-features.

> **key:** For every line that looks right, ask what the runtime does with the value it will actually receive. Every bug in this course is a gap between the type or value the author pictured and the one the engine sees.

**Quiz:** Review this generated handler: `app.post("/limit", async (req, res) => { const n = req.body.limit || 100; if (n > MAX) return res.status(400).end(); await store.set(req.user.id, n); res.end(); })`. A client sends JSON `{ "limit": 0 }` meaning "block all". What is stored?
A. 100
B. 0
C. "0"
D. Nothing, because 0 > MAX fails

*Answer:* A. 100. 0 is falsy, so || substitutes 100 and the client's explicit setting is lost. Use ?? and validate that limit is a finite non-negative number.

**Quiz:** Which change to a generated `getUserIds()` most needs a reviewer to ask about the data source?
A. It switched from for...of to forEach for logging
B. It renamed a local variable
C. It started returning `JSON.parse(body).ids as number[]` where ids are 64-bit database keys
D. It added a JSDoc comment

*Answer:* C. It started returning `JSON.parse(body).ids as number[]` where ids are 64-bit database keys. 64-bit keys above 2^53 lose precision in JSON.parse, and the cast hides both the precision loss and any shape mismatch. Ask for string IDs or BigInt parsing with validation.

**Quiz:** A test suite for a date helper passes on a developer laptop in Europe and in CI. Which extra run is most likely to expose a date-only parsing bug?
A. Running tests twice
B. Running with TZ=America/Los_Angeles (west of UTC)
C. Running with TZ=UTC
D. Running on a faster machine

*Answer:* B. Running with TZ=America/Los_Angeles (west of UTC). Date-only strings parse as UTC midnight, which is still the previous day in zones west of UTC. Laptops in Europe and CI machines in UTC see the same calendar day and hide the bug.

**Quiz:** A generated client does `const order = await (await fetch(url)).json(); if (order) ship(order);` and the API answers 404 with `{"error":"no such order"}`. What happens?
A. ship() is called with { error: "no such order" }
B. fetch rejects, so ship() is skipped
C. json() returns null for a 404, so ship() is skipped
D. order is undefined, so ship() is skipped

*Answer:* A. ship() is called with { error: "no such order" }. fetch resolves for every HTTP status and json() parses whatever body came back. The error object is truthy, so it is shipped. Check res.ok before reading the body, and throw with the status.

## Sources

- [ECMAScript Language Specification (current draft)](https://tc39.es/ecma262/)
- [MDN: Equality comparisons and sameness](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness)
- [MDN: Number.MAX_SAFE_INTEGER](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)
- [MDN: this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
- [MDN: String (UTF-16 code units, code points, graphemes)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
- [MDN: Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
- [MDN: Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
- [Node.js: The event loop, timers and process.nextTick()](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Node.js 22 docs: process (nextTick vs queueMicrotask)](https://nodejs.org/docs/latest-v22.x/api/process.html)
- [Node.js 22 docs: command-line options (--unhandled-rejections)](https://nodejs.org/docs/latest-v22.x/api/cli.html)
- [Node.js 22 docs: Modules: TypeScript (type stripping)](https://nodejs.org/docs/latest-v22.x/api/typescript.html)
- [Node.js 22 docs: ECMAScript modules](https://nodejs.org/docs/latest-v22.x/api/esm.html)
- [TypeScript Handbook: Type Compatibility (A Note on Soundness)](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
- [TypeScript Handbook: Everyday Types (assertions, non-null)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript TSConfig reference](https://www.typescriptlang.org/tsconfig/)
- [typescript-eslint: no-floating-promises](https://typescript-eslint.io/rules/no-floating-promises/)
- [MDN: Window.fetch() (no rejection on HTTP error statuses)](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch)
- [Node.js 22 docs: Stream (pipe, pipeline, backpressure)](https://nodejs.org/docs/latest-v22.x/api/stream.html)
- [Node.js 22 docs: Events (error events, capture rejections)](https://nodejs.org/docs/latest-v22.x/api/events.html)
- [Node.js: Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
- [Express: Error handling (async handlers in Express 5)](https://expressjs.com/en/guide/error-handling.html)
- [ESLint blog: Interesting bugs caught by no-constant-binary-expression](https://eslint.org/blog/2022/07/interesting-bugs-caught-by-no-constant-binary-expression/)
- [TypeScript issue #9998: Trade-offs in Control Flow Analysis](https://github.com/microsoft/TypeScript/issues/9998)
- [Announcing TypeScript 6.0 (new defaults)](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/)
