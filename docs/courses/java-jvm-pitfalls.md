# Java and JVM pitfalls: equality, memory model, collections, generics

Review generated Java for the bugs the compiler accepts: boxed equality, null unboxing, hash contracts, overflow, BigDecimal scale, locales, fail-fast iterators, erasure, data races and init order.

Systems foundations · Core · 24 lessons · about 320 minutes · https://devdump.katkode.com/courses/java-jvm-pitfalls

Why it matters: equals/hashCode contracts, the Integer cache, autoboxing nulls, visibility without happens-before, fail-fast iterators, BigDecimal scale and erased generics are classic Java bugs that review has to catch because the compiler will not.

Prerequisites: [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Explain why == on Integer or String passes small tests and fails in production, from boxing and interning rules in the JLS
- Predict when a conditional expression, an overload or a Map lookup silently unboxes, boxes or misses a key
- Spot broken equals/hashCode, comparator and compareTo contracts and the data that exposes them
- Compute the result of int overflow, byte widening, midpoints, Math.abs, % and shifts, and fix them
- Use BigDecimal, java.time zones and DST rules, and locale-aware text methods correctly
- Name the happens-before edge for shared state and recognize races, deadlocks, silent pool failures and leaked ThreadLocals
- Explain erasure, try/finally and stream rules, construction order, --release, and Spring, JPA and JSON mapping defaults
- Apply a Java review checklist, javac -Xlint:all, Error Prone, SpotBugs and test-count checks to AI-generated code

## Lesson 1: Two kinds of equality: ==, the Integer cache and interned strings

Here is a helper an assistant might write to check that two orders belong to the same customer. The ids are `Integer` objects because they came out of a `Map` or an ORM entity. The unit test uses customer 42 and passes. In production, customer ids are in the thousands, and the method says the same customer is two different people.

Every example in this course was run on OpenJDK 27 (the `java` single-file launcher) and shows its real output. When a behavior changed between Java versions, the lesson says which version changed it. Examples that use a library (Spring, JDBC, Gson, Jackson, SLF4J, AssertJ) name the library version next to their output.

```
static boolean sameUser(Integer a, Integer b) {
    return a == b;               // looks fine in a unit test with small ids
}

System.out.println(sameUser(42, 42));
System.out.println(sameUser(4242, 4242));

// output (OpenJDK 27):
// true
// false
```
*The same method, the same kind of input, two different answers. Nothing warns at compile time.*

To see why, separate Java's two families of types. A **primitive** type (`int`, `long`, `double`, `boolean` and four more) holds the value itself. A **reference** type (any class, such as `Integer` or `String`) holds a *reference*, a pointer-like handle to an object on the heap. The Java Language Specification (JLS), in [section 15.21.3](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.21.3), says that when both operands of `==` are references, the result is true only if they "both refer to the same object or array". It compares *identity*, not contents.

Passing the `int` 42 where an `Integer` is expected is **boxing**: the compiler wraps the primitive in a wrapper object. The bytecode, disassembled with `javap -c` (the JDK's class-file disassembler), shows how: javac turns every boxing into a call to `Integer.valueOf`, and `a == b` into `if_acmpne`, an instruction that compares two references.

```
$ javac Eq.java && javap -c Eq
  static boolean sameUser(java.lang.Integer, java.lang.Integer);
         0: aload_0
         1: aload_1
         2: if_acmpne     9      // compare references, not values
  ...
  public static void main(java.lang.String[]);
         0: getstatic     #7     // Field java/lang/System.out:Ljava/io/PrintStream;
         3: bipush        42
         5: invokestatic  #13    // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;
```
*Abridged javap output: boxing is a library call, and == on two Integers is a reference comparison.*

So the answer depends on whether `Integer.valueOf(4242)` returns the same object twice. The [JLS, section 5.1.7](https://docs.oracle.com/javase/specs/jls/se27/html/jls-5.html#jls-5.1.7) guarantees identical references only for small values: boxing a constant `int` in the range -128 to 127 must always give the same object. The [Integer.valueOf Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Integer.html#valueOf%28int%29) says the method "will always cache values in the range -128 to 127, inclusive, and may cache other values outside of this range."

That word *may* matters. OpenJDK's [Integer source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/Integer.java) says the cache size "may be controlled by the `-XX:AutoBoxCacheMax=<size>` option". Run the same program with `-XX:AutoBoxCacheMax=5000` and `sameUser(4242, 4242)` prints true. The bug can hide on one JVM configuration and appear on another.

**Animation: Where two boxed Integers point**
1. Two variables of type Integer hold references. Before anything is assigned there is nothing to compare.
2. valueOf(42) returns the shared object from the cache both times, so a == b compares one reference with itself: true.
3. valueOf(4242) is outside the guaranteed range, so each call allocates a new object. a == b now compares two different references: false.
4. a.equals(b) asks the objects to compare their int values, so it is true for both 42 and 4242. That is the comparison the method meant.

**Predict:** Strings are references too. Predict the four booleans:
```
String a = "order-7";
String b = "order-" + 7;
int n = 7;
String c = "order-" + n;
System.out.println((a == b) + " " + (a == c) + " "
    + a.equals(c) + " " + (a == c.intern()));
```

*Answer:* Output: `true false true true`.

The [JLS, section 3.10.5](https://docs.oracle.com/javase/specs/jls/se27/html/jls-3.html#jls-3.10.5) says string literals, "or, more generally, strings that are the values of constant expressions", are interned: there is one shared instance. `"order-" + 7` is a constant expression, so javac folds it into the literal `"order-7"` and `a == b` holds. `"order-" + n` uses a variable, and "Strings computed by concatenation at run time are newly created and therefore distinct." `intern()` returns the shared instance, which is why the last test is true.

> **warn:** `==` on wrappers and strings passes exactly the tests that generated code tends to come with: small numbers and string literals. Review every `==` or `!=` whose operands are `Integer`, `Long`, `Short`, `Character`, `String` or any other class, and ask whether identity is really what is meant.

The fixes are short:

- Compare contents with `a.equals(b)`, or `Objects.equals(a, b)` when either side may be null.
- Use a primitive (`int`, `long`) when null is not a meaningful value: then `==` compares values.
- Enums are the safe exception. Each enum constant exists once, and the [JLS, section 8.9.1](https://docs.oracle.com/javase/specs/jls/se27/html/jls-8.html#jls-8.9.1) says `==` may be used in place of `equals` when one side is known to be an enum constant.

When a field must be a wrapper (nullable database column, generic collection), the comparison is the place to be careful, not the declaration.

Looking ahead: [JEP 401](https://openjdk.org/jeps/401), a preview feature integrated for JDK 28, turns `Integer` and the other wrappers into value classes when preview features are enabled, and then `==` compares their values. Previews are off by default, so on JDK 27 and in normal builds `==` still compares identity. Use `equals` either way.

`equals` has traps of its own. `Objects.equals(a, b)` calls `a.equals(b)`, and the [Long.equals Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Long.html#equals%28java.lang.Object%29) is true only if the argument "is a Long object that contains the same long value". So `Objects.equals(id, 1)` with a `Long id` boxes the 1 to an `Integer` and is always false, a cousin of the `Map<Long, _>.get(int)` miss in lesson 2.

Arrays never override `equals` or `hashCode`, so they compare by identity everywhere: in a `HashSet<int[]>`, as map keys, and inside `Objects.hash(bytes)`, which treats the whole `byte[]` as a single object and hashes its identity. Use `Arrays.equals` and `Arrays.hashCode`. Error Prone reports these as `EqualsIncompatibleType` and `ArrayHashCode`.

```
Long id = 1L;
System.out.println(Objects.equals(id, 1) + " " + id.equals(1) + " " + id.equals(1L));
Set<int[]> seen = new HashSet<>();
seen.add(new int[]{1, 2});
System.out.println(seen.contains(new int[]{1, 2}));
byte[] k1 = {1, 2, 3}, k2 = {1, 2, 3};
System.out.println((Objects.hash(k1) == Objects.hash(k2)) + " "
    + (Arrays.hashCode(k1) == Arrays.hashCode(k2)));

// output (OpenJDK 27):
// false false true
// false
// false true
```
*All three compile without a warning under javac -Xlint:all.*

> **key:** `==` on two references asks "same object?". Boxing goes through a cache that only guarantees -128 to 127, and only strings that are compile-time constants are guaranteed to be shared, so `==` on wrappers or strings is right only by accident.

**Quiz:** A generated method compares two `Long` timestamps in milliseconds with `a == b`. Its tests use `0L` and `1L` and pass. What happens in production?
A. It is always correct, because Long overrides == to compare values
B. Equal timestamps usually compare false, because large values are boxed into distinct objects
C. It fails to compile, because == is not defined for Long
D. It throws NullPointerException whenever the values differ

*Answer:* B. Equal timestamps usually compare false, because large values are boxed into distinct objects. `==` on two `Long` references compares identity. Values in the cached range (which includes 0 and 1) share objects, so the test passes; a millisecond timestamp is far outside that range, so two equal values are normally two objects and the comparison is false. Use `equals`, `Objects.equals` or primitives.

## Lesson 2: Autoboxing traps: null unboxing, ?: and overloads

Unboxing is boxing in reverse: an `Integer` used where an `int` is needed is converted with `intValue()`. The [JLS, section 5.1.8](https://docs.oracle.com/javase/specs/jls/se27/html/jls-5.html#jls-5.1.8) says what happens when the reference is null: "If r is null, unboxing conversion throws a NullPointerException". The call is invisible in the source, so the exception appears on a line with no method call on it.

A tiny example: `int stock = map.get("pear");` throws if the key is missing, because `Map.get` returns null for an absent key. Most reviewers catch that one. The conditional operator hides it better.

```
static Map<String, Integer> stock = new HashMap<>(Map.of("apple", 3));

static Integer orZero(String item) {                 // "null-safe" lookup
    return stock.containsKey(item) ? stock.get(item) : 0;   // Integer : int
}
static Integer cached(String item, boolean useCache) {
    Integer fallback = null;
    return useCache ? stock.get(item) : fallback;          // Integer : Integer
}

System.out.println(cached("pear", true));   // null, no exception
System.out.println(orZero("pear"));         // 0, key absent
Map<String, Integer> m = new HashMap<>();
m.put("pear", null);                        // key present, value null
stock = m;
System.out.println(orZero("pear"));

// output (OpenJDK 27):
// null
// 0
// Exception ... NullPointerException: Cannot invoke "java.lang.Integer.intValue()"
//   because the return value of "java.util.Map.get(Object)" is null
```
*orZero returns Integer and looks null-safe. It throws when the key exists with a null value.*

Why does a method that returns `Integer` unbox anything? The type of `cond ? x : y` is decided by the [JLS, section 15.25](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.25), not by the method's return type. If both branches are *numeric expressions*, it is a **numeric conditional expression**, and the JLS table for an `Integer` branch and an `int` branch gives type `int` (binary numeric promotion). So Java unboxes `stock.get(item)` to `int`, then boxes the result again for the `return`. When the map value is null, the unboxing throws.

With `Integer` on both sides (the `cached` method) the expression is a reference conditional, nothing is unboxed, and null flows through. The difference is one literal `0` versus a variable of type `Integer`.

**Animation: How orZero turns a null into an exception**
1. The key "pear" exists in the map, so the condition is true and the second operand is chosen.
2. Map.get returns the stored value, which is null. So far nothing has failed: a null Integer is a legal value.
3. Because the other branch is the int 0, the whole expression has type int. The compiler inserted intValue() on the Integer branch.
4. Calling intValue() on null throws. Since JDK 15 (JDK 14 behind a flag) the message names the null expression, which is how you find an invisible call.

That detailed message comes from [JEP 358: Helpful NullPointerExceptions](https://openjdk.org/jeps/358) (a JEP, JDK Enhancement Proposal, is the OpenJDK design document for a feature), delivered in JDK 14 behind the flag -XX:+ShowCodeDetailsInExceptionMessages and [on by default since JDK 15](https://www.oracle.com/java/technologies/javase/15-relnote-issues.html#JDK-8233014). Older JVMs, and JDK 14 without the flag, print only the line number, which on a line like `orZero` points at nothing obviously dereferenced.

Boxing also interacts with **overload resolution**, the compile-time choice between methods of the same name. `List<Integer>` has two `remove` methods: `remove(int index)` and `remove(Object o)`. Java picks the most specific method that applies *without* boxing first, so `ids.remove(1)` removes position 1, not the value 1.

```
List<Integer> ids = new ArrayList<>(List.of(10, 20, 30, 1));
ids.remove(1);                    // remove(int index)
System.out.println(ids);
ids.remove(Integer.valueOf(1));   // remove(Object)
System.out.println(ids);

Map<Long, String> users = Map.of(7L, "ana");
int id = 7;
System.out.println(users.get(id) + " " + users.containsKey(id));

Set<Short> s = new HashSet<>();
for (short i = 0; i < 5; i++) { s.add(i); s.remove(i - 1); }
System.out.println(s.size());

// output (OpenJDK 27):
// [10, 30, 1]
// [10, 30]
// null false
// 5
```
*Three silent mismatches. javac -Xlint:all prints no warning for any of them.*

The last two have the same root. [Map.get](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Map.html#get%28java.lang.Object%29) and `Collection.remove` take `Object`, not the element type, for compatibility with code written before generics. So `users.get(id)` compiles with an `int`: it is boxed to an `Integer`, and an `Integer` never equals a `Long`, even with the same numeric value. In the `Set<Short>` loop, `i - 1` is an `int` expression (arithmetic promotes `short` to `int`), so it boxes to `Integer` and removes nothing: the set ends with 5 elements, not 1.

> **warn:** In review, look at the *static* type of every key passed to `get`, `containsKey`, `remove` and `contains`. If it is not exactly the collection's element type (`int` for `Long` keys, an `int` expression for `Short` elements), the call compiles and silently finds nothing.

A boxing-adjacent trap with a misleading name: [Boolean.getBoolean](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Boolean.html#getBoolean%28java.lang.String%29) does not parse its argument. It "Returns true if and only if the system property named by the argument exists and is equal to, ignoring case, the string "true"". Generated code that reads a feature flag from an environment variable and passes the *value* to `Boolean.getBoolean` always gets false. `Integer.getInteger` and `Long.getLong` also read system properties. The parsing methods are `Boolean.parseBoolean` and `Integer.parseInt`.

```
String flag = "true";                        // e.g. read from an env var
System.out.println(Boolean.getBoolean(flag) + " " + Boolean.parseBoolean(flag)
    + " " + Integer.getInteger("8080"));

// output (OpenJDK 27):
// false true null
```
*getBoolean looked for a system property named "true"; getInteger for one named "8080".*

> **tip:** Boxed values are shared objects, which also makes them dangerous as locks: `synchronized` on an `Integer` or `Boolean` field locks an object that other code may hold too. Lesson 14 covers that, with the javac warning JDK 27 prints for it.

**Quiz:** `Integer limit = config.isPremium() ? user.getLimit() : 100;` where `getLimit()` returns `Integer` and can return null. What happens for a premium user whose limit is null?
A. limit becomes null, since both sides can be stored in an Integer
B. limit becomes 100, since a null branch falls through to the default
C. NullPointerException, since Integer : int has type int and the null is unboxed
D. A compile-time error, since the branches have different types

*Answer:* C. NullPointerException, since Integer : int has type int and the null is unboxed. The JLS classifies `Integer : int` as a numeric conditional expression of type `int`, so the `Integer` branch is unboxed before the result is boxed again for the assignment. Unboxing null throws. Writing `Integer.valueOf(100)`, or making both branches `Integer`, keeps it a reference conditional.

## Lesson 3: equals and hashCode: the contract HashMap relies on

A tiny example first. A `Point` class overrides `equals` so that two points with the same coordinates are equal, and forgets `hashCode`. `new Point(1, 2).equals(new Point(1, 2))` is true. Yet a `HashSet` that contains `new Point(1, 2)` says it does not contain `new Point(1, 2)`. Assistants produce this often when asked to "add equals to this class".

The rule being broken is in the [Object.hashCode Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Object.html#hashCode%28%29): if two objects are equal according to `equals`, calling `hashCode` on each must produce the same integer. The Javadoc of [Object.equals](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Object.html#equals%28java.lang.Object%29) adds that overriding `equals` therefore generally requires overriding `hashCode`, "so as to maintain the general contract for the hashCode method, which states that equal objects must have equal hash codes."

```
static final class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        return o instanceof Point p && p.x == x && p.y == y;
    }
    // hashCode() not overridden: inherits identity hash from Object
}

Set<Point> seen = new HashSet<>();
seen.add(new Point(1, 2));
System.out.println(new Point(1, 2).equals(new Point(1, 2)) + " "
    + seen.contains(new Point(1, 2)));
List<Point> list = new ArrayList<>(List.of(new Point(1, 2)));
System.out.println(list.contains(new Point(1, 2)));   // List uses equals only

// output (OpenJDK 27):
// true false
// true
```
*A List finds the point, a HashSet does not. Tests that only use lists will not notice, but javac -Xlint:all does: "warning: [overrides] Class Point overrides equals, but neither it nor any superclass overrides hashCode method".*

The inherited `Object.hashCode` is an *identity* hash: the Javadoc says it returns, as far as is reasonably practical, "distinct integers for distinct objects". Two separately constructed points get unrelated hashes.

A `HashMap` (which also backs `HashSet`) uses the hash *before* it ever calls `equals`. As *Hash table internals: hashing, open addressing, Robin Hood, Swiss* explains, Java's table size is a power of two and the bucket is the low bits of the spread hash, `(h ^ (h >>> 16)) & (n - 1)`. In OpenJDK's [HashMap source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/HashMap.java), a lookup goes to that one bucket and tests `e.hash == hash` before `equals`. A different hash means a different bucket, and `equals` is never consulted. (Two identity hashes could collide by luck; the contract is about not relying on luck.)

The second classic is a **mutable key**: an object whose `equals` and `hashCode` depend on a field that changes after it was inserted. The [Map Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Map.html) warns: "The behavior of a map is not specified if the value of an object is changed in a manner that affects equals comparisons while the object is a key in the map." Here is that behavior made concrete, with a `Tag` whose hash is its name's hash.

```
static final class Tag {
    String name;                                   // mutable
    Tag(String n) { name = n; }
    @Override public boolean equals(Object o) { return o instanceof Tag t && t.name.equals(name); }
    @Override public int hashCode() { return name.hashCode(); }
}

Tag t = new Tag("java");
Set<Tag> tags = new HashSet<>(Set.of(t));
t.name = "jvm";                                   // mutate a key after insert
System.out.println(tags.contains(t) + " " + tags.contains(new Tag("java"))
    + " " + tags.size() + " " + tags.iterator().next().name);

// output (OpenJDK 27):
// false false 1 jvm
```
*The set still holds the object, iteration finds it, but no lookup can.*

**Animation: A mutated key is stranded in its old bucket**
1. "java".hashCode() is 3254818; spread with h ^ (h >>> 16) it is 3254803, and the low 4 bits pick bucket 3 of 16. The Tag is stored there.
2. The code sets t.name = "jvm". The object changes in place, but HashMap does not know: it still sits in bucket 3, with the old cached hash.
3. contains(t) now hashes "jvm": 105633, spread 105632, bucket 0. Bucket 0 is empty, so the answer is false without calling equals.
4. contains(new Tag("java")) goes to bucket 3 and finds the entry, but equals compares "java" with "jvm": false. Neither name can reach it.

**Records** (final since Java 16) generate `equals`, `hashCode` and `toString` from their components, which removes the first bug class. They introduce a quieter one. The [Record.equals Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Record.html#equals%28java.lang.Object%29) says a reference component is compared with `Objects.equals(this.c, r.c)`. For an array, `Objects.equals` falls back to the array's own `equals`, which is identity.

```
record Key(String tenant, byte[] digest) {}

Key k1 = new Key("acme", new byte[]{1, 2, 3});
Key k2 = new Key("acme", new byte[]{1, 2, 3});
System.out.println(k1.equals(k2) + " " + Arrays.equals(k1.digest(), k2.digest()));
System.out.println(k1);

// output (OpenJDK 27):
// false true
// Key[tenant=acme, digest=[B@49c386c8]
```
*A record used as a cache key with an array component never hits. The toString shows the clue: [B@... is an identity, not contents.*

Records have two more gaps. A record is shallowly immutable: its fields are final, but a `List` component can still be changed through the reference the caller kept, which changes the record's `hashCode` while it sits in a set. Copy in a compact constructor with `List.copyOf`. And the [Record.hashCode Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Record.html#hashCode%28%29) says the precise algorithm "is unspecified and is subject to change", so record and enum hash codes do not belong in anything persisted, such as a shard or partition number.

Hand-written classes have the classic **overload** mistake: `public boolean equals(Point p)` declares a new method instead of overriding `equals(Object)`, and `HashSet` never calls it. An `@Override` annotation turns that into a compile error, and Error Prone's `NonOverridingEquals` flags the overload. For JPA entities and Lombok's generated `equals`, see lesson 22.

```
record Order(String id, List<String> items) {}
record SafeOrder(String id, List<String> items) {
    SafeOrder { items = List.copyOf(items); }      // defensive copy
}
List<String> items = new ArrayList<>(List.of("a"));
Order o = new Order("o-1", items);
int before = o.hashCode();
items.add("b");
System.out.println(o.items() + " hash changed: " + (before != o.hashCode()));
SafeOrder so = new SafeOrder("o-1", items);
items.add("c");
System.out.println(so.items());

// Point with equals(Point p) and a matching hashCode, no @Override:
Set<Point> pts = new HashSet<>(List.of(new Point(1, 2)));
System.out.println(new Point(1, 2).equals(new Point(1, 2)) + " " + pts.contains(new Point(1, 2)));

// output (OpenJDK 27):
// [a, b] hash changed: true
// [a, b]
// true false
```
*The record's list changed after construction; the copied one did not see "c". The overloaded equals works when called directly and is ignored by HashSet.*

> **warn:** Review checklist for any class used as a map key or set element: `equals` and `hashCode` are overridden together and use the same fields; those fields are final (or at least never change while the object is in a collection); and no record component is an array or another type with identity `equals`. For arrays, store an immutable `List`, or write `equals` and `hashCode` with `Arrays.equals` and `Arrays.hashCode`.

**Quiz:** A generated entity uses a database-assigned `id` in `equals` and `hashCode`. The id is null until `save()` runs. Code adds new entities to a `HashSet`, then saves them. What breaks?
A. Nothing: HashSet recomputes hashes when an element changes
B. save() throws ConcurrentModificationException
C. The set rejects the second unsaved entity, and after saving, contains() on the saved entities can fail
D. Only performance suffers, because all unsaved entities collide in one bucket

*Answer:* C. The set rejects the second unsaved entity, and after saving, contains() on the saved entities can fail. Before saving, every unsaved entity has a null id, so they are all equal and the set keeps one. Saving changes the hash of an object that is already stored, which strands it in its old bucket exactly like the mutated `Tag`. HashSet never recomputes hashes of stored elements.

## Lesson 4: Ordering bugs: comparator overflow, contracts and compareTo

Sorting code is short, which makes it a favorite for generation, and its bugs are data-dependent, which makes them easy to miss. Start with the most common one: `(a, b) -> a - b`. A **comparator** returns a negative number, zero or a positive number when the first argument is less than, equal to or greater than the second, so subtraction looks perfect. It works for small numbers and fails when the difference does not fit in an `int`.

```
Comparator<Integer> bySub = (a, b) -> a - b;
List<Integer> xs = new ArrayList<>(List.of(5, Integer.MIN_VALUE, 0, Integer.MAX_VALUE, -3));
xs.sort(bySub);
System.out.println("subtract: " + xs);
xs.sort(Integer::compare);
System.out.println("compare:  " + xs);

// output (OpenJDK 27):
// subtract: [0, 5, 2147483647, -2147483648, -3]
// compare:  [-2147483648, -3, 0, 5, 2147483647]
```
*With subtraction the "sorted" list is not sorted. Integer.compare (or Comparator.comparingInt) never overflows.*

**Animation: Why MIN_VALUE - 5 says MIN_VALUE is bigger**
1. MIN_VALUE in 32-bit two's complement is a 1 followed by 31 zeros. It is the most negative int.
2. b is 5.
3. Subtracting borrows out of the sign bit. The mathematically correct result needs 33 bits; Java silently keeps the low 32, whose sign bit is 0.
4. A positive result means "a is greater". Every comparison between a large negative and a positive number can flip like this, so the sort order is wrong.

The bits come straight from the [JLS, section 15.18.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.18.2) and [section 4.2.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html#jls-4.2.2): integer arithmetic wraps around, and "The integer operators do not indicate overflow or underflow in any way." Lesson 5 is about overflow in general.

The second bug is a comparator that breaks the **contract**. The [Comparator.compare Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Comparator.html#compare%28T,T%29) requires `signum(compare(x, y)) == -signum(compare(y, x))` for all x and y, transitivity, and consistency for elements that compare as equal. A comparator that never returns 0 (`a < b ? -1 : 1`) violates the first rule for x = y: `compare(x, x)` is 1, and 1 is not -1.

```
Comparator<Integer> noTies = (a, b) -> a < b ? -1 : 1;   // never returns 0
for (int distinct : new int[]{100, 3}) {
    Random r = new Random(42);
    List<Integer> big = new ArrayList<>();
    for (int i = 0; i < 2000; i++) big.add(r.nextInt(distinct));
    try {
        big.sort(noTies);
        System.out.println(distinct + " distinct values: sorted without complaint");
    } catch (IllegalArgumentException e) {
        System.out.println(distinct + " distinct values: " + e);
    }
}

// output (OpenJDK 27):
// 100 distinct values: sorted without complaint
// 3 distinct values: java.lang.IllegalArgumentException: Comparison method violates its general contract!
```
*The same comparator passes on one data set and throws on another with many duplicates.*

[List.sort](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/List.html#sort%28java.util.Comparator%29) documents this: it may throw `IllegalArgumentException` "if the comparator is found to violate the Comparator contract". The word *found* is the trap. The sort (a merge sort variant called TimSort) only notices when its internal assumptions fail during merging, which depends on list length and how many ties there are. In our runs (seeds 0 to 199), 2000 values drawn from 0 to 2 threw for every seed, while values from 0 to 99 threw for 76 of the 200 seeds and sorted silently for the rest, including seed 42 above. So the bug can survive tests and fail in production on a different data shape.

**Predict:** Predict the two set sizes:
```
Set<BigDecimal> hs = new HashSet<>(List.of(new BigDecimal("2.0"), new BigDecimal("2.00")));
Set<BigDecimal> ts = new TreeSet<>(List.of(new BigDecimal("2.0"), new BigDecimal("2.00")));
System.out.println(hs.size() + " " + ts.size());
```

*Answer:* Output: `2 1`.

`HashSet` uses `equals`, and `BigDecimal.equals` compares value *and* scale (2.0 has scale 1, 2.00 has scale 2). `TreeSet` uses `compareTo`, which compares only the numeric value, so it sees one element. The [Comparable Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Comparable.html) calls this an ordering "inconsistent with equals", names `BigDecimal` as the exception among core classes, and warns that sorted sets and maps then behave "strangely". Lesson 7 explains scale.

Floating point adds two more edge values. `==` on `double` is not an equivalence relation: the [Double Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Double.html#equivalenceRelation) lists the exceptions, NaN is not equal to itself, and +0.0 equals -0.0. `Double.equals` and `Double.compare` deliberately disagree with `==` on both. Mixing the two in one class, for example `==` in `equals` and `Double.compare` in `compareTo`, breaks the consistency the collections rely on.

```
double nan = 0.0 / 0.0;
System.out.println((nan == nan) + " " + Double.valueOf(nan).equals(nan) + " " + Double.compare(nan, nan));
System.out.println((0.0 == -0.0) + " " + Double.valueOf(0.0).equals(-0.0) + " " + Double.compare(0.0, -0.0));

// output (OpenJDK 27):
// false true 0
// true false 1
```

**Predict:** Predict the size:
```
record Person(String name, int age) {}
var byAge = new TreeSet<>(Comparator.comparingInt(Person::age));
byAge.addAll(List.of(new Person("ana", 30),
    new Person("bo", 30), new Person("cy", 25)));
System.out.println(byAge.size());
```

*Answer:* It prints `2`. bo is gone.

A `TreeSet` decides duplicates with the comparator, not `equals`: bo compares as 0 with ana, so `add` treats bo as already present. The [TreeMap Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/TreeMap.html) says the ordering "must be consistent with equals if this sorted map is to correctly implement the Map interface". Add a tiebreaker, `.thenComparing(Person::name)`, and the size is 3.

A related surprise: a `PriorityQueue` is sorted only at its head. Our run printed `new PriorityQueue<>(List.of(5, 1, 4, 2, 3))` as `[1, 2, 4, 5, 3]`, while polling returned 1, 2, 3, 4, 5. The [PriorityQueue Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/PriorityQueue.html) says its iterator is "not guaranteed to traverse the elements of the priority queue in any particular order", so code that logs, serializes or returns a priority queue through `toString`, `forEach` or a stream shows heap order, not sorted order.

> **key:** Build comparators from the library: `Integer.compare`, `Comparator.comparingInt(User::age)`, `.thenComparing(...)`, `Comparator.nullsFirst(...)`. They never overflow, return 0 for ties and stay consistent. Treat any hand-written `a - b` or any comparator without a zero branch as a bug.

**Quiz:** A comparator sorts by a `double score` field with `(a, b) -> (int) (a.score - b.score)`. Scores are at least 0 and below 1. What is the result?
A. Correct order, because the cast rounds to the nearest integer
B. Every pair compares as equal, so the list keeps its input order
C. IllegalArgumentException on every call
D. Correct order, but only after sorting twice

*Answer:* B. Every pair compares as equal, so the list keeps its input order. Any difference between two scores in [0, 1) lies in (-1, 1), and the narrowing cast truncates toward zero, so it becomes 0. The comparator says every pair is equal and the stable sort leaves the list as it was. `Comparator.comparingDouble(Item::score)` is the fix.

## Lesson 5: Integer arithmetic: overflow, late widening, % and shifts

You met this one in *Reviewing AI-generated code: the bugs that look right*: a cache entry should live for 30 days, the code computes the time to live in milliseconds into a `long`, the result is negative and every entry expires immediately. This lesson gives the exact rules behind it and the integer traps that sit next to it.

The cause is *when* the widening happens. In `days * 24 * 60 * 60 * 1000` every operand is an `int`, so every multiplication is done in 32-bit `int` arithmetic. Only the finished (already wrapped) result is converted to `long` for the assignment. Making one operand a `long` literal (`24L`) makes the whole chain 64-bit from that point on.

```
int days = 30;
long ttlMs = days * 24 * 60 * 60 * 1000;          // int math, then widened
long ttlOk = days * 24L * 60 * 60 * 1000;
System.out.println(ttlMs + " " + ttlOk);

try { Math.multiplyExact(days * 24 * 60 * 60, 1000); }
catch (ArithmeticException e) { System.out.println(e); }

// output (OpenJDK 27):
// -1702967296 2592000000
// java.lang.ArithmeticException: integer overflow
```
*The true value 2,592,000,000 is above Integer.MAX_VALUE (2,147,483,647), so it wraps by 2^32 to -1,702,967,296.*

The [JLS, section 15.17.1](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.17.1) defines the wrap precisely: "If an integer multiplication overflows, then the result is the low-order bits of the mathematical product as represented in some sufficiently large two's-complement format." **Two's complement** is the encoding where the top bit has weight $-2^{31}$, so dropping bits beyond 32 is the same as subtracting multiples of $2^{32}$. Unlike signed overflow in C, this is fully defined behavior; it is simply wrong for the program. The `Math.*Exact` methods (`addExact`, `multiplyExact`, `toIntExact`) throw instead of wrapping.

**Animation: TTL in milliseconds: long math vs int math**
1. One day is 86,400,000 ms. Up to 24 days the int result and the long result are the same line.
2. Past 24.855 days the true value exceeds 2,147,483,647. The int result drops by 2^32 and becomes negative.
3. At 30 days: 2,592,000,000 in long math, -1,702,967,296 in int math. Exactly what the program printed.
4. Around 50 days the int value climbs back through zero and becomes positive but wrong, so a sign check would not catch every case.

Three more integer rules that generated code gets wrong:

- **Math.abs can be negative.** The [Math.abs Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Math.html#abs%28int%29) says that for `Integer.MIN_VALUE` "the result is that same value, which is negative", because +2147483648 does not fit. A string's `hashCode` can be `MIN_VALUE`.
- **% keeps the sign of the dividend.** The [JLS, section 15.17.3](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.17.3): "the result of the remainder operation can be negative only if the dividend is negative". So `hash % n` can be a negative array index. `Math.floorMod` returns a result with the sign of the divisor.
- **Shift distances are masked.** For an `int`, the [JLS, section 15.19](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.19) uses only "the five lowest-order bits" of the distance, so `1 << 32` is `1 << 0`.

```
int h = "polygenelubricants".hashCode();
System.out.println(h + " " + Math.abs(h) + " " + (Math.abs(h) % 10) + " " + Math.floorMod(h, 10));
System.out.println((-7 % 3) + " " + Math.floorMod(-7, 3) + " " + (-7 / 2));
int one = 1;
System.out.println((one << 32) + " " + (1L << 32));

short count = 32767;
count += 1;                                        // compiles: implicit (short) cast
int total = 10;
total += 2.9;                                      // compiles: (int)(10 + 2.9)
System.out.println(count + " " + total);

int lo = 2_000_000_000, hi = 2_100_000_000;
System.out.println((lo + hi) / 2 + " " + (lo + (hi - lo) / 2) + " " + ((lo + hi) >>> 1));

// output (OpenJDK 27):
// -2147483648 -2147483648 -8 2
// -1 2 -3
// 1 4294967296
// -32768 12
// -97483648 2050000000 2050000000
```
*shard = Math.abs(hash) % 10 picks shard -8 for this key. The midpoint of two large ints overflows unless you write it carefully.*

The compound assignments compile without a cast because the [JLS, section 15.26.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.26.2) defines `E1 op= E2` as `E1 = (T) ((E1) op (E2))`: a hidden narrowing cast to the type of the left side. `total = total + 2.9` would be a compile error; `total += 2.9` silently drops the fraction. Integer division also truncates toward zero, so `-7 / 2` is -3, not -4.

javac can flag some of this. With `-Xlint:lossy-conversions` (in the javac manual since JDK 20, and part of `-Xlint:all`; `javac --help-lint` describes it as warning "about possible lossy conversions in compound assignment and bit shift operations") OpenJDK 27 prints:

```
$ javac -Xlint:all Ints.java
Ints.java:15: warning: [lossy-conversions] shifting int by 32 bits is equivalent to shifting by 0 bit(s)
        System.out.println((one << 32) + " " + (1L << 32));
                                   ^
Ints.java:21: warning: [lossy-conversions] implicit cast from double to int in compound assignment is possibly lossy
        total += 2.9;                                      // compiles: (int)(10 + 2.9)
                 ^
2 warnings
```
*Note what it does not flag: count += 1 on a short, the int multiplication chain, Math.abs and %. Those need a human reader.*

> **warn:** Arithmetic checklist: is any product or sum of `int`s widened only after it is computed? Can a value reach `MIN_VALUE` before `Math.abs` or negation? Is `%` used on a possibly negative number to build an index? Is a shift distance computed? Is a compound assignment narrowing? Byte and char arithmetic promote to `int` first, so `'a' + 1` is the `int` 98, and `"" + c + 1` is the string "a1".

**Quiz:** `long bytes = sizeMb * 1024 * 1024;` with `int sizeMb`. Which input is the smallest that gives a wrong value?
A. sizeMb = 2048
B. sizeMb = 1024
C. sizeMb = 4096
D. None: the result is stored in a long, so it is always correct

*Answer:* A. sizeMb = 2048. The multiplication is done in `int` and overflows once the product exceeds 2,147,483,647. 2048 x 1,048,576 = 2,147,483,648, one more than `MAX_VALUE`, which wraps to -2,147,483,648. 1024 MB gives 1,073,741,824 and is fine. Write `sizeMb * 1024L * 1024`.

## Lesson 6: Bits, bytes and algorithm arithmetic: signed bytes and midpoints

Ask an assistant for a helper that prints a SHA-256 digest as hex and you will often get the loop below. It compiles, it prints something hex-looking, and a test that only checks "the output is not empty" passes. Run it on four real bytes and the result is wrong twice: `0xAB` prints as `ffffffab`, and `0x01` prints as `1`, so the string has the wrong length and two different digests can print the same text.

This lesson collects the bugs that live in bit widths and integer arithmetic inside small algorithms: signed bytes, end-of-stream checks, short reads, binary-search midpoints, the misleading `Double.MIN_VALUE`, and averages that truncate. Lesson 5 covered overflow and casts in general; here they show up inside code that looks like a textbook answer.

```
static String hexBad(byte[] digest) {
    StringBuilder sb = new StringBuilder();
    for (byte b : digest) sb.append(Integer.toHexString(b));
    return sb.toString();
}

byte[] d = {(byte) 0xAB, 0x01, (byte) 0xFF, 0x0A};
System.out.println(hexBad(d));
System.out.println(HexFormat.of().formatHex(d));                    // JDK 17+
System.out.println(Integer.toHexString(d[0] & 0xFF) + " " + Byte.toUnsignedInt(d[0])
    + " " + ((byte) 0xFF == 0xFF));

// output (OpenJDK 27):
// ffffffab1ffffffffa
// ab01ff0a
// ab 171 false
```
*Eight hex digits should come out; eighteen do. HexFormat (JDK 17) prints two digits per byte. The last line shows that (byte) 0xFF is not equal to 0xFF.*

Java's `byte` is **signed**: it holds -128 to 127, and the bit pattern `1010 1011` (0xAB) means -85. `Integer.toHexString` takes an `int`, so the byte is first widened. The [JLS, section 5.1.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-5.html#jls-5.1.2) says a widening conversion of a signed integer "simply sign-extends the two's-complement representation of the integer value to fill the wider format": the top bit is copied into the 24 new bits, which become all ones. The `int` is still -85, and its hex form is `ffffffab`.

The second bug is independent: `toHexString` prints no leading zeros, so 0x01 becomes `1` and 0x0A becomes `a`. The fixes are [HexFormat](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/HexFormat.html) (`HexFormat.of().formatHex(bytes)`), or masking with `b & 0xFF` plus a two-digit format such as `String.format("%02x", b & 0xFF)`. The mask works because `0xFF` is an `int` with only the low 8 bits set, so the AND clears the copied sign bits.

**Animation: Widening a signed byte: where ffffffab comes from**
1. A byte has 8 bits and is signed. The top bit is 1, so in two's complement 0xAB means -85, not 171.
2. Widening to int sign-extends (JLS 5.1.2): the top bit is copied into the 24 new high bits. The value is still -85.
3. toHexString prints all 32 bits of the int as an unsigned number: ffffffab. A digest printed this way is too long and cannot be compared with other tools.
4. b & 0xFF widens b, then ANDs with an int whose only set bits are the low 8, so the copied sign bits are cleared. The result is 171.
5. Now the byte prints as ab. A byte below 0x10 would still print one digit, which is why %02x or HexFormat is the full fix.

**Predict:** Predict both strings before revealing:
```
System.out.println(Integer.toHexString((byte) 0x0A) + " "
    + Integer.toHexString((byte) 0xAB));
```

*Answer:* Output: `a ffffffab`.

0x0A has its top bit clear, so it is a positive byte (10). Sign extension copies a 0, and the hex form is just `a`, one digit. 0xAB has its top bit set, so it is negative, and widening fills the high bits with ones. One loop produces both bugs, the missing leading zero and the eight-digit byte.

The same sign rule breaks stream copying. [InputStream.read()](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/io/InputStream.html#read%28%29) returns an `int`: "The value byte is returned as an int in the range 0 to 255. If no byte is available because the end of the stream has been reached, the value -1 is returned." The return type is `int` precisely so that all 256 byte values and the end marker fit. Store the result in a `byte` and the data byte 0xFF becomes -1, which is indistinguishable from end of stream: the copy stops early on the first 0xFF, which binary files and UTF-16 text contain all the time.

The other half of the stream contract is **short reads**. For `read(byte[] b, int off, int len)` the Javadoc says "An attempt is made to read as many as len bytes, but a smaller number may be read." Sockets, pipes and decompressing streams routinely return fewer bytes. `readNBytes(b, off, len)` (JDK 9) "blocks until len bytes of input data have been read, end of stream is detected, or an exception is thrown".

```
InputStream in = new ByteArrayInputStream(new byte[]{65, (byte) 0xFF, 66});
ByteArrayOutputStream out = new ByteArrayOutputStream();
byte c;
while ((c = (byte) in.read()) != -1) out.write(c);      // 0xFF looks like EOF
System.out.println("copied " + out.size() + " of 3 bytes");
// with int ci instead of byte c:                       copied 3 of 3 bytes

InputStream net = new SequenceInputStream(new ByteArrayInputStream(new byte[10]),
                                          new ByteArrayInputStream(new byte[6]));
byte[] header = new byte[16];
int n = net.read(header);                               // one read, assumed to fill
System.out.println("read() filled " + n + " of 16");
// a fresh stream with readNBytes(header, 0, 16):      readNBytes filled 16 of 16

// output (OpenJDK 27):
// copied 1 of 3 bytes
// read() filled 10 of 16
```
*SequenceInputStream stands in for a network stream: one read returns only what the first part has. A parser that assumes 16 bytes then reads 6 bytes of zeros.*

Binary search has a famous one. `int mid = (low + high) / 2;` is correct mathematically and wrong in `int`: when `low + high` exceeds $2^{31} - 1$ the sum wraps to a negative number, and `mid` becomes a negative index. Joshua Bloch described in a [2006 Google Research post](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) that the JDK's own `Arrays.binarySearch` contained this bug and that "It was reported to Sun recently when it broke someone's program, after lying in wait for nine years or so." It needs arrays (or index ranges) above about a billion elements, so ordinary tests never reach it.

The fixes are `low + (high - low) / 2`, which never exceeds `high`, or `(low + high) >>> 1`: the unsigned shift treats the wrapped sum as the unsigned 32-bit number it really is and halves it correctly.

```
int lo = 1_500_000_000, hi = 2_000_000_000;      // e.g. offsets in a large index
System.out.println((lo + hi) / 2);
System.out.println((lo + hi) >>> 1);
System.out.println(lo + (hi - lo) / 2);

// output (OpenJDK 27):
// -397483648
// 1750000000
// 1750000000
```

**Animation: Midpoint of lo and hi: true value vs (lo + hi) / 2 in int**
1. With lo fixed at 1.5 billion, the true midpoint rises smoothly as hi grows. Simplified: real int division truncates, which a smooth curve ignores.
2. Once lo + hi passes 2^31 (the dashed line), the int sum wraps by 2^32 and the computed midpoint jumps to a large negative number. At hi = 2 billion we got -397483648.
3. With a smaller lo the wrap starts later, which is why searches over small arrays never show it. The curves agree until the sum crosses 2^31.

Four more that generated code produces with confidence:

- **`Double.MIN_VALUE` is not the most negative double.** The [Double Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Double.html#MIN_VALUE) defines it as "the smallest positive nonzero value of type double". Seeding a maximum search with it returns 4.9E-324 for all-negative data. `Integer.MIN_VALUE`, by contrast, really is the most negative `int`, which is why the mistake looks natural. Use `Double.NEGATIVE_INFINITY` or the first element.
- **Integer division before widening.** `double avg = sum / count` divides two `int`s first, so 7 / 2 is 3, then widens 3 to 3.0. `done / total * 100` is 0 until `done == total`.
- **`Arrays.fill(grid, new int[n])`** stores one row object in every slot, so writing `grid[0][0]` changes every row.
- **`indexOf(x) > 0`** misses a match at index 0; the test should be `>= 0`, or `contains`. And a leading zero makes a literal octal: `010` is 8.

```
double best = Double.MIN_VALUE;
for (double t : new double[]{-5.0, -2.5, -9.0}) best = Math.max(best, t);
System.out.println("max temp = " + best);

int sum = 7, count = 2, done = 3, total = 8;
double avg = sum / count;
System.out.println("avg = " + avg + ", pct = " + (done / total * 100) + "%");
System.out.println("avg = " + (double) sum / count + ", pct = " + (done * 100 / total) + "%");

int[][] grid = new int[3][];
Arrays.fill(grid, new int[3]);
grid[0][0] = 7;
System.out.println(Arrays.deepToString(grid));
System.out.println("csv,header".indexOf("csv") > 0);
System.out.println(Arrays.toString(new int[]{010, 020, 100}));

// output (OpenJDK 27):
// max temp = 4.9E-324
// avg = 3.0, pct = 0%
// avg = 3.5, pct = 37%
// [[7, 0, 0], [7, 0, 0], [7, 0, 0]]
// false
// [8, 16, 100]
```
*Every line compiles without a warning under javac -Xlint:all. The fixed average casts one operand before dividing.*

> **warn:** Look for `toHexString(` on bytes, `(byte) in.read()`, an unchecked `read(buf)`, `(low + high) / 2`, `Double.MIN_VALUE` seeds and `int / int` into a `double`. [SpotBugs](https://spotbugs.readthedocs.io/en/latest/bugDescriptions.html) flags most: `INT_BAD_COMPARISON_WITH_SIGNED_BYTE`, `EOS_BAD_END_OF_STREAM_CHECK`, `RR_NOT_CHECKED`, `IM_AVERAGE_COMPUTATION_COULD_OVERFLOW`, `ICAST_IDIV_CAST_TO_DOUBLE`, `RV_CHECK_FOR_POSITIVE_INDEXOF`. Error Prone has `ComparisonOutOfRange`.

> **key:** Know the width and signedness of every value: `byte` is signed and sign-extends, `read()` returns an `int` so -1 can be told apart from 0xFF, a read may return fewer bytes than asked, and `int` sums wrap. When a test uses small arrays and ASCII data, these bugs are invisible.

**Quiz:** A generated binary search uses `int mid = (lo + hi) / 2;` over a sorted index of 1.5 billion entries. All tests use arrays of 1,000 elements. What happens in production?
A. Nothing: Java promotes the sum to long automatically when it overflows
B. Searches that reach the upper part of the index compute a negative mid and throw ArrayIndexOutOfBoundsException
C. The search returns the wrong element but never throws
D. It fails to compile, because the array is larger than Integer.MAX_VALUE

*Answer:* B. Searches that reach the upper part of the index compute a negative mid and throw ArrayIndexOutOfBoundsException. Once `lo + hi` exceeds 2^31 - 1, the `int` sum wraps negative (JLS integer operators do not signal overflow), so `mid` is negative and the array access throws. With 1,000 elements the sum never gets close. Use `lo + (hi - lo) / 2` or `(lo + hi) >>> 1`.

## Lesson 7: Floating point and BigDecimal: money, scale and rounding

Add ten cents ten times and compare with one: `double total = 0; for (...) total += 0.10;` ends at `0.9999999999999999`, and `total == 1.0` is false. As *Reviewing AI-generated code* showed, a `double` is an IEEE 754 *binary* number ([JLS, section 4.2.3](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html#jls-4.2.3)), 0.1 has no exact binary form, and each addition rounds.

The usual advice is "use `BigDecimal` for money". Generated code follows the advice and then trips over `BigDecimal`'s own rules, which are about **scale**.

```
System.out.println(new BigDecimal(0.1));
System.out.println(BigDecimal.valueOf(0.1) + " " + new BigDecimal("0.1"));

BigDecimal a = new BigDecimal("2.0"), b = new BigDecimal("2.00");
System.out.println(a.equals(b) + " " + a.compareTo(b) + " " + a.hashCode() + " " + b.hashCode());
System.out.println(a.stripTrailingZeros().equals(b.stripTrailingZeros()));

// output (OpenJDK 27):
// 0.1000000000000000055511151231257827021181583404541015625
// 0.1 0.1
// false 0 621 6202
// true
```
*new BigDecimal(0.1) faithfully copies the binary error. valueOf(0.1) goes through Double.toString and gives 0.1.*

A `BigDecimal` is an arbitrary-size integer called the **unscaled value** plus an `int` **scale**: the number is unscaled x $10^{-scale}$. So 2.0 is (20, scale 1) and 2.00 is (200, scale 2). The [BigDecimal.equals Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/math/BigDecimal.html#equals%28java.lang.Object%29) is explicit: "Unlike compareTo, this method considers two BigDecimal objects equal only if they are equal in value and scale. Therefore 2.0 is not equal to 2.00". `hashCode` follows `equals`, which is why the hashes differ (621 and 6202 above).

The `double` constructor is documented as surprising too: the [BigDecimal(double) Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/math/BigDecimal.html#%3Cinit%3E%28double%29) says "The results of this constructor can be somewhat unpredictable" and explains that `new BigDecimal(0.1)` is not exactly 0.1.

**Animation: BigDecimal is an unscaled integer plus a scale**
1. 2.0 is stored as 20 with scale 1; 2.00 as 200 with scale 2. Both mean the number two.
2. equals compares both fields: 20 vs 200 and 1 vs 2 differ, so equals is false and the hash codes differ. A HashSet keeps both.
3. compareTo compares numeric values only: 20 x 10^-1 = 200 x 10^-2. It returns 0, so a TreeSet keeps one.
4. stripTrailingZeros normalizes both to (2, scale 0). After that, equals agrees with compareTo.

**Predict:** `new BigDecimal("10.00").divide(new BigDecimal("3"))`: what happens?

*Answer:* It throws `ArithmeticException: Non-terminating decimal expansion; no exact representable decimal result.`

The one-argument [divide](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/math/BigDecimal.html#divide%28java.math.BigDecimal%29) promises an *exact* quotient, and throws if "the exact quotient cannot be represented (because it has a non-terminating decimal expansion)". 10/3 never terminates. Pass a scale and rounding mode, `divide(three, 2, RoundingMode.HALF_EVEN)` gives `3.33`, or a `MathContext`, `divide(three, MathContext.DECIMAL64)` gives `3.333333333333333`. The bug passes every test whose divisions happen to terminate (divide by 2, 4, 5, 10).

Rounding has its own traps. `RoundingMode.HALF_EVEN` (banker's rounding) sends ties to the even neighbor, `HALF_UP` sends them away from zero, and accounting rules usually say which one is required. `Math.round` is a third rule: its [Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Math.html#round%28double%29) says ties round "to positive infinity", so `Math.round(-2.5)` is -2. Casting a `double` to `int` or `long` is a fourth: the [JLS, section 5.1.3](https://docs.oracle.com/javase/specs/jls/se27/html/jls-5.html#jls-5.1.3) truncates toward zero, clamps values that are too large to `MAX_VALUE`, and turns NaN into 0, all without an exception.

```
System.out.println(new BigDecimal("2.345").setScale(2, RoundingMode.HALF_EVEN) + " "
    + new BigDecimal("2.355").setScale(2, RoundingMode.HALF_EVEN) + " "
    + new BigDecimal("2.345").setScale(2, RoundingMode.HALF_UP));
System.out.println(Math.round(2.5) + " " + Math.round(-2.5) + " " + Math.rint(2.5));

float f = 16_777_217;                  // 2^24 + 1
long big = 9_007_199_254_740_993L;     // 2^53 + 1
System.out.println((int) f + " " + (long) (double) big);
System.out.println((int) 3.9e10 + " " + (int) Double.NaN + " " + (long) -0.9);

// output (OpenJDK 27):
// 2.34 2.36 2.35
// 3 -2 2.0
// 16777216 9007199254740992
// 2147483647 0 0
```
*float has a 24-bit significand and double a 53-bit one, so the first integer they cannot hold exactly is 2^24 + 1 and 2^53 + 1. Large ids stored in a double lose their last digits.*

Turning numbers back into text has its own surprises. [BigDecimal.toString](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/math/BigDecimal.html#toString%28%29) uses "scientific notation if an exponent is needed", so `stripTrailingZeros()` on 100.00 prints `1E+2`. `toPlainString()` never uses an exponent. `Double.toString` switches to scientific notation for magnitudes of $10^7$ and above or below $10^{-3}$. Both end up in CSV files, JSON written by hand, payment-gateway fields and string comparisons in tests.

```
BigDecimal amount = new BigDecimal("100.00").stripTrailingZeros();
System.out.println(amount + " " + amount.toPlainString() + " " + new BigDecimal("0.00000010"));
System.out.println(10_000_000.0 + " " + 0.0001 + " " + 123456.0);

// output (OpenJDK 27):
// 1E+2 100 1.0E-7
// 1.0E7 1.0E-4 123456.0
```
*An amount field that a gateway expects as "100" receives "1E+2".*

> **key:** For money: build `BigDecimal` from strings or `valueOf`, never `new BigDecimal(double)`; compare amounts with `compareTo`, not `equals`; give every `divide` a scale and a `RoundingMode`; and decide the rounding rule on purpose. Or store integer minor units (cents) in a `long` and watch for overflow as in lesson 5.

**Quiz:** A test asserts `assertEquals(new BigDecimal("5"), invoice.total())` and the total is computed as `price.multiply(qty)` with `price = 2.50` and `qty = 2`. It fails. Why?
A. multiply rounded 5.00 to 4.99
B. The result is 5.00 with scale 2, and assertEquals uses equals, which compares scale
C. BigDecimal cannot represent 2.50 exactly
D. multiply returns a double

*Answer:* B. The result is 5.00 with scale 2, and assertEquals uses equals, which compares scale. The product's scale is the sum of the operands' scales (2 + 0), so the result is `5.00`. `assertEquals` calls `equals`, which compares value and scale, and `5` has scale 0. Use `compareTo(...) == 0` or normalize the scale before comparing.

## Lesson 8: Strings, locales and dates: output that depends on the machine

Today is 2026-12-31. Format it with the pattern `"YYYY-MM-dd"` and Java prints `2027-12-31`. The pattern looks like the ISO date every assistant has seen a thousand times, and for 51 weeks of the year it prints the right thing. In the [DateTimeFormatter pattern table](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/format/DateTimeFormatter.html#patterns), `Y` is **week-based-year**, `y` is year-of-era, `u` is year, `D` is day-of-year (not day of month) and `m` is minute (not month).

A **week-based year** numbers weeks, not days: the days of a week all belong to the year that owns that week. Which year owns the week that straddles New Year depends on the locale's rules for the first day of the week and the minimum days in the first week.

```
LocalDate d = LocalDate.of(2026, 12, 31);
System.out.println(d.format(DateTimeFormatter.ofPattern("YYYY-MM-dd")) + " "
    + d.format(DateTimeFormatter.ofPattern("yyyy-MM-dd")) + " "
    + d.format(DateTimeFormatter.ofPattern("uuuu-MM-DD")));
System.out.println(d.format(DateTimeFormatter.ofPattern("YYYY", Locale.US)) + " "
    + d.format(DateTimeFormatter.ofPattern("YYYY", Locale.UK)));
LocalDateTime t = LocalDateTime.of(2026, 2, 5, 9, 41);
System.out.println(t.format(DateTimeFormatter.ofPattern("yyyy-mm-dd")));

// output (OpenJDK 27, default locale en_US):
// 2027-12-31 2026-12-31 2026-12-365
// 2027 2026
// 2026-41-05
```
*Three pattern-letter bugs. yyyy-mm-dd prints the minute (41) where the month should be.*

**Animation: The week around New Year 2027, three ways**
1. Seven days from Sunday 27 December 2026 to Saturday 2 January 2027. yyyy simply follows the calendar.
2. In the US locale, weeks start on Sunday and the week containing 1 January is week 1. That whole week belongs to 2027, including five December days.
3. In the UK locale (ISO-like: weeks start Monday, week 1 needs 4 days), this week is the last week of 2026, so 1 and 2 January print 2026.
4. Same code, same date, different year depending on the server locale. Every value was printed by Java, not computed by hand.

Locale changes strings too. The [String.toLowerCase() Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html#toLowerCase%28%29) gives the exact example: `"TITLE".toLowerCase()` in a Turkish locale returns "tıtle" with a dotless i (U+0131), and it recommends `toLowerCase(Locale.ROOT)` for "locale insensitive strings" such as "programming language identifiers, protocol keys, and HTML tags". `String.format` is locale-sensitive as well, so a decimal comma can end up in a CSV file or a JSON number.

```
Locale.setDefault(Locale.forLanguageTag("tr-TR"));
String header = "title";
System.out.println(header.toUpperCase() + " " + header.toUpperCase().equals("TITLE")
    + " " + header.toUpperCase(Locale.ROOT).equals("TITLE"));
System.out.println("TITLE".toLowerCase().equals("title") + " " + "TITLE".equalsIgnoreCase("title"));
System.out.println(String.format("%.2f", 1234.5));

// output (OpenJDK 27):
// TİTLE false true
// false true
// 1234,50
```
*A header or enum lookup normalized with toUpperCase() fails for users on a Turkish-locale machine.*

Regular-expression APIs hide in ordinary-looking methods. [String.split](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html#split%28java.lang.String%29) takes a regex, and its Javadoc says "Trailing empty strings are therefore not included in the resulting array". [replaceAll](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html#replaceAll%28java.lang.String,java.lang.String%29) treats `$` in the *replacement* as a group reference and a backslash as an escape character, so user text containing `$1` breaks it. `String.replace` is the literal version.

```
System.out.println(Arrays.toString("a,b,,c,,".split(",")));
System.out.println(Arrays.toString("a,b,,c,,".split(",", -1)));
System.out.println("1.2.3".split(".").length + " " + "1.2.3".split("\\.").length);
System.out.println(Arrays.toString("a|b".split("|")));
String user = "Ana $1";
try { System.out.println("Hello NAME".replaceAll("NAME", user)); }
catch (RuntimeException e) { System.out.println(e); }
System.out.println("Hello NAME".replace("NAME", user));

// output (OpenJDK 27):
// [a, b, , c]
// [a, b, , c, , ]
// 0 3
// [a, |, b]
// java.lang.IndexOutOfBoundsException: No group 1
// Hello Ana $1
```
*A CSV row with empty trailing columns loses them; "." matches every character; "|" is an empty alternation that splits between characters.*

Two more facts that depend on the machine or the version:

- **Default charset.** Up to JDK 17, `getBytes()`, `new String(bytes)` and `FileReader` without a charset used the platform encoding. [JEP 400](https://openjdk.org/jeps/400), delivered in JDK 18, made UTF-8 the default. With `-Dfile.encoding=COMPAT` the old behavior returns: on our machine with `LANG=C`, `"café".getBytes().length` printed 4 (US-ASCII, the é replaced) instead of 5. Pass a `Charset` explicitly anyway.
- **length() counts UTF-16 code units.** A flag emoji built from two regional indicators has `length()` 4 and 2 code points. For what that means for truncation and validation, see *Encodings, parsers and Unicode attacks*.

Four smaller text traps, all from input that looks ordinary:

- [String.trim](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html#trim%28%29) removes only characters "less than or equal to 'U+0020'", and `strip()` uses `Character.isWhitespace`, which excludes the non-breaking space U+00A0. Text pasted from a web page keeps its NBSP through both.
- `Integer.parseInt` and `Character.isDigit` accept digits from other scripts, such as Arabic-Indic digits, while the regex `\d` means "[0-9] if UNICODE_CHARACTER_CLASS is not set" ([Pattern Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/regex/Pattern.html)). A validator and a parser can disagree about the same string.
- `String.matches` must match the *whole* string; `Matcher.find` searches inside it.
- In `MessageFormat` a single quote starts a quoted section, so "Don't retry {0}" loses both the apostrophe and the placeholder, and numbers get the locale's grouping separators.

Time zones and date arithmetic are lesson 9.

```
String cell = "\u00A0" + "42" + "\u00A0";       // copied from a web page
System.out.println("[" + cell.trim() + "] [" + cell.strip() + "] " + cell.strip().length());
String zip = "\u0663\u0664";                    // Arabic-Indic digits 3 and 4
System.out.println(zip.matches("\\d+") + " " + Character.isDigit(zip.charAt(0)) + " " + Integer.parseInt(zip));
System.out.println("order-123".matches("\\d+") + " " + Pattern.compile("\\d+").matcher("order-123").find());
System.out.println(MessageFormat.format("Don't retry {0}", "job-7"));
System.out.println(MessageFormat.format("Don''t retry {0}", "job-7"));
System.out.println(MessageFormat.format("/orders/{0}", 1234567));

// output (OpenJDK 27, default locale en_US):
// [ 42 ] [ 42 ] 4
// false true 34
// false true
// Dont retry {0}
// Don't retry job-7
// /orders/1,234,567
```
*The NBSP survives trim and strip (length 4). The digits fail `\d+` yet parse as 34. The URL path gets a thousands separator.*

> **warn:** Search a diff for `YYYY`, `DD`, lowercase `mm` in date patterns, `toUpperCase()` or `toLowerCase()` without a `Locale`, `String.format` feeding machine-readable output, `split` or `replaceAll` with an argument that is not meant as a regex, and `getBytes()` or `new String(bytes)` without a charset.

**Quiz:** A generated log-rotation job names files with `DateTimeFormatter.ofPattern("YYYY-MM-dd")`. It has run correctly since March. When does it first misbehave on a US-locale server?
A. Never: Y and y are synonyms in DateTimeFormatter
B. On 29 February, because Y ignores leap days
C. In the last days of December, when it writes next year's file name
D. At midnight UTC on every Sunday

*Answer:* C. In the last days of December, when it writes next year's file name. `Y` is the week-based year. In the US locale the week containing 1 January belongs to the new year, so the last few December days print next year's number (2027-12-31 on 31 December 2026). The file names jump a year ahead and sort out of order.

## Lesson 9: Time zones, DST and clocks: java.time used wrongly

A scheduler reads its zone from a config file and builds it with `TimeZone.getTimeZone(zoneName)`. Someone writes "America/San_Francisco", which sounds right but is not a zone in the tz database (the city used for US Pacific time is Los Angeles). There is no exception. The [TimeZone.getTimeZone Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/TimeZone.html#getTimeZone%28java.lang.String%29) says it returns "the specified TimeZone, or the GMT zone if the given ID cannot be understood", so every job now runs eight hours early (seven in summer), and only in production, where the config differs.

Lesson 8 covered date *formatting*. This lesson is about *time arithmetic*: zones, daylight saving time (DST), parsing that silently corrects invalid dates, and clocks.

```
TimeZone tz = TimeZone.getTimeZone("America/San_Francisco");
System.out.println(tz.getID() + " offset=" + tz.getRawOffset());
try { ZoneId.of("America/San_Francisco"); }
catch (DateTimeException e) { System.out.println(e); }
System.out.println(ZoneId.of("America/Los_Angeles"));

// output (OpenJDK 27):
// GMT offset=0
// java.time.zone.ZoneRulesException: Unknown time-zone ID: America/San_Francisco
// America/Los_Angeles
```
*The legacy API falls back to GMT silently. ZoneId.of from java.time throws, which is the behavior you want for configuration.*

Three-letter IDs are a related trap. The TimeZone Javadoc says IDs such as "PST" are supported only for compatibility and "their use is deprecated because the same abbreviation is often used for multiple time zones (for example, "CST" could be U.S. "Central Standard Time" and "China Standard Time")". Use region IDs such as `America/Chicago`.

To reason about the rest you need the three main java.time types:

- An **Instant** is a point on the timeline, counted from 1970-01-01T00:00Z. It has no zone and no calendar.
- A **LocalDateTime** is a wall-clock reading ("2026-03-08 02:30") with no zone. It does not identify an instant until you say where.
- A **ZonedDateTime** is a wall-clock reading plus a zone's rules, which give the **offset** from UTC at that moment. In New York the offset is -05:00 in winter and -04:00 in summer. The change in March skips an hour of wall-clock time (a **gap**) and the change in November repeats one (an **overlap**).

**Animation: New York wall clock vs UTC on 2026-03-08 (spring forward)**
1. Before 07:00 UTC, New York is at -05:00, so local time is UTC minus 5 hours: 06:00 UTC is 01:00 local.
2. At 07:00 UTC the offset becomes -04:00 and the local clock jumps from 02:00 straight to 03:00. No instant has a local time between 02:00 and 03:00: that hour is the gap.
3. Asking for 02:30 local is asking for a time that never happens. ZonedDateTime shifts it forward by the length of the gap, to 03:30 EDT, without an exception.

```
ZoneId ny = ZoneId.of("America/New_York");
ZonedDateTime sat = ZonedDateTime.of(2026, 3, 7, 12, 0, 0, 0, ny);
System.out.println(sat.plusDays(1));
System.out.println(sat.plusHours(24));
System.out.println(sat.plus(Duration.ofDays(1)));
System.out.println(LocalDateTime.of(2026, 3, 8, 2, 30).atZone(ny));
ZonedDateTime fall = LocalDateTime.of(2026, 11, 1, 1, 30).atZone(ny);
System.out.println(fall + " later=" + fall.withLaterOffsetAtOverlap());

// output (OpenJDK 27):
// 2026-03-08T12:00-04:00[America/New_York]
// 2026-03-08T13:00-04:00[America/New_York]
// 2026-03-08T13:00-04:00[America/New_York]
// 2026-03-08T03:30-04:00[America/New_York]
// 2026-11-01T01:30-04:00[America/New_York] later=2026-11-01T01:30-05:00[America/New_York]
```
*"One day later" gives two different answers across the March change. 02:30 in the gap becomes 03:30; 01:30 in the overlap is ambiguous and takes the earlier offset.*

`plusDays(1)` adds a calendar day: same wall-clock time tomorrow, whatever the offset does. `plusHours(24)` and `plus(Duration.ofDays(1))` add exactly 86,400 seconds of elapsed time, which lands at 13:00 on a 23-hour day. The [ZonedDateTime Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/ZonedDateTime.html) gives the gap and overlap rules: in a gap "the resulting zoned date-time will have a local date-time shifted forwards by the length of the Gap", and in an overlap the previous offset is retained unless you ask for `withLaterOffsetAtOverlap()`.

Neither result is wrong in general. The review question is which one the code *meant*: a **Period** (years, months, days) is calendar time, a **Duration** (seconds and nanoseconds) is elapsed time. Billing cycles, "every day at 09:00" schedules and SLA windows each need a specific one, and generated code picks whichever it saw first.

**Predict:** Using the `sat` value above (Saturday 2026-03-07 12:00 in New York), predict:
```
Duration.between(sat, sat.plusDays(1)).toHours()
```

*Answer:* It prints `23`.

Noon Saturday to noon Sunday is one calendar day, but the clocks skipped an hour overnight, so only 23 hours of elapsed time passed. Code that computes "hours per day" as 24, or that splits a day into 24 hourly buckets by wall-clock hour, is off by one hour twice a year in zones with DST.

Parsing has a quieter problem. A formatter built with `DateTimeFormatter.ofPattern` uses the **SMART** resolver style, and the [ResolverStyle Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/format/ResolverStyle.html) says smart mode resolves a day-of-month "converting any value beyond the last valid day-of-month to be the last valid day-of-month". So a validator that parses user input with `ofPattern("yyyy-MM-dd")` accepts 2023-02-31 as February 28.

The obvious fix, `.withResolverStyle(ResolverStyle.STRICT)`, then rejects *valid* dates, because `yyyy` is year-of-era and a strict resolver also wants the era. Use `uuuu` (proleptic year) with STRICT. The predefined `DateTimeFormatter.ISO_LOCAL_DATE`, used by `LocalDate.parse(text)`, is already strict.

```
System.out.println(LocalDate.parse("2023-02-31", DateTimeFormatter.ofPattern("yyyy-MM-dd")));
try { LocalDate.parse("2023-02-28",
          DateTimeFormatter.ofPattern("yyyy-MM-dd").withResolverStyle(ResolverStyle.STRICT)); }
catch (DateTimeParseException e) { System.out.println(e.getMessage()); }
DateTimeFormatter strict = DateTimeFormatter.ofPattern("uuuu-MM-dd")
                                            .withResolverStyle(ResolverStyle.STRICT);
System.out.println(LocalDate.parse("2023-02-28", strict));
try { LocalDate.parse("2023-02-31", strict); }
catch (DateTimeParseException e) { System.out.println(e.getMessage()); }

// output (OpenJDK 27; the field order inside {} varies by run):
// 2023-02-28
// Text '2023-02-28' could not be parsed: Unable to obtain LocalDate from TemporalAccessor:
//   {YearOfEra=2023, MonthOfYear=2, DayOfMonth=28},ISO of type java.time.format.Parsed
// 2023-02-28
// Text '2023-02-31' could not be parsed: Invalid date 'FEBRUARY 31'
```
*February 31 is silently corrected under SMART; STRICT with yyyy fails even for February 28; STRICT with uuuu behaves like a validator.*

The rest are about units and clocks:

- **Month arithmetic clamps.** `2024-01-31.plusMonths(1)` is 2024-02-29, and adding another month gives 03-29, while `plusMonths(2)` gives 03-31. Month steps do not compose.
- **Truncating getters.** `Duration.ofMinutes(90).toHours()` is 1, and `Period.ofMonths(1).getDays()` is 0, not 30.

Clocks and units have their own rules:

- **Elapsed time needs `System.nanoTime`.** The [System Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/System.html#nanoTime%28%29) says it "can only be used to measure elapsed time and is not related to any other notion of system or wall-clock time", and tells you to compare `System.nanoTime() - startTime >= timeoutNanos` rather than `System.nanoTime() >= startTime + timeoutNanos` "because of the possibility of numerical overflow". `currentTimeMillis` follows the OS clock, which can be stepped.
- **Epoch units.** Passing milliseconds to `Instant.ofEpochSecond` lands in the year 55840.
- **The default zone.** `LocalDate.now()` uses the JVM's default zone, which on a server is whatever the host or container is configured with. Inject a [Clock](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/Clock.html), whose stated purpose is "to allow alternate clocks to be plugged in".
- **Legacy `java.util.Date`.** `new Date(2026, 1, 15)` counts years from 1900 and months from 0.

```
LocalDate jan31 = LocalDate.of(2024, 1, 31);
System.out.println(jan31.plusMonths(1) + " " + jan31.plusMonths(1).plusMonths(1) + " " + jan31.plusMonths(2));
System.out.println(Period.ofMonths(1).getDays() + " " + Duration.ofMinutes(90).toHours());
long millis = 1_700_000_000_000L;
System.out.println(Instant.ofEpochSecond(millis) + " vs " + Instant.ofEpochMilli(millis));
Clock fixed = Clock.fixed(Instant.parse("2026-12-31T23:30:00Z"), ZoneOffset.UTC);
System.out.println(LocalDate.now(fixed) + " in UTC, "
    + LocalDate.now(fixed.withZone(ZoneId.of("Asia/Tokyo"))) + " in Tokyo");
System.out.println(new SimpleDateFormat("yyyy-MM-dd").format(new Date(2026, 1, 15)));

// output (OpenJDK 27):
// 2024-02-29 2024-03-29 2024-03-31
// 0 1
// +55840-11-08T22:13:20Z vs 2023-11-14T22:13:20Z
// 2026-12-31 in UTC, 2027-01-01 in Tokyo
// 3926-02-15
```
*The same instant is a different "today" in two zones; a fixed Clock makes that testable. The deprecated Date constructor gives the year 3926.*

> **warn:** Look for `TimeZone.getTimeZone` on config strings, three-letter zone IDs, `LocalDateTime` for events, `Duration` where a calendar day was meant (or the reverse), `ofPattern` as a validator, `now()` without a `Clock`, `currentTimeMillis` for timeouts and epoch numbers without units. Error Prone has `InvalidTimeZoneID`, `JavaTimeDefaultTimeZone`, `JavaUtilDate` and `DurationGetTemporalUnit`. Run tests with `-Duser.timezone=America/New_York` and dates on both DST changes.

> **key:** Store instants as `Instant` (or UTC), convert to a zone only to show or schedule; build zones with `ZoneId.of` so typos fail; decide for every addition whether it is calendar time (`Period`, `plusDays`) or elapsed time (`Duration`); parse with `uuuu` and STRICT; and measure time with `nanoTime` and an injected `Clock`.

**Quiz:** A daily report job stores its last run as a `ZonedDateTime` in America/New_York and schedules the next run with `last.plus(Duration.ofDays(1))`. It ran at 12:00 on Saturday 2026-03-07. When does it run on the following days?
A. At 12:00 every day, because ZonedDateTime keeps the wall-clock time
B. At 11:00 from Sunday on, because the clocks went forward
C. It throws DateTimeException on Sunday, because of the DST gap
D. At 13:00 from Sunday on, until the November change moves it back

*Answer:* D. At 13:00 from Sunday on, until the November change moves it back. `Duration.ofDays(1)` is exactly 24 hours of elapsed time. Sunday 2026-03-08 has only 23 hours, so Saturday 12:00 EST plus 24 hours is Sunday 13:00 EDT, as in the run above, and every later run keeps that wall-clock time. `last.plusDays(1)` keeps 12:00.

## Lesson 10: Collections: views, immutable lists and fail-fast iterators

Removing items while looping is the collections bug everyone has heard of: `for (String u : users) if (cond) users.remove(u);` throws `ConcurrentModificationException`. Fewer people know that it sometimes *does not* throw, and silently skips an element instead. To see why, look at how `ArrayList`'s iterator is built.

The enhanced `for` loop calls `iterator()`, then `hasNext()` and `next()` until `hasNext()` is false. In the [ArrayList source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/ArrayList.java), `hasNext()` is just `return cursor != size;`. `next()` first checks `modCount != expectedModCount`, where `modCount` counts structural changes to the list and `expectedModCount` is the iterator's copy from when it was created.

```
List<String> users = new ArrayList<>(List.of("ana", "bo", "cy", "di"));
try { for (String u : users) if (u.equals("bo")) users.remove(u); }   // throws
catch (ConcurrentModificationException e) { System.out.println("first loop: " + e); }

List<String> users2 = new ArrayList<>(List.of("ana", "bo", "cy", "di"));
for (String u : users2) if (u.equals("cy")) users2.remove(u);   // no exception
System.out.println(users2);

List<String> users3 = new ArrayList<>(List.of("ana", "bo", "cy", "cy"));
for (String u : users3) if (u.equals("cy")) users3.remove(u);
System.out.println(users3);

// output (OpenJDK 27):
// first loop: java.util.ConcurrentModificationException
// [ana, bo, di]
// [ana, bo, cy]
```
*Removing the second-to-last element ends the loop early: di is never visited, and in users3 the second "cy" survives a loop meant to remove all of them.*

**Animation: ArrayList iterator: cursor, size and modCount**
1. Loop removing "cy". Two next() calls have returned ana and bo; cursor is 2. modCount and expectedModCount are both 0.
2. next() checks modCount == expectedModCount, returns "cy" and moves cursor to 3. The body calls users.remove("cy").
3. remove shifts "di" left into index 2, size becomes 3 and modCount becomes 1. The iterator is now out of date.
4. hasNext() returns cursor != size, and 3 != 3 is false. The loop ends before next() can check modCount: no exception, and "di" is never visited.
5. Removing "bo" instead leaves cursor 2 and size 3, so hasNext() is true and the next next() sees modCount 1 vs 0: ConcurrentModificationException.

The ArrayList Javadoc warns about exactly this: fail-fast iterators "throw ConcurrentModificationException on a best-effort basis. Therefore, it would be wrong to write a program that depended on this exception for its correctness: the fail-fast behavior of iterators should be used only to detect bugs." The fixes are `users.removeIf(u -> ...)`, an explicit `Iterator` with `it.remove()`, or building a new list.

The exception name misleads: it has nothing to do with threads here. One thread modified the list through a path the iterator did not know about.

The second family is **views**: objects that look like independent lists but share storage with something else.

- [Arrays.asList](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Arrays.html#asList%28T...%29) returns "a fixed-size list backed by the specified array": `set` writes through to the array and `add` throws `UnsupportedOperationException`. Given an `int[]`, it returns a `List<int[]>` of size 1, because generics cannot hold primitives.
- `Collections.unmodifiableList` returns "an unmodifiable view": you cannot change it, but changes to the original show through. `List.copyOf` makes a real copy.
- `subList` is a view of a range; a structural change to the parent invalidates it.
- [Unmodifiable lists](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/List.html#unmodifiable) from `List.of`, `List.copyOf` and `Stream.toList()` (JDK 16) reject mutation, and `List.of` and `List.copyOf` also "disallow null elements".

```
String[] arr = {"x", "y"};
List<String> view = Arrays.asList(arr);
view.set(0, "changed");
System.out.println(arr[0]);                            // changed
view.add("z");                                         // UnsupportedOperationException
int[] nums = {3, 1, 2};
System.out.println(Arrays.asList(nums).size());        // 1
List.of("a", "b").contains(null);                      // NullPointerException
new ArrayList<>(List.of("a", "b")).contains(null);     // ok: false
Map.of("k", 1, "k", 2);                                // IllegalArgumentException

List<String> src = new ArrayList<>(List.of("a"));
List<String> ro = Collections.unmodifiableList(src);
List<String> copy = List.copyOf(src);
src.add("b");
System.out.println(ro + " " + copy);                   // [a, b] [a]

List<Integer> all = new ArrayList<>(List.of(1, 2, 3, 4, 5));
List<Integer> page = all.subList(0, 2);
all.add(6);
System.out.println(page);                              // ConcurrentModificationException
```
*Each comment is the real result on OpenJDK 27 (the throwing lines were run one at a time inside try blocks).*

> **warn:** `List.of(...).contains(null)` throws: `Collection.contains` documents `NullPointerException` as optional "if the specified element is null and this collection does not permit null elements". So a "cleanup" from `new ArrayList<>(...)` to `List.of(...)` can start throwing on lookups and on every later `add`. Also, `Map.of` and `Set.of` iteration order "is unspecified and is subject to change": it differed between runs of one program on OpenJDK 27.

Swapping map implementations changes null rules. [ConcurrentHashMap](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) "does not allow null to be used as a key or value", unlike `HashMap`, so replacing one with the other (a common generated fix for lesson 13's races) can start throwing `NullPointerException` on data that worked before. The [Map Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Map.html) also gives null a meaning in the compute methods: "If the mapping function returns null, no mapping is recorded" for `computeIfAbsent`, and for `merge` "If the remapping function returns null, the mapping is removed".

Also: `new HashMap<>(n)` sets a *capacity*, not a size; `HashMap.newHashMap(n)` (JDK 19) "Creates a new, empty HashMap suitable for the expected number of mappings". In a `WeakHashMap`, values must not "strongly refer to their own keys", or entries are never collected. `HashMap` iteration order changed between JDK versions (lesson 20).

```
Map<String, String> owners = new HashMap<>();
owners.put("k", null);
try { new ConcurrentHashMap<>(owners); } catch (NullPointerException e) { System.out.println("CHM copy: NPE"); }
Map<String, Integer> cache = new HashMap<>();
cache.computeIfAbsent("x", k -> null);
Map<String, Integer> stock = new HashMap<>(Map.of("apple", 1));
stock.merge("apple", -1, (a, b) -> a + b == 0 ? null : a + b);
System.out.println(cache.containsKey("x") + " " + stock);

// output (OpenJDK 27):
// CHM copy: NPE
// false {}
```
*The HashMap with a null value cannot be copied into a ConcurrentHashMap. A null from the function means "no entry", for both compute and merge.*

**Quiz:** A method returns `Collections.unmodifiableList(this.items)` so callers "cannot change our state". What can still go wrong?
A. Nothing: the returned list is a frozen snapshot
B. Callers can cast it back to ArrayList and add to it
C. Callers see later changes the class makes to items, and iterating it while the class modifies items can throw ConcurrentModificationException
D. It throws on get() if items contains null

*Answer:* C. Callers see later changes the class makes to items, and iterating it while the class modifies items can throw ConcurrentModificationException. `unmodifiableList` wraps the same backing list. Callers cannot modify it, but it is not a snapshot: they observe every later change, and an iteration that overlaps a modification fails fast (or silently misbehaves). Return `List.copyOf(items)` for a snapshot. The wrapper class is not an `ArrayList`, so the cast fails.

## Lesson 11: Generics are erased: unchecked casts and heap pollution

Generic type arguments such as the `String` in `List<String>` exist for the compiler only. The [JLS, section 4.6](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html#jls-4.6) defines **type erasure**, the mapping from generic types to plain ones that the compiled code uses: `List<String>` and `List<Integer>` both erase to `List`, and a type variable `T` erases to its bound, usually `Object`. At run time a list does not know what it was declared to hold: `new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()` is true.

To keep programs type safe anyway, javac inserts a cast (the `checkcast` instruction) where a value leaves generic code and is used as a specific type. That design has a consequence reviewers must know: a wrong value can enter a collection without any error, and the exception appears later, somewhere else.

```
@SuppressWarnings("unchecked")
static <T> T fromCache(Map<String, Object> cache, String key) {
    return (T) cache.get(key);                  // unchecked: no check happens here
}

Map<String, Object> cache = new HashMap<>();
cache.put("ids", List.of(1, 2, 3));
List<String> names = fromCache(cache, "ids");   // no exception here
System.out.println("got " + names.size() + " names");
String first = names.get(0);                    // the hidden cast is here

// output (OpenJDK 27):
// got 3 names
// class java.lang.Integer cannot be cast to class java.lang.String (java.lang.Integer
// and java.lang.String are in module java.base of loader 'bootstrap')
```
*A typed cache helper of the kind assistants write. The @SuppressWarnings hides the one warning that would have pointed at it.*

**Animation: Where an erased cast is actually checked**
1. A List<Integer> goes into a Map<String, Object>. Nothing about its element type is stored with it.
2. Inside fromCache, (T) is an unchecked cast. T erases to Object, so the bytecode contains no check at all.
3. At the call site javac inserts checkcast List, which only checks the erased type. The List<Integer> passes, now typed as List<String>.
4. size() needs no cast, so it works. The polluted list can travel far through the program like this.
5. Only where an element is used as a String does javac insert checkcast String. The exception points here, far from the bug in fromCache.

The JLS has a name for the state in the middle: **heap pollution**, when "a variable of a parameterized type will refer to an object that is not of that parameterized type" ([JLS, section 4.12.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html#jls-4.12.2)). It also says how it starts: heap pollution "can only occur if the program performed some operation involving a raw type that would give rise to a compile-time unchecked warning" (or an unchecked cast like ours). So unchecked warnings are the signal, and `@SuppressWarnings("unchecked")` on a method is a line to read carefully.

A **raw type** is a generic type used without type arguments, like plain `List`. The [JLS, section 4.8](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html#jls-4.8) says raw types are "allowed only as a concession to compatibility of legacy code" and their use in new code "is strongly discouraged".

```
static void addLegacy(List raw) { raw.add(42); }  // raw type

List<String> tags = new ArrayList<>();
addLegacy(tags);
System.out.println(tags);

$ javac -Xlint:all Erasure.java
Erasure.java:8: warning: [rawtypes] found raw type: List
    static void addLegacy(List raw) { raw.add(42); }  // raw type
                          ^
Erasure.java:8: warning: [unchecked] unchecked call to add(E) as a member of the raw type List
    static void addLegacy(List raw) { raw.add(42); }  // raw type
                                             ^
// program output (OpenJDK 27):
// [42]
```
*A List<String> now holds an Integer. Printing works (println takes Object); the first String-typed read will throw. (javac's 'where E is a type-variable' note lines are omitted.)*

Arrays behave the opposite way, which is why generic code and arrays mix badly. Arrays are **covariant** (a `String[]` is an `Object[]`) and carry their element type at run time, so a wrong store fails immediately with `ArrayStoreException` ([JLS, section 10.5](https://docs.oracle.com/javase/specs/jls/se27/html/jls-10.html#jls-10.5)): `Object[] objs = new String[2]; objs[0] = 1;` throws `java.lang.ArrayStoreException: java.lang.Integer`. Generics are **invariant** (`List<String>` is not a `List<Object>`) and check at compile time, so once an unchecked operation slips past the compiler nothing checks at run time.

Erasure also explains things generated code sometimes tries and cannot do: `new T()`, `T.class`, `x instanceof List<String>` on an `Object` (javac 27: "Object cannot be safely cast to List<String>"), or two overloads `g(List<String>)` and `g(List<Integer>)` (javac 27: "name clash: g(List<Integer>) and g(List<String>) have the same erasure"). The usual workaround is to pass a `Class<T>` token and call `type.cast(value)`, which checks for real.

> **key:** Treat every unchecked or rawtypes warning, and every `@SuppressWarnings("unchecked")`, as a claim that needs proof. Erased casts check only the erased type, so the `ClassCastException` shows up at a later read, often in code that is not part of the diff. Compile reviewed code with `-Xlint:all` (or at least `-Xlint:unchecked,rawtypes`).

**Quiz:** `static <T> List<T> parse(String json, Class<T> type)` is implemented as `return (List<T>) mapper.readValue(json, List.class);` and called with `User.class`. The JSON library returns maps for objects. Where does the program fail?
A. Inside parse, at the cast to List<T>
B. At compile time, because List.class is a raw type
C. Nowhere: the Class<T> argument makes the cast checked
D. At the first place a caller uses an element as a User, with ClassCastException

*Answer:* D. At the first place a caller uses an element as a User, with ClassCastException. The cast to `List<T>` is unchecked: it only verifies `List`. The type token is never used, so the list of maps flows out as `List<User>`, and the exception appears wherever an element is first treated as a `User`. javac warns about the unchecked cast unless the warning is suppressed.

## Lesson 12: The Java memory model: visibility needs happens-before

A background worker loops until another thread clears a flag. The code is four lines long, has no data structure to corrupt, and an assistant will write it without a second thought. In our runs on OpenJDK 27 the worker never stopped.

```
public class StopFlag {
    static boolean running = true;          // not volatile

    public static void main(String[] args) throws Exception {
        Thread worker = new Thread(() -> {
            long spins = 0;
            while (running) { spins++; }     // the JIT may read running once
            System.out.println("worker stopped after " + spins + " spins");
        });
        worker.setDaemon(true);
        worker.start();
        Thread.sleep(500);
        running = false;
        System.out.println("main set running = false");
        worker.join(2000);
        System.out.println(worker.isAlive() ? "worker still running after 2 s" : "worker exited");
    }
}

// output (OpenJDK 27):
// main set running = false
// worker still running after 2 s

// output with -Xint (interpreter only, no JIT):
// main set running = false
// worker stopped after 76526599 spins
// worker exited
```
*The same program stops when only the interpreter runs it, and never stops once the JIT compiles the loop.*

Nothing here is a JVM bug. The [JLS, chapter 17.4](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html#jls-17.4) (the **Java memory model**) says which writes a read is allowed to see. Within one thread, actions happen in program order. Between threads, a read is only guaranteed to see a write if the write **happens-before** the read, a partial order built from synchronization. Two accesses to the same variable, at least one a write, that are not ordered by happens-before form a **data race** ([section 17.4.5](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html#jls-17.4.5)).

Our worker races with `main` on `running`. With no happens-before edge, the JIT compiler (see *Interpreters and JIT compilers: bytecode, inline caches, tiers, deopt*) may treat `running` as unchanged by the loop, read it once and spin forever. The JLS gives this exact example in [section 17.3](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html#jls-17.3): for a non-volatile `this.done`, "The compiler is free to read the field this.done just once, and reuse the cached value in each execution of the loop." It adds that "neither Thread.sleep nor Thread.yield have any synchronization semantics", so a sleep in the loop is not a fix.

**Animation: The stop flag with and without volatile**
1. The worker loop is hot, so the JIT compiles it. Since nothing orders the field with another thread, it may load running once, before the loop.
2. main writes false. The write reaches memory, but the compiled loop never loads the field again, so it never sees it.
3. With volatile, every read of running is a synchronization action. The JIT must load it on each iteration.
4. The volatile write by main happens-before every later volatile read of running, so the next load sees false and the loop exits.

The JLS lists the edges you can rely on ([section 17.4.5](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html#jls-17.4.5)):

- "An unlock on a monitor happens-before every subsequent lock on that monitor" (`synchronized` blocks on the same object).
- "A write to a volatile field happens-before every subsequent read of that field."
- "A call to `start()` on a thread happens-before any actions in the started thread."
- "All actions in a thread happen-before any other thread successfully returns from a `join()` on that thread."
- Happens-before is transitive, and the [java.util.concurrent package](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/package-summary.html#MemoryVisibility) adds more, such as: putting an object into a concurrent collection happens-before taking it out in another thread.

Declaring `running` as `volatile` fixes the program: it printed "worker stopped after ... spins" and "worker exited". So does an `AtomicBoolean` or reading and writing the flag inside `synchronized`.

**Publication** is the second visibility bug: handing a newly built object to another thread through a plain field. Without a happens-before edge, the other thread may see the reference before it sees the constructor's writes. The [JLS, section 17.5](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html#jls-17.5) makes one exception: a thread that sees a reference to an object after its constructor finished "is guaranteed to see the correctly initialized values for that object's final fields". Its example `FinalFieldExample` shows a reader that is guaranteed to see 3 in the final field `x` but "could see 0" in the non-final field `y`. Immutable objects with `final` fields are safe to share even through a race; objects with plain fields are not.

The double-checked locking pattern for lazy singletons is the famous case. Its history and the orderings involved are covered in *Memory ordering (acquire/release, seq_cst) and the C++/Rust model*; in Java the fix is a `volatile` field, or a holder class whose static initializer does the work.

> **warn:** A niche permission that is still in the spec: the [JLS, section 17.7](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html#jls-17.7) treats a write to a non-volatile `long` or `double` as "two separate writes: one to each 32-bit half", so a racing reader may see half of one value and half of another. Writes to references and to volatile `long` and `double` "are always atomic". 64-bit HotSpot does not split these writes in practice, but the language does not promise it.

> **tip:** `volatile` applies to the field, not to what it points to. A `volatile int[] counts` makes the *reference* volatile; writes to `counts[i]` get no happens-before edge. Use `AtomicIntegerArray` or `AtomicReferenceArray`. SpotBugs reports `VO_VOLATILE_REFERENCE_TO_ARRAY`; lesson 14 covers it with the other locking mistakes.

> **key:** If two threads touch a variable and one of them writes, find the happens-before edge: `volatile`, a lock, an atomic, a concurrent collection, `start` or `join`. If you cannot name it, the code has a data race, and the JIT is allowed to make the race visible long after the tests pass.

**Quiz:** A reviewer suggests fixing the stop flag by adding `Thread.sleep(10)` inside the loop. Is that correct?
A. No: the JLS says sleep has no synchronization semantics, so the compiler may still read the field once
B. Yes: sleep flushes the thread's cache, so the next read sees the write
C. Yes, but only on x86, where caches are coherent
D. No: sleep inside a loop throws IllegalMonitorStateException

*Answer:* A. No: the JLS says sleep has no synchronization semantics, so the compiler may still read the field once. JLS 17.3 states that neither `Thread.sleep` nor `Thread.yield` has synchronization semantics, and uses a sleep loop over a non-volatile flag as its example of a loop that may never terminate. Cache coherence does not help when the value never leaves a register. Use `volatile` or an `AtomicBoolean`.

## Lesson 13: Atomicity: lost updates and thread-safe classes used unsafely

Visibility is half the story. Even when every write is visible, a *sequence* of operations can interleave with another thread's. `count++` looks like one operation but is three: read `count`, add one, write it back. Two threads can both read 7 and both write 8. Making the field `volatile` makes each read and write visible; it does not make the three steps one.

```
static int plain = 0;
static volatile int vol = 0;
static final AtomicInteger atomic = new AtomicInteger();
static final LongAdder adder = new LongAdder();

Runnable work = () -> {
    for (int i = 0; i < 1_000_000; i++) {
        plain++; vol++; atomic.incrementAndGet(); adder.increment();
    }
};
Thread a = new Thread(work), b = new Thread(work);
a.start(); b.start(); a.join(); b.join();
System.out.println("plain=" + plain + " volatile=" + vol
    + " atomic=" + atomic.get() + " adder=" + adder.sum());

// output, three runs (OpenJDK 27):
// plain=1809166 volatile=1748634 atomic=2000000 adder=2000000
// plain=1705808 volatile=1691070 atomic=2000000 adder=2000000
// plain=1872025 volatile=1796454 atomic=2000000 adder=2000000
```
*Two million increments; the plain and volatile counters lose between 6.4% and 15.4% of them, a different amount on every run.*

`AtomicInteger.incrementAndGet` is a single atomic read-modify-write, and `LongAdder` spreads contention over several cells and sums them on read (both are explained in *Atomics and compare-and-swap (CAS)*). Either one is correct here.

The same bug hides inside "thread-safe" classes. Each single-key method of `ConcurrentHashMap` (`get`, `put`, `merge`) is atomic, but two calls in a row are not (and the Javadoc warns that bulk methods such as `putAll` and `clear` are not atomic either). A **check-then-act** sequence (read, decide, write) leaves a gap in which another thread can change the map.

```
ConcurrentHashMap<String, Integer> hits = new ConcurrentHashMap<>();
ConcurrentHashMap<String, Integer> hits2 = new ConcurrentHashMap<>();
// two threads, each runs 100,000 times:
Integer old = hits.get("/home");
hits.put("/home", old == null ? 1 : old + 1);   // each call is atomic, the pair is not
hits2.merge("/home", 1, Integer::sum);           // one atomic read-modify-write

// output (OpenJDK 27):
// get+put=132867 merge=200000
```
*Replacing HashMap with ConcurrentHashMap is a common generated "fix" for a race. It removes crashes and keeps the lost updates.*

**Animation: Two threads, one get-then-put, one lost update**
1. The map holds 7. Thread 1 calls get and receives 7.
2. Before thread 1 writes, thread 2 also calls get and receives 7. Each get was atomic and correct.
3. Both compute 8 and put it. The map ends at 8 after two increments: one update is lost.
4. merge does the read, the function and the write as one atomic step per key, so the second thread starts from 8 and writes 9.

`ConcurrentHashMap` offers atomic compound operations for this: `merge`, `compute`, `computeIfAbsent`, `putIfAbsent` and `replace(key, old, new)`. Its [Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) also warns that `size`, `isEmpty` and `containsValue` "are typically useful only when a map is not undergoing concurrent updates in other threads".

The compound methods have their own rule. For [computeIfAbsent](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html#computeIfAbsent%28K,java.util.function.Function%29) the Javadoc says "The mapping function must not modify this map during computation" and documents `IllegalStateException` "if the computation detectably attempts a recursive update". A memoized recursive function, a favorite generated snippet, does exactly that:

```
static long fib(Map<Integer, Long> memo, int n) {
    if (n < 2) return n;
    return memo.computeIfAbsent(n, k -> fib(memo, k - 1) + fib(memo, k - 2));
}

try { fib(new ConcurrentHashMap<>(), 30); }
catch (IllegalStateException e) { System.out.println("ConcurrentHashMap: " + e); }
try { fib(new HashMap<>(), 30); }
catch (ConcurrentModificationException e) { System.out.println("HashMap: " + e); }

// output (OpenJDK 27):
// ConcurrentHashMap: java.lang.IllegalStateException: Recursive update
// HashMap: java.util.ConcurrentModificationException
```
*HashMap.computeIfAbsent detects the same misuse "on a best-effort basis" (its Javadoc) and throws ConcurrentModificationException in a single thread.*

Classes that are not thread-safe at all still get shared. `SimpleDateFormat` keeps parse state in fields; its [Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/text/SimpleDateFormat.html) says "Date formats are not synchronized" and suggests `DateTimeFormatter`, which "is immutable and thread-safe". A `static final SimpleDateFormat` shared by two threads, each round-tripping one date 20,000 times, gave in one run: "exceptions: 33, distinct wrong results: 635", for example "2026-01-15 became 0000-01-00". The output is different on every run, which is the point: such bugs look like flaky data, not like a crash.

`Collections.synchronizedList` makes each call atomic, but its Javadoc says "It is imperative that the user manually synchronize on the returned list when traversing it", because iteration is many calls.

> **warn:** Look for these sequences on shared state: `get` then `put`, `containsKey` then `put`, `if (x == null) x = new ...`, `size()` used for a decision, and iteration over a synchronized wrapper without a `synchronized` block. A thread-safe class makes each call safe; it says nothing about the sequence.

**Quiz:** `if (!sessions.containsKey(id)) sessions.put(id, new Session(id));` runs in many request threads, where `sessions` is a `ConcurrentHashMap`. What is the best fix?
A. Make the sessions field volatile
B. Replace it with sessions.computeIfAbsent(id, Session::new)
C. Wrap the map with Collections.synchronizedMap
D. No fix is needed: ConcurrentHashMap methods are atomic

*Answer:* B. Replace it with sessions.computeIfAbsent(id, Session::new). The two calls are separately atomic, so two threads can both see the key missing and both create a session, and the later `put` overwrites the first. `computeIfAbsent` performs the check and the insert atomically and calls the function at most once per absent key. `volatile` only affects the reference to the map.

## Lesson 14: Locks and deadlocks: lock order, shared monitors and waiting correctly

Here is the transfer method an assistant writes when asked to make account transfers thread-safe. It locks both accounts, so no update can be lost, and a single-threaded test passes instantly. Under load, with one thread paying x to y while another pays y to x, both threads stop forever. The program does not crash, use CPU or log anything.

Lesson 13 was about updates that are lost because nothing is locked. This lesson is about what goes wrong once code starts locking: deadlocks, locks that are shared by accident, locks that are never released, and waiting without a loop.

```
static void transfer(Account from, Account to, long amount) {
    synchronized (from) {
        synchronized (to) {
            from.balance -= amount;
            to.balance += amount;
        }
    }
}
// thread "pay-x-to-y": 1,000,000 x transfer(x, y, 1)
// thread "pay-y-to-x": 1,000,000 x transfer(y, x, 1)

// output (OpenJDK 27):
// after 4 s: t1 alive=true t2 alive=true

$ jcmd <pid> Thread.print        (abridged)
Found one Java-level deadlock:
=============================
"pay-x-to-y":
  waiting to lock monitor 0x00000009f1c348c0 (object 0x0000007001b6ae98, a Bank$Account),
  which is held by "pay-y-to-x"
"pay-y-to-x":
  waiting to lock monitor 0x00000009f1c347e0 (object 0x0000007001b6ae80, a Bank$Account),
  which is held by "pay-x-to-y"
Found 1 deadlock.
```
*The JVM detects the cycle when you ask for a thread dump (jcmd or jstack), but it cannot break it: a thread blocked on synchronized cannot time out or be interrupted.*

A **deadlock** needs a cycle of waiting: thread 1 holds lock A and waits for B, while thread 2 holds B and waits for A. `transfer(x, y)` locks x then y; `transfer(y, x)` locks y then x. As long as the two calls never overlap at the wrong instant, everything works, which is why tests with one thread, or with transfers in one direction, never see it.

The standard fix is a **global lock order**: every thread acquires locks in the same order, for example by account id, so a cycle cannot form ([CERT LCK07-J](https://wiki.sei.cmu.edu/confluence/display/java/LCK07-J.+Avoid+deadlock+by+requesting+and+releasing+locks+in+the+same+order)). The alternative is `ReentrantLock.tryLock` with a timeout, which lets a thread back off and retry instead of waiting forever.

**Animation: Two transfers in opposite directions form a wait cycle**
1. Each thread enters its outer synchronized block: pay-x-to-y locks x, pay-y-to-x locks y. So far nothing is wrong.
2. Each now needs the lock the other holds. The waits-for arrows close a cycle, and neither thread can proceed. synchronized has no timeout, so this lasts until the JVM exits.
3. Fix: always lock the lower id first. Both threads now start with x, so whoever gets x also gets y; the other simply waits for x. No cycle can form.

```
static void transfer(Account from, Account to, long amount) {
    Account first = from.id < to.id ? from : to;     // one global order: lower id first
    Account second = first == from ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.balance -= amount;
            to.balance += amount;
        }
    }
}

// output (OpenJDK 27, same two threads):
// done in 271 ms, balances 1000000 1000000
```
*The ordered version finishes, and the balances are back where they started because the two directions cancel.*

The second family is locking on an object that other code also locks. `synchronized` locks the *object*, not the variable, so two "private" lock fields that refer to the same object are one lock. Boxed values are shared through the cache from lesson 1 (`Integer` 0 is one object JVM-wide), and string literals are interned, so `private final String LOCK = "lock"` in two unrelated classes is the same monitor. At best that is contention; with nested locking it is a deadlock between libraries that never call each other.

[JEP 390](https://openjdk.org/jeps/390) (JDK 16) designated `Integer`, `Boolean` and the other wrappers as **value-based classes**, whose instances should not be used for identity, and added compile-time and run-time warnings "to inform programmers that their synchronization operations will not work in a future release". On JDK 27 javac prints the warning by default.

```
static class Inventory {
    private final Integer lock = 0;              // looks private
    private int stock;
    void add(int n) { synchronized (lock) { stock += n; } }
}
static class Metrics {
    private final Integer guard = 0;             // "another" private lock
}
System.out.println("same object: " + (new Inventory().lock == new Metrics().guard));
Object a = "lock", b = "lock";
System.out.println("two String literal locks are one object: " + (a == b));

$ javac Locks.java
Locks.java:8: warning: [identity] attempt to synchronize on an instance of a value-based class
        void add(int n) { synchronized (lock) { stock += n; } }
                          ^
// output (OpenJDK 27):
// same object: true
// two String literal locks are one object: true
```
*On JDK 27 the lint category is called identity; javac --help-lint lists the old name, synchronization, as a deprecated alias.*

**Quiz:** Two unrelated libraries each guard their internal cache with `private static final String LOCK = "lock";` and `synchronized (LOCK)`. What can happen in an application that uses both?
A. Nothing: each class has its own private field, so each has its own lock
B. A compile error, because two classes cannot share a String constant
C. Their critical sections exclude each other, and if one library holds LOCK while waiting for something the other library needs, the two can deadlock
D. The JVM detects the shared monitor and silently creates two separate locks

*Answer:* C. Their critical sections exclude each other, and if one library holds LOCK while waiting for something the other library needs, the two can deadlock. String literals are interned (JLS 3.10.5), so both fields refer to one String object and both libraries synchronize on the same monitor. They serialize each other for no reason, and nested locking across them can deadlock. Use a dedicated `private final Object lock = new Object()`. SpotBugs reports this as `DL_SYNCHRONIZATION_ON_SHARED_CONSTANT`.

Explicit locks and waiting have their own rules:

- **Release in `finally`, right after locking.** The [Lock Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/locks/Lock.html) gives the idiom `l.lock(); try { ... } finally { l.unlock(); }`. A `lock()` inside the `try`, or code between `lock()` and `try`, can leave the lock held forever after an exception.
- **`wait` belongs in a loop.** The [Object Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Object.html#wait%28long,int%29) says "A thread can wake up without being notified, interrupted, or timing out, a so-called spurious wakeup", and that applications must guard against it by testing the condition and waiting again. `if (!ready) wait();` is a bug; `while (!ready) wait();` is the pattern. Better still, use a `BlockingQueue` or `CountDownLatch`.

Three more rules from the same family:

- **No upgrades.** The [ReentrantReadWriteLock Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html): "upgrading from a read lock to the write lock is not possible". A thread that holds the read lock and calls `writeLock().lock()` waits for itself.
- **`volatile int[]` makes only the reference volatile**, not the elements. Use `AtomicIntegerArray`.
- **`thread.run()` runs the task on the calling thread.** Only `start()` creates a thread.

**Predict:** What does this print?
```
Semaphore slots = new Semaphore(2);
Thread.currentThread().interrupt();   // cancelled request
try { slots.acquire(); remoteCall(); }
catch (InterruptedException e) {}
finally { slots.release(); }
System.out.println(slots.availablePermits());
```

*Answer:* It printed `3`.

`acquire()` threw `InterruptedException` without taking a permit, but the `finally` released one anyway. The [Semaphore Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/Semaphore.html) says "There is no requirement that a thread that releases a permit must have acquired that permit". Every cancelled request now raises the limit by one. Acquire *before* the `try`, so the `finally` only runs once the permit is held.

```
ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
rw.readLock().lock();
boolean upgraded = rw.writeLock().tryLock(1, TimeUnit.SECONDS);   // lock() would hang
System.out.println("write lock while holding read lock: " + upgraded);
rw.readLock().unlock();

Thread t = new Thread(() -> System.out.println("task runs on "
    + Thread.currentThread().getName()), "worker-1");
t.run();                                                           // meant start()

// output (OpenJDK 27):
// write lock while holding read lock: false
// task runs on main
```
*With lock() instead of tryLock, the first part never returns. The second part shows run() executing the task on main, so nothing runs in parallel.*

> **warn:** Check nested locks for one order, `synchronized` on anything but a dedicated `final Object`, `lock()` without an immediate `try`, `wait` outside `while`, and `release()` without a held permit. [SpotBugs](https://spotbugs.readthedocs.io/en/latest/bugDescriptions.html): `DL_SYNCHRONIZATION_ON_BOXED_PRIMITIVE`, `DL_SYNCHRONIZATION_ON_SHARED_CONSTANT`, `UL_UNRELEASED_LOCK`, `WA_NOT_IN_LOOP`, `RU_INVOKE_RUN`. Error Prone: `LockNotBeforeTry`, `WaitNotInLoop`. `jcmd <pid> Thread.print` names deadlocks.

> **key:** Lock objects you own (`private final Object lock = new Object()`), acquire multiple locks in one global order, release explicit locks in `finally`, wait in a loop, and prefer `java.util.concurrent` tools to `wait`/`notify`. A deadlock is silent: no exception, no CPU, just a request that never returns.

## Lesson 15: Executors, futures and virtual threads: where failures go

Generated concurrent code often submits work and never looks at the result. In Java that means never looking at the *failure* either. An exception thrown inside a task submitted with `ExecutorService.submit` is captured in the returned `Future` and rethrown, wrapped in `ExecutionException`, only when someone calls `get()`. If nobody does, nothing is printed.

`execute(Runnable)` behaves differently: the exception escapes to the worker thread, and the default uncaught exception handler prints it. The two methods look interchangeable, and they are not.

```
ExecutorService pool = Executors.newFixedThreadPool(2);
Future<?> f = pool.submit(() -> { throw new IllegalStateException("job failed"); });
Thread.sleep(200);
System.out.println("submitted job done=" + f.isDone() + ", nothing printed so far");
try { f.get(); } catch (ExecutionException e) { System.out.println("get(): " + e.getCause()); }

CompletableFuture<Integer> cf = CompletableFuture.supplyAsync(() -> 1 / 0, pool)
    .thenApply(x -> x + 1);
Thread.sleep(200);
System.out.println("cf done=" + cf.isDone() + " exceptionally=" + cf.isCompletedExceptionally());

// output (OpenJDK 27):
// submitted job done=true, nothing printed so far
// get(): java.lang.IllegalStateException: job failed
// cf done=true exceptionally=true

pool.execute(() -> { throw new IllegalStateException("job failed"); });
// output (run alone as Exec.java, stack trace abridged):
// Exception in thread "pool-1-thread-1" java.lang.IllegalStateException: job failed
//     at Exec.lambda$main$0(Exec.java:5)
//     at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1090)
```
*The CompletableFuture chain failed with ArithmeticException and the thenApply stage was skipped; without join(), get() or an exceptionally/handle stage, nobody hears about it.*

**Animation: Where a task exception ends up**
1. A task throws. Where the exception goes depends only on how the task was handed to the pool.
2. With submit, the pool catches the exception and stores it in the Future as the task's outcome.
3. If some caller calls get(), the exception comes back wrapped in ExecutionException. If no one does, it is gone.
4. With execute, the exception kills that worker thread (the pool replaces it) and the thread's uncaught exception handler prints it. Loud, but nothing in the code reacts to it.

Interrupts are the other channel that gets dropped. `Thread.interrupt()` is Java's cooperative cancellation request. The [Thread.interrupt Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Thread.html#interrupt%28%29) says that if the thread is blocked in `wait`, `join` or `sleep`, "its interrupted status will be cleared and it will receive an InterruptedException". So a `catch (InterruptedException e) {}` erases the only record that someone asked the thread to stop. Lesson 17 shows the code; the rule is to rethrow, or call `Thread.currentThread().interrupt()` to restore the status.

**Virtual threads** ([JEP 444](https://openjdk.org/jeps/444), final in JDK 21) change two pieces of advice that generated code often copies from older material:

- Pooling. JEP 444 says virtual threads "are cheap and plentiful, and thus should never be pooled: A new virtual thread should be created for every application task." Use `Executors.newVirtualThreadPerTaskExecutor()`, and limit concurrency to a resource with a `Semaphore`, not with a small pool.
- Pinning. In JDK 21 to 23, a virtual thread that blocked inside `synchronized` stayed **pinned** to its carrier (platform) thread, and the advice was to switch to `ReentrantLock`. [JEP 491](https://openjdk.org/jeps/491), delivered in JDK 24, removed that case, eliminating "nearly all cases of virtual threads being pinned". Pinning still happens when native code calls back into Java code that blocks, and when a virtual thread blocks while loading a class or inside a class initializer.

> **tip:** Lesson 16 continues with the production side of executors: periodic tasks that stop after one exception, pools whose queue keeps them at core size, `CompletableFuture`'s shared default pool, `CompletionException` wrapping, and `ThreadLocal` values leaking between pooled tasks. Lesson 14 covers deadlocks and lock misuse.

> **warn:** For every `submit`, `supplyAsync` or `runAsync` in a diff, find who observes the failure: a `get()` or `join()`, an `exceptionally` or `handle` stage, or a deliberate log. For every `catch (InterruptedException e)`, check that it rethrows or restores the interrupt. For virtual threads, check the JDK version before accepting pinning workarounds, and reject pools of virtual threads.

**Quiz:** A nightly job does `pool.submit(() -> exportAll())` and returns. `exportAll` starts throwing `IOException` wrapped in `UncheckedIOException` after a disk fills up. What do the logs show?
A. A stack trace from the default uncaught exception handler
B. The JVM exits with a non-zero status
C. A RejectedExecutionException the next time the job runs
D. Nothing: the exception is stored in a Future that nobody reads

*Answer:* D. Nothing: the exception is stored in a Future that nobody reads. `submit` wraps the task so that any exception becomes the `Future`'s outcome. Only `get()` rethrows it. Since the code drops the `Future`, the failure is invisible. With `execute` the uncaught handler would at least print it; better, observe the result and alert on failure.

## Lesson 16: Thread pools in production: silent stops, stuck queues, leaked context

A service keeps a configuration cache fresh with a scheduled task that runs every minute. One day the config service times out once. The refresher throws, and from that moment on it never runs again. Nothing is logged, the process looks healthy, and the cache quietly goes stale for weeks.

Lesson 15 showed that `submit` stores a task's exception in a `Future`. This lesson follows the same idea into the rest of `java.util.concurrent`: periodic tasks, pool sizing, `CompletableFuture` defaults, and per-thread state that outlives a task.

```
static final AtomicInteger runs = new AtomicInteger();
static void refreshCache() {
    if (runs.incrementAndGet() == 3) throw new IllegalStateException("config service timed out");
}

ScheduledExecutorService ses = Executors.newSingleThreadScheduledExecutor();
ScheduledFuture<?> f = ses.scheduleAtFixedRate(() -> refreshCache(), 0, 50, TimeUnit.MILLISECONDS);
Thread.sleep(1000);                       // room for 20 runs
System.out.println("runs=" + runs.get() + " done=" + f.isDone());
try { f.get(); } catch (ExecutionException e) { System.out.println("get(): " + e.getCause()); }

// output (OpenJDK 27):
// runs=3 done=true
// get(): java.lang.IllegalStateException: config service timed out
```
*Twenty runs were due; three happened. The only trace of the failure is inside a future that, in real code, nobody calls get() on.*

This is documented. The [ScheduledExecutorService Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ScheduledExecutorService.html) lists the ways a periodic task ends, and one is: "An execution of the task throws an exception. In this case calling get on the returned future will throw ExecutionException, holding the exception as its cause." It adds: "Subsequent executions are suppressed." The fix is a `try/catch` around the whole body that logs and continues ([CERT TPS03-J](https://wiki.sei.cmu.edu/confluence/display/java/TPS03-J.+Ensure+that+tasks+executing+in+a+thread+pool+do+not+fail+silently)).

The older `java.util.Timer` fails differently: an uncaught exception kills its single thread, and the [Timer Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Timer.html) says that after the thread terminates unexpectedly "any further attempt to schedule a task on the timer will result in an IllegalStateException".

```
Timer timer = new Timer();
timer.schedule(new TimerTask() {
    public void run() { throw new IllegalStateException("task bug"); }
}, 0);
Thread.sleep(200);
try { timer.schedule(new TimerTask() { public void run() {} }, 0); }
catch (IllegalStateException e) { System.out.println("next schedule: " + e); }

// output (OpenJDK 27):
// Exception in thread "Timer-0" java.lang.IllegalStateException: task bug
//     at Refresh$1.run(Refresh.java:19)
// next schedule: java.lang.IllegalStateException: Timer already cancelled.
```

Pool sizing is the second trap. `new ThreadPoolExecutor(core, max, keepAlive, unit, queue)` looks like "start with core threads and grow to max under load". The real rule for a new task, from the [ThreadPoolExecutor Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html), is: if fewer than `corePoolSize` threads run, start a thread; otherwise *queue* the task; only if the queue refuses it, start a thread up to `maximumPoolSize`; otherwise reject it.

With an unbounded queue the queue never refuses. The Javadoc says it plainly: "Thus, no more than corePoolSize threads will ever be created. (And the value of the maximumPoolSize therefore doesn't have any effect.)" `Executors.newFixedThreadPool` uses such a queue, so under overload the backlog grows until memory runs out; `newCachedThreadPool` has the opposite problem, no limit on threads.

**Animation: What ThreadPoolExecutor does with a new task**
1. The first tasks each start a core thread, until corePoolSize threads exist.
2. After that, a new task goes to the queue, even if maximumPoolSize is much larger. The pool only grows when the queue says no.
3. A LinkedBlockingQueue without a capacity always accepts, so the lower branch is unreachable: the pool stays at core size and the queue grows without bound.
4. With a bounded queue, a full queue sends tasks to the lower branch: extra threads up to the maximum, then the rejection handler. Overload becomes visible instead of growing memory.

```
for (BlockingQueue<Runnable> q : List.<BlockingQueue<Runnable>>of(
        new LinkedBlockingQueue<>(), new ArrayBlockingQueue<>(10))) {
    ThreadPoolExecutor pool = new ThreadPoolExecutor(2, 50, 60, TimeUnit.SECONDS, q);
    int rejected = 0;
    for (int i = 0; i < 100; i++) {                       // 100 tasks of 200 ms each
        try { pool.execute(() -> sleep(200)); }
        catch (RejectedExecutionException e) { rejected++; }
    }
    System.out.printf("%s: threads=%d queued=%d rejected=%d%n",
        q.getClass().getSimpleName(), pool.getPoolSize(), q.size(), rejected);
    pool.shutdownNow();
}

// output (OpenJDK 27):
// LinkedBlockingQueue: threads=2 queued=98 rejected=0
// ArrayBlockingQueue: threads=50 queued=10 rejected=40
```
*The same core and maximum sizes give 2 threads with one queue and 50 with the other. Neither is right by default; the choice of queue is the sizing decision.*

**Quiz:** A generated service creates `new ThreadPoolExecutor(4, 64, 30, SECONDS, new LinkedBlockingQueue<>())` "so it can scale to 64 threads". Traffic spikes to ten times normal. How many threads run the tasks?
A. 64, because the pool grows to its maximum under load
B. Somewhere between 4 and 64, depending on how long tasks take
C. It throws RejectedExecutionException once 64 tasks are queued
D. 4: the unbounded queue accepts every task, so the pool never grows past core size

*Answer:* D. 4: the unbounded queue accepts every task, so the pool never grows past core size. Extra threads are only created when the queue rejects a task, and an unbounded `LinkedBlockingQueue` never does. The Javadoc states that no more than `corePoolSize` threads will ever be created. The spike becomes a growing queue and growing latency. Use a bounded queue and a deliberate rejection policy.

`CompletableFuture` has its own defaults. The [CompletableFuture Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletableFuture.html) says "All async methods without an explicit Executor argument ... are performed using the ForkJoinPool.commonPool()". That pool is shared by the whole JVM, including parallel streams, and is sized from the CPU count: on our run limited to 2 processors its parallelism was 1. (Up to JDK 24 the Javadoc made an exception: with a parallelism below 2, each async task got a new thread instead.) The [ForkJoinPool Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ForkJoinPool.html) warns that its compensation for blocked threads is not guaranteed "in the face of blocked I/O or other unmanaged synchronization". So `supplyAsync(() -> httpCall())` without an executor lets a few slow calls stall every other user of the pool.

Two more surprises sit in the same class:

- Dependent stages see a wrapper. The [CompletionStage Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletionStage.html) says that when a stage fails, dependent stages "complete exceptionally as well, with a CompletionException holding the exception as its cause". An `instanceof` check in `exceptionally` on the original type then fails.
- `cancel(true)` does not stop the work: for `mayInterruptIfRunning` the Javadoc says "this value has no effect in this implementation because interrupts are not used to control processing."

```
String name = CompletableFuture.supplyAsync(() -> load(7))       // throws NotFoundException
    .thenApply(String::toUpperCase)
    .exceptionally(ex -> ex instanceof NotFoundException ? "guest" : "ERROR " + ex)
    .join();
System.out.println(name);
// fixed: Throwable cause = ex instanceof CompletionException ce ? ce.getCause() : ex;

CompletableFuture<Void> slow = CompletableFuture.runAsync(() -> {
    started.countDown();
    try { Thread.sleep(300); System.out.println("slow task finished anyway"); }
    catch (InterruptedException e) { System.out.println("slow task interrupted"); }
});
started.await();
System.out.println("cancel(true) returned " + slow.cancel(true));

// output (OpenJDK 27):
// ERROR java.util.concurrent.CompletionException: Cf$NotFoundException: user 7
// cancel(true) returned true
// slow task finished anyway
```
*The fallback never triggers because ex is a CompletionException; with the unwrapping line it returned guest. cancel reports success while the task runs to the end.*

The last trap is per-thread state. A **ThreadLocal** gives each thread its own copy of a variable, and web code uses it for "the current user" or a request id (SLF4J's MDC works the same way). Pool threads live much longer than one task. [JEP 506](https://openjdk.org/jeps/506), which made **scoped values** final in JDK 25, states the risk directly: "if a thread pool is used, the value of a thread-local variable set in one task could, if not properly cleared, accidentally leak into an unrelated task, potentially leading to dangerous security vulnerabilities."

The fix is `try { CURRENT.set(u); ... } finally { CURRENT.remove(); }`. On JDK 25 and later, `ScopedValue.where(KEY, value).run(task)` binds a value only for the duration of the call. Also shut executors down; since JDK 19 `ExecutorService` is `AutoCloseable`, and [close()](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ExecutorService.html#close%28%29) "waits until all tasks have completed execution and the executor has terminated".

```
static final ThreadLocal<String> CURRENT_USER = new ThreadLocal<>();

static void handle(String user, ExecutorService pool) throws Exception {
    pool.submit(() -> {
        if (user != null) CURRENT_USER.set(user);       // set for authenticated requests only
        System.out.println("request by " + user + " sees CURRENT_USER=" + CURRENT_USER.get());
    }).get();                                           // no CURRENT_USER.remove()
}
try (ExecutorService pool = Executors.newFixedThreadPool(1)) {
    handle("alice", pool);
    handle(null, pool);                                 // anonymous request, same pooled thread
}
ScopedValue<String> USER = ScopedValue.newInstance();
ScopedValue.where(USER, "alice").run(() -> System.out.println("inside: " + USER.get()));
System.out.println("outside: bound=" + USER.isBound());

// output (OpenJDK 27):
// request by alice sees CURRENT_USER=alice
// request by null sees CURRENT_USER=alice
// inside: alice
// outside: bound=false
```
*The anonymous request runs as alice. A scoped value is unbound again as soon as run() returns.*

> **warn:** For every `scheduleAtFixedRate`, `scheduleWithFixedDelay` or `TimerTask`, check that the body catches and logs everything. For every `ThreadPoolExecutor`, read the queue: unbounded means max is ignored. For every `supplyAsync`/`runAsync` without an executor, ask whether it blocks. Check `exceptionally` for `instanceof` without unwrapping, `ThreadLocal.set` or `MDC.put` without `remove` in `finally`, and executors never shut down. Error Prone: `FutureReturnValueIgnored`.

> **key:** Every task needs an owner for its failure, every pool needs a bounded queue and a rejection policy chosen on purpose, blocking work needs its own executor (virtual threads for I/O), and per-thread state must be cleared in `finally` or replaced with a `ScopedValue`.

## Lesson 17: Exceptions and resources: finally, suppression and interrupts

A `finally` block runs whether the `try` block completes normally or throws. That makes it a tempting place for cleanup, and a dangerous place for a `return`. Predict what `save()` returns below before reading on.

```
static int save() {
    try {
        throw new IllegalStateException("disk full");
    } finally {
        return -1;                         // discards the exception
    }
}
static int counter() {
    int x = 1;
    try { return x; }                      // value 1 is saved here
    finally { x = 99; }
}
System.out.println(save() + " " + counter());

// output (OpenJDK 27):
// -1 1

$ javac -Xlint:finally Exc.java
Exc.java:11: warning: [finally] finally clause cannot complete normally
        }
        ^
1 warning
```
*The disk-full exception vanishes. javac warns only with -Xlint:finally or -Xlint:all.*

The [JLS, section 14.20.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-14.html#jls-14.20.2) specifies it: if the `try` block throws a value V and "the finally block completes abruptly for reason S, then the try statement completes abruptly for reason S (and the throw of value V is discarded and forgotten)". A `return`, `break`, `continue` or a new `throw` in `finally` is an abrupt completion. In `counter()` the return value 1 was already computed when `finally` ran, so changing `x` afterwards changes nothing.

**try-with-resources** exists to get cleanup right. Resources declared in `try (...)` are closed automatically, and the [JLS, section 14.20.3](https://docs.oracle.com/javase/specs/jls/se27/html/jls-14.html#jls-14.20.3) says "Resources are closed in the reverse order from that in which they were initialized". If the body throws and `close()` also throws, the body's exception wins and the close exception is attached to it as a **suppressed** exception instead of replacing it.

**Animation: try-with-resources: close order and suppressed exceptions**
1. Resources open left to right: a, then b.
2. The body throws IOException. This is the primary exception.
3. Resources close in reverse order. b.close() throws too; that exception is added to the primary as suppressed, not thrown instead of it.
4. a.close() also throws and is also suppressed. The catch block receives the original IOException with both close failures attached.

That trace is the real output of the program on OpenJDK 27. Compare a hand-written `finally { a.close(); }`: if `close` throws there, it replaces the body's exception, which is the one you needed. The [AutoCloseable Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/AutoCloseable.html) adds a rule for implementers: `close` should not throw `InterruptedException`, because it would be suppressed and the interrupt lost.

Resources also hide in APIs that do not look like resources. The stream returned by [Files.lines](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/nio/file/Files.html#lines%28java.nio.file.Path%29) "contains a reference to an open file", which is closed only by closing the stream, and the Javadoc says the method "must be used within a try-with-resources statement or similar control structure". `Files.list` and `Files.walk` hold open directories the same way. A generated `Files.lines(path).count()` leaves the file open until the garbage collector happens to clean up.

```
static void waitForJob(Object lock) {
    try {
        synchronized (lock) { lock.wait(10_000); }
    } catch (InterruptedException e) {
        // swallowed: the interrupt status is now cleared
    }
}

Thread t = new Thread(() -> {
    waitForJob(new Object());
    System.out.println("after swallow, interrupted = " + Thread.currentThread().isInterrupted());
});
t.start(); t.interrupt(); t.join();

// output (OpenJDK 27):
// after swallow, interrupted = false
```
*The thread was asked to stop, and after this method returns nothing remembers it. Shutdown hangs or a pool cannot cancel its tasks.*

Errors also disappear in logging and in ignored return values:

- SLF4J uses `{}` placeholders and `String.format` uses `%s`; mixing them prints the placeholder literally. The [SLF4J FAQ](https://www.slf4j.org/faq.html) says that if the last argument "is an exception, then it will be interpreted as an exception instead of an additional unused object parameter", so pass the exception itself, last. Logging `e.getMessage()` drops the stack trace, and `throw new RuntimeException(e.getMessage())` drops the cause; use `new RuntimeException("context", e)`.
- Methods on immutable types return a new value: `s.trim();` and `total.add(x);` on their own do nothing.
- Old file APIs report failure as a boolean. [File.renameTo](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/io/File.html#renameTo%28java.io.File%29) says "The return value should always be checked", and `delete` and `mkdirs` also return false instead of throwing. `java.nio.file.Files` methods throw an exception that says why.

```
log.info("user %s logged in", user);                        // printf-style in SLF4J
System.out.println(String.format("user {} logged in", user)); // SLF4J-style in format
try { Integer.parseInt("12x"); }
catch (NumberFormatException e) {
    log.error("parse failed: {}", e.getMessage());             // stack trace lost
    log.error("parse failed for {}", "12x", e);                // exception last: stack kept
}
String name = "  report.csv ";
name.trim();                                                   // result discarded
BigDecimal total = new BigDecimal("10.00");
total.add(new BigDecimal("5.00"));                             // result discarded
System.out.println("[" + name + "] " + total);
System.out.println("delete returned " + new File("missing-dir/report.csv").delete());

// output (SLF4J 2.0.13 with Logback 1.4.14, OpenJDK 27; stack trace abridged):
// 05:51:42.810 [main] INFO orders -- user %s logged in
// user {} logged in
// 05:51:42.812 [main] ERROR orders -- parse failed: For input string: "12x"
// 05:51:42.812 [main] ERROR orders -- parse failed for 12x
// java.lang.NumberFormatException: For input string: "12x"
//     at java.base/java.lang.Integer.parseInt(Integer.java:529)
// [  report.csv ] 10.00
// delete returned false
```
*Only the second error line carries a stack trace. The discarded results leave name and total unchanged, and delete fails without saying why.*

Two blocking defaults cause hangs rather than lost errors. The [Process Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Process.html) warns that "failure to promptly write the input stream or read the output stream of the process may cause the process to block, or even deadlock"; redirect output with `ProcessBuilder.redirectOutput` or drain it on another thread, and use `waitFor` with a timeout. And network calls wait forever unless told otherwise: for `HttpRequest.Builder.timeout` the [Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html#timeout%28java.time.Duration%29) says "The effect of not setting a timeout is the same as setting an infinite Duration, i.e., block forever", and for [URLConnection](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/net/URLConnection.html#setConnectTimeout%28int%29) "A timeout of zero is interpreted as an infinite timeout", which is the default.

> **key:** No `return`, `break` or `throw` inside `finally`. Use try-with-resources for everything `AutoCloseable`, including streams from `Files.lines` and `Files.list`. When you catch `InterruptedException` and cannot rethrow it, call `Thread.currentThread().interrupt()` before returning.

**Quiz:** `try { return compute(); } finally { cache.clear(); }` where `cache.clear()` can throw `IllegalStateException` and `compute()` succeeds. What does the caller get?
A. The IllegalStateException; the computed value is discarded
B. compute()'s value, and the clear() exception is suppressed
C. compute()'s value, and the exception is printed by the uncaught handler
D. Both: the value is returned and the exception is attached to it

*Answer:* A. The IllegalStateException; the computed value is discarded. The `return` makes the `try` block complete abruptly with a value. Then `finally` completes abruptly by throwing, and by JLS 14.20.2 the try statement completes for that reason: the exception propagates and the return value is forgotten. Suppression only happens for try-with-resources closes.

**Quiz:** A generated handler logs failures with `log.error("payment failed: {}", e.getMessage());` using SLF4J. An on-call engineer looks at the log after an incident. What is missing?
A. Nothing: SLF4J appends the stack trace of the current exception automatically
B. The message, because {} is not replaced when the argument is a String
C. The whole line, because error() needs a Throwable argument
D. The exception type and stack trace: only the message text was passed, so there is no Throwable to print

*Answer:* D. The exception type and stack trace: only the message text was passed, so there is no Throwable to print. SLF4J prints a stack trace only when a `Throwable` is passed, as the last argument. `e.getMessage()` is a plain string, so the log shows the message and nothing about where it came from (and for many exceptions the message is null). Write `log.error("payment failed for {}", id, e)`. Our run printed a stack trace only for that form.

## Lesson 18: Streams and Optional: lazy, single-use and side-effect free

Streams are where generated Java looks most idiomatic, and the bugs are in the rules that the fluent style hides: a stream is lazy, it can be consumed only once, its operations may be skipped, and collectors have strict input requirements.

Start with `Collectors.toMap`. Turning a list of users into a map by email is a one-liner, and it fails on the first duplicate email and on the first null value.

```
record User(String email, String team) {}
List<User> users = Arrays.asList(new User("ana@x.io", "core"), new User("ana@x.io", "web"),
                                 new User("bo@x.io", null));

try { users.stream().collect(Collectors.toMap(User::email, User::team)); }
catch (RuntimeException e) { System.out.println(e); }
try { users.stream().collect(Collectors.toMap(User::email, User::team, (a, b) -> b)); }
catch (RuntimeException e) { System.out.println(e); }

// output (OpenJDK 27):
// java.lang.IllegalStateException: Duplicate key ana@x.io (attempted merging values core and web)
// java.lang.NullPointerException
```
*The first call throws IllegalStateException; with a merge function it gets past the duplicate and then throws NullPointerException on the null team.*

The [Collectors.toMap Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/Collectors.html#toMap%28java.util.function.Function,java.util.function.Function%29) is explicit: "If the mapped keys contain duplicates (according to Object.equals(Object)), an IllegalStateException is thrown when the collection operation is performed." The null failure is in the implementation: in OpenJDK's [Collectors source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/stream/Collectors.java) the two-argument version calls `Objects.requireNonNull` on every value, and the version with a merge function calls `Map.merge`, which rejects null values. Test data with unique, non-null fields never triggers either.

Next, side effects. A **behavioral parameter** is a lambda you pass to a stream operation. The [Stream Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/Stream.html) says an implementation "is free to elide operations (or entire stages) from a stream pipeline -- and therefore elide invocation of behavioral parameters -- if it can prove that it would not affect the result of the computation."

```
List<String> audit = new ArrayList<>();
long n = List.of("a", "b", "c").stream().peek(audit::add).count();
System.out.println(n + " " + audit);
long m = List.of("a", "b", "c").stream().filter(s -> true).peek(audit::add).count();
System.out.println(m + " " + audit);

// output (OpenJDK 27):
// 3 []
// 3 [a, b, c]
```
*Adding a filter that keeps everything changes whether peek runs.*

**Animation: Why count() can skip the whole pipeline**
1. Pipeline 1: source, peek, count. peek neither adds nor removes elements, so the count must equal the source size.
2. count() asks the source for its size and returns 3 without traversing. peek never runs, so audit stays empty.
3. Pipeline 2 adds a filter that keeps everything. A filter may drop elements, so the size is no longer known in advance.
4. Now count() must pull every element through filter and peek, so audit receives a, b, c. Same intent, different side effects.

The [count() API note](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/Stream.html#count%28%29) describes this optimization with a `peek(System.out::println).count()` example, which prints nothing. The note is new in the Java 9 documentation; Java 8's `count()` has none. So `peek` is for debugging, and any side effect that matters (auditing, metrics, writes) belongs in `forEach` or in ordinary code.

Three more rules:

- **Single use.** The Stream Javadoc: "A stream should be operated on (invoking an intermediate or terminal stream operation) only once." Reusing one throws `IllegalStateException: stream has already been operated upon or closed`.
- **Parallel side effects.** `IntStream.range(0, 10_000).parallel().forEach(out::add)` into an `ArrayList` gave sizes 6455, 8582, 2507, 6833 and 8105 in five runs. Collect instead: `.boxed().toList()` returned 10000. See the stream package notes on [side effects](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/package-summary.html#SideEffects).
- **Optional.orElse is eager.** Java evaluates method arguments before the call, so `opt.orElse(expensiveDefault())` always runs `expensiveDefault()`; `orElseGet(Streams::expensiveDefault)` runs it only when empty.

```
Optional<String> name = Optional.of("ana");
System.out.println("orElse:");
name.orElse(expensiveDefault());          // prints "(expensiveDefault ran)"
System.out.println("orElseGet:");
name.orElseGet(Streams::expensiveDefault);

// output (OpenJDK 27):
// orElse:
//   (expensiveDefault ran)
// orElseGet:
```
*Harmless for a constant, a bug when the default opens a connection, creates a user or logs an alert.*

`toList` has three versions with different rules. [Stream.toList()](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/Stream.html#toList%28%29) (JDK 16) returns a list that "is unmodifiable; calls to any mutator method will always cause UnsupportedOperationException to be thrown", yet it accepts null elements, unlike `List.of` and `Collectors.toUnmodifiableList()`. `Collectors.toList()` makes no promise about mutability, and in OpenJDK returns a mutable `ArrayList`. Replacing one with another in a refactor changes behavior at the next `add`.

Two more: `Optional.of(x)` throws `NullPointerException` when x is null (`Optional.ofNullable` is the null-tolerant one), and for parallel streams `forEach` "does not guarantee to respect the encounter order of the stream"; `forEachOrdered` does.

```
List<String> names = Stream.of("ana", null).toList();
System.out.println(names);
try { names.add("bo"); } catch (UnsupportedOperationException e) { System.out.println("toList().add: UOE"); }
List<String> mutable = Stream.of("ana").collect(Collectors.toList());
mutable.add("bo");
System.out.println(mutable);
try { Optional.of(System.getenv("NO_SUCH_VAR_X")); }
catch (NullPointerException e) { System.out.println("Optional.of(null): NPE"); }
StringBuilder sb = new StringBuilder(), sb2 = new StringBuilder();
IntStream.range(0, 8).parallel().forEach(i -> { synchronized (sb) { sb.append(i); } });
IntStream.range(0, 8).parallel().forEachOrdered(sb2::append);
System.out.println(sb + " " + sb2);

// output (OpenJDK 27; the first number of the last line varies by run):
// [ana, null]
// toList().add: UOE
// [ana, bo]
// Optional.of(null): NPE
// 45672301 01234567
```

> **warn:** `Optional` is designed for return values. Its [Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Optional.html) says it "is primarily intended for use as a method return type where there is a clear need to represent 'no result'". Watch for `opt.get()` without a check (it throws `NoSuchElementException`), `Optional` fields and parameters, and methods returning `Optional` that return `null`.

**Quiz:** `long sent = recipients.stream().map(r -> mailer.send(r)).count();` (send returns a boolean) in a code path that must send every email. On OpenJDK 27, how many emails are sent for a list of 100 recipients?
A. Exactly 100, because map runs once per element
B. It does not compile, because send returns void
C. Exactly 1, because count() short-circuits after the first element
D. Possibly none: map does not change the element count, so count() may compute 100 from the source size without running map

*Answer:* D. Possibly none: map does not change the element count, so count() may compute 100 from the source size without running map. `map` keeps the number of elements, so the implementation may answer `count()` from the list's size and skip the pipeline, exactly as with `peek`. We ran it with a 100-element `ArrayList`: it printed "100 counted, 0 sent". Send in a `for` loop or `forEach` and count separately.

## Lesson 19: Construction order: overridable calls, static init, constants

Object construction in Java runs in a fixed order, and code that runs "too early" sees fields at their **default values**: 0, false or null. The tiny example: a base class constructor calls an overridable `render()`, and a subclass overrides it to print a field it sets in its own constructor.

```
static abstract class Widget {
    Widget() { render(); }                  // calls an overridable method
    abstract void render();
}
static class Label2 extends Widget {
    private String text;
    Label2(String t) { super(); text = t; }
    void render() { System.out.println("render text=" + text); }
}
static class Label3 extends Widget {
    private String text;
    Label3(String t) { text = t; super(); }  // JDK 25+: flexible constructor body
    void render() { System.out.println("render text=" + text); }
}
new Label2("Hi");
new Label3("Hi");

// output (OpenJDK 27):
// render text=null
// render text=Hi
```
*The subclass method runs before the subclass constructor body. Assigning the field before super() fixes it on JDK 25 and later.*

The [JLS, section 12.5](https://docs.oracle.com/javase/specs/jls/se27/html/jls-12.html#jls-12.5) gives the procedure: allocate the object with every field at its default value, run the constructor's prologue, call the superclass constructor, then run this class's field initializers, then the rest of the constructor body. Method calls are dynamically dispatched even during construction, so `Widget()` calls `Label2.render()` while `text` is still null. JLS Example 12.5-2 shows the same thing with a field `three` that prints 0.

[JEP 513: Flexible Constructor Bodies](https://openjdk.org/jeps/513), final in JDK 25, allows statements, including assignments to the class's own fields that have no initializer, before `super(...)`. That is `Label3`. On older JDKs the fix is not to call overridable methods from a constructor at all (make them `private`, `static` or `final`, or use a factory method).

**Animation: new Label("..."): the order fields are filled in**
1. Step 1: memory for a Label is allocated and every field holds its default value.
2. Step 2: Label() calls super(), so Widget() runs before any Label field initializer.
3. Widget() calls render(), dispatched to Label.render. text.length() evaluates to 5 even though the field is still null: text is a constant variable, so javac inlined "Hello".
4. log.size() reads the real field, which is still null. The helpful NPE message names it.
5. Had render() not thrown, step 3 would run the field initializers after super() returned, and only then the rest of Label().

That inlining is the niche part. A **constant variable** is "a final variable of primitive type or type String that is initialized with a constant expression" ([JLS, section 4.12.4](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html#jls-4.12.4)), and references to it compile to the value itself. So `final String text = "Hello"` behaves as if initialized, while `final List<String> log = new ArrayList<>()` or `final String text = "Hello".trim()` does not. Two fields that look alike behave differently during construction.

The same rule bites across classes: a `public static final int LIMIT = 10` is copied into every class that uses it at compile time. The [JLS, section 13.4.9](https://docs.oracle.com/javase/specs/jls/se27/html/jls-13.html#jls-13.4.9) says pre-existing binaries "will not see any new value for a usage of the field unless they are recompiled", so redeploying only the library leaves old copies of 10 in its callers.

Static initialization has the same shape. The [JLS, section 12.4.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-12.html#jls-12.4.2) initializes constant variables first, then runs the static initializers "in textual order, as though they were a single block."

```
static class Config {
    static final Config INSTANCE = new Config();   // runs before the next line
    static final List<String> DEFAULTS = new ArrayList<>(List.of("a"));
    static final int LIMIT = 10;                    // constant variable: inlined
    static int timeout = 30;
    final int size;
    final int t;
    Config() { size = (DEFAULTS == null ? -1 : DEFAULTS.size()); t = timeout + LIMIT; }
}
System.out.println("Config size=" + Config.INSTANCE.size + " t=" + Config.INSTANCE.t);

// output (OpenJDK 27):
// Config size=-1 t=10
```
*The singleton is built while DEFAULTS is still null and timeout is still 0. LIMIT is 10 because it is a constant.*

javac can catch the constructor case. `-Xlint:this-escape` (in the javac manual since JDK 21) warns about "constructors leaking this prior to subclass initialization". The [manual](https://docs.oracle.com/en/java/javase/27/docs/specs/man/javac.html) says warnings "are only generated if a subclass could exist that is outside of the current module (or package, if no module)", so it stayed silent on our nested test classes, while a public class in an exported package gave:

`ui/Widget.java:4: warning: [this-escape] possible 'this' escape before subclass is fully initialized`

When a static initializer throws, the failure is reported once and then replaced by a misleading error. The [JLS, section 12.4.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-12.html#jls-12.4.2) marks the class as being "in an erroneous state", and on every later use "initialization is not possible. Release LC and throw a NoClassDefFoundError." The first access gets `ExceptionInInitializerError` with the real cause; every later one gets `NoClassDefFoundError: Could not initialize class ...`, which reads like a classpath problem. In logs, the useful error is often far above the repeated one. Generated code that loads files or config in `static final` fields makes this easy to hit.

```
static class Rates {
    static final Map<String, BigDecimal> TABLE = load();
    static Map<String, BigDecimal> load() { throw new IllegalStateException("rates.csv not found"); }
}
for (int i = 0; i < 2; i++) {
    try { Rates.TABLE.size(); }
    catch (Throwable t) { System.out.println(t.getClass().getName() + ": " + t.getMessage()); }
}

// output (OpenJDK 27):
// java.lang.ExceptionInInitializerError: null
// java.lang.NoClassDefFoundError: Could not initialize class Extra$Rates
```
*Only the first error's message points at the cause (getCause() is the IllegalStateException). The second's message says nothing about rates.csv; since JDK 18 its cause chain still names it, so log the full stack trace.*

> **warn:** In constructors, look for calls to overridable methods, listener registration (`bus.register(this)`), starting threads, and storing `this` in a static field: each lets code see a half-built object. In static initializers, look for a static instance created above other static fields it depends on.

**Quiz:** `class Base { Base() { init(); } void init() {} }` and `class Child extends Base { private int retries = 3; void init() { System.out.println(retries); } }`. What does `new Child()` print?
A. 3
B. 0
C. Nothing; init() in Base runs instead of the override
D. It does not compile, because init() is called before Child exists

*Answer:* B. 0. Base's constructor runs before Child's field initializers, and the call is dispatched to `Child.init()`, so it sees the default value 0. `retries` is not final, so it is not a constant variable and nothing is inlined. With `private final int retries = 3`, it would print 3.

## Lesson 20: Written for another JDK: --release, removed APIs and changed defaults

An assistant trained on code from many Java versions writes `events.getFirst()`, a method added to `List` in Java 21. The developer builds on JDK 27 with `-source 17 -target 17`, because production runs Java 17. It compiles with only an options warning, and the class file says version 61, Java 17. On the Java 17 servers it throws `NoSuchMethodError` the first time that line runs.

Generated code mixes API generations freely: it uses methods that are too new for the target, methods that were removed, and methods that never existed. This lesson is about catching all three at build time.

```
List<String> events = new ArrayList<>(List.of("login", "view", "logout"));
System.out.println(events.getFirst());      // added in Java 21 (SequencedCollection)

$ javac -source 17 -target 17 Latest.java
warning: [options] location of system modules is not set in conjunction with -source 17
  not setting the location of system modules may lead to class files that cannot run on JDK 17
    --release 17 is recommended instead of -source 17 -target 17 because it sets the
    location of system modules automatically
1 warning
$ javap -v Latest | grep major       major version: 61
$ javap -c Latest | grep getFirst    invokeinterface #30, 1  // InterfaceMethod java/util/List.getFirst:()Ljava/lang/Object;

$ javac --release 17 Latest.java
Latest.java:6: error: cannot find symbol
        System.out.println(events.getFirst());
                                 ^
  symbol:   method getFirst()
  location: variable events of type List<String>
```
*Run on OpenJDK 27. With -source/-target the class file is "Java 17" but calls a Java 21 method; --release 17 rejects the call at compile time.*

`-source` sets the language level and `-target` the class-file version, but neither changes which *library* javac compiles against. [JEP 247](https://openjdk.org/jeps/247) (JDK 9), which added `--release`, explains the gap: "By default, however, javac compiles against the most-recent version of the platform APIs. The compiled program can therefore accidentally use APIs only available in the current version of the platform." `--release N` compiles against a record of release N's public API, so a missing method is a compile error instead of a production crash.

This has bitten real projects. JDK 9 added overrides of `ByteBuffer.position(int)`, `flip()` and friends that return `ByteBuffer` instead of `Buffer`. Code compiled on a newer JDK with `-target 8` linked to the new signatures, and [FLINK-18455](https://issues.apache.org/jira/browse/FLINK-18455) shows Apache Flink failing on Java 8 with `NoSuchMethodError: java.nio.ByteBuffer.position(I)Ljava/nio/ByteBuffer;`. In Maven the fix is `maven.compiler.release`; in Gradle, `options.release`.

**Animation: Which release first compiles each API (javac --release N on JDK 27)**
1. We compiled one call to each API with javac --release 11, 17, 21 and 25 on JDK 27. Each row is an API an assistant might use; each column a target release.
2. Green compiled, red failed with "cannot find symbol". Stream.toList needs 16 or later, HexFormat 17, getFirst 21, HashMap.newHashMap 19 (first tested at 21), and Stream.gather (final in JDK 24) first compiles in the 25 column, the next release we tested.
3. A Java 11 or 17 target rejects some calls that look ordinary today. With -source/-target instead of --release, all of these would compile and fail at run time.
4. String.isNullOrEmpty compiles on no release at all: it is Guava's Strings.isNullOrEmpty attributed to String. Invented methods fail on every target, which at least makes them easy to catch.

**Quiz:** A build uses `-source 11 -target 11` on JDK 21. The generated code calls `String.isBlank()`, `Stream.toList()` and `Files.readString()`. Which call fails when the jar runs on a Java 11 server?
A. Only Stream.toList(), which was added in Java 16
B. All three, because the jar was compiled on JDK 21
C. None, because -target 11 guarantees the jar runs on Java 11
D. Only Files.readString(), because file APIs are platform-specific

*Answer:* A. Only Stream.toList(), which was added in Java 16. `isBlank` and `Files.readString` exist since Java 11; `Stream.toList` was added in 16. With `-source/-target` javac links against JDK 21's library, so the call compiles and throws `NoSuchMethodError` on Java 11. `--release 11` would have rejected it at compile time.

Removed and restricted APIs fail in other ways:

- **Removed modules.** [JEP 320](https://openjdk.org/jeps/320) removed the Java EE and CORBA modules in JDK 11, including JAXB (`java.xml.bind`). Generated code still reaches for `javax.xml.bind.DatatypeConverter.printHexBinary`; use `HexFormat` (JDK 17) or `java.util.Base64` (JDK 8).
- **Strong encapsulation.** Since [JEP 403](https://openjdk.org/jeps/403) (JDK 17) one option can no longer reopen JDK internals, so `setAccessible(true)` on a private JDK field throws `InaccessibleObjectException`.
- **Removed methods.** `Thread.stop()` is gone from the JDK 26 and 27 API. Finalization is deprecated for removal ([JEP 421](https://openjdk.org/jeps/421), JDK 18); use try-with-resources or `Cleaner`.
- **Deprecated constructors.** The `java.net.URL` constructors are `@Deprecated(since="20")`, and the [URL Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/net/URL.html) says `equals` and `hashCode` resolve host names: "this operation is a blocking operation". A `HashSet<URL>` does DNS lookups. Use `URI`.

```
$ javac Invented.java       // return !String.isNullOrEmpty(s) && m.getOrThrow(s) > 0;
Invented.java:5: error: cannot find symbol
  symbol:   method isNullOrEmpty(String)
  location: class String
Invented.java:5: error: cannot find symbol
  symbol:   method getOrThrow(String)
  location: variable m of type Map<String,Integer>
$ javac Jaxb.java           // import javax.xml.bind.DatatypeConverter;
Jaxb.java:1: error: package javax.xml.bind does not exist
$ javac Stop.java           // static void kill(Thread t) { t.stop(); }
Stop.java:2: error: cannot find symbol
  symbol:   method stop()

Field value = String.class.getDeclaredField("value");
value.setAccessible(true);
// java.lang.reflect.InaccessibleObjectException: Unable to make field private final byte[]
//   java.lang.String.value accessible: module java.base does not "opens java.lang" to
//   unnamed module @345965f2
```
*All four on OpenJDK 27 (compiler output abridged). The first three fail at compile time; the reflective one only when the line runs.*

Language rules changed too, and code written in the old style keeps the old pitfalls. A `switch` on a `String` or enum throws `NullPointerException` when the selector is null, even if it has a `default`. [JEP 441](https://openjdk.org/jeps/441) (JDK 21) kept that rule: "without a case null, the switch throws NullPointerException, just as before. (To maintain backward compatibility with the current semantics of switch, the default label does not match a null selector.)" JDK 21 added `case null`.

Exhaustiveness is the other difference. An old-style `switch` *statement* over an enum compiles even when a constant is missing, so a new enum value silently takes no branch. A `switch` *expression* must cover every value, so adding a constant breaks the build where it should. A `default` branch in a switch expression over an enum or sealed type gives that check away.

**Predict:** What does `label(null)` do?
```
static String label(String code) {
    switch (code) {
        case "A": return "active";
        default:  return "unknown";
    }
}
```

*Answer:* It throws `NullPointerException`. The `default` label does not match a null selector (JEP 441), so the switch fails before any label is tested. With JDK 21 or later, `case null, default -> "unknown"` in an arrow switch handles it, which our run printed as `unknown`.

```
enum Status { NEW, PAID, REFUNDED }       // REFUNDED added later

static int fee(Status s) {
    int fee = 0;
    switch (s) {                            // old-style statement: no exhaustiveness check
        case NEW:  fee = 0; break;
        case PAID: fee = 30; break;
    }
    return fee;
}
System.out.println("REFUNDED fee=" + fee(Status.REFUNDED));
// output (OpenJDK 27):
// REFUNDED fee=0

static int fee2(Status s) {
    return switch (s) { case NEW -> 0; case PAID -> 30; };
}
// javac: error: the switch expression does not cover all possible input values
//   missing patterns:
//       Status.REFUNDED
```
*The statement form silently returns 0 for the new constant; the expression form refuses to compile until someone decides what a refund costs.*

"Unspecified" in a Javadoc means "will change". [JEP 180](https://openjdk.org/jeps/180) (JDK 8) changed `HashMap`'s internals and said "Some user-visible behaviors, such as iteration order, will change within the bounds of their current specifications". Tests that compared `map.toString()` or JSON field order broke on that upgrade, and lesson 10 showed `Map.of` order differing between runs. Treat any test that depends on hash iteration order as a test that depends on the JDK version.

> **warn:** In the build: `--release` (`maven.compiler.release`), never bare `-source/-target`; CI that runs the tests on the oldest JDK you support; `javac -Xlint:deprecation,removal`; `jdeps --jdk-internals` for internal API use. In the diff: imports from `javax.xml.bind`, `setAccessible` on JDK classes, `finalize`, `new URL(...)`, URLs in hash collections (Error Prone `URLEqualsHashCode`), old-style enum switches (`MissingCasesInEnumSwitch`), and switches whose selector can be null.

> **key:** Compile with `--release` set to the oldest Java you run, so "does this method exist there?" becomes a compile error. Invented and removed APIs fail at compile time; APIs that are merely too new fail at run time unless `--release` is set.

## Lesson 21: Spring proxies: @Transactional, @Async and singleton state

Generated Spring code is full of annotations that look like they do something by themselves: `@Transactional` on a method means "this runs in a transaction", `@Async` means "this runs on another thread". In Spring's default mode both are implemented by a **proxy**, an object Spring generates at startup that wraps your bean and runs extra code around each call that passes through it. Calls that do not pass through the proxy get none of it, and nothing warns you.

The examples below were run with Spring Framework 6.1.6 on OpenJDK 27, with a transaction manager that only prints what Spring asks it to do, so the transaction boundaries are visible without a database.

```
@Service
public static class OrderService {
    public void placeAll(List<String> orders) {
        for (String o : orders) place(o);                    // self-invocation: this.place(o)
    }
    @Transactional
    public void place(String order) {
        System.out.println("  place " + order + " txActive="
            + TransactionSynchronizationManager.isActualTransactionActive());
    }
}
OrderService svc = ctx.getBean(OrderService.class);
System.out.println("bean class: " + svc.getClass().getSimpleName());
svc.place("A-1");                                            // external call
svc.placeAll(List.of("B-1", "B-2"));

// output (Spring 6.1.6, OpenJDK 27; section headings omitted):
// bean class: App$OrderService$$SpringCGLIB$$0
//   [tx] begin shop.App$OrderService.place
//   place A-1 txActive=true
//   [tx] commit
//   place B-1 txActive=false
//   place B-2 txActive=false
```
*The bean you get is a generated subclass. Calling place from outside starts and commits a transaction; calling it from placeAll inside the same object does not.*

The class name `App$OrderService$$SpringCGLIB$$0` shows it: Spring generated a subclass of `OrderService`, and that proxy's `place` begins a transaction, calls the real `place` on the target object, and commits. Inside `placeAll`, `place(o)` means `this.place(o)`, and `this` is the target, not the proxy.

The [Spring reference](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) states it: "In proxy mode (which is the default), only external method calls coming in through the proxy are intercepted. This means that self-invocation (in effect, a method within the target object calling another method of the target object) does not lead to an actual transaction at runtime even if the invoked method is marked with @Transactional." It also warns that misplaced annotations "may be silently ignored: Your code might appear to "work" until you test a rollback scenario." On visibility: "As of 6.0, protected or package-visible methods can also be made transactional for class-based proxies by default"; before 6.0 only public methods were.

**Animation: Only calls through the proxy get a transaction**
1. svc.place("A-1") goes to the proxy, which asks the transaction manager to begin, calls the real method, then commits. That is the begin, place, commit in the output.
2. svc.placeAll(...) also goes through the proxy, but placeAll has no @Transactional, so the proxy just delegates to the target.
3. Inside the target, this.place() is an ordinary Java call. It never reaches the proxy, so no transaction starts: each order is written on its own, and a failure halfway leaves the earlier ones committed.

Rollback rules surprise in the other direction. The [rollback documentation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) says "Checked exceptions that are thrown from a transactional method do not result in a rollback in the default configuration." By default only unchecked exceptions (`RuntimeException` and `Error`) roll back. So a method that inserts two rows and then throws `IOException` commits both rows, even though the caller sees the exception. `@Transactional(rollbackFor = Exception.class)` changes that.

```
@Transactional
public void importFile(String name) throws IOException {
    System.out.println("  insert row 1, insert row 2");
    throw new IOException("row 3 unreadable in " + name);
}
@Transactional(rollbackFor = Exception.class)
public void importFileFixed(String name) throws IOException { /* same body */ }

// output (Spring 6.1.6, OpenJDK 27):
// checked exception:
//   [tx] begin shop.App$OrderService.importFile
//   insert row 1, insert row 2
//   [tx] commit
//   caller got row 3 unreadable in orders.csv
// rollbackFor = Exception.class:
//   [tx] begin shop.App$OrderService.importFileFixed
//   insert row 1, insert row 2
//   [tx] rollback
//   caller got row 3 unreadable in orders.csv
```
*Both callers see the same exception. Only the second transaction rolls back.*

**Quiz:** A generated `@Transactional` method in a Spring service inserts an order row and an audit row, then calls a file parser that throws `java.io.IOException`. The exception propagates to the controller. With default settings, what is in the database?
A. Neither row, because any exception rolls the transaction back
B. Only the order row, because the audit insert is undone
C. Both rows, committed: checked exceptions do not trigger a rollback by default
D. Neither row, because the transaction is never started for methods that declare throws

*Answer:* C. Both rows, committed: checked exceptions do not trigger a rollback by default. Spring rolls back on unchecked exceptions by default; a checked exception such as `IOException` leads to a commit. Our printing transaction manager showed begin, both inserts, then commit. Add `rollbackFor = Exception.class`, or wrap the checked exception in an unchecked one.

`@Async` uses the same proxy mechanism. The [scheduling reference](https://docs.spring.io/spring-framework/reference/integration/scheduling.html) says "Local calls within the same class cannot get intercepted that way", so a self-call runs synchronously on the caller's thread. And for a method returning `void` there is no `Future` to carry an exception back: "By default, the exception is merely logged."

The third pattern is state in a bean. "The singleton scope is the default scope in Spring", says the [bean scopes reference](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html), and "As a rule, you should use the prototype scope for all stateful beans and the singleton scope for stateless beans." A generated service that stores `currentUser` or a working list in a field shares it between all concurrent requests: the data race from lesson 13 in a place that does not look concurrent.

```
@Async public void sendReceipt(String order) {
    System.out.println("  sendReceipt " + order + " on " + Thread.currentThread().getName());
    if (order.equals("bad")) throw new IllegalStateException("SMTP refused " + order);
}
public void checkout(String order) { sendReceipt(order); /* self-invocation */ }

private String currentUser;                         // field in a singleton CartService
public String greet(String user) throws InterruptedException {
    currentUser = user;
    Thread.sleep(50);                               // e.g. a database call
    return "hello " + currentUser;
}

// output (Spring 6.1.6, OpenJDK 27; log lines abridged):
//   sendReceipt bad on SimpleAsyncTaskExecutor-1
// SEVERE: Unexpected exception occurred invoking async method:
//   public void shop.AsyncApp$Mailer.sendReceipt(java.lang.String)
// java.lang.IllegalStateException: SMTP refused bad
//   sendReceipt ok-1 on main                       (checkout: self-invocation)
// same instance: true
//   alice got: hello bob
//   bob got: hello bob
```
*The failed email is only a log line. The self-call ran on main. Two requests for different users shared one field, and alice was greeted as bob.*

Two framework defaults round this out:

- **Open session in view.** Spring Boot's [application properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) list `spring.jpa.open-in-view` with default `true`: it "Binds a JPA EntityManager to the thread for the entire processing of the request". Lazy associations then load during view rendering, which hides the `LazyInitializationException` that lesson 22 describes and moves queries out of the transaction.
- **Boot 3 migration.** The [Spring Boot 3.0 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide) moves Jakarta EE APIs from `javax` to `jakarta` packages and requires Java 17. Generated code that mixes `javax.persistence` or `javax.validation` imports into a Boot 3 project is mixing two API generations, which lesson 20 is about.

> **warn:** Search for `@Transactional`, `@Async` and `@Cacheable` methods that are called from the same class; `@Transactional` methods that throw checked exceptions without `rollbackFor`; `@Async void` methods whose failures matter; mutable instance fields in `@Service`, `@Component` and `@Controller` classes; beans created with `new`, which get no proxy and no injection; and `javax.*` imports in a Boot 3 codebase. A rollback test (throw after the first write, then count rows) catches most of these.

> **key:** In Spring's default proxy mode an annotation only works when the call crosses the proxy: from another bean, not through `this`. Checked exceptions commit unless configured, `@Async void` failures are only logged, and beans are shared singletons, so they must not keep request state in fields.

## Lesson 22: Persistence and JSON defaults: NULL as 0, ordinal enums, number types

A `customer` table has a nullable `discount_pct` column: NULL means "no discount negotiated yet", 0 means "negotiated, and it is zero". Generated JDBC code reads it with `rs.getInt("discount_pct")`, and both customers come back as 0. Nothing failed; the distinction is gone.

Libraries that map between Java objects and rows or JSON make dozens of default decisions for you, and several of them silently turn missing or unusual data into plausible values. This lesson collects the ones that most often produce wrong data in generated code. (Security bugs in this layer, such as SQL injection and unsafe deserialization, are covered in *Injection: when data becomes code* and *Secure code review*.)

```
st.execute("create table customer(name text, discount_pct int)");
st.execute("insert into customer values ('ana', 0), ('bo', null)");
try (ResultSet rs = st.executeQuery("select name, discount_pct from customer order by name")) {
    while (rs.next()) {
        int pct = rs.getInt("discount_pct");                        // NULL becomes 0
        boolean wasNull = rs.wasNull();
        Integer boxed = rs.getObject("discount_pct", Integer.class); // keeps NULL
        System.out.println(rs.getString("name") + ": getInt=" + pct
            + " wasNull=" + wasNull + " getObject=" + boxed);
    }
}

// output (PostgreSQL 17, pgJDBC 42.6.2, OpenJDK 27):
// ana: getInt=0 wasNull=false getObject=0
// bo: getInt=0 wasNull=true getObject=null
```
*getInt cannot return null, so the JDBC API returns 0. wasNull() right after the getter, or getObject with a wrapper type, keeps the difference.*

This is the JDBC contract, not a driver quirk. The [ResultSet.getInt Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.sql/java/sql/ResultSet.html#getInt%28java.lang.String%29) says it returns "the column value; if the value is SQL NULL, the value returned is 0". `getLong` and `getDouble` behave the same way and `getBoolean` returns false. `wasNull()` reports whether the *last* column read was NULL, so it must be called immediately after the getter. `getObject(column, Integer.class)` returns a nullable `Integer`, and lesson 2 explains why that value must then not flow into an `int`.

JPA (Jakarta Persistence) has defaults that matter just as much. The cheapest way to see them is to ask the annotations themselves.

```
System.out.println("@Enumerated value default: " + Enumerated.class.getMethod("value").getDefaultValue());
System.out.println("@ManyToOne fetch default:  " + ManyToOne.class.getMethod("fetch").getDefaultValue());
System.out.println("@OneToMany fetch default:  " + OneToMany.class.getMethod("fetch").getDefaultValue());

enum StatusV1 { NEW, PAID, SHIPPED }
enum StatusV2 { NEW, REFUNDED, PAID, SHIPPED }     // REFUNDED inserted "where it belongs"
List<StatusV1> written = List.of(StatusV1.PAID, StatusV1.SHIPPED, StatusV1.NEW, StatusV1.PAID);
int[] column = written.stream().mapToInt(Enum::ordinal).toArray();   // what ORDINAL stores
System.out.println("written " + written + " stored " + Arrays.toString(column));
List<StatusV2> read = Arrays.stream(column).mapToObj(i -> StatusV2.values()[i]).toList();
System.out.println("read after deploy " + read);

// output (jakarta.persistence-api 3.1.0, OpenJDK 27):
// @Enumerated value default: ORDINAL
// @ManyToOne fetch default:  EAGER
// @OneToMany fetch default:  LAZY
// written [PAID, SHIPPED, NEW, PAID] stored [1, 2, 0, 1]
// read after deploy [REFUNDED, PAID, NEW, REFUNDED]
```
*Annotation defaults read by reflection, then the effect of ORDINAL storage simulated with plain enums: the stored numbers do not change, their meaning does.*

**Animation: ORDINAL storage: the column keeps numbers, the enum changes meaning**
1. With @Enumerated defaulting to ORDINAL, each row stores the constant's position: PAID is 1, SHIPPED (SHIP) is 2, NEW is 0.
2. A new version inserts REFUNDED (REFUND) between NEW and PAID. Every constant after it moves up by one position. No migration touches the column.
3. Reading the old rows with the new enum: paid orders now look refunded and shipped orders look merely paid. Only NEW, before the insertion point, survives.

The [Enumerated Javadoc](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/Enumerated.html) lists the default as ORDINAL. Use `@Enumerated(EnumType.STRING)`, or an `AttributeConverter` with explicit codes, so reordering or inserting constants cannot reinterpret stored data.

[ManyToOne](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/ManyToOne.html) defaults to EAGER, while [OneToMany](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/OneToMany.html) defaults to LAZY. A loop over orders that touches each customer can issue one query per row; the [Hibernate User Guide](https://docs.hibernate.org/orm/6.6/userguide/html_single/Hibernate_User_Guide.html) calls that "the strategy generally termed N+1". Lazy ones fail the other way: "LAZY associations must be initialized prior to being accessed. Otherwise, a LazyInitializationException is thrown." (Not run here.) Catch both with SQL logging or a query-count assertion in tests.

Lombok adds its own defaults to entities. Per the [Lombok docs](https://projectlombok.org/features/EqualsAndHashCode), `@EqualsAndHashCode` (part of `@Data`) uses "all non-static, non-transient fields", which on an entity includes the generated id and lazy collections: lesson 3's mutable-key bug, plus database loads inside `hashCode`. The Hibernate guide suggests you "may want to consider not implementing equals/hashCode altogether" for most entities.

> **warn:** Lombok's `@Builder` ignores field initializers unless the field is marked `@Builder.Default`: the [Builder docs](https://projectlombok.org/features/Builder) say a field never set during a build session "always gets 0 / null / false". So `private List<String> tags = new ArrayList<>();` is null after `builder().build()`. We could not run this one: Lombok 1.18.32 from our local Maven cache failed inside javac 27 with an annotation processor exception, itself an example of lesson 20's version drift.

JSON mappers decide number types when the target type does not. Gson's [troubleshooting guide](https://github.com/google/gson/blob/main/Troubleshooting.md) says "When parsing a JSON number as Object, Gson will by default always return a double". So in a `Map<String, Object>`, `3` becomes `3.0`, a cast to `Integer` throws, and an id above $2^{53}$ loses digits. The same guide explains that for a class without a no-argument constructor Gson creates the object "without invoking the constructor and without running any initializers", so field defaults are missing, and that "Due to legacy reasons Gson performs parsing by default in lenient mode".

Jackson 2.x makes different choices. Its `DeserializationFeature` source documents `FAIL_ON_NULL_FOR_PRIMITIVES` as disabled by default: a JSON null into an `int` gives 0, "same defaulting as what JVM uses", and, from 2.19 on, the source adds that it "will be changed to enabled in 3.0". `USE_BIG_DECIMAL_FOR_FLOATS` is off, so untyped decimals become `Double`. `FAIL_ON_UNKNOWN_PROPERTIES` is on (Spring Boot's auto-configured mapper turns it off).

```
Map<String, Object> m = gson.fromJson("{\"count\": 3, \"id\": 12345678901234567}",
                                      new TypeToken<Map<String, Object>>() {}.getType());
System.out.println("gson map: " + m + " count is " + m.get("count").getClass().getSimpleName());
static class Settings { int retries = 3; List<String> tags = new ArrayList<>(); Settings(String name) {} }
Settings s = gson.fromJson("{}", Settings.class);
System.out.println("gson Settings: retries=" + s.retries + " tags=" + s.tags);

static class Item { public String sku; public int qty; }
Item it = om.readValue("{\"sku\": \"A-1\", \"qty\": null}", Item.class);
System.out.println("jackson qty from null: " + it.qty);
Map<?, ?> price = om.readValue("{\"price\": 19.99}", Map.class);
System.out.println("jackson untyped price: " + price.get("price").getClass().getSimpleName());

// output (Gson 2.10.1, Jackson 2.15.4, OpenJDK 27):
// gson map: {count=3.0, id=1.2345678901234568E16} count is Double
// gson Settings: retries=0 tags=null
// jackson qty from null: 0
// jackson untyped price: Double
```
*Every line is a plausible value that is wrong: a double count, a rounded id, a retry count of 0, a missing quantity read as 0, money as a binary double (lesson 7).*

Jackson 3.0 flips several of these defaults, which matters when generated code mixes advice from both versions. The [Jackson 3 migration guide](https://github.com/FasterXML/jackson/blob/master/jackson3/MIGRATING_TO_JACKSON_3.md) lists, among others, `FAIL_ON_UNKNOWN_PROPERTIES` disabled in 3.0 (with the warning "May mask real issues with name mismatch") and `FAIL_ON_NULL_FOR_PRIMITIVES` enabled. It also moves the Java package from `com.fasterxml.jackson` to `tools.jackson`. So the same `ObjectMapper` code can accept a misspelled field on 3.x that it rejected on 2.x, or reject a null it used to turn into 0. Pin the behavior you rely on explicitly in configuration, and test it.

**Quiz:** A generated client parses a response with Gson into `Map<String, Object>` and reads `int count = (Integer) map.get("count");`. The JSON is `{"count": 3}`. What happens with Gson's default settings?
A. count is 3, because Gson picks Integer for whole numbers
B. count is 0, because the cast fails silently
C. A compile error, because Object cannot be cast to Integer
D. ClassCastException, because Gson stores the number as the Double 3.0

*Answer:* D. ClassCastException, because Gson stores the number as the Double 3.0. When the target type is `Object`, Gson returns every JSON number as a `Double` by default (its troubleshooting guide says so, and our run printed `count=3.0`). Casting a `Double` to `Integer` throws at run time. Deserialize into a typed class, or configure `setObjectToNumberStrategy`.

> **key:** Mapping layers fill gaps with defaults: 0 for NULL, ordinal positions for enums, EAGER or LAZY fetches, `double` for numbers, skipped constructors. For every mapped field ask what happens when the value is null, missing, very large or newly added, and make the choice explicit (`wasNull`, `EnumType.STRING`, typed DTOs, explicit mapper features).

## Lesson 23: Tests that do not run, and tests that do not test

An assistant adds `PaymentServiceSpec.java` with ten careful test methods to a Maven project. CI is green. Months later someone notices that the class has never run: Maven's test plugin did not pick it up, and a run with zero tests in that class is still a passing run.

Generated tests fail in two ways that both look like success: they are never executed, or they execute and assert nothing. Neither shows up as a red build, so a reviewer has to look for them.

Maven runs unit tests with the Surefire plugin, which selects classes by file name. The [Surefire documentation](https://maven.apache.org/surefire/maven-surefire-plugin/examples/inclusion-exclusion.html) says that by default it includes `**/Test*.java`, `**/*Test.java`, `**/*Tests.java` and `**/*TestCase.java`. `PaymentServiceSpec` matches none of them. `PaymentServiceIT` follows the naming convention of Failsafe, the separate plugin for integration tests, so `mvn test` skips it too.

Surefire's `failIfNoTests` parameter would catch a run with no tests at all, but the [test goal reference](https://maven.apache.org/surefire/maven-surefire-plugin/test-mojo.html) lists its default as false. Even when it is set, it does not notice one missing class among many. The reliable check is the test count in the report: it should go up when a diff adds tests.

**Animation: From a test file to an executed test**
1. PaymentServiceTest matches **/*Test.java, the Jupiter engine finds methods annotated with org.junit.jupiter.api.Test, and each one runs and is counted.
2. PaymentServiceSpec matches no include pattern, so Surefire never hands it to JUnit. The build reports fewer tests, but nothing fails.
3. A correctly named class whose methods use JUnit 4's org.junit.Test passes the filter, but a project with only the Jupiter engine has nothing that recognizes those annotations, so none of its methods run.

**Quiz:** A generated diff adds four test classes to a Maven project with default Surefire settings: `OrderTests`, `OrderSpec`, `TestOrder` and `OrderIT`. Which ones does `mvn test` run?
A. All four, because they are in src/test/java
B. OrderTests and TestOrder
C. Only OrderTests
D. OrderTests, TestOrder and OrderIT

*Answer:* B. OrderTests and TestOrder. The default includes are `Test*`, `*Test`, `*Tests` and `*TestCase`. `OrderTests` matches `*Tests` and `TestOrder` matches `Test*`. `OrderSpec` matches nothing, and `*IT` is the Failsafe plugin's integration-test pattern, which `mvn test` does not run.

The second way tests vanish is mixing JUnit generations, which assistants do constantly because both are common in their training data. JUnit 5's Jupiter API lives in `org.junit.jupiter.api`; JUnit 4's is `org.junit`. The [JUnit 5 migration tips](https://docs.junit.org/5.12.2/user-guide/index.html#migrating-from-junit4-tips) list what changed: "@Before and @After no longer exist; use @BeforeEach and @AfterEach instead", and the same for `@BeforeClass`, `@Rule` and `@Test(expected = ...)`. JUnit 4 tests run on the JUnit Platform only through the separate Vintage engine.

So a test class with Jupiter's `@Test` and JUnit 4's `@Before` compiles (both jars are often on the classpath through transitive dependencies), the tests run, and the setup method silently does not. A class that uses only `org.junit.Test` in a Jupiter-only project is found and runs zero tests. Error Prone's `JUnit4TestNotRun` and `JUnit4SetUpNotRun` checks look for related mistakes.

**Predict:** Jupiter only, no Vintage engine. What happens?
```
import org.junit.Before;
import org.junit.jupiter.api.Test;
class OrderRepositoryTest {
  OrderRepository repo;
  @Before void setUp() { repo = new MemRepo(); }
  @Test void savesOrder() { repo.save(new Order("A-1")); }
}
```

*Answer:* `savesOrder` runs, because its `@Test` is Jupiter's. `setUp` never runs: `@Before` is a JUnit 4 annotation, and the migration tips say it no longer exists in Jupiter. So `repo` is null and the test throws `NullPointerException`. That one at least fails. Had `setUp` only reset shared state, the test would pass while testing leftovers from an earlier test. The fix is `org.junit.jupiter.api.BeforeEach`.

Tests that run can still check nothing:

- **Assertions with no matcher.** In AssertJ, `assertThat(x)` only builds an assertion object; nothing is checked until you call `isEqualTo` or another method on it. Mockito's `verify(mock);` without a method call is the same mistake (Error Prone `MockitoUsage`).
- **Expected exceptions without `fail()`.** `try { call(); } catch (Ex e) { }` passes whether or not `call()` throws (Error Prone `MissingFail`). Use `assertThrows` around exactly one call.
- **The `assert` keyword.** Java assertions "are disabled by default", says the [Oracle assertions guide](https://docs.oracle.com/javase/8/docs/technotes/guides/language/assert.html), which also says "Do not use assertions for argument checking in public methods". The [JLS, section 14.10](https://docs.oracle.com/javase/specs/jls/se27/html/jls-14.html#jls-14.10) adds that when an assertion is disabled, its execution "has no effect whatsoever". Surefire turns them on for tests (`enableAssertions` defaults to true), so a validation written with `assert` passes its tests and does nothing in production.

```
static BigDecimal total(int qty) {
    assert qty >= 0 : "qty must not be negative";      // validation by assert
    return new BigDecimal("2.50").multiply(BigDecimal.valueOf(qty));
}
System.out.println("total(-1) = " + total(-1));
assertThat(total(2));                                  // no matcher: checks nothing
System.out.println("vacuous assertThat passed");
try { assertThat(total(2)).isEqualTo(new BigDecimal("4.00")); }
catch (AssertionError e) { System.out.println("real assertion: " + e.getMessage().strip().replace('\n', ' ')); }

// output (AssertJ 3.24.2, OpenJDK 27, java without -ea):
// total(-1) = -2.50
// vacuous assertThat passed
// real assertion: expected: 4.00  but was: 5.00
// with java -ea:
// Exception in thread "main" java.lang.AssertionError: qty must not be negative
```
*Production runs without -ea, so the negative quantity sails through. The bare assertThat passes for any value; the real assertion compares values, so its wrong expectation (4.00 against 5.00) fails.*

Finally, tests can pass only on the author's machine. Lesson 8 showed output that depends on the default locale, lesson 9 code that depends on the default time zone, and lesson 10 iteration order that is unspecified. A test that asserts `String.format("%.2f", x)` equals "1.50", or compares `map.toString()` with a literal, encodes the developer's environment. Run the suite at least once with `-Duser.language=tr -Duser.country=TR -Duser.timezone=America/New_York` and on a second JDK version.

> **warn:** For every generated test: does the file name match a Surefire include pattern? Do all JUnit imports come from one generation (`org.junit.jupiter.api` or `org.junit`, not both)? Does every `assertThat` end in a matcher, every `verify` name a method, every expected exception use `assertThrows`? Is production behavior validated by `assert`? Compare the test count before and after the change, and mutate one line of the code under test to see whether any test fails.

> **key:** A green build proves only that the tests that ran did not fail. Check that the new tests ran (count them), that each one can fail (break the code and watch it go red), and that nothing relies on `assert`, the default locale, zone or hash order.

**Quiz:** A generated service validates input with `assert amount > 0 : "amount must be positive";` and its unit tests, run by Maven Surefire, include a test that a negative amount is rejected. That test passes. What happens in production, started with plain `java -jar app.jar`?
A. Negative amounts are rejected with AssertionError, as in the tests
B. Negative amounts are rejected with IllegalArgumentException
C. The JVM refuses to start, because assertions need -ea
D. Negative amounts are accepted: assertions are disabled by default, and Surefire enabled them only for the tests

*Answer:* D. Negative amounts are accepted: assertions are disabled by default, and Surefire enabled them only for the tests. Assertions are off unless the JVM is started with `-ea`, and a disabled `assert` has no effect at all (JLS 14.10). Surefire's `enableAssertions` defaults to true, so the test saw the check that production never runs. Validate with an explicit `if` and `throw new IllegalArgumentException(...)`.

## Lesson 24: A Java review checklist for generated code

The bugs in this course share a shape: the code is idiomatic, compiles cleanly, and passes tests built from small numbers, unique keys, string literals, one thread and the developer's locale. A review has to supply the inputs the tests did not. This lesson collects what to look for, and which tool catches what.

For the language-independent part (invented APIs, swallowed errors, weak tests), see *Reviewing AI-generated code: the bugs that look right*. For security classes such as injection and deserialization, see *Secure code review: spot the bug in Python, Go, JS, C and Rust* and *Injection: when data becomes code*.

**Animation: How the bugs in this course showed up when we ran them**
1. Every runnable example in this course was compiled with javac -Xlint:all and run on OpenJDK 27. Sort the bugs by how they announced themselves.
2. The compiler warned about a handful: lossy compound assignments and shifts, equals without hashCode, raw and unchecked operations, finally blocks that cannot complete normally, and synchronizing on a boxed value.
3. Some threw, but only on the right input: a null map value, a list with many ties, a duplicate key, a division that does not terminate. Typical test data misses them.
4. The rest produced wrong answers with no signal from javac or the JVM. A reviewer who knows the rule, or a bug-pattern checker such as Error Prone, has to catch these.

**Values and equality**

1. `==` or `!=` between `Integer`, `Long`, `String` or other objects: should it be `equals` or `Objects.equals`? (lesson 1)
2. Wrapper types that can be null flowing into `int` contexts, especially `cond ? wrapper : 0` and `int x = map.get(k)`. (lesson 2)
3. Keys passed to `get`, `remove`, `contains` whose static type differs from the element type; `list.remove(int)` on a `List<Integer>`. (lesson 2)
4. `equals` without `hashCode`; hash fields that change; records with array components. (lesson 3)
5. Comparators using subtraction or never returning 0; `compareTo` inconsistent with `equals` in sorted collections. (lesson 4)

**Numbers, text and time**

6. `int` products widened after the fact; `Math.abs` on hashes; `%` building indexes; computed shift distances; narrowing compound assignments. (lesson 5)
7. `double` for money; `new BigDecimal(double)`; `BigDecimal.equals`; `divide` without a rounding mode; the rounding rule. (lesson 7)
8. `YYYY`, `DD`, lowercase `mm`; case conversion and `String.format` without a `Locale`; `split` and `replaceAll` with non-regex intent; missing charsets. (lesson 8)

**Collections and types**

9. Removing inside for-each; `Arrays.asList`, `subList` and unmodifiable views treated as copies; `List.of` with nulls. (lesson 10)
10. Unchecked casts, raw types and `@SuppressWarnings("unchecked")`. (lesson 11)

**Concurrency and control flow**

11. Every variable shared between threads: name its happens-before edge. Plain `boolean` flags, lazy singletons, objects published through plain fields. (lesson 12)
12. `count++` on shared fields; get-then-put on concurrent maps; `computeIfAbsent` that recurses; shared `SimpleDateFormat`. (lesson 13)
13. Futures nobody reads; swallowed `InterruptedException`; pooled virtual threads; pinning advice from before JDK 24. (lesson 15)
14. `return` in `finally`; resources without try-with-resources, including `Files.lines`. (lesson 17)
15. `toMap` without a merge function or with nullable values; side effects in `peek`, `map` or parallel `forEach`; reused streams; `orElse` with an expensive argument. (lesson 18)
16. Overridable calls or `this` leaks in constructors; static fields that depend on later static fields. (lesson 19)

**Bits, time, locks and pools**

17. Bytes widened into `int` (`toHexString(b)`, `(byte) in.read()`); a single `read(buf)` assumed to fill the buffer; `(low + high) / 2`; `Double.MIN_VALUE` as a seed; `int / int` assigned to a `double`. (lesson 6)
18. `TimeZone.getTimeZone` on a config string; three-letter zone IDs; `plusHours(24)` where a calendar day was meant, or the reverse; `ofPattern` used to validate input; `now()` without a `Clock`; `currentTimeMillis` for timeouts; epoch numbers without a unit. (lesson 9)
19. Nested locks without one global order; `synchronized` on boxed values or string literals; `lock()` not followed by `try`; `wait` outside `while`; `release()` in a `finally` whose acquire may have failed. (lesson 14)
20. Periodic tasks without a catch-all; `ThreadPoolExecutor` with an unbounded queue; `supplyAsync` around blocking calls without an executor; `instanceof` in `exceptionally`; `ThreadLocal` or MDC values never removed. (lesson 16)

**Versions, frameworks and tests**

21. `-source/-target` without `--release`; APIs newer than the oldest runtime; invented methods; `javax.xml.bind`, `setAccessible` on JDK classes, `new URL(...)`; switches on a nullable selector and enum switch statements without all cases. (lesson 20)
22. Spring `@Transactional`, `@Async` or `@Cacheable` methods called through `this`; checked exceptions out of `@Transactional` without `rollbackFor`; `@Async void`; request state in singleton bean fields. (lesson 21)
23. `rs.getInt` on nullable columns; `@Enumerated` without `EnumType.STRING`; loops over EAGER or LAZY associations; Lombok `@Data` or `@Builder` on entities; untyped JSON numbers, nulls into primitives and mapper defaults that differ between Jackson 2 and 3. (lesson 22)
24. Test classes Surefire will not pick up; JUnit 4 and Jupiter imports mixed; `assertThat` without a matcher; `assert` used for validation; tests tied to locale, zone or hash order. (lesson 23)

**Errors and runtime**

25. Exceptions logged as `e.getMessage()` or rethrown without the cause; ignored results from immutable types and `File` methods; child processes whose output is never read; HTTP calls without timeouts. (lesson 17)
26. Container memory: the [java manual](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html) gives `-XX:MaxRAMPercentage` a default of 25 percent of the memory available to the JVM, so a container JVM without heap settings uses a quarter of its limit for heap. Choose the percentage on purpose, and remember the heap is not the JVM's only memory (metaspace and thread stacks have their own options).
27. Performance claims based on a hand-written timing loop: warm-up and dead-code elimination by the JIT make such numbers unreliable. Ask for a [JMH](https://github.com/openjdk/jmh) benchmark.

> **tip:** Automate the cheap part: compile with `javac -Xlint:all` and `--release`, failing on warnings; run [Error Prone](https://errorprone.info/bugpatterns) and [SpotBugs](https://spotbugs.readthedocs.io/en/latest/bugDescriptions.html), which name many bugs here (BoxedPrimitiveEquality, MisusedWeekYear, FutureReturnValueIgnored); test under `-Duser.language=tr`, a DST zone and the oldest supported JDK; feed large and negative numbers, nulls, duplicates, 0xFF bytes and more threads than cores.

> **key:** For each line of generated Java, ask which input the author's tests did not try: a value above 127, a null, a duplicate, a negative hash, a December date, a Turkish locale, a second thread, an exception in cleanup. Most of these bugs are visible in the code once you know the rule that produces them.

**Predict:** Review this generated snippet and list every bug before revealing:
```
Map<Long, Integer> stock = loadStock();
int qty = flag ? stock.get(id) : 0;      // id is an int
if (qty == 0) log.info("out of stock " +
    new SimpleDateFormat("YYYY-MM-dd").format(new Date()));
```

*Answer:* 1. `stock.get(id)` with an `int` boxes to `Integer`, which never equals a `Long` key, so it always returns null (lesson 2).
2. `flag ? stock.get(id) : 0` is a numeric conditional of type `int`, so the null is unboxed: `NullPointerException` whenever `flag` is true (lesson 2).
3. `YYYY` is the week-based year, wrong in the last days of December in the US locale (lesson 8).
4. A new `SimpleDateFormat` per call is thread-safe but wasteful; a shared one would not be safe. Prefer a constant `DateTimeFormatter` with `uuuu` or `yyyy` (lessons 8 and 13).

**Quiz:** Which of these bugs would `javac -Xlint:all` on OpenJDK 27 have reported?
A. Integer ids compared with ==
B. A record with a byte[] component used as a HashMap key
C. int total = 0; total += price * 1.08;
D. A non-volatile boolean stop flag

*Answer:* C. int total = 0; total += price * 1.08;. The `lossy-conversions` lint flags an implicit narrowing cast from `double` to `int` in a compound assignment, as in lesson 5. None of the other three produces a warning: they compile cleanly and need a reviewer or a targeted test.

**Quiz:** An assistant replaced a `HashMap` with a `ConcurrentHashMap` to fix lost counts and an occasional `ConcurrentModificationException` from a stats endpoint that iterates a counter map updated by many threads with `map.put(k, map.get(k) + 1)`. What should the review say?
A. Approve: ConcurrentHashMap makes the update atomic
B. Approve, but also make the map field volatile
C. The crash is gone but updates are still lost, and get can return null for new keys; use merge(k, 1, Integer::sum)
D. Reject: ConcurrentHashMap cannot store Integer values

*Answer:* C. The crash is gone but updates are still lost, and get can return null for new keys; use merge(k, 1, Integer::sum). Each single-key call on `ConcurrentHashMap` is atomic, the get-then-put pair is not, so increments are still lost (lesson 13). `map.get(k) + 1` also unboxes null for a key that is not there yet (lesson 2). `merge` fixes both in one atomic call.

**Quiz:** A diff adds `scheduler.scheduleAtFixedRate(this::syncPrices, 0, 1, MINUTES)` where `syncPrices` calls an HTTP API built with `HttpRequest.newBuilder(uri).build()`. Tests pass. What should the review ask for?
A. A try/catch that logs inside the task, since one exception stops all later runs, and a request timeout, since the default is to wait forever
B. Nothing: the scheduler retries failed runs automatically
C. Only a timeout; exceptions in scheduled tasks are printed by the default handler
D. Replace scheduleAtFixedRate with Thread.sleep in a loop, which is equivalent and simpler

*Answer:* A. A try/catch that logs inside the task, since one exception stops all later runs, and a request timeout, since the default is to wait forever. A periodic task that throws once has its later executions suppressed, and the exception stays inside a future nobody reads (lesson 16). An HTTP request without `timeout(...)` can block forever (lesson 17), and a blocked run also stops the schedule, because the next run waits for the current one to finish.

## Sources

- [JLS SE 27, chapter 5: Conversions and Contexts (boxing 5.1.7, unboxing 5.1.8)](https://docs.oracle.com/javase/specs/jls/se27/html/jls-5.html)
- [JLS SE 27, chapter 15: Expressions (15.17-15.29)](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html)
- [JLS SE 27, chapter 17: Threads and Locks (memory model)](https://docs.oracle.com/javase/specs/jls/se27/html/jls-17.html)
- [JLS SE 27, chapter 12: Execution (class and instance initialization)](https://docs.oracle.com/javase/specs/jls/se27/html/jls-12.html)
- [JLS SE 27, chapter 4: Types, Values, and Variables (erasure, raw types, heap pollution)](https://docs.oracle.com/javase/specs/jls/se27/html/jls-4.html)
- [JLS SE 27, chapter 14: Blocks and Statements (try, finally, try-with-resources)](https://docs.oracle.com/javase/specs/jls/se27/html/jls-14.html)
- [Java SE 27 API: Integer](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Integer.html)
- [Java SE 27 API: Object (equals and hashCode contracts)](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Object.html)
- [Java SE 27 API: Comparator](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Comparator.html)
- [Java SE 27 API: BigDecimal](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/math/BigDecimal.html)
- [Java SE 27 API: DateTimeFormatter](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- [Java SE 27 API: ConcurrentHashMap](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- [javac manual, Java SE 27 (-Xlint keys)](https://docs.oracle.com/en/java/javase/27/docs/specs/man/javac.html)
- [JEP 400: UTF-8 by Default](https://openjdk.org/jeps/400)
- [Java SE 27 API: ThreadPoolExecutor (queuing and pool sizing)](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [Java SE 27 API: CompletableFuture](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Java SE 27 API: ZonedDateTime (gaps and overlaps)](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/ZonedDateTime.html)
- [Java SE 27 API: InputStream](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/io/InputStream.html)
- [JEP 247: Compile for Older Platform Versions (--release)](https://openjdk.org/jeps/247)
- [Spring Framework reference: Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Java SE 27 API: java.sql.ResultSet](https://docs.oracle.com/en/java/javase/27/docs/api/java.sql/java/sql/ResultSet.html)
- [Maven Surefire: inclusions and exclusions of tests](https://maven.apache.org/surefire/maven-surefire-plugin/examples/inclusion-exclusion.html)
- [SpotBugs bug descriptions](https://spotbugs.readthedocs.io/en/latest/bugDescriptions.html)
- [Error Prone bug patterns](https://errorprone.info/bugpatterns)
