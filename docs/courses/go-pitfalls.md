# Go pitfalls: nil interfaces, slice aliasing, goroutine leaks

Spot the Go bugs that compile cleanly: shadowed errors, typed nils, aliasing, receivers, go.mod semantics, defer, leaks, sync, the memory model, context, net/http, database/sql, conversions and tests.

Systems foundations · Core · 24 lessons · about 315 minutes · https://devdump.katkode.com/courses/go-pitfalls

Why it matters: Typed nils inside interfaces, append aliasing, unsynchronized maps, leaked goroutines, defer in loops, shadowed errors and context misuse are Go bugs that compile cleanly and pass simple tests.

Prerequisites: [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Explain why := in an inner block, a typed nil in an interface, or %v in Errorf breaks error handling
- Predict when append, range, receivers and struct copies share or copy memory, and fix aliasing bugs
- Explain how go.mod's go and godebug lines change loop variables, panic(nil), ServeMux patterns, rand.Seed and timers
- Trace defer, panic and recover across functions and goroutines
- Find goroutine leaks, WaitGroup races and copied or re-entered mutexes in a diff
- Use the Go memory model's happens-before rules to judge whether shared state is synchronised
- Spot silent integer, float, string, time and encoding/json conversions that lose data
- Review handlers, database code and tests with go vet, -race, linters and a checklist of semantic bugs

## Lesson 1: Why Go bugs compile: zero values and the review toolbox

Go's compiler is strict. An unused variable or import is an error, types must match exactly, and there are no implicit numeric conversions. So it is tempting to believe that Go code which compiles is mostly right. It is not. Here is a 20-line program that compiles cleanly and crashes on its first run:

```
package main

import (
	"errors"
	"fmt"
)

type RateLimited struct{ RetryAfter int }

func (e *RateLimited) Error() string { return fmt.Sprintf("rate limited, retry in %ds", e.RetryAfter) }

func call() error { return fmt.Errorf("call api: %w", &RateLimited{RetryAfter: 30}) }

func main() {
	err := call()
	var byValue RateLimited
	fmt.Println("As(&value):", errors.As(err, &byValue)) // wrong target type
	var byPtr *RateLimited
	fmt.Println("As(&ptr):  ", errors.As(err, &byPtr), byPtr.RetryAfter)
}

$ go run .
panic: errors: *target must be interface or implement error

goroutine 1 [running]:
errors.As({0x104720bd8, 0x140000a2080}, {0x1047099c0, 0x14000088040})
...
```
*Every program in this course was run with Go 1.24.2 on darwin/arm64; outputs are copied from the terminal (long paths shortened to ...). The current release in December 2026 is Go 1.27; later changes that affect a bug are noted where they apply.*

**What happened.** `errors.As` looks through an error chain for an error of a given type and copies it into a target variable. Its [documentation](https://pkg.go.dev/errors#As) says it "panics if target is not a non-nil pointer to either a type that implements error, or to any interface type". `Error` is declared on `*RateLimited` (a pointer receiver), so a plain `RateLimited` value is not an error, and `&byValue` is the wrong kind of target. The compiler cannot object: `As` takes its target as `any`, the empty interface that accepts every type.

The bug is invisible to the type checker but not to Go's own linter. `go vet` runs a set of analyzers over the code, and one of them, `errorsas`, knows the rule:

```
$ go vet .
# example.com/errsas
# [example.com/errsas]
./main.go:17:29: second argument to errors.As must be a non-nil pointer to either a type that implements error, or to any interface type
```
*go vet reports the line and the rule. The fix (lesson 4) is a target of type *RateLimited.*

This course is about that class of bug: code that compiles, reads correctly and passes a happy-path test, but is wrong because of how Go actually evaluates it. Each lesson shows code of the kind an assistant writes, asks you to find the problem, explains the rule in the [language specification](https://go.dev/ref/spec) or standard library docs that causes it, and shows the fix and the tool (if any) that would have caught it. The language-independent habits (invented APIs, swallowed errors, tests that test nothing) are in the course *Reviewing AI-generated code: the bugs that look right*; this one is Go specifics.

**Zero values.** Go never leaves a variable uninitialized. The [spec](https://go.dev/ref/spec#The_zero_value) says a variable with no explicit initial value gets its type's zero value: `false` for booleans, `0` for numbers, `""` for strings, and `nil` for pointers, functions, interfaces, slices, channels and maps. [Effective Go](https://go.dev/doc/effective_go#allocation_new) encourages designs where the zero value is ready to use. The catch is that the nil kinds behave very differently when you use them, so a forgotten initialization fails in different ways:

**Animation: What each zero value does when you use it**
1. Every type has a zero value. Numbers and strings are simply usable. The last five columns are all nil, yet each nil kind has its own rules.
2. Safe reads: a nil slice has length 0, ranges zero times and accepts append; a nil map reads as empty (the spec: "equivalent to an empty map except that no elements may be added").
3. Panics: dereferencing a nil pointer, calling a nil func, assigning to a nil map, and indexing a nil slice, read or write (length 0, so any index is out of range; the ok read cell means len, range and append).
4. The quiet one: sending to or receiving from a nil channel blocks forever. No panic, no error: a goroutine simply stops (lesson 13).

**The review toolbox.** Four tools see different things:

1. **The compiler** checks types, unused names and some constant overflow. It knows nothing about what a function expects at run time.
2. **`go vet`** runs heuristic analyzers (33 are listed by `go tool vet help` in Go 1.24.2: `printf`, `copylocks`, `lostcancel`, `loopclosure` and more). Its [docs](https://pkg.go.dev/cmd/vet) warn that it "uses heuristics that do not guarantee all reports are genuine problems", and silence proves nothing.
3. **The race detector** (`go test -race`, `go run -race`) reports data races that actually happen during that run ([race detector article](https://go.dev/doc/articles/race_detector)).
4. **You.** Most bugs in this course are invisible to all three tools.

**Plain `go test` runs only part of vet.** `go help test` (Go 1.24): "Only a high-confidence subset of the default go vet checks are used. That subset is: atomic, bool, buildtags, directive, errorsas, ifaceassert, nilfunc, printf, stringintconv, and tests." Go 1.27 adds `stdversion`. So `copylocks`, `lostcancel`, `httpresponse` and most other analyzers in this course run only when CI calls `go vet ./...` explicitly (lesson 23).

Two linters go further. [staticcheck](https://staticcheck.dev/docs/checks/) has checks such as SA4005 (a field assignment on a value receiver) and SA1019 (deprecated APIs). [golangci-lint](https://golangci-lint.run/docs/linters/) bundles staticcheck and vet with smaller linters named after bugs in this course: `makezero`, `bodyclose`, `sqlclosecheck`, `rowserrcheck`, `nilerr`, `errorlint`, `exhaustive`, `recvcheck`. Each lesson names the tool that would have caught its bug, or says that none does.

Some Go bugs are taught elsewhere and only recalled here: writes to a nil map, `fatal error: concurrent map writes`, errors discarded with `_`, `text/template` versus `html/template`, and race detector basics are in *Secure code review: spot the bug in Python, Go, JS, C and Rust*. One habit to start now: **read the `go` line in `go.mod` first**. The language version declared there changes how loops behave (lesson 9), several standard library defaults (lesson 10) and, on toolchains before Go 1.27, how timers behave (lesson 13).

> **key:** Compiling is not evidence of correctness in Go. For every diff: run `go vet ./...` and `go test -race ./...`, check the `go` line in `go.mod`, and then read for the semantic bugs no tool reports.

**Quiz:** Which tool would have caught the errors.As bug above before the program ran?
A. The compiler, as a type error
B. go vet, through its errorsas analyzer
C. The race detector
D. None of them: only running the code finds it

*Answer:* B. go vet, through its errorsas analyzer. errors.As takes any, so the compiler accepts every target. go vet's errorsas analyzer checks that the target is a non-nil pointer to an error type or interface. The race detector only watches concurrent memory accesses.

**Quiz:** Which of these statements panics when the variable holds its zero value?
A. n := len(s) for a nil slice s
B. v := m["k"] for a nil map m
C. s = append(s, 1) for a nil slice s
D. m["k"] = 1 for a nil map m

*Answer:* D. m["k"] = 1 for a nil map m. A nil map reads as empty but no elements may be added, so the assignment panics. len of a nil slice is 0 and append allocates a new array, so both are fine.

## Lesson 2: Shadowing with := : the error that never leaves the block

Start with three lines. `x := 1`, then inside an `if` block `x := 2` (used there), then after the block `fmt.Println(x)`. It prints 1. The inner `:=` did not change `x`; it declared a second, unrelated variable that happens to share the name and lives only inside the block. The outer `x` is said to be **shadowed** inside that block: the inner declaration hides it there.

The [spec](https://go.dev/ref/spec#Declarations_and_scope) allows this on purpose: "An identifier declared in a block may be redeclared in an inner block." The rule for `:=` ([short variable declarations](https://go.dev/ref/spec#Short_variable_declarations)) is the part to memorise: `:=` may *reuse* an existing variable only if it was declared "earlier in the same block ... with the same type, and at least one of the non-blank variables is new". In any inner block, `:=` always makes new variables.

**Predict:** In the function below, load(-2) fails. What does processAll return?

```
var err error
for _, id := range ids {
	name, err := load(id)
	if err != nil {
		break
	}
	fmt.Println("loaded", name)
}
return err
```

*Answer:* It returns nil. The loop body is an inner block, so `name, err := load(id)` declares a new `err` each iteration. The `break` leaves the loop with the failure stored only in that inner variable, which then goes out of scope. The outer `err` was never assigned.

**Animation: Two variables called err**
1. The function declares err in the function body block. It is nil.
2. First iteration: := inside the loop body declares name and a NEW err. load(1) succeeds.
3. Second iteration: a fresh inner err receives "negative id". The if sees it and breaks.
4. After the loop the inner err is out of scope. return err reads the outer one, still nil. The caller believes every id loaded.

```
func processAll(ids []int) error {
	var err error
	for _, id := range ids {
		name, err := load(id) // := declares a NEW err inside the loop body
		if err != nil {
			break
		}
		fmt.Println("loaded", name)
	}
	return err // the outer err: never assigned
}

func main() {
	err := processAll([]int{1, -2, 3})
	fmt.Println("err:", err)
}

$ go run .
loaded user-1
err: <nil>
```
*Both err variables are used, so the compiler has nothing to complain about.*

Why nothing complains: the inner `err` is used (by the `if`) and the outer one is used (by `return`), so the "declared and not used" error never fires. The fix is to assign instead of declare (declare `var name string` before the loop and write `name, err = load(id)`), or better, to return at the point of failure: `return fmt.Errorf("load %d: %w", id, err)`. Returning early also keeps the error's context.

The same mechanism breaks package-level setup. Generated initialisation code often looks like this:

```
type DB struct{ dsn string }

func open(dsn string) (*DB, error) { return &DB{dsn: dsn}, nil }

var db *DB // package-level handle used by every request

func setup() error {
	db, err := open("postgres://localhost/app") // new local db shadows the global
	if err != nil {
		return err
	}
	log.Println("connected to", db.dsn)
	return nil
}

func main() {
	if err := setup(); err != nil {
		log.Fatal(err)
	}
	fmt.Println("global db is nil:", db == nil)
	fmt.Println(db.dsn)
}

$ go run .
2026/12/31 04:27:10 connected to postgres://localhost/app
global db is nil: true
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x2 addr=0x0 pc=0x1007672dc]

...
```
*The log line proves the connection worked, which makes the later nil pointer harder to trace back.*

Inside `setup`, `db, err := ...` is in the function's block, not the package block, so `db` is a brand-new local. The global stays nil until the first request dereferences it, far from the cause. Look for this wherever a function is meant to fill a package variable: `db`, `logger`, `cfg`, `client`.

Go does catch one variant. With named results, a bare `return` under a shadowing declaration is rejected. The spec permits this as an "implementation restriction" when "a different entity ... with the same name as a result parameter is in scope at the place of the return" ([return statements](https://go.dev/ref/spec#Return_statements)):

```
package main

import "strconv"

func parse(s string) (n int, err error) {
	if s != "" {
		n, err := strconv.Atoi(s)
		if err != nil {
			return
		}
		_ = n
	}
	return
}

func main() { parse("x") }

$ go run .
# example.com/shadowret
./main.go:9:4: result parameter n not in scope at return
	./main.go:7:3: inner declaration of var n int
./main.go:9:4: result parameter err not in scope at return
	./main.go:7:6: inner declaration of var err error
```
*The gc compiler refuses a bare return when a result name is shadowed. A return with explicit values (return n, err) is accepted and reads the inner variables.*

**Tools.** `go vet` does not check shadowing. The separate [shadow analyzer](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/shadow) does (it flags "a variable declared in an inner scope with the same name and type as a variable in an outer scope"), but it is not part of `go vet`'s default set and it is noisy, because shadowing `err` in a short `if` is idiomatic. In review, scan every `:=` inside an `if`, `for`, `switch`, `select` or closure body and ask: does this name already exist outside, and did the author mean to update it?

**The opposite mistake: one `err` shared with a goroutine.** Shadowing creates a second variable where one was meant. Closures can do the reverse: a goroutine that *assigns* (`=`) to the enclosing function's `err` while the function also assigns it. That is a data race (lesson 15), and one of the two errors is lost. Uber's study of races in its Go code, [A Study of Real-World Data Races in Golang](https://arxiv.org/abs/2204.00764) (PLDI 2022), lists this "idiomatic err variable capture" as a common pattern. Here `loadPrefs` fails and the function reports success:

```
func main() {
	var err error
	var user, prefs string
	var wg sync.WaitGroup
	wg.Add(1)
	go func() {
		defer wg.Done()
		user, err = loadUser() // writes the outer err
	}()
	prefs, err = loadPrefs() // the parent writes it too
	wg.Wait()
	fmt.Printf("user=%q prefs=%q err=%v\n", user, prefs, err)
}

$ go run -race .
==================
WARNING: DATA RACE
Write at 0x00c0000b0010 by goroutine 6:
  main.main.func1()
Previous write at 0x00c0000b0010 by main goroutine:
  main.main()
Goroutine 6 (running) created at:
  main.main()
==================
user="ana" prefs="" err=<nil>
Found 1 data race(s)
exit status 66
```
*The goroutine's err = nil landed after the parent's err = "prefs: timeout". Without -race, five runs printed the same wrong line and no warning. Give each goroutine its own variables and collect results through a channel or errgroup (lesson 16).*

> **warn:** `:=` in an inner block never assigns to an outer variable. A `break` or fall-through after an inner `x, err := ...` loses `err`, and `db, err := open()` inside a function never sets a package-level `db`.

**Quiz:** In one block: a, err := f() then b, err := g(). Which is true of the second statement?
A. It declares b and assigns to the existing err
B. It does not compile, because err already exists
C. It declares a new err that shadows the first
D. It declares b and discards g's error

*Answer:* A. It declares b and assigns to the existing err. In the same block, := may redeclare a variable if at least one name on the left is new (b). Redeclaration does not create a variable; it assigns to the original err. Shadowing only happens across blocks.

**Quiz:** Which change fixes processAll most robustly?
A. Rename the inner variable to err2
B. Add _ = err after the loop
C. Return fmt.Errorf("load %d: %w", id, err) inside the if instead of break
D. Run go vet before merging

*Answer:* C. Return fmt.Errorf("load %d: %w", id, err) inside the if instead of break. Returning at the point of failure removes the need to carry err out of the loop, and wrapping with %w keeps the id and the original error. Renaming still leaves the outer err unassigned; go vet does not check shadowing.

## Lesson 3: Typed nil: a nil pointer inside an interface is not nil

Two lines that disagree: store a nil `*int` in a variable of type `any`, and the pointer compares equal to nil while the interface does not.

```
package main

import "fmt"

func main() {
	var p *int     // a nil pointer
	var x any = p  // store it in an interface
	fmt.Println(p == nil, x == nil)
}

$ go run .
true false
```

The reason is how interface values are built. The [Go FAQ](https://go.dev/doc/faq#nil_error) explains that an interface value has two parts, "a type T and a value V". It is nil "only if the V and T are both unset". Store a nil pointer of type `*int` and you get (T=`*int`, V=nil): a non-nil interface holding a nil pointer. The comparison `x == nil` asks "are both words empty?", and the type word is not.

**Animation: An interface is a (type, value) pair**
1. var err error: both words are empty. This is the only nil interface, so err == nil is true.
2. return verr, where verr is a `*ValidationError` that was never set: the value word is a nil pointer, but the type word now says `*ValidationError`.
3. err == nil compares both words with an empty interface. The type word differs, so the answer is false even though the pointer inside is nil.
4. The fix returns a literal nil on success, so both words stay empty and the caller's check works.

**Predict:** validate below returns a *ValidationError variable that is only set on failure. What happens for validate("ana"), a valid name?

```
func validate(name string) error {
	var verr *ValidationError
	if name == "" {
		verr = &ValidationError{Field: "name"}
	}
	return verr
}
```

*Answer:* The caller sees a non-nil error for every valid name, so every request is rejected. Worse, the error's `Error` method dereferences a nil pointer when called directly. The run below shows both, and one more twist: `fmt` prints the value as `<nil>`.

```
// validate returns a *ValidationError when the name is empty.
func validate(name string) error {
	var verr *ValidationError
	if name == "" {
		verr = &ValidationError{Field: "name"}
	}
	return verr // a nil *ValidationError, wrapped in a non-nil error
}

func main() {
	err := validate("ana")
	fmt.Println("err == nil:", err == nil)
	fmt.Printf("dynamic type %T, printed as %v\n", err, err)
	if err != nil {
		fmt.Println("request rejected:", err.Error())
	}
}

$ go run .
err == nil: false
dynamic type *main.ValidationError, printed as <nil>
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x2 addr=0x0 pc=0x10443a06c]

goroutine 1 [running]:
main.(*ValidationError).Error(...)
...
```

Note the middle line. `%v` printed `<nil>`, so a log line would claim there was no error while the code took the error branch. That is documented behaviour: the [fmt docs](https://pkg.go.dev/fmt) say that if an `Error` or `String` method panics because of a nil receiver, "the output is the undecorated string, "<nil>"". Then `err.Error()` called directly has no such protection, and `e.Field` dereferences nil.

**The fix**: never return a concrete pointer variable through an interface result. Return the literal `nil` on success, and make functions that return errors declare the result type as `error`, not `*MyError` (a `*MyError` result assigned to an `error` variable by the caller recreates the bug).

```
func validate(name string) error {
	if name == "" {
		return &ValidationError{Field: "name"}
	}
	return nil // an untyped nil: the interface itself is nil
}

func main() {
	fmt.Println(validate("ana") == nil, validate(""))
}

$ go run .
true invalid name
```

The same trap applies to any interface: an `io.Reader` holding a nil `*bytes.Buffer`, a `http.Handler` holding a nil `*MyHandler`. A nil pointer *receiver* can be legitimate (methods on `*T` may be called on a nil `*T` and can check for it), which is exactly why the runtime cannot reject it for you.

A related trap is the **type assertion** `x.(T)`, which extracts a concrete type from an interface. The [spec](https://go.dev/ref/spec#Type_assertions) says that if the assertion is false, "a run-time panic occurs", unless you use the two-result form `v, ok := x.(T)`:

```
package main

import "fmt"

func main() {
	var v any = "42" // e.g. a value decoded from JSON or a context
	n, ok := v.(int)
	fmt.Println(n, ok)
	m := v.(int) // single-value form panics on mismatch
	fmt.Println(m)
}

$ go run .
0 false
panic: interface conversion: interface {} is string, not int
...
```
*Values from JSON decoded into any, context values and map[string]any configs are the usual sources. JSON numbers decode as float64, not int (lesson 22).*

> **key:** An interface is nil only when its type and value are both unset. In review, look for functions with an `error` (or other interface) result that return a pointer variable instead of a literal `nil`, and for single-result type assertions on data from outside the program.

**Quiz:** func find() *NotFound returns nil. The caller writes var err error = find(); if err != nil { ... }. What happens?
A. It does not compile: *NotFound is not error
B. The if body is skipped, because the pointer is nil
C. The if body runs, because err holds a typed nil *NotFound
D. It panics at the assignment

*Answer:* C. The if body runs, because err holds a typed nil *NotFound. Assigning the `*NotFound` result to an error variable stores (T=`*NotFound`, V=nil). That interface is not nil, so the check succeeds. Declare find's result as error and return a literal nil.

**Quiz:** A config value is read as v := cfg["port"] from a map[string]any filled by encoding/json. Which line is safe?
A. port, ok := v.(int)
B. port := v.(int)
C. port := int(v)
D. port := v.(int) after checking v != nil

*Answer:* A. port, ok := v.(int). The two-result form never panics; ok reports whether the dynamic type matched. Here it would be false, because JSON numbers decode into float64. The code must then handle float64 (assert it and convert with a range check). int(v) does not compile on an interface, and v.(int) panics whether or not v was checked for nil, because the dynamic type is float64.

## Lesson 4: Errors: %w versus %v, errors.Is, errors.As and == panics

Go errors are ordinary values of the interface type `error`. Code adds context by wrapping: `fmt.Errorf("find %q: %w", k, err)`. The [fmt docs](https://pkg.go.dev/fmt#Errorf) say that with a `%w` verb "the returned error will implement an Unwrap method returning the operand". With `%v` you get a new error whose text happens to contain the old one, and no link back. The two lines print identically:

```
var ErrNotFound = errors.New("not found")

func findV(k string) error { return fmt.Errorf("find %q: %v", k, ErrNotFound) }
func findW(k string) error { return fmt.Errorf("find %q: %w", k, ErrNotFound) }

func main() {
	ev, ew := findV("ana"), findW("ana")
	fmt.Println(ev)
	fmt.Println(ew)
	fmt.Printf("%%v: == %v  Is %v\n", ev == ErrNotFound, errors.Is(ev, ErrNotFound))
	fmt.Printf("%%w: == %v  Is %v\n", ew == ErrNotFound, errors.Is(ew, ErrNotFound))

	_, err := os.Open("/no/such/file")
	fmt.Println(err)
	fmt.Println("== fs.ErrNotExist:", err == fs.ErrNotExist, " Is:", errors.Is(err, fs.ErrNotExist))
	var pe *fs.PathError
	if errors.As(err, &pe) {
		fmt.Println("As *fs.PathError: op =", pe.Op, " path =", pe.Path)
	}
}

$ go run .
find "ana": not found
find "ana": not found
%v: == false  Is false
%w: == false  Is true
open /no/such/file: no such file or directory
== fs.ErrNotExist: false  Is: true
As *fs.PathError: op = open  path = /no/such/file
```

Three lessons in one run. First, `==` compares interface values, so once an error is wrapped, `err == ErrNotFound` is false whichever verb was used. Second, [errors.Is](https://pkg.go.dev/errors#Is) walks the chain of `Unwrap` calls; an error matches "if it is equal to that target or if it implements a method Is(error) bool such that Is(target) returns true". With `%v` the chain is cut and `Is` fails too. Third, standard library errors are already wrapped: `os.Open` returns a `*fs.PathError`, so comparing with `==` against `fs.ErrNotExist` is false.

**Animation: What errors.Is walks**
1. With %v the new error stores only text. There is no Unwrap, so errors.Is(err, ErrNotFound) has nowhere to go and returns false.
2. With %w the error keeps a pointer to ErrNotFound. errors.Is calls Unwrap and finds it. == still compares only the outer value.
3. os.Open wraps the system call error in a *fs.PathError (operation, path, cause). errors.Is unwraps to syscall.Errno ENOENT.
4. ENOENT is not ErrNotExist, but syscall.Errno has an Is method that reports ENOENT as matching fs.ErrNotExist (Go source, syscall_unix.go). That is the "implements Is" clause of the docs.

**errors.As** extracts a typed error from the chain so you can read its fields. The target must be a pointer to the type actually stored. Many custom errors use pointer receivers and are created with `&T{...}`, so the stored type is `*T` and the target is a `**T`: declare `var rl *RateLimited` and pass `&rl`. Lesson 1's version passed `&byValue`, a pointer to a plain `RateLimited` value, which panicked and which `go vet` flags. The corrected program: Since [Go 1.26](https://go.dev/doc/go1.26#errorspkgerrors) the generic `errors.AsType[*RateLimited](err)` returns the match and a bool. The type is a type argument constrained to `error`, so a wrong one such as `RateLimited` is a compile error instead of a run-time panic.

```
type RateLimited struct{ RetryAfter int }

func (e *RateLimited) Error() string { return fmt.Sprintf("rate limited, retry in %ds", e.RetryAfter) }

func call() error { return fmt.Errorf("call api: %w", &RateLimited{RetryAfter: 30}) }

func main() {
	err := call()
	var rl *RateLimited // the type actually stored in the chain is *RateLimited
	if errors.As(err, &rl) {
		fmt.Println("retry after", rl.RetryAfter, "s;", err)
	}
}

$ go run .
retry after 30 s; call api: rate limited, retry in 30s
```

**Comparing errors can panic.** `==` on interfaces compares dynamic types and then values. The [spec](https://go.dev/ref/spec#Comparison_operators): "A comparison of two interface values with identical dynamic types causes a run-time panic if that type is not comparable." Slices, maps and funcs are not comparable, and neither is a struct containing one. An error type with a `[]string` field, compared with `==`, takes down the process. Interface-keyed maps (`map[any]bool`) have the same rule ([map types](https://go.dev/ref/spec#Map_types)): a slice stored as a key panics with `hash of unhashable type []int`. `errors.Is` checks whether the target's type is comparable before using `==` (see `isComparable` in the Go source of [errors](https://pkg.go.dev/errors#Is)).

```
package main

import "fmt"

type MultiError struct{ Errs []string }

func (m MultiError) Error() string { return fmt.Sprint(m.Errs) }

func main() {
	seen := map[any]bool{}
	seen["a"] = true
	seen[42] = true
	fmt.Println(len(seen))

	var e1 error = MultiError{Errs: []string{"x"}}
	var e2 error = MultiError{Errs: []string{"x"}}
	fmt.Println("comparing errors...")
	fmt.Println(e1 == e2)
}

$ go run .
2
comparing errors...
panic: runtime error: comparing uncomparable type main.MultiError

goroutine 1 [running]:
...
```

Review rules for errors:

- `err == ErrX` is only correct if no layer wraps; prefer `errors.Is(err, ErrX)` everywhere.
- `strings.Contains(err.Error(), "not found")` breaks on any rewording; ask for a sentinel or type.
- A `%v` in `fmt.Errorf` with an error operand is a deliberate break of the chain (sometimes right at an API boundary, usually an accident).
- Since [Go 1.20](https://go.dev/doc/go1.20) an error may wrap several errors (`errors.Join`, or several `%w` verbs); `Is` and `As` search all branches.
- Since [Go 1.27](https://go.dev/doc/go1.27#vet), vet's printf check reports `%w` applied to a `*E` when `E` itself implements `error`, a pointer that breaks type assertions and `errors.Is`.
- A result used before its error is checked (`f, err := os.Open(p); name := f.Name(); if err != nil ...`) is a bug even when it runs. Go 1.21 to 1.24 had a compiler bug that could delay the nil check so such code did not panic; [Go 1.25](https://go.dev/doc/go1.25#nil-pointer-bug) fixed it, and the same code now panics.

**Errors that turn into success.** Two return statements look like error handling and are the opposite. `if err != nil { return nil }` in a function returning `error` reports success on failure; it often appears after an assistant "fixes" a compile error about an unused `err`. `return nil, nil` from a function returning `(*T, error)` tells the caller "no error" and hands it a nil pointer:

```
type Config struct{ Port int }

func loadConfig(path string) (*Config, error) {
	b, err := os.ReadFile(path)
	if err != nil {
		return nil, nil // "handled": no config, no error
	}
	var c Config
	if err := json.Unmarshal(b, &c); err != nil {
		return nil, err
	}
	return &c, nil
}

func saveConfig(path string, c *Config) error {
	b, err := json.Marshal(c)
	if err != nil {
		return nil // should be: return err
	}
	return os.WriteFile(path, b, 0o644)
}

func main() {
	fmt.Println("save:", saveConfig("/no/such/dir/x.json", &Config{Port: 1}))
	cfg, err := loadConfig("missing.json")
	if err != nil {
		fmt.Println("error:", err)
		return
	}
	fmt.Println("port:", cfg.Port)
}

$ go run .
save: open /no/such/dir/x.json: no such file or directory
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x2 addr=0x0 pc=0x100f74c44]

goroutine 1 [running]:
...
```
*saveConfig's json.Marshal branch would turn a failure into nil (not triggered in this run). loadConfig returned nil, nil for a missing file, so the caller's err check passed and cfg.Port dereferenced nil.*

golangci-lint's `nilerr` "Find[s] the code that returns nil even if it checks that the error is not nil", and `nilnil` "Checks that there is no simultaneous return of nil error and an invalid value". If "not found" is a normal outcome, say so in the API: return a sentinel such as `ErrNotFound`, or `(T, bool)`. staticcheck adds SA1032, "Wrong order of arguments to errors.Is": `errors.Is(ErrNotFound, err)` compiles and is almost always false.

> **warn:** One character decides whether callers can test an error: `%w` keeps the chain, `%v` flattens it to text. Code with `==` against a sentinel passes unit tests that return the sentinel directly and fails once a real layer wraps it.

**Quiz:** err := fmt.Errorf("query: %w", sql.ErrNoRows). Which check is true?
A. err == sql.ErrNoRows
B. Neither, because the text changed
C. Both
D. errors.Is(err, sql.ErrNoRows)

*Answer:* D. errors.Is(err, sql.ErrNoRows). The wrapper is a different value, so == is false. %w makes it implement Unwrap, and errors.Is follows that to sql.ErrNoRows.

**Quiz:** A custom error is returned as &TimeoutError{...}, and Error has a pointer receiver. Which errors.As call is correct?
A. var t TimeoutError; errors.As(err, &t)
B. var t *TimeoutError; errors.As(err, &t)
C. var t *TimeoutError; errors.As(err, t)
D. errors.As(err, TimeoutError{})

*Answer:* B. var t *TimeoutError; errors.As(err, &t). The chain holds a `*TimeoutError`, so the target must point to a `*TimeoutError` variable. A target of type `*TimeoutError` (the address of a value) panics because TimeoutError does not implement error; passing t itself hands As a nil pointer; TimeoutError{} is not a pointer at all. go vet's errorsas flags all three.

## Lesson 5: Slices share arrays: append aliasing and the three-index slice

Tiny example: `s := []int{1, 2, 3}`, `t := s[:2]`, `t[0] = 9`. Now `s[0]` is 9 too. A slice does not own its elements. The Go blog's [slices article](https://go.dev/blog/slices-intro) defines it: "A slice is a descriptor of an array segment. It consists of a pointer to the array, the length of the segment, and its capacity (the maximum length of the segment)." Assigning or passing a slice copies that three-word descriptor, called the **slice header**, never the array.

`append` is where this bites. The [spec](https://go.dev/ref/spec#Appending_and_copying_slices): "If the capacity of s is not large enough to fit the additional values, append allocates a new, sufficiently large underlying array ... Otherwise, append re-uses the underlying array." So whether `append` writes into memory that someone else can see depends on spare capacity, which depends on how the caller built the slice.

**Animation: Two appends, one spare slot**
1. base has length 2 and capacity 4: two elements in use, two spare slots in the same array.
2. a := withTriage(base). Capacity suffices, so append writes "triage" into slot 2 and returns a header of length 3 over the SAME array.
3. b := append(base, "urgent"). base still says length 2, so this append also writes slot 2, overwriting a's element.
4. Fix: base[:2:2] has capacity 2, so append(base[:2:2], "triage") must copy into a new array. c owns its slot; only d still writes base's spare slot.

```
package main

import "fmt"

// withTriage returns the tags plus a "triage" tag.
func withTriage(tags []string) []string {
	return append(tags, "triage")
}

func main() {
	base := make([]string, 0, 4)
	base = append(base, "go", "review")

	a := withTriage(base)       // writes "triage" into base's spare slot
	b := append(base, "urgent") // writes "urgent" into the SAME slot
	fmt.Println("a:", a)
	fmt.Println("b:", b)
	fmt.Println(len(base), cap(base), len(a), cap(a))

	// Fix: cap the slice so append must copy
	c := append(base[:len(base):len(base)], "triage")
	d := append(base, "urgent")
	fmt.Println("c:", c, "d:", d)
}

$ go run .
a: [go review urgent]
b: [go review urgent]
2 4 3 4
c: [go review triage] d: [go review urgent]
```
*a changed after it was returned. A test that passes a slice literal (capacity equal to length) never sees this, because then append always copies.*

The bug is not in `withTriage` alone or in the caller alone; it is in the combination, which is why it survives review of either half. How capacity grows when `append` must reallocate is an implementation detail not fixed by the spec, so never reason from "it probably reallocated".

The same aliasing appears when a function appends to a parameter and the caller keeps using its own header:

```
package main

import "fmt"

func addFour(s []int) {
	s = append(s, 4) // changes the local header; may write the shared array
}

func main() {
	s := make([]int, 3, 10)
	addFour(s)
	fmt.Println(s, len(s))
	fmt.Println(s[:4]) // reslicing up to cap reveals the write
}

$ go run .
[0 0 0] 3
[0 0 0 4]
```
*The caller's length is unchanged (the new header was dropped), but the 4 was written into the shared array.*

**Predict:** This backtracking function, a shape assistants produce often, should return all 8 subsets of [1 2 3]. What goes wrong?

```
if i == len(nums) {
	res = append(res, path)
	return
}
dfs(i + 1)
path = append(path, nums[i])
dfs(i + 1)
path = path[:len(path)-1]
```

*Answer:* `res = append(res, path)` stores a header that points into `path`'s backing array. Later appends to `path` overwrite those elements, so earlier "results" change after they were stored. The output below has duplicates and is missing `[3]`, `[2 3]` and `[1 3]`.

```
func subsets(nums []int) [][]int {
	var res [][]int
	var path []int
	var dfs func(i int)
	dfs = func(i int) {
		if i == len(nums) {
			res = append(res, path) // stores the slice header, not a copy
			return
		}
		dfs(i + 1) // skip nums[i]
		path = append(path, nums[i])
		dfs(i + 1) // take nums[i]
		path = path[:len(path)-1]
	}
	dfs(0)
	return res
}

func main() {
	fmt.Println(subsets([]int{1, 2, 3}))
}

$ go run .
[[] [2] [2] [1 2] [1] [1 2] [1 2] [1 2 3]]

// with res = append(res, slices.Clone(path)):
$ go run .
[[] [3] [2] [2 3] [1] [1 3] [1 2] [1 2 3]]
```
*slices.Clone (Go 1.21) copies the current elements at the moment the result is stored.*

**Fixes**, in order of preference:

- Copy where you store or return: `slices.Clone(s)`, or `append([]T(nil), s...)`.
- Limit capacity with a **full slice expression** `s[low:high:max]`. The [spec](https://go.dev/ref/spec#Slice_expressions) says it builds the same slice as `s[low:high]` but "controls the resulting slice's capacity" (max minus low), so the next append must allocate. `slices.Clip(s)` is `s[:len(s):len(s)]`.
- Document ownership: a function that appends to or keeps its argument should say so, and its callers must use the returned slice.
- `copy` is not `append`. The [spec](https://go.dev/ref/spec#Appending_and_copying_slices): "The number of elements copied is the minimum of len(src) and len(dst)", so `dst := make([]T, 0, len(src)); copy(dst, src)` copies nothing and returns 0. Allocate with a length, `make([]T, len(src))`; go vet is silent on this one.

**make with a length, then append.** `make([]T, n)` creates a slice of *length* n, all zero values ([spec](https://go.dev/ref/spec#Making_slices_maps_and_channels)); `append` adds after the last of them. Generated code that wants to preallocate writes `make([]T, len(x))` and then appends, producing n zero values followed by the real data. Downstream that shows up as empty strings in an SQL IN list or zero IDs in JSON:

```
func main() {
	ids := []int{7, 8, 9}
	out := make([]string, len(ids)) // length 3, not just capacity 3
	for _, id := range ids {
		out = append(out, strconv.Itoa(id))
	}
	fmt.Printf("len=%d %q\n", len(out), out)

	fixed := make([]string, 0, len(ids)) // length 0, capacity 3
	for _, id := range ids {
		fixed = append(fixed, strconv.Itoa(id))
	}
	fmt.Printf("len=%d %q\n", len(fixed), fixed)
}

$ go run .
len=6 ["" "" "" "7" "8" "9"]
len=3 ["7" "8" "9"]
```
*Preallocate capacity with make([]T, 0, n), or keep the length and assign out[i] = ... instead of appending. golangci-lint's makezero "Find[s] slice declarations with non-zero initial length".*

**Variadic calls share the caller's slice.** A function declared `func f(xs ...string)` receives a slice. Called as `f(s...)`, it gets *your* slice: the [spec](https://go.dev/ref/spec#Passing_arguments_to_..._parameters) says the argument "is passed unchanged as the value for a ...T parameter. In this case no new slice is created." Called with separate arguments, it gets a fresh one. So a helper that normalises its arguments in place silently edits the caller's data only for one calling style:

```
func normalize(tags ...string) []string {
	for i := range tags {
		tags[i] = strings.ToLower(tags[i]) // writes into the caller's array
	}
	return tags
}

func main() {
	orig := []string{"Go", "Rust"}
	norm := normalize(orig...)
	fmt.Println(norm, orig)

	orig2 := []string{"Go", "Rust"}
	norm2 := normalize(orig2[0], orig2[1]) // separate args: a new slice is built
	fmt.Println(norm2, orig2)
}

$ go run .
[go rust] [go rust]
[go rust] [Go Rust]
```
*Inside a variadic function, treat the parameter as borrowed: copy it (slices.Clone) before writing. A related vet check since Go 1.22, appends, reports append(s) with no values, which does nothing.*

> **key:** A slice is (pointer, length, capacity). `append` writes in place when capacity allows, so two slices derived from one base can overwrite each other. Copy when storing or returning a slice that the caller may keep appending to, and cap shared prefixes with `s[:n:n]`.

**Quiz:** prefix := make([]string, 1, 8); x := append(prefix, "a"); y := append(prefix, "b"). What is x[1]?
A. "a"
B. "b"
C. "" (empty)
D. It panics: index out of range

*Answer:* B. "b". prefix has spare capacity, so both appends write index 1 of the same array. The second write wins and x and y both show "b".

**Quiz:** Which expression guarantees that append(t, v) cannot overwrite elements visible through s?
A. t := s[:]
B. t := s[0:len(s)]
C. t := s
D. t := s[:len(s):len(s)]

*Answer:* D. t := s[:len(s):len(s)]. Only the full slice expression sets capacity equal to length, forcing append to allocate a new array. The others keep s's capacity.

## Lesson 6: Range copies, retained arrays and slices.Delete

A `for range` loop assigns each element to the iteration variable, and assignment copies. For a slice of structs, `it` is a copy of the struct, so changing `it.Price` changes nothing in the slice. This passes code review surprisingly often because the loop reads naturally:

**Animation: Writing to the copy**
1. items[0] is {book 2000}. range copies it into it.
2. The discount is applied to it, a separate struct on the stack.
3. Next iteration: it is overwritten with a copy of items[1]. The 1800 is gone; items[0] was never touched.
4. The fixed version indexes the slice, so the assignment goes through to the backing array.

```
func main() {
	items := []Item{{"book", 2000}, {"pen", 300}}
	applyDiscount(items)
	fmt.Println(items)
	applyDiscountFixed(items)
	fmt.Println(items)

	arr := [3]int{1, 2, 3}
	for i, v := range arr { // range over an array copies the array first
		arr[2] = 100
		if i == 2 {
			fmt.Println("v at i=2:", v)
		}
	}
	fmt.Println(arr)
}

$ go run .
[{book 2000} {pen 300}]
[{book 1800} {pen 270}]
v at i=2: 3
[1 2 100]
```
*Second half: ranging over an array value copies the array before the loop starts, so v at i=2 is the old 3.*

The [spec for range](https://go.dev/ref/spec#For_range) explains both results: "The range expression x is evaluated before beginning the loop" (with an exception only when there is at most one iteration variable and the length is constant). Evaluating an array-typed expression yields the whole array value; evaluating a slice yields only its header. That second fact causes a different surprise: appending to the slice inside the loop does not make the loop longer.

```
package main

import "fmt"

func main() {
	queue := []string{"a", "b"}
	for _, job := range queue { // the range expression is evaluated once
		if job == "a" {
			queue = append(queue, "a-retry")
		}
		fmt.Println("ran", job)
	}
	fmt.Println("queue:", queue)
}

$ go run .
ran a
ran b
queue: [a b a-retry]
```
*A retry queue built this way never runs its retries. Use an index loop over a growing slice, or a real queue.*

**Retained arrays.** Slicing never copies, so a small slice of a large array keeps the whole array reachable. The garbage collector frees whole objects, not parts of one (see *Garbage collection: tracing, generational and concurrent collectors*), so returning `file[:16]` from a 64 MiB buffer keeps all 64 MiB alive for as long as the header is stored, for example in a cache of file signatures. Capacity tells you what is held:

```
// header returns the first 16 bytes of a large file read into memory.
func header(file []byte) []byte {
	return file[:16]
}

func headerFixed(file []byte) []byte {
	return bytes.Clone(file[:16])
}

func main() {
	file := make([]byte, 64<<20) // a 64 MiB upload
	h := header(file)
	g := headerFixed(file)
	fmt.Println("len", len(h), "cap", cap(h))
	fmt.Println("len", len(g), "cap", cap(g))
}

$ go run .
len 16 cap 67108864
len 16 cap 16
```
*bytes.Clone (Go 1.20) "returns a copy of b[:len(b)]", detached from the big array.*

**slices.Delete** ([docs](https://pkg.go.dev/slices#Delete)) "modifies s in place by removing the elements s[i:j], and returns the modified slice". The caller's original header still has the old length, so its last elements are stale. [Go 1.22](https://go.dev/doc/go1.22) changed what they contain: Delete, DeleteFunc, Compact, CompactFunc and Replace "now zero the elements between the new length and the old length". So since Go 1.22, code that ignores the result sees a zero where a real element used to be, and other slices that share the array see it too.

**Animation: slices.Delete(s, 1, 2) in Go 1.22 and later**
1. s has length 4. We delete index 1 (the 20).
2. Delete shifts the tail left in place: 30 and 40 move down one slot.
3. Since Go 1.22 the freed slot is zeroed. The returned t has length 3; s still has length 4 and now ends in 0.

```
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := []int{10, 20, 30, 40}
	t := slices.Delete(s, 1, 2) // remove index 1
	fmt.Println("s:", s, "t:", t)

	u := []int{10, 20, 30, 40}
	slices.Delete(u, 1, 2) // result dropped
	fmt.Println("u:", u)
}

$ go run .
s: [10 30 40 0] t: [10 30 40]
u: [10 30 40 0]

$ go vet .
# example.com/slicedel
# [example.com/slicedel]
./main.go:14:15: result of slices.Delete call not used
```
*go vet's unusedresult analyzer reports a dropped slices.Delete result.*

> **key:** `range` gives you copies: write through `s[i]` to modify elements. The range expression is evaluated once. A sub-slice keeps its whole backing array alive; clone small pieces of big buffers. Always use the result of `slices.Delete`, `append` and friends.

**Quiz:** for _, u := range users { u.Active = false } where users is []User. After the loop, how many users are inactive?
A. None that were active before
B. All of them
C. Only the last one
D. It does not compile

*Answer:* A. None that were active before. u is a copy of each element; the assignment changes only the copy. Use for i := range users { users[i].Active = false } or a []*User.

**Quiz:** A cache stores sig := body[:8] for each uploaded 10 MiB body. What is the memory effect?
A. 8 bytes per entry
B. Nothing: the GC copies the 8 bytes out
C. About 10 MiB per entry, because each sig keeps its whole body array alive
D. It depends on GOGC

*Answer:* C. About 10 MiB per entry, because each sig keeps its whole body array alive. A slice header points into the original array, and the collector cannot free part of an object. bytes.Clone(body[:8]) stores an independent 8-byte array.

## Lesson 7: Maps: random order, copied values and NaN keys

Build a query string by ranging over a map of parameters, call it four times on the same map, and you get up to four different strings. The [spec](https://go.dev/ref/spec#For_range) is explicit: "The iteration order over maps is not specified and is not guaranteed to be the same from one iteration to the next." The Go blog's [maps article](https://go.dev/blog/maps) adds: "If you require a stable iteration order you must maintain a separate data structure that specifies that order."

```
// queryString builds "k=v&k=v" from a map of parameters.
func queryString(params map[string]string) string {
	var parts []string
	for k, v := range params {
		parts = append(parts, k+"="+v)
	}
	return strings.Join(parts, "&")
}

func main() {
	p := map[string]string{"a": "1", "b": "2", "c": "3", "d": "4"}
	for i := 0; i < 4; i++ {
		fmt.Println(queryString(p))
	}
	fmt.Println(p) // fmt sorts map keys when printing
}

$ go run .
a=1&b=2&c=3&d=4
b=2&c=3&d=4&a=1
b=2&c=3&d=4&a=1
d=4&a=1&b=2&c=3
map[a:1 b:2 c:3 d:4]
```
*The last line looks ordered because fmt sorts map keys when printing. A test that prints the map hides the problem.*

**Animation: Four ranges over the same map**
1. Call 1 happened to come out in key order. A test written against this output passes once.
2. Calls 2 and 3 started at a different key. Same map, same program, different string.
3. Call 4 started elsewhere again. Any signature, cache key or golden file computed from this string is unstable.
4. Fix: collect the keys, sort them (slices.Sorted(maps.Keys(m)) since Go 1.23, or sort.Strings), then build the string. url.Values.Encode already sorts by key.

Where order matters in practice: HMAC or cache keys built from a map, generated SQL column lists, "first match wins" rules stored in a map, and test assertions on joined output. The [fmt docs](https://pkg.go.dev/fmt) say maps "are printed in a consistent order, sorted by the values of the keys", and [net/url](https://pkg.go.dev/net/url#Values.Encode) `Values.Encode` returns pairs "sorted by key", so both are safe; your own loops are not.

**Changing a map while ranging** is allowed, with weak guarantees. The same spec paragraph: an entry removed before it is reached "will not be produced", but an entry created during iteration "may be produced during the iteration or may be skipped". A loop that adds derived keys while ranging may or may not process them, differently on each run.

**Map elements are not addressable.** The spec's list of [addressable operands](https://go.dev/ref/spec#Address_operators) (variables, pointer indirections, slice indexing, fields of addressable structs, indexing of addressable arrays) does not include map index expressions, so you cannot take `&m[k]` or assign to a field of a struct stored in a map. The compiler rejects the direct form, so generated code reaches for a copy, and then forgets to store it back:

```
package main

type Session struct{ Visits int }

func main() {
	sessions := map[string]Session{}
	sessions["s1"].Visits++
}

$ go run .
# example.com/mapassign
./main.go:7:2: cannot assign to struct field sessions["s1"].Visits in map

// the workaround that compiles:
func main() {
	sessions := map[string]Session{"s1": {}}

	// sessions["s1"].Visits++ does not compile, so the code reads a copy:
	s := sessions["s1"]
	s.Visits++
	fmt.Println(sessions["s1"].Visits) // the map still holds the old value

	sessions["s1"] = s // write the copy back
	fmt.Println(sessions["s1"].Visits)
}

$ go run .
0
1
```

The read gives you a copy of the struct (lesson 6's rule again). Either write it back with `m[k] = s`, or store pointers (`map[string]*Session`), which makes `m[k].Visits++` legal but means every reader shares the same struct, so concurrent access now needs a lock.

**NaN keys** are the niche case. A map finds keys with `==`, and IEEE 754 says NaN is not equal to anything, including itself. So every insert under a NaN key makes a new entry, no lookup ever finds one, and `delete(m, k)` with a NaN `k` removes nothing. Float keys come from data (a `0.0/0.0` average, a parsed `"NaN"` string) more often than you would think:

```
func main() {
	counts := map[float64]int{}
	for _, x := range []float64{1.5, math.NaN(), math.NaN()} {
		counts[x]++
	}
	fmt.Println(len(counts), counts)
	_, ok := counts[math.NaN()]
	fmt.Println("lookup NaN:", ok)
	for k := range counts {
		delete(counts, k)
	}
	fmt.Println("after delete loop:", len(counts))
	clear(counts)
	fmt.Println("after clear:", len(counts))
}

$ go run .
3 map[NaN:1 NaN:1 1.5:1]
lookup NaN: false
after delete loop: 2
after clear: 0
```
*clear (Go 1.21) "deletes all entries, resulting in an empty map", including NaN keys that delete cannot reach.*

Two notes for context. Since [Go 1.24](https://go.dev/doc/go1.24) the runtime's maps are Swiss tables (*Hash table internals: hashing, open addressing, Robin Hood and Swiss tables* explains the design); none of the rules above changed. And maps are not safe for concurrent use without a lock: an unsynchronised write is detected as `fatal error: concurrent map writes`, covered in *Secure code review: spot the bug in Python, Go, JS, C and Rust*.

> **key:** Never depend on map iteration order: sort the keys. Map values are copies; write them back or store pointers. Float map keys need a plan for NaN, and `clear` is the only way to drop NaN entries.

**Quiz:** A function computes an HMAC over strings.Join of "k=v" pairs built by ranging over a map[string]string. Tests pass. What is the risk?
A. None: Go maps iterate in insertion order
B. The HMAC leaks the key order
C. Signatures differ between calls for the same parameters, so verification fails intermittently
D. It panics for maps with more than 8 entries

*Answer:* C. Signatures differ between calls for the same parameters, so verification fails intermittently. Iteration order is unspecified and varies run to run. Sort the keys (or use url.Values.Encode) before building the signed string. The test probably passed on a one-key map or on a lucky order.

**Quiz:** counts := map[string]Stats{}; s := counts[k]; s.N++. What else is needed for counts[k].N to change?
A. counts[k] = s
B. Nothing, s refers to the map element
C. &counts[k] instead of counts[k]
D. A sync.Mutex

*Answer:* A. counts[k] = s. s is a copy of the stored struct. Assign it back with counts[k] = s. &counts[k] does not compile because map elements are not addressable.

## Lesson 8: Methods and embedding: value receivers, shallow copies, promotion

A tiny type: `type Counter struct{ n int }` with a method `func (c Counter) Inc() { c.n++ }`. Call `c.Inc()` twice and print `c.n`. It prints 0. Nothing is wrong with the syntax: `c.Inc()` is legal, the increment runs, and the result is thrown away.

The word to know is **receiver**: the `c` before the method name. It is either a value (`c Counter`) or a pointer (`c *Counter`). The [Go FAQ](https://go.dev/doc/faq#methods_on_values_or_pointers) gives the rule: the receiver "behaves exactly as if it were an argument to the method", and a value receiver "is called with a copy of the caller's argument ... so changes it makes will be invisible to the caller". Lessons 6 and 7 showed range and map values as copies; a value receiver is the same copy, hidden behind a dot.

```
type Counter struct{ n int }

func (c Counter) Inc()     { c.n++ } // value receiver: c is a copy
func (c Counter) Get() int { return c.n }

func main() {
	var c Counter
	c.Inc()
	c.Inc()
	fmt.Println("after two Inc calls:", c.n)

	c.n = 1
	get := c.Get // method value: receiver copied now
	c.n = 99
	fmt.Println("method value:", get(), "direct:", c.Get())
}

$ go run .
after two Inc calls: 0
method value: 1 direct: 99
```
*Both lines are real output. The second shows a related trap: a method value (c.Get without the call) copies the receiver at the moment it is written.*

Why the compiler accepts `c.Inc()` either way: Go inserts `&c` or `*p` automatically when you call a method on an addressable variable or a pointer, so the call site looks identical for both receiver kinds. Only the declaration tells you whether the method can change anything.

The second line comes from the [spec on method values](https://go.dev/ref/spec#Method_values): for `get := c.Get`, "The expression x is evaluated and saved during the evaluation of the method value; the saved copy is then used as the receiver in any calls, which may be executed later." The same happens in `defer c.Get()` and `go c.Run()` with value receivers: the goroutine or deferred call works on the copy taken at that line, not on the variable you keep editing.

**Fix:** use a pointer receiver for any method that modifies the receiver, and keep one receiver kind per type (the FAQ recommends consistency). Lesson 14 shows the worst version: a value receiver on a type that holds a `sync.Mutex`, so each call locks its own copy.

**Struct assignment is shallow.** `test := base` copies every field of the struct. For a string or an int that is a real copy. A map field, though, is a reference to one hash table (the Go blog: ["Map types are reference types, like pointers or slices"](https://go.dev/blog/maps)), and a slice field is the three-word header from lesson 5, still pointing at the same array. Generated code that copies a default config and then tweaks the copy, or a test that copies a fixture per case, edits the original through the copy:

**Animation: What test := base copies**
1. base holds a string, a map reference and a slice header. The map and the array live outside the struct.
2. test := base copies the three fields. Name is now independent, but both Headers point to one map and both Tags headers point to one array.
3. test.Headers["X-Debug"] = "1" and test.Tags[0] = "changed" write through the shared references. base now has X-Debug and Tags [changed b].
4. The fix: give the copy its own map and array with maps.Clone and slices.Clone. Writes through test no longer reach base. Both clones are one level deep.

```
type Config struct {
	Name    string
	Headers map[string]string
	Tags    []string
}

func main() {
	base := Config{Name: "base", Headers: map[string]string{"Accept": "json"}, Tags: []string{"a", "b"}}

	test := base // copies the struct, not what its fields point to
	test.Name = "test"
	test.Headers["X-Debug"] = "1"
	test.Tags[0] = "changed"
	fmt.Printf("base: %+v\n", base)

	base2 := Config{Name: "base", Headers: map[string]string{"Accept": "json"}, Tags: []string{"a", "b"}}
	safe := base2
	safe.Headers = maps.Clone(base2.Headers)
	safe.Tags = slices.Clone(base2.Tags)
	safe.Headers["X-Debug"] = "1"
	safe.Tags[0] = "changed"
	fmt.Printf("base2: %+v\n", base2)
}

$ go run .
base: {Name:base Headers:map[Accept:json X-Debug:1] Tags:[changed b]}
base2: {Name:base Headers:map[Accept:json] Tags:[a b]}
```
*base was never assigned after the copy, yet its map and slice changed. base2 shows the cloned version.*

[maps.Clone](https://pkg.go.dev/maps#Clone) and `slices.Clone` are shallow too: a map of slices still shares the inner slices. For nested data, write a `Clone()` method on the type and test it by mutating the clone. No vet check or common linter reports this; the review rule is to look at every `x := y` of a struct that has map, slice or pointer fields and ask whether the code later writes through `x`.

**Predict:** Money has func (m *Money) MarshalJSON() that prints "USD 19.99". An Order holds Total Money. What do json.Marshal(o) and json.Marshal(&o) print?

*Answer:* They differ. `json.Marshal(o)` prints `{"id":7,"total":{"Cents":1999}}`: the custom method was skipped and the raw struct was encoded. `json.Marshal(&o)` prints `{"id":7,"total":"USD 19.99"}`. Same data, same types; the output depends on whether the caller passed a value or a pointer.

```
type Money struct{ Cents int64 }

func (m *Money) MarshalJSON() ([]byte, error) { // pointer receiver
	return json.Marshal(fmt.Sprintf("USD %d.%02d", m.Cents/100, m.Cents%100))
}

type Order struct {
	ID    int   `json:"id"`
	Total Money `json:"total"`
}

func main() {
	o := Order{ID: 7, Total: Money{Cents: 1999}}
	a, _ := json.Marshal(o)
	b, _ := json.Marshal(&o)
	fmt.Println("Marshal(o): ", string(a))
	fmt.Println("Marshal(&o):", string(b))
}

$ go run .
Marshal(o):  {"id":7,"total":{"Cents":1999}}
Marshal(&o): {"id":7,"total":"USD 19.99"}
```

The [spec on method sets](https://go.dev/ref/spec#Method_sets): "The method set of a defined type T consists of all methods declared with receiver type T", while the method set of `*T` includes methods with receiver `*T` or `T`. So a `Money` value does not implement `json.Marshaler`; only `*Money` does. encoding/json can still take the address of a value it reached through a pointer, but not of a copy. The package's [v2 migration notes](https://pkg.go.dev/encoding/json#hdr-Migrating_to_v2) spell it out: "In v1, MarshalJSON methods declared on a pointer receiver are only called if the Go value is addressable", and "Values obtained from an interface or map element are not addressable." In encoding/json/v2 (Go 1.27) the method is always called.

**Fix:** declare `MarshalJSON` (and `MarshalText`, `String`) on the value receiver. `UnmarshalJSON` must keep a pointer receiver, because it writes into the value.

**Embedding promotes methods, including ones you did not want.** A struct may embed a type by naming it without a field name. [Effective Go](https://go.dev/doc/effective_go#embedding): "the methods of that type become methods of the outer type". That is convenient until the embedded type implements a standard interface. `time.Time` has `MarshalJSON` and `String`, so a struct that embeds it *is* a `json.Marshaler`, and when a value "implements Marshaler and is not a nil pointer, Marshal calls Marshaler.MarshalJSON to produce JSON" ([Marshal docs](https://pkg.go.dev/encoding/json#Marshal)). The other fields are never looked at:

```
type Event struct {
	time.Time        // embedded: its methods are promoted to Event
	Name      string `json:"name"`
}

func main() {
	e := Event{Time: time.Date(2026, 12, 31, 0, 0, 0, 0, time.UTC), Name: "launch"}
	b, err := json.Marshal(e)
	fmt.Println(string(b), err)
	fmt.Println(e) // String() is promoted too
}

$ go run .
"2026-12-31T00:00:00Z" <nil>
2026-12-31 00:00:00 +0000 UTC
```
*Name is gone from the JSON and from the printed value. The struct marshals as a bare timestamp.*

The fix is a named field, `At time.Time`, with the tag `json:"at"`. The same promotion turns a struct that embeds an `error` into an error, one that embeds `sync.Mutex` into a type whose `Lock` and `Unlock` are part of its public API, and one that embeds a type with `String()` into something `fmt` prints by that method.

**A String method that calls itself.** `fmt` prints any value that has a `String() string` method by calling it. Inside `String`, formatting the receiver with `%v` or `%s` therefore calls `String` again:

```
type Level int

func (l Level) String() string {
	return fmt.Sprintf("level-%v", l) // %v calls l.String() again
}

func main() {
	fmt.Println(Level(3))
}

$ go run .
runtime: goroutine stack exceeds 1000000000-byte limit
runtime: sp=0x140200e03a0 stack=[0x140200e0000, 0x140400e0000]
fatal error: stack overflow
...

$ go vet .
# example.com/stringer
# [example.com/stringer]
./main.go:8:9: fmt.Sprintf format %v with arg l causes recursive (example.com/stringer.Level).String method call
```
*The stack grows until the runtime gives up (the default limit on 64-bit systems is 1 GB). go vet's printf check sees the recursion; fix with fmt.Sprintf("level-%d", int(l)).*

**iota enums whose zero value is a real state.** In a `const` block, `iota` is "the index of the respective ConstSpec in that constant declaration, starting at zero" ([spec](https://go.dev/ref/spec#Iota)). Lesson 1 showed that every missing value is the zero value. Put the two together and a forgotten field, an old client, or a NULL column mapped to 0 all mean the *first* constant:

```
type Status int

const (
	Active Status = iota // 0: the zero value is a real state
	Suspended
	Deleted
)

type Account struct {
	ID     int    `json:"id"`
	Status Status `json:"status"`
}

func main() {
	var a Account
	err := json.Unmarshal([]byte(`{"id": 5}`), &a) // old client: no status field
	fmt.Println(a, err, "active:", a.Status == Active)
}

$ go run .
{5 0} <nil> active: true
```
*The request never mentioned status, and the account is Active.*

**Fix:** reserve zero for "unknown": `StatusUnknown Status = iota` first (or start at `iota + 1`), and reject unknown values when decoding. A related slip: in `const ( A Status = iota; B; C )` only the first line names the type explicitly, but the later lines repeat the whole expression, so B and C are typed too; write `const ( A Status = 1; B = 2 )` and B is an untyped constant. staticcheck's SA9004 ("Only the first constant has an explicit type") flags that.

**Tools** ([staticcheck checks](https://staticcheck.dev/docs/checks/), [golangci-lint linters](https://golangci-lint.run/docs/linters/)): staticcheck SA4005 "Field assignment that will never be observed. Did you mean to use a pointer receiver?"; golangci-lint `recvcheck` "Checks for receiver type consistency" and `exhaustive` checks that switches over an enum cover every constant. go vet's printf check catches the String recursion. Nothing catches shallow copies or the pointer-receiver MarshalJSON.

> **key:** A value receiver works on a copy; a method value copies its receiver when written. Struct assignment copies map and slice references, not their contents. Embedding promotes every method, including MarshalJSON, String and Error. Pointer-receiver MarshalJSON runs only for addressable values (v1). Give enums a zero value that means unknown.

**Quiz:** func (c Cart) Add(item string) { c.Items = append(c.Items, item) }. After cart.Add("x"), len(cart.Items) is still 0. Which change fixes it?
A. Return nothing and call cart.Add(&"x")
B. Change the receiver to (c *Cart)
C. Initialise Items with make first
D. Use copy instead of append

*Answer:* B. Change the receiver to (c *Cart). The value receiver gets a copy of Cart; append updates the copy's slice header, which is discarded. A pointer receiver writes the caller's Cart. Initialising Items does not help: the new header still lives only in the copy.

**Quiz:** type Audit struct { time.Time; User string `json:"user"` }. What does json.Marshal(Audit{Time: t, User: "ana"}) produce?
A. {"Time":"...","user":"ana"}
B. {"user":"ana"}
C. Only the timestamp, as a JSON string
D. An error: embedded fields cannot be marshaled

*Answer:* C. Only the timestamp, as a JSON string. Embedding promotes time.Time's MarshalJSON to Audit, so Audit implements json.Marshaler and its own method (Time's) encodes the whole value. User is never looked at. Use a named field such as At time.Time.

## Lesson 9: Loop variables: what Go 1.22 changed and why go.mod decides

This program collects three closures in a loop and calls them afterwards. Before Go 1.22 it printed `3 3 3`; since Go 1.22 it prints `0 1 2`. The [Go 1.22 release notes](https://go.dev/doc/go1.22#language): "Previously, the variables declared by a "for" loop were created once and updated by each iteration. In Go 1.22, each iteration of the loop creates new variables, to avoid accidental sharing bugs." The spec now says it directly for three-clause loops: "Each iteration has its own separate declared variable (or variables) [Go 1.22]" ([for statements](https://go.dev/ref/spec#For_clause)).

```
// go.mod says: go 1.21   (then the same file with go 1.22)
package main

import (
	"fmt"
	"sync"
)

func main() {
	var prints []func()
	for i := 0; i < 3; i++ {
		prints = append(prints, func() { fmt.Print(i, " ") })
	}
	for _, p := range prints {
		p()
	}
	fmt.Println()

	var wg sync.WaitGroup
	results := make([]string, 3)
	for idx, name := range []string{"a", "b", "c"} {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results[idx] = name
		}()
	}
	wg.Wait()
	fmt.Println(results)
}

// go 1.21
$ go run .
3 3 3 
[  c]

// go 1.22
$ go run .
0 1 2 
[a b c]
```
*Same source file, same Go 1.24.2 toolchain; only the go line in go.mod differs. The goroutine result under 1.21 is a data race and changes from run to run.*

**Animation: One variable per loop versus one per iteration**
1. go 1.21 semantics: the loop declares one i. Each closure captures that variable, not its current value.
2. The post statement i++ runs until i == 3 ends the loop. All three closures then read the same variable: 3 3 3.
3. go 1.22 semantics: each iteration gets a fresh i, initialised from the previous iteration's value before the post statement runs. Each closure keeps its own.

**The version is chosen per module, not per toolchain.** The Go blog post [Fixing For Loops in Go 1.22](https://go.dev/blog/loopvar-preview) explains that the new semantics apply to code in modules that declare `go 1.22` or later in their go.mod files, and that `//go:build` lines can make the decision per file. That is a real hazard for generated code: a snippet written for the new semantics behaves differently when pasted into a module whose go.mod still says `go 1.21`, even if everyone builds with the newest Go.

`go vet`'s `loopclosure` analyzer follows the same rule. The [release notes](https://go.dev/doc/go1.22#vet) say that for files requiring Go 1.22 or newer it "no longer reports references to loop variables from within a function literal". In the 1.21 module it still catches the goroutine case:

```
$ go vet .
# example.com/loop121
# [example.com/loop121]
./main.go:24:12: loop variable idx captured by func literal
./main.go:24:19: loop variable name captured by func literal
```
*Under go 1.22 the same command prints nothing, because the code is now correct.*

**What did not change.** A pointer to the range variable still points to the per-iteration *copy*, not to the slice element. Under 1.21 every pointer pointed to the single shared variable (so the map below held three copies of the last user); under 1.22 the pointers differ, but writing through them still does not touch the slice:

```
func main() {
	users := []User{{"ana"}, {"bo"}, {"cy"}}
	byName := map[string]*User{}
	for _, u := range users {
		byName[u.Name] = &u
	}
	fmt.Println(byName["ana"].Name, byName["bo"].Name, byName["cy"].Name)
	byName["ana"].Name = "ANA"
	fmt.Println(users[0].Name)
}

// go 1.21
$ go run .
cy cy cy
ana

// go 1.22
$ go run .
ana bo cy
ana
```
*users[0].Name stays "ana" in both. To point at elements, use for i := range users { byName[users[i].Name] = &users[i] }.*

Review checklist for loops:

- Read the `go` line in go.mod (and any `//go:build go1.xx` line in the file) before judging closure or goroutine capture.
- `v := v` or `i := i` copies inside loops are leftovers from the old rule. Harmless under 1.22, but a sign the code was written for older semantics, so check the rest of it for other pre-1.22 habits.
- Since Go 1.22, `for i := range 10` ranges over an integer, and since Go 1.23 range accepts iterator functions; both follow the per-iteration rule.

**A real incident.** On 2020-02-29 Let's Encrypt found that when a certificate request contained N domain names needing a CAA recheck, its CA software "would pick one domain name and check it N times" ([incident report](https://community.letsencrypt.org/t/2020-02-29-caa-rechecking-bug/114591)). The incident report filed with Mozilla named the cause as "a common mistake in Go: taking a reference to a loop iterator variable". The code was shaped like this:

```
for k, v := range m {
	// Make a copy of k because it will be reassigned with each loop.
	kCopy := k
	authzPB, err := modelToAuthzPB(&v)
```

The author copied `k` but passed `&v`, so every authorization was built from one shared variable. 3,048,289 valid certificates were affected and announced for revocation ([revocation notice](https://community.letsencrypt.org/t/revoking-certain-certificates-on-march-4/114864)); the fix passed the model by value ([boulder PR 4690](https://github.com/letsencrypt/boulder/pull/4690)). Go 1.22's per-iteration variables prevent this only in modules whose go line says so.

> **warn:** Loop variable capture is a property of the module's declared language version, not of the code alone. The same file prints `3 3 3` or `0 1 2` depending on go.mod.

**Quiz:** A module's go.mod says go 1.20. It is built with Go 1.24. Inside a for i := 0; i < 3; i++ loop, each iteration starts go func() { use(i) }(). What do the goroutines see?
A. 0, 1 and 2, because the toolchain is 1.24
B. A vet error that stops the build
C. A compile error asking to copy i
D. One shared i, so they may all see 3 (and there is a data race)

*Answer:* D. One shared i, so they may all see 3 (and there is a data race). Semantics follow the module's go line, so this module keeps the old one-variable rule. go vet reports the capture, but vet output does not stop go build.

**Quiz:** Under Go 1.22 semantics: for _, u := range users { ptrs = append(ptrs, &u) }; then *ptrs[0] = User{Name: "x"}. Is users[0] changed?
A. Yes, ptrs[0] points to users[0]
B. No, ptrs[0] points to iteration 0's copy of the element
C. Only if users is an array
D. It does not compile

*Answer:* B. No, ptrs[0] points to iteration 0's copy of the element. Each iteration has its own u, but u is still a copy of the element. Take &users[i] to point into the slice.

## Lesson 10: go.mod decides more than loops: GODEBUG, compiler fixes, old APIs

Lesson 9 showed one program printing `3 3 3` or `0 1 2` depending only on the `go` line in go.mod. Loop variables are not the only behaviour that line controls. The standard library also changes behaviour between releases, and each such change gets a named **GODEBUG setting** that can restore the old behaviour. The [GODEBUG documentation](https://go.dev/doc/godebug) explains how the default is picked: "When compiling a work module or workspace that declares an older Go version, the Go toolchain amends its defaults to match that older Go version as closely as possible." Its example: with go.mod saying `go 1.20`, a Go 1.21 toolchain builds a program that "defaults to panicnil=1".

So a generated snippet written against current behaviour can run with older behaviour, silently, in a module whose go line is old. Here is one file with two such settings in play:

**Predict:** The file below registers "GET /items/{id}" and seeds math/rand with 42. It is built with the Go 1.24 toolchain in a module whose go.mod says go 1.21. What does GET /items/42 return?

*Answer:* A 404, with no panic and no warning. In a `go 1.21` module the build defaults to `httpmuxgo121=1`, the pre-1.22 ServeMux, which treats `GET /items/{id}` as a literal path that no request will ever match. Change the go line to 1.24 and the same file returns 200. The `rand.Seed(42)` line flips the other way: it gives the same numbers on every run in the 1.21 module and is ignored in the 1.24 one.

```
// go.mod: go 1.21, then the same file with go 1.24
func main() {
	rand.Seed(42)
	fmt.Println("after Seed(42):", rand.Intn(1000), rand.Intn(1000))

	mux := http.NewServeMux()
	mux.HandleFunc("GET /items/{id}", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "item %q", r.PathValue("id"))
	})
	rec := httptest.NewRecorder()
	mux.ServeHTTP(rec, httptest.NewRequest("GET", "/items/42", nil))
	fmt.Println("GET /items/42 ->", rec.Code, rec.Body.String())
}

// go 1.21 (two runs)
$ go run .
after Seed(42): 305 987
GET /items/42 -> 404 404 page not found
$ go run .
after Seed(42): 305 987
GET /items/42 -> 404 404 page not found

// go 1.24 (two runs)
$ go run .
after Seed(42): 726 692
GET /items/42 -> 200 item "42"
$ go run .
after Seed(42): 973 979
GET /items/42 -> 200 item "42"
```
*Same source file, same Go 1.24.2 toolchain; only the go line differs. httptest.NewRecorder runs the handler in-process, so no network is involved.*

**ServeMux patterns.** Go 1.22 added methods and wildcards to [http.ServeMux](https://pkg.go.dev/net/http#ServeMux) patterns. The [routing blog post](https://go.dev/blog/routing-enhancements): "previous versions of Go accepted patterns with braces and treated them literally, but Go 1.22 uses braces for wildcards. The GODEBUG setting httpmuxgo121 restores the old behavior." Routes written in the 1.22 syntax are dead in an older module, while tests of other routes still pass.

**rand.Seed.** The [Go 1.24 release notes](https://go.dev/doc/go1.24#mathrandpkgmathrand): "Calls to the deprecated top-level Seed function no longer have any effect. To restore the old behavior use GODEBUG setting randseednop=0." A test or simulation that seeded the global generator to get a repeatable sequence becomes nondeterministic when the go line is raised. For repeatable sequences create your own generator, `rand.New(rand.NewSource(42))`; anything security-related needs crypto/rand, a topic for *Secure code review: spot the bug in Python, Go, JS, C and Rust*.

**Animation: Which behaviour the go line selects (Go 1.24 toolchain)**
1. One toolchain, five possible go lines. Loop variables follow the language version; the other rows are GODEBUG defaults chosen from the same line. Simplified: real modules can declare patch versions such as go 1.22.3.
2. A go 1.21 module: old loop variables, old ServeMux patterns, asynchronous timer channels and a working rand.Seed. Only panic(nil) already behaves the new way.
3. A go 1.24 module gets every new behaviour. The same source file can be correct in one column and broken in another.
4. A godebug line in go.mod (Go 1.23 and later) overrides one setting: httpmuxgo121=0 gives a go 1.21 module the new ServeMux while everything else stays as before.
5. Settings are eventually removed. Go 1.27 deleted asynctimerchan, so time channels are synchronous for every go line; code that depended on the old timers changes when the toolchain is upgraded.

**Overriding one setting.** Since Go 1.23 a `godebug` block in go.mod sets defaults directly. The [go.mod reference](https://go.dev/doc/modules/gomod-ref#godebug) says these "override any toolchain defaults, and are overridden by explicit //go:debug lines in main packages", and that they "only apply for builds of main packages and test binaries in the current module. They have no effect when a module is used as a dependency." That last sentence matters for libraries: a library's go.mod cannot choose the behaviour its users get. Loop variables are the exception: they follow each module's own go line, while GODEBUG defaults come from the main module's go line. The same module as above, still `go 1.21`, with one line added:

```
// go.mod
module example.com/mux121

go 1.21

godebug httpmuxgo121=0

$ go run .
after Seed(42): 305 987
GET /items/42 -> 200 item "42"
```
*The route now matches. rand.Seed still repeats because randseednop keeps its go 1.21 default.*

**panic(nil).** Before Go 1.21, `panic(nil)` made `recover()` return nil, which is indistinguishable from "no panic happened". The [runtime docs](https://pkg.go.dev/runtime#PanicNilError): "Starting in Go 1.21, programs that call panic(nil) observe recover returning a *PanicNilError." The setting is `panicnil`, again chosen by the go line. In practice this shows up as `panic(err)` where `err` happens to be nil, inside a worker guarded by the usual `if r := recover(); r != nil`:

```
func run(job func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("job panicked: %v", r)
		}
	}()
	job()
	return nil
}

func main() {
	var cause error // nil: the code meant to panic with a real error
	err := run(func() { panic(cause) })
	fmt.Println("run returned:", err)
}

// go 1.20
$ go run .
run returned: <nil>

// go 1.24
$ go run .
run returned: job panicked: panic called with nil argument
```
*Under go 1.20 the job panicked and run reported success. Lesson 12 covers recover itself.*

**Compiler fixes change what runs.** Not every change has a GODEBUG switch. Lesson 4's review list mentioned using a result before checking its error. The [Go 1.25 release notes](https://go.dev/doc/go1.25#nil-pointer-bug) describe "a compiler bug, introduced in Go 1.21, that could incorrectly delay nil pointer checks", with this exact program:

```
package main

import "os"

func main() {
	f, err := os.Open("nonExistentFile")
	name := f.Name()
	if err != nil {
		return
	}
	println(name)
}

$ go run .; echo "exit $?"
exit 0
```
*Run with Go 1.24.2: no panic, exit status 0. The release notes say that from Go 1.25 the same program panics with a nil pointer dereference.*

The notes explain: "in Go versions 1.21 through 1.24, the compiler incorrectly delayed the nil check until after the error check, causing the program to execute successfully, in violation of the Go spec." Their advice is the review rule: "put the non-nil error check earlier in your code, preferably immediately after the error-generating statement." So a green test run on Go 1.24 is not evidence that such code is safe, and a toolchain upgrade can turn the latent bug into a production crash. The [nilness analyzer](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/nilness) (in gopls, not in default go vet) finds some of these.

**Remembered APIs.** Models learn from years of older code, so generated Go mixes eras. Some old APIs no longer compile:

```
func main() {
	m := map[string]int{"b": 2, "a": 1}
	keys := maps.Keys(m) // x/exp/maps returned a slice; std maps returns an iterator
	sort.Strings(keys)
	fmt.Println(keys)
}

$ go build .
# example.com/mapskeys
./main.go:12:15: cannot use keys (variable of func type iter.Seq[string]) as []string value in argument to sort.Strings
```
*golang.org/x/exp/maps.Keys returned a slice; the standard maps.Keys (Go 1.23) returns an iterator. The fix is slices.Sorted(maps.Keys(m)).*

A compile error is the cheap case; treat it as a sign of the code's age and check the rest of the diff for pre-1.22 habits (`v := v` copies, `rand.Seed`, hand-written loops over keys). The quiet cases compile: `io/ioutil` ("Deprecated: As of Go 1.16, the same functionality is now provided by package io or package os", [docs](https://pkg.go.dev/io/ioutil)), `strings.Title` (deprecated because its word-boundary rule "does not handle Unicode punctuation properly"), and `rand.Seed`. staticcheck SA1019 reports uses of deprecated identifiers; golangci-lint `exptostd` flags x/exp functions that now exist in the standard library.

The opposite drift also compiles: code that calls standard library functions *newer* than the module's go line. Go 1.24.2 builds the program below in a go 1.21 module and it runs; `go vet`'s `stdversion` analyzer is what notices, and [Go 1.27](https://go.dev/doc/go1.27#go-command) made `go test` run it by default:

```
// go.mod: go 1.21
func main() {
	m := map[string]int{"b": 2, "a": 1}
	fmt.Println(slices.Sorted(maps.Keys(m)))
}

$ go run .
[a b]

$ go vet .
# example.com/stdver
# [example.com/stdver]
./main.go:11:21: slices.Sorted requires go1.23 or later (module is go1.21)
./main.go:11:33: maps.Keys requires go1.23 or later (module is go1.21)

// and on the ServeMux file above, in its go 1.21 module:
$ go vet .
./main.go:16:31: http.PathValue requires go1.22 or later (module is go1.21)
```
*The last line is from go vet on the mux121 module (header lines omitted). r.PathValue is the giveaway that the routes were written for Go 1.22 patterns.*

Two more facts that keep go lines old. [Go 1.26](https://go.dev/doc/go1.26#go-command): "go mod init now defaults to a lower go version in new go.mod files"; a 1.26 toolchain writes `go 1.25.0`. So new modules do not get the newest semantics by default either. And invented module paths are a separate review problem: an import of a package that does not exist, or of a look-alike that does, is covered in *Reviewing AI-generated code: the bugs that look right* and from the supply-chain side in the secure code review course.

> **key:** Read go.mod before judging behaviour: the go line picks loop semantics and GODEBUG defaults (panicnil, httpmuxgo121, randseednop, asynctimerchan before Go 1.27), and godebug lines override them for main packages only. A toolchain upgrade can still change behaviour through compiler fixes and removed settings. Run go vet so stdversion catches APIs newer than the go line.

**Quiz:** A test calls rand.Seed(42) and compares rand.Intn results with golden values. It passed for years. After go.mod is bumped from go 1.21 to go 1.24 it fails randomly. Why?
A. Go 1.24 changed the rand algorithm, so the golden values must be regenerated once
B. Since Go 1.24 the top-level Seed is a no-op (randseednop=1), so the global generator is randomly seeded on every run
C. go 1.24 runs tests in parallel by default
D. The test cache was invalidated

*Answer:* B. Since Go 1.24 the top-level Seed is a no-op (randseednop=1), so the global generator is randomly seeded on every run. The go line picks the randseednop default. Under go 1.24 Seed does nothing and every run differs. Use a local generator: r := rand.New(rand.NewSource(42)), and call r.Intn.

**Quiz:** Why can upgrading the toolchain from Go 1.24 to Go 1.25, with go.mod unchanged, make a previously passing program panic?
A. go.mod is ignored by newer toolchains
B. Go 1.25 removed the panicnil setting
C. Go 1.25 fixed a compiler bug that delayed nil checks, so code that uses a result before checking err now dereferences nil as the spec requires
D. Go 1.25 made all GODEBUG settings default to new behaviour

*Answer:* C. Go 1.25 fixed a compiler bug that delayed nil checks, so code that uses a result before checking err now dereferences nil as the spec requires. The release notes describe the 1.21 to 1.24 compiler bug that let f.Name() run on a nil *os.File without panicking when err was checked later. The fix is not tied to the go line. Check errors immediately after the call.

## Lesson 11: defer: arguments now, call later, and what never runs

`defer f(x)` means: evaluate `f` and `x` now, call `f` when the surrounding function returns. The [spec](https://go.dev/ref/spec#Defer_statements): "Each time a "defer" statement executes, the function value and parameters to the call are evaluated as usual and saved anew but the actual function is not invoked. Instead, deferred functions are invoked immediately before the surrounding function returns, in the reverse order they were deferred." Every rule in this lesson follows from that sentence.

```
package main

import (
	"fmt"
	"time"
)

func logDuration(name string, d time.Duration) {
	fmt.Printf("%s took %v\n", name, d.Round(time.Millisecond))
}

func handle() {
	start := time.Now()
	defer logDuration("handle", time.Since(start)) // time.Since runs NOW
	time.Sleep(120 * time.Millisecond)
}

func handleFixed() {
	start := time.Now()
	defer func() { logDuration("handleFixed", time.Since(start)) }() // runs at return
	time.Sleep(120 * time.Millisecond)
}

func main() {
	handle()
	handleFixed()
	for i := 0; i < 3; i++ {
		defer fmt.Println("deferred", i)
	}
}

$ go run .
handle took 0s
handleFixed took 122ms
deferred 2
deferred 1
deferred 0

$ go vet .
# example.com/deferargs
# [example.com/deferargs]
./main.go:14:30: call to time.Since is not deferred
```
*go vet's defers analyzer knows this exact mistake with time.Since. The three deferred Printlns show last-in, first-out order.*

**Animation: When the deferred arguments are evaluated**
1. handle runs defer logDuration(..., time.Since(start)). The arguments are evaluated immediately: time.Since(start) is about 0.
2. The real work: a 120 ms sleep. The saved argument does not change.
3. At return the deferred call runs with the value saved at the defer statement and logs "took 0s".
4. handleFixed defers a closure with no arguments. time.Since runs inside it, at return, and logs 122ms.

**Defer in a loop.** Deferred calls run when the *function* returns, not at the end of each iteration. A loop that opens files and defers `Close` keeps every file open until the loop and the function finish. With 500 files that is 500 open descriptors at once; with a directory of 100,000 it runs into the process's open-file limit.

```

func countBytes(paths []string) (int64, error) {
	var total int64
	for _, p := range paths {
		f, err := openTracked(p)
		if err != nil {
			return 0, err
		}
		defer f.Close() // runs when countBytes returns, not per iteration
		st, _ := f.Stat()
		total += st.Size()
		if p == paths[len(paths)-1] {
			fmt.Println("open files at last iteration:", open)
		}
	}
	return total, nil
}


$ go run .
open files at last iteration: 500
500 <nil> open after return: 0
```
*A counter wraps os.File to show how many files are open at the last iteration. Fix: move the body into a helper function (or a func literal called immediately) so each defer runs per file.*

**Deferred cleanup that loses errors.** Buffered writers hold data until you flush. The [encoding/csv docs](https://pkg.go.dev/encoding/csv#Writer): "Writes are buffered, so Writer.Flush must eventually be called to ensure that the record is written to the underlying io.Writer." A generated export function that returns without flushing writes nothing, and reports success. `defer f.Close()` also discards `Close`'s error, and the Linux [close(2) manual](https://man7.org/linux/man-pages/man2/close.2.html) warns that "errors on a previous write(2) operation are reported only on the final close()" on some file systems.

The fix uses another defer rule: a deferred function literal can read and modify the function's **named result parameters** after the return statement sets them (same spec section: deferred functions run "after any result parameters are set by that return statement but before the function returns to its caller").

```
func export(path string, rows [][]string) error {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer f.Close()
	w := csv.NewWriter(f)
	for _, r := range rows {
		if err := w.Write(r); err != nil {
			return err
		}
	}
	return nil // forgot w.Flush(): rows are still in the buffer
}

func exportFixed(path string, rows [][]string) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer func() {
		if cerr := f.Close(); cerr != nil && err == nil {
			err = cerr // report a Close failure through the named result
		}
	}()
	w := csv.NewWriter(f)
	if err := w.WriteAll(rows); err != nil { // WriteAll calls Flush
		return err
	}
	return w.Error()
}

func main() {
	rows := [][]string{{"id", "name"}, {"1", "ana"}}
	export("a.csv", rows)
	a, _ := os.ReadFile("a.csv")
	fmt.Printf("export wrote %d bytes\n", len(a))
	exportFixed("b.csv", rows)
	b, _ := os.ReadFile("b.csv")
	fmt.Printf("exportFixed wrote %d bytes: %q\n", len(b), b)
}

$ go run .
export wrote 0 bytes
exportFixed wrote 14 bytes: "id,name\n1,ana\n"
```

**Exits that skip defers.** [os.Exit](https://pkg.go.dev/os#Exit): "The program terminates immediately; deferred functions are not run." `log.Fatal` calls `os.Exit(1)` after logging. So a `log.Fatal` in `main` skips every deferred flush, temp-file removal and buffered log write. The common fix is a `run() error` function holding all the logic and defers, with `main` doing only `if err := run(); err != nil { log.Fatal(err) }`.

```
package main

import (
	"fmt"
	"log"
)

func main() {
	defer fmt.Println("flush metrics, remove temp files")
	if err := fmt.Errorf("config missing"); err != nil {
		log.Fatal(err) // calls os.Exit(1): deferred calls do not run
	}
}

$ go run .
2026/12/31 04:27:24 config missing
exit status 1
```
*The deferred Println never printed.*

> **key:** Deferred arguments are evaluated at the defer statement; wrap them in a closure to evaluate at return. Defers run at function exit, not loop-iteration exit. Check that deferred cleanup of writers reports its error, and that nothing between the defers and the end of main calls os.Exit or log.Fatal.

**Quiz:** x := 1; defer fmt.Println(x); x = 2. What prints when the function returns?
A. 2
B. 1
C. Nothing: defer needs a function literal
D. It depends on inlining

*Answer:* B. 1. The argument x is evaluated and saved when the defer statement runs, so the deferred call prints 1. defer func() { fmt.Println(x) }() would print 2.

**Quiz:** An HTTP handler loops over 1,000 object keys, opening each with a reader and defer r.Close(). What happens under load?
A. Each reader closes at the end of its iteration
B. go vet rejects defer in loops
C. The compiler moves the defer out of the loop
D. All 1,000 stay open until the handler returns, so descriptors or connections can run out

*Answer:* D. All 1,000 stay open until the handler returns, so descriptors or connections can run out. defer is function-scoped. Close explicitly in the loop, or put each iteration in its own function so its defer runs per item.

## Lesson 12: panic and recover stop at the goroutine boundary

A **panic** is Go's run-time failure: an out-of-range index, a nil pointer dereference, a failed type assertion, or an explicit `panic(v)`. It unwinds the current goroutine, running its deferred calls. A deferred function can stop the unwinding by calling **recover**. The [spec](https://go.dev/ref/spec#Handling_panics) is precise about the limits. If nothing recovers, unwinding continues "up to any deferred by the top-level function in the executing goroutine. At that point, the program is terminated". And "The return value of recover is nil when the goroutine is not panicking or recover was not called directly by a deferred function."

Two consequences follow. A panic in one goroutine cannot be recovered by another, and it kills the whole program, not just that goroutine. And a recover wrapped in a helper does nothing.

```
func safely(f func()) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("recovered:", r)
		}
	}()
	f()
}

func main() {
	safely(func() { panic("in the same goroutine") })

	safely(func() {
		go func() { // a new goroutine: the deferred recover above cannot see this
			var m map[string]int
			m["x"] = 1
		}()
		time.Sleep(50 * time.Millisecond)
	})
	fmt.Println("not reached")
}

$ go run .
recovered: in the same goroutine
panic: assignment to entry in nil map

goroutine 4 [running]:
main.main.func2.1()
	.../recovergo/main.go:23 +0x34
created by main.main.func2 in goroutine 1
	.../recovergo/main.go:21 +0x24
exit status 2
```
*safely's deferred recover protects only the goroutine that called safely. The nil-map write happened in a new goroutine, so the whole process exited.*

**Animation: Each goroutine unwinds alone**
1. First call: the panic happens inside safely's own goroutine. Unwinding reaches safely's deferred function, recover returns the value, and main continues.
2. Second call: f starts a new goroutine. It has its own stack with no deferred calls of its own.
3. The nil-map write panics there. Unwinding runs that goroutine's defers (none), reaches its top, and the spec says the program terminates. safely's recover never ran.

This matters most in servers. The [net/http docs](https://pkg.go.dev/net/http#Handler): "If ServeHTTP panics, the server (the caller of ServeHTTP) assumes that the effect of the panic was isolated to the active request. It recovers the panic, logs a stack trace ... and either closes the network connection or sends an HTTP/2 RST_STREAM." That safety net covers only the handler's goroutine. A generated handler that does `go sendWebhook(...)` or `go audit.Log(...)` has stepped outside it: one nil map or bad index in that goroutine terminates the entire server, every in-flight request included. Background goroutines need their own deferred recover (and logging), or must not be able to panic.

The second trap: recovery code factored into a helper. Here the deferred closure calls `helper()`, which calls `recover()`. Recover is now called by `helper`, not directly by the deferred function, so it returns nil and the panic continues:

```
package main

import "fmt"

func helper() any { return recover() }

func f() (err error) {
	defer func() {
		if r := helper(); r != nil { // recover called indirectly: returns nil
			err = fmt.Errorf("recovered: %v", r)
		}
	}()
	panic("boom")
}

func main() {
	fmt.Println(f())
}

$ go run .
panic: boom

goroutine 1 [running]:
main.f()
	.../deferret/main.go:13 +0x5c
main.main()
	.../deferret/main.go:17 +0x1c
exit status 2

func f() {
	defer recover() // recover is the deferred call itself
	panic("boom")
}

$ go run .
panic: boom
...
```
*Both programs end in panic: boom. Neither recover stopped anything.*

`defer recover()` fails too (second program above): there recover is the deferred call itself, not called *by* a deferred function. The working shape is always `defer func() { if r := recover(); r != nil { ... } }()`.

A design note for review: Go's convention is that expected failures are `error` values and panics mean bugs. A library that recovers every panic and turns it into an ordinary error hides those bugs. Recover at boundaries (a request, a job, a worker goroutine), log with the stack, and keep the failure visible. No recover can stop a fatal runtime error such as concurrent map writes, a stack overflow, running out of memory or "all goroutines are asleep": those end the process.

**The guard `if r := recover(); r != nil` has a hole in old modules.** Before Go 1.21, `panic(nil)` made `recover()` return nil, so this guard treated a panic as "nothing happened" and the function returned normally. Since Go 1.21, recover returns a `*runtime.PanicNilError` ([runtime docs](https://pkg.go.dev/runtime#PanicNilError)), but only in modules whose go line is 1.21 or later; lesson 10 runs both cases. The usual source is `panic(err)` with an `err` that happens to be nil.

> **warn:** A panic in any goroutine without its own deferred recover terminates the whole program. net/http's recovery protects handler goroutines only, not goroutines that handlers start.

**Quiz:** A worker pool starts N goroutines; main has defer func(){ recover() }(). One worker indexes past the end of a slice. What happens?
A. The whole program terminates
B. Only that worker goroutine stops; the rest continue
C. main's deferred recover catches it
D. The index is clamped to the last element

*Answer:* A. The whole program terminates. recover only works for panics in its own goroutine. The worker's unwinding reaches the top of its goroutine and the program terminates. Each worker needs its own deferred recover if panics must be contained.

**Quiz:** Which deferred function actually stops a panic?
A. defer func() { go func() { recover() }() }()
B. defer handlePanic() where handlePanic calls a helper that calls recover
C. defer func() { logPanic(recover()) }()
D. defer func() { safeRecover() }() where safeRecover calls recover

*Answer:* C. defer func() { logPanic(recover()) }(). Only the logPanic version calls recover directly from the deferred function (the result is then passed to logPanic). In the other three recover is called one level deeper or in another goroutine, so it returns nil.

## Lesson 13: Goroutine leaks: the send nobody receives

Nothing in Go stops a goroutine from outside. The [spec](https://go.dev/ref/spec#Go_statements) says only that "When the function terminates, its goroutine also terminates". A goroutine blocked forever on a channel operation never terminates, and it keeps its stack and everything it references reachable. Such a goroutine is a **leak**: invisible in a unit test, a slow memory climb in a server.

The most common shape is a timeout written with `select`. It looks complete:

```
// fetch returns the result, or an error after 10ms.
func fetch() (string, error) {
	ch := make(chan string) // unbuffered: a send waits for a receiver
	go func() { ch <- slowFetch() }()
	select {
	case r := <-ch:
		return r, nil
	case <-time.After(10 * time.Millisecond):
		return "", errors.New("timeout") // nobody will ever receive from ch
	}
}

func fetchFixed() (string, error) {
	ch := make(chan string, 1) // room for the late result: the send never blocks
	go func() { ch <- slowFetch() }()
	select {
	case r := <-ch:
		return r, nil
	case <-time.After(10 * time.Millisecond):
		return "", errors.New("timeout")
	}
}

func main() {
	fmt.Println("goroutines at start:", runtime.NumGoroutine())
	for i := 0; i < 100; i++ {
		fetchFixed()
	}
	time.Sleep(400 * time.Millisecond)
	fmt.Println("after 100 fetchFixed calls:", runtime.NumGoroutine())
	for i := 0; i < 100; i++ {
		fetch()
	}
	time.Sleep(400 * time.Millisecond) // every slowFetch has finished by now
	fmt.Println("after 100 fetch calls:", runtime.NumGoroutine())
}

$ go run .
goroutines at start: 1
after 100 fetchFixed calls: 1
after 100 fetch calls: 101
```
*fetchFixed runs first: no goroutines left over. Then 100 calls to fetch leave 100 goroutines blocked forever.*

**Animation: Why the worker never finishes**
1. fetch starts the worker and waits in select on two channels: the result and a 10 ms timer.
2. At 10 ms the timer fires. fetch returns "timeout" and nobody will ever read ch again.
3. At 200 ms the worker sends on the unbuffered ch. A send there completes only when a receiver takes it, so it waits forever.
4. With make(chan string, 1) the late send drops into the buffer and returns. The worker exits; the buffer is garbage once nothing references ch.

The [memory model](https://go.dev/ref/mem#chan) states the channel rules that decide this. "A receive from an unbuffered channel is synchronized before the completion of the corresponding send on that channel": an unbuffered send cannot finish without a receiver. For buffered channels, "The kth receive from a channel with capacity C is synchronized before the completion of the k+Cth send": with capacity C, the first C sends complete without any receive. So the rule for result channels is simple: **capacity at least the number of senders that might outlive the receiver**. One worker, capacity 1; first-of-N replies, capacity N.

Other leak shapes to look for in review:

- **The consumer leaves early.** A loop ranging over a results channel returns on the first error or on a limit, while producers are still sending (the final lesson has a real one).
- **Nobody closes the channel.** A goroutine ranging over a channel ends only when it is closed.
- **Work that ignores cancellation.** A goroutine that never selects on `ctx.Done()` keeps running after its caller gave up (lesson 16).
- **Timers before Go 1.23.** `time.After` in a loop used to keep each timer alive until it fired. The [Go 1.23 notes](https://go.dev/doc/go1.23#timer-changes): unreferenced timers and tickers "become eligible for garbage collection immediately, even if their Stop methods have not been called", when the main program's module declares `go 1.23` or later in go.mod. Go 1.27 removed the `asynctimerchan` setting, so timer channels are unbuffered whatever go.mod says.

**Finding leaks.** In tests, compare `runtime.NumGoroutine()` before and after (as in the run above, after giving slow work time to finish). In a running service, the [runtime/pprof](https://pkg.go.dev/runtime/pprof#Profile) `goroutine` profile gives "stack traces of all current goroutines"; thousands of goroutines parked on the same `chan send` line is the signature of this bug. Since [Go 1.27](https://go.dev/doc/go1.27#goroutineleak-profiles) the `goroutineleak` profile (also served at `/debug/pprof/goroutineleak`) uses the garbage collector to report goroutines blocked on a channel or lock that no runnable goroutine can reach, which is exactly the fetch leak; leaks through global variables can still be missed.

**Predict:** A function starts 3 goroutines that each query one replica and send the reply on ch := make(chan Reply). It returns the first reply. What happens to the other two goroutines?

*Answer:* They block forever on `ch <- reply`, because the caller received only once and no one else will receive. Every call leaks two goroutines. Fix: `make(chan Reply, 3)`, so all three sends complete, and pass a context that is cancelled after the first reply so the slow queries stop early.

> **key:** For every `go` statement, ask how this goroutine ends: on every path, including timeouts, errors and early returns. A send on a result channel needs either a guaranteed receiver or enough buffer for every sender.

**Quiz:** Which change fixes the leak in fetch without changing its behaviour?
A. Use time.NewTimer instead of time.After
B. Close ch after the timeout
C. Make ch buffered with capacity 1
D. Call runtime.Gosched() in the worker

*Answer:* C. Make ch buffered with capacity 1. With capacity 1 the worker's single send completes even if no one ever receives. Closing ch from the receiver side would make the worker panic with send on closed channel.

**Quiz:** A test checks runtime.NumGoroutine() right after calling fetch 100 times and sees 101. Is the leak proven?
A. Not yet: the workers may still be inside slowFetch; wait longer than the slowest work and check that the count stays high
B. Yes, any count above 1 is a leak
C. No, the scheduler reuses goroutines
D. Only with -race

*Answer:* A. Not yet: the workers may still be inside slowFetch; wait longer than the slowest work and check that the count stays high. Right after the calls, the workers are legitimately still running. A leak is a goroutine that never finishes; the run above sleeps 400 ms, twice the 200 ms work, before counting.

## Lesson 14: Channels, WaitGroups and mutexes: rules the compiler does not check

Channels have three states: nil, open and closed. Each operation behaves differently in each state, and only some of the outcomes are errors you would notice. From the [spec](https://go.dev/ref/spec#Send_statements): "A send on a closed channel proceeds by causing a run-time panic. A send on a nil channel blocks forever." From [receive operations](https://go.dev/ref/spec#Receive_operator): "Receiving from a nil channel blocks forever. A receive operation on a closed channel can always proceed immediately, yielding the element type's zero value after any previously sent values have been received."

Two more rules generated loops get wrong. A `break` inside a `select` (or `switch`) leaves only that statement, not the enclosing `for` ([spec](https://go.dev/ref/spec#Break_statements)); use a labelled break or `return`. And when several cases are ready, `select` picks one "via a uniform pseudo-random selection" ([spec](https://go.dev/ref/spec#Select_statements)), so listing `ctx.Done()` first gives it no priority.

```
func main() {
	ch := make(chan int, 1)
	ch <- 7
	close(ch)
	v, ok := <-ch
	fmt.Println("buffered value after close:", v, ok)
	v, ok = <-ch
	fmt.Println("drained closed channel:  ", v, ok)

	try("send on closed channel", func() { ch <- 1 })
	try("close closed channel", func() { close(ch) })
	var nilch chan int
	try("close nil channel", func() { close(nilch) })
	select {
	case <-nilch:
		fmt.Println("never")
	default:
		fmt.Println("receive from nil channel: would block forever (select default taken)")
	}
}

$ go run .
buffered value after close: 7 true
drained closed channel:   0 false
send on closed channel   panic: send on closed channel
close closed channel     panic: close of closed channel
close nil channel        panic: close of nil channel
receive from nil channel: would block forever (select default taken)
```
*try runs one operation and reports a panic. The buffered 7 was still delivered after close; only then did receives return the zero value with ok == false.*

**Animation: Channel operations by state**
1. Open channels work as expected; a send or receive may wait for a partner or for buffer space, but it completes.
2. Closed: send and a second close panic. Receive never fails: it drains buffered values, then returns zero values forever. Use v, ok := <-ch or range to notice the close.
3. Nil: send and receive block forever (useful to disable a select case on purpose, a leak by accident). close(nil) panics.

The design rule that keeps these panics away: **only the sender closes, exactly once, after its last send**. With several senders, none of them can safely close; a coordinator closes after a `sync.WaitGroup` says all senders are done.

**WaitGroup.Add in the wrong place.** A `WaitGroup` counts outstanding work: `Add(n)` before starting, `Done()` when finished, `Wait()` blocks until zero. The [sync docs](https://pkg.go.dev/sync#WaitGroup.Add): "Note that calls with a positive delta that occur when the counter is zero must happen before a Wait." Generated code often puts `wg.Add(1)` inside the goroutine, where it may run after `Wait` has already seen zero:

```
func main() {
	for trial := 0; trial < 5; trial++ {
		var wg sync.WaitGroup
		var done atomic.Int64
		for i := 0; i < 50; i++ {
			go func() {
				wg.Add(1) // too late: Wait may already have seen a zero counter
				defer wg.Done()
				done.Add(1)
			}()
		}
		wg.Wait()
		fmt.Println("finished before Wait returned:", done.Load(), "of 50")
	}
}

$ go run .
finished before Wait returned: 37 of 50
finished before Wait returned: 19 of 50
finished before Wait returned: 29 of 50
finished before Wait returned: 39 of 50
finished before Wait returned: 14 of 50
```
*Wait returned while most goroutines had not even started. Results are missing and the count changes every run.*

Move `wg.Add(1)` before the `go` statement. [Go 1.25](https://go.dev/doc/go1.25) (newer than the Go 1.24 used for these runs) adds `WaitGroup.Go`, which does the `Add`, the `go` and the `Done` for you, and a vet analyzer, `waitgroup`, "which reports misplaced calls to sync.WaitGroup.Add".

**Copied mutexes.** The [sync docs](https://pkg.go.dev/sync#Mutex) say "A Mutex must not be copied after first use." A copy is a separate lock. Methods with value receivers copy the whole struct, mutex included, on every call, so each call locks its own private copy and nothing is protected:

```
type Counter struct {
	mu sync.Mutex
	n  map[string]int
}

func (c Counter) Inc(k string) { // value receiver: c is a copy, including mu
	c.mu.Lock()
	defer c.mu.Unlock()
	c.n[k]++
}


$ go vet .
# example.com/mutexcopy
# [example.com/mutexcopy]
./main.go:13:9: Inc passes lock by value: example.com/mutexcopy.Counter contains sync.Mutex

$ go run .
fatal error: concurrent map writes
...
```
*The map inside is shared (a map value is a reference), the lock is not. go vet's copylocks analyzer catches the receiver; the run dies with a fatal error.*

**Mutexes are not reentrant.** "A locked Mutex is not associated with a particular goroutine" ([sync](https://pkg.go.dev/sync#Mutex.Unlock)), so locking it again from the goroutine that holds it simply waits forever. This happens when a locked method calls another locked method of the same type:

```
func (s *Store) Get(k string) int {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.data[k]
}

func (s *Store) Incr(k string) {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.data[k] = s.Get(k) + 1 // Get locks mu again: Go mutexes are not reentrant
}

$ go run .
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [sync.Mutex.Lock]:
...
main.(*Store).Get(0x14000010060, {0x1029c4e20, 0x1})
	.../reentrant/main.go:14 +0x8c
main.(*Store).Incr(0x14000010060, {0x1029c4e20, 0x1})
	.../reentrant/main.go:22 +0xb8
```
*Fix: an unexported helper (get) that assumes the lock is held; exported methods lock once and call helpers.*

**RWMutex read locks do not nest either.** The [RLock docs](https://pkg.go.dev/sync#RWMutex.RLock): "It should not be used for recursive read locking; a blocked Lock call excludes new readers from acquiring the lock." If a writer arrives between the outer and inner `RLock`, the inner one waits for the writer, and the writer waits for the outer reader:

```

func get(k string) string {
	mu.RLock()
	defer mu.RUnlock()
	return cfg[k]
}

func describe() string {
	mu.RLock()
	defer mu.RUnlock()
	time.Sleep(10 * time.Millisecond) // a writer arrives meanwhile
	return "mode=" + get("mode")      // second RLock waits behind the writer
}

$ go run .
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [sync.RWMutex.RLock]:
...
main.get({0x100f0953d, 0x4})
	.../rwrecursive/main.go:13 +0x8c
main.describe()
	.../rwrecursive/main.go:22 +0xc4
...
goroutine 5 [sync.RWMutex.Lock]:
```
*Without a concurrent writer the nested RLock succeeds, so tests pass. It deadlocks only under write traffic.*

**select has no priority, measured.** The opening text of this lesson quoted the rule: when several cases are ready, `select` picks one at random. A worker loop that lists `ctx.Done()` first, as generated workers usually do, keeps taking jobs after cancellation whenever both cases are ready:

```
func worker(ctx context.Context, jobs <-chan int) (done int) {
	for {
		select {
		case <-ctx.Done(): // listed first, but has no priority
			return done
		case _, ok := <-jobs:
			if !ok {
				return done
			}
			done++
		}
	}
}

func workerFixed(ctx context.Context, jobs <-chan int) (done int) {
	for {
		if ctx.Err() != nil { // checked before every job
			return done
		}
		select {
		case <-ctx.Done():
			return done
		case _, ok := <-jobs:
			if !ok {
				return done
			}
			done++
		}
	}
}

// main: 100 buffered jobs, ctx cancelled first, then 10 calls of each
$ go run .
0 3 0 0 1 0 0 0 0 2  <- worker, 10 calls
0 0 0 0 0 0 0 0 0 0  <- workerFixed, 10 calls
```
*Each worker call returns as soon as select happens to pick ctx.Done(). Checking ctx.Err() before every receive gives cancellation the priority that the case order does not.*

**A WaitGroup passed by value is a different WaitGroup.** Like a Mutex, a `WaitGroup` "must not be copied after first use" ([sync docs](https://pkg.go.dev/sync#WaitGroup)). A worker that takes `wg sync.WaitGroup` as a parameter calls `Done` on its copy, and the original's `Wait` never returns. The same program shows vet's `sigchanyzer` check: [signal.Notify](https://pkg.go.dev/os/signal#Notify) "will not block sending to c: the caller must ensure that c has sufficient buffer space", so an unbuffered channel can miss the signal.

```
func work(id int, wg sync.WaitGroup) { // wg passed by value: a copy
	defer wg.Done()
	fmt.Println("worker", id)
}

func main() {
	var wg sync.WaitGroup
	wg.Add(1)
	go work(1, wg)
	wg.Wait()

	sig := make(chan os.Signal) // unbuffered
	signal.Notify(sig, os.Interrupt)
}

$ go vet .
# example.com/wgcopy
# [example.com/wgcopy]
./main.go:10:22: work passes lock by value: sync.WaitGroup contains sync.noCopy
./main.go:18:13: call of work copies lock value: sync.WaitGroup contains sync.noCopy
./main.go:22:2: misuse of unbuffered os.Signal channel as argument to signal.Notify

$ go run .
worker 1
fatal error: all goroutines are asleep - deadlock!

...
```
*Pass *sync.WaitGroup (or use a closure, or Go 1.25's wg.Go). copylocks is not in go test's vet subset, so only an explicit go vet finds this.*

**The runtime's deadlock detector is a last resort.** The `all goroutines are asleep - deadlock!` errors in this lesson appear only when *every* goroutine is blocked. In a server, some goroutine (a listener, a timer) is always runnable, so a deadlock between two request goroutines just hangs them. In the ASPLOS 2019 study of real Go concurrency bugs by Tu, Liu, Song and Zhang ([paper](https://songlh.github.io/paper/go-study.pdf)), the built-in detector "can only detect two blocking bugs" of the 21 the authors reproduced. The same study found that "more blocking bugs in our studied Go applications are caused by wrong message passing than by wrong shared memory protection". Goroutine dumps (lesson 13) are how such hangs are found in practice.

> **key:** Only senders close channels, once. `wg.Add` goes before `go`. Types containing a mutex use pointer receivers and are never copied. Locked methods never call other locking methods of the same lock, read locks included.

**Quiz:** Several producer goroutines send on results; each one runs defer close(results) when done. What happens?
A. The channel closes when the last producer finishes
B. Receivers block forever
C. close is ignored when other senders exist
D. The first producer to finish closes it; the others then panic on send or on a second close

*Answer:* D. The first producer to finish closes it; the others then panic on send or on a second close. close is not reference-counted. Have a separate goroutine wait on a WaitGroup for all producers and close once.

**Quiz:** type Cache struct { mu sync.Mutex; m map[string]string } with func (c Cache) Set(k, v string) { c.mu.Lock(); ... }. What does go vet say, and what is the fix?
A. Nothing; the code is correct
B. copylocks: Set passes lock by value; use a pointer receiver (c *Cache)
C. lostcancel; call Unlock
D. It is a compile error

*Answer:* B. copylocks: Set passes lock by value; use a pointer receiver (c *Cache). A value receiver copies the struct including mu, so each call locks a private copy. Pointer receivers share one mutex.

## Lesson 15: The Go memory model: happens-before, not timing

This program starts a loader goroutine and spins until a flag says the config is ready. It printed `loaded` every time we ran it. Is it correct?

```
package main

import (
	"fmt"
	"time"
)

var ready bool
var config string

func load() {
	time.Sleep(10 * time.Millisecond) // the "slow" initialisation
	config = "loaded"
	ready = true
}

func main() {
	go load()
	for !ready { // spin until load has run
	}
	fmt.Println(config)
}

$ go run .
loaded

$ go run -race .
==================
WARNING: DATA RACE
Write at 0x0001003cada8 by goroutine 6:
  main.load()
      .../spinflag/main.go:14 +0x78

Previous read at 0x0001003cada8 by main goroutine:
  main.main()
      .../spinflag/main.go:19 +0x34
...
WARNING: DATA RACE
Read at 0x0001003a49c0 by main goroutine:
  main.main()
      .../spinflag/main.go:21 +0x50
...
Previous write at 0x0001003a49c0 by goroutine 6:
  main.load()
      .../spinflag/main.go:13 +0x34
...
loaded
Found 2 data race(s)
exit status 66
```

No. The [Go memory model](https://go.dev/ref/mem) defines a **data race** as "a write to a memory location happening concurrently with another read or write to that same location, unless all the accesses involved are atomic". Two goroutines touch `ready` and `config` with no synchronisation, so both are races, and the race detector reports both. The memory model document contains almost exactly this program and says: "there is no guarantee that the write to done will ever be observed by main, since there are no synchronization events between the two threads. The loop in main is not guaranteed to finish."

It works today by accident. We compiled it with `-gcflags=-S`: Go 1.24's arm64 code reloads `ready` from memory on every iteration (`MOVBU main.ready(SB), R2` then `TBZ` back to that load). Nothing promises that. A compiler is allowed to keep the flag in a register, and the hardware may make `ready` visible before `config` (see *Memory ordering (acquire/release, seq_cst) and the C++/Rust model* for why). "It printed the right thing" is not evidence for concurrent code.

**Animation: Racy flag versus a synchronising channel**
1. Racy version: the loader writes config, then ready. Main reads ready in a loop. No operation links the two goroutines.
2. Without a happens-before edge, main may never see ready change, or may see ready == true and still read an old config. Both are allowed outcomes of a racy program.
3. Fixed: the loader closes a channel after writing config. Main blocks on <-done.
4. The memory model: closing a channel is synchronized before a receive that returns because it is closed. Everything the loader did before close happens before main continues, so config is visible.

**Happens-before** is the ordering the memory model guarantees between goroutines. You only get it from synchronising operations. The rules you will use most, quoted from the [memory model](https://go.dev/ref/mem#synchronization):

- "A send on a channel is synchronized before the completion of the corresponding receive from that channel."
- "The closing of a channel is synchronized before a receive that returns a zero value because the channel is closed."
- "For any sync.Mutex or sync.RWMutex variable l and n < m, call n of l.Unlock() is synchronized before call m of l.Lock() returns."
- "The completion of a single call of f() from once.Do(f) is synchronized before the return of any call of once.Do(f)."
- Atomic operations in `sync/atomic` also synchronise; the document says they behave as if executed "in some sequentially consistent order", the same semantics as C++'s sequentially consistent atomics and Java's volatile variables.

**Lost updates.** `counter++` reads, adds and writes back. Two goroutines can both read the same old value and both write old+1. Run with two goroutines each adding one million:

```
func main() {
	var plain int
	var safe atomic.Int64
	var wg sync.WaitGroup
	for g := 0; g < 2; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 1_000_000; i++ {
				plain++ // load, add, store: not one step
				safe.Add(1)
			}
		}()
	}
	wg.Wait()
	fmt.Println("plain:", plain, "atomic:", safe.Load())
}

$ go run .
plain: 1202765 atomic: 2000000

$ go run -race .
...
plain: 1996658 atomic: 2000000
Found 2 data race(s)
exit status 66
```
*The plain counter lost hundreds of thousands of increments in the first run (the number differs every run). atomic.Int64 (a type since Go 1.19) gives exactly 2000000.*

**Double-checked locking** is the classic "optimisation" that reintroduces a race: check a pointer without the lock, and lock only to create it. The memory model calls it out by name as incorrect, because the unsynchronised read can see the pointer before it sees the fields written through it. Go has the correct tool built in: `sync.Once`, and since [Go 1.21](https://go.dev/doc/go1.21#syncpkgsync) `sync.OnceValue`, which runs a function once and returns its result to every caller with the `once.Do` guarantee.

```

// getClient: "double-checked locking" as often generated
func getClient() *Client {
	if client == nil { // unsynchronized read
		mu.Lock()
		if client == nil {
			client = &Client{name: "api"}
		}
		mu.Unlock()
	}
	return client
}

// The fix: sync.OnceValue (Go 1.21) runs the function once and publishes its result safely.
var getClientFixed = sync.OnceValue(func() *Client { return &Client{name: "api"} })


$ go run -race .
==================
WARNING: DATA RACE
Read at 0x0001049e8800 by goroutine 6:
  main.getClient()
      .../once/main.go:17 +0x28
...
Previous write at 0x0001049e8800 by goroutine 7:
  main.getClient()
      .../once/main.go:20 +0xa8
...
```
*The race detector flags the unlocked read at line 17 against the write at line 20. getClientFixed produces no report.*

Why "harmless" races are not harmless in Go: the memory model warns that "races on multiword data structures can lead to inconsistent values not corresponding to a single write", naming "interface values, maps, slices, and strings", whose internal (pointer, length) or (pointer, type) pairs can be torn. A reader can see a new pointer with an old length. Go's memory safety assumes a race-free program.

**At scale.** Uber ran the race detector over its Go monorepo and reported the results in [A Study of Real-World Data Races in Golang](https://arxiv.org/abs/2204.00764): in "46 million lines of Go codebase hosting 2100 distinct microservices", it "found over 2000 data races, and fixed over 1000" in six months. The recurring patterns match this course: closures capturing loop variables and `err` (lessons 2 and 9), slices and maps shared across goroutines (lessons 5 and 7), values passed instead of pointers (lessons 8 and 14), misplaced `WaitGroup.Add` (lesson 14), and parallel table-driven tests (lesson 23).

**What -race cannot promise.** It reports only races that happen during the run. In the ASPLOS 2019 study by Tu et al. ([paper](https://songlh.github.io/paper/go-study.pdf)), running each reproduced bug 100 times with the detector "successfully detected 7/13 traditional bugs and 3/4 bugs caused by anonymous functions", and four of those needed around 100 runs. A clean `-race` run is evidence about the interleavings you exercised, nothing more.

> **key:** Correct concurrent Go is defined by happens-before edges, not by what happened when you ran it. Every shared variable needs a channel operation, a lock, a `sync.Once` or an atomic between its writer and its readers. Run tests with `-race`; it only sees the interleavings your tests execute.

**Quiz:** A goroutine sets results = r and then sets done = true (a plain bool). Main loops until done is true, then reads results. What does the memory model guarantee?
A. Main sees r once it sees done == true
B. Nothing: both variables are raced, so main may spin forever or read stale results
C. The program is correct on x86 only
D. Go inserts fences for bool writes

*Answer:* B. Nothing: both variables are raced, so main may spin forever or read stale results. There is no synchronising operation between the goroutines. Replace done with a channel close, a sync.WaitGroup, or an atomic.Bool (whose Store and Load synchronise).

**Quiz:** Which change makes counter++ from many goroutines correct?
A. Declare counter as volatile
B. Run with GOMAXPROCS=1
C. Call runtime.Gosched() after each increment
D. Use atomic.Int64 and counter.Add(1)

*Answer:* D. Use atomic.Int64 and counter.Add(1). Go has no volatile. Atomic Add makes the read-modify-write one indivisible operation. GOMAXPROCS=1 hides the symptom but the program still has a data race (goroutines can be preempted mid-update).

## Lesson 16: context: cancellation that actually propagates

A `context.Context` carries a deadline, a cancellation signal and request-scoped values down a call tree. Each derived context (`WithCancel`, `WithTimeout`, `WithValue`) is a child of the one it came from, and cancelling a parent cancels all its children. Functions are expected to watch `ctx.Done()` and stop when it closes. The [context docs](https://pkg.go.dev/context) also set the conventions: the context is the first parameter, named `ctx`, and "Do not store Contexts inside a struct type".

Bugs come in two opposite kinds: cancellation that leaks or never arrives, and cancellation that arrives too early.

**Animation: A context tree in an HTTP request**
1. net/http gives each request a context. The handler derives a timeout for the query and passes the request context to a background email goroutine.
2. The docs: the request context "is canceled when the client's connection closes, the request is canceled (with HTTP/2), or when the ServeHTTP method returns." The handler returns 202 and cancellation flows down.
3. The email was meant to outlive the request. context.WithoutCancel (Go 1.21) keeps the parent's values but not its cancellation, so the detached child survives. It then needs its own timeout.

**The cancel function must be called.** `WithCancel` and `WithTimeout` return a `cancel` function. The [package docs](https://pkg.go.dev/context#pkg-overview): "Failing to call the CancelFunc leaks the child and its children until the parent is canceled. The go vet tool checks that CancelFuncs are used on all control-flow paths." Discarding it with `_` is a frequent generated-code shortcut:

```
package main

import (
	"context"
	"fmt"
	"time"
)

func query(ctx context.Context) error {
	ctx, _ = context.WithTimeout(ctx, time.Second)
	select {
	case <-time.After(10 * time.Millisecond):
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func main() { fmt.Println(query(context.Background())) }

$ go run .
<nil>

$ go vet .
# example.com/ctxlost
# [example.com/ctxlost]
./main.go:10:7: the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
```
*It runs fine, which is why it ships. The timer and the child context live until the timeout fires, and under a Background parent there is no earlier cancellation. Fix: ctx, cancel := ...; defer cancel().*

**Cancellation that arrives too early.** The handler below sends an email in a goroutine and returns 202 Accepted. The [net/http docs](https://pkg.go.dev/net/http#Request.Context) say the request context is canceled "when the ServeHTTP method returns", so the email is cancelled almost immediately, and nobody is waiting to see the error:

```
func sendEmail(ctx context.Context, to string) error {
	select {
	case <-time.After(50 * time.Millisecond): // the SMTP call
		fmt.Println("sent to", to)
		return nil
	case <-ctx.Done():
		return fmt.Errorf("email to %s: %w", to, ctx.Err())
	}
}

// handler simulates an HTTP handler: ctx is the request context,
// canceled by net/http when the handler returns.
func handler(ctx context.Context, errs chan<- error) {
	go func() { errs <- sendEmail(ctx, "ana@example.com") }() // fire and forget
	// ... respond 202 Accepted and return
}

func handlerFixed(ctx context.Context, errs chan<- error) {
	bg := context.WithoutCancel(ctx) // keeps values, drops cancellation (Go 1.21)
	go func() { errs <- sendEmail(bg, "bo@example.com") }()
}

func serve(h func(context.Context, chan<- error), errs chan error) {
	ctx, cancel := context.WithCancel(context.Background())
	h(ctx, errs)
	cancel() // the request is over
	fmt.Println("result:", <-errs)
}

func main() {
	errs := make(chan error, 1)
	serve(handler, errs)
	serve(handlerFixed, errs)
}

$ go run .
result: email to ana@example.com: context canceled
sent to bo@example.com
result: <nil>
```
*serve simulates net/http by cancelling the request context when the handler returns. WithoutCancel "returns a derived context that points to the parent context and is not canceled when parent is canceled".*

**Cancellation that never arrives.** The opposite generated pattern uses `context.Background()` or `context.TODO()` deep inside a request path, or calls `time.Sleep` in a retry loop. Both ignore the caller: when the client disconnects, the work continues. A cancellable wait is `select { case <-time.After(d): case <-ctx.Done(): return ctx.Err() }`, and long loops check `ctx.Err()` each iteration. A derived context can only shorten a deadline: `WithTimeout` under a parent with an earlier deadline keeps the parent's.

**Value keys.** `context.WithValue(ctx, key, v)` attaches a value. The [docs](https://pkg.go.dev/context#WithValue): the key "should not be of type string or any other built-in type to avoid collisions between packages using context". Two packages that both use the string `"user"` overwrite each other silently:

```
// package auth
func withUser(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, "user", id)
}

// package tracing, written by someone else, also picks "user"
func withTraceUser(ctx context.Context, name string) context.Context {
	return context.WithValue(ctx, "user", name)
}

type ctxKey struct{} // unexported key type: no other package can build it

func main() {
	ctx := withUser(context.Background(), "u-42")
	ctx = withTraceUser(ctx, "debug-bot")
	fmt.Println("auth sees user:", ctx.Value("user"))

	ctx2 := context.WithValue(context.Background(), ctxKey{}, "u-42")
	fmt.Println("typed key:", ctx2.Value(ctxKey{}), " string key:", ctx2.Value("user"))
}

$ go run .
auth sees user: debug-bot
typed key: u-42  string key: <nil>
```
*With an unexported key type, no other package can even construct the key, so collisions are impossible.*

**errgroup's context dies with Wait.** `golang.org/x/sync/errgroup` (outside the standard library) is what generated code reaches for to run calls in parallel. Its [WithContext docs](https://pkg.go.dev/golang.org/x/sync/errgroup#WithContext): "The derived Context is canceled the first time a function passed to Go returns a non-nil error or the first time Wait returns, whichever occurs first." Combined with lesson 2's shadowing, that gives this bug, where every fetch succeeds and the save fails:

```
func fetch(ctx context.Context, id int) (int, error) {
	select {
	case <-time.After(10 * time.Millisecond):
		return id * 10, nil
	case <-ctx.Done():
		return 0, ctx.Err()
	}
}

func save(ctx context.Context, total int) error {
	if err := ctx.Err(); err != nil {
		return fmt.Errorf("save: %w", err)
	}
	fmt.Println("saved", total)
	return nil
}

func handle(ctx context.Context) error {
	g, ctx := errgroup.WithContext(ctx) // shadows the request ctx
	res := make([]int, 3)
	for i := range 3 {
		g.Go(func() error {
			v, err := fetch(ctx, i)
			res[i] = v
			return err
		})
	}
	if err := g.Wait(); err != nil {
		return err
	}
	return save(ctx, res[0]+res[1]+res[2]) // ctx was canceled by Wait
}

func main() {
	fmt.Println("handle:", handle(context.Background()))
}

$ go run .
handle: save: context canceled
```
*Run with golang.org/x/sync v0.11.0. g, ctx := errgroup.WithContext(ctx) shadows the request context, and after Wait the derived one is cancelled. Name it gctx and keep ctx for the work after Wait.*

errgroup also answers the fan-out question. A `go` statement per item of a caller-controlled list starts as many goroutines (and connections, and file descriptors) as the list is long. [Group.SetLimit](https://pkg.go.dev/golang.org/x/sync/errgroup#Group.SetLimit) "limits the number of active goroutines in this group to at most n"; further calls to `Go` block until a slot frees.

> **key:** Every `WithCancel`/`WithTimeout` gets `defer cancel()`. Work that must outlive a request uses `context.WithoutCancel` plus its own timeout; work that must not outlive it uses the request context and watches `ctx.Done()`. Context keys are unexported types.

**Quiz:** A handler starts go audit.Write(r.Context(), event) and returns. In production, audit records are often missing. Why?
A. The request context is canceled when the handler returns, so Write sees ctx.Done() and gives up
B. audit.Write is too slow
C. Goroutines started from handlers do not run
D. r.Context() is nil after return

*Answer:* A. The request context is canceled when the handler returns, so Write sees ctx.Done() and gives up. net/http cancels the request context when ServeHTTP returns. Detach with context.WithoutCancel(r.Context()) and add a timeout, or do the write before responding.

**Quiz:** ctx, _ := context.WithTimeout(parent, 5*time.Second) in a function that returns in 10 ms. What is the effect?
A. None; the context is garbage collected at return
B. A compile error
C. The child context and its timer stay alive until the 5 s timeout or until parent is canceled; go vet reports lostcancel
D. The parent is canceled after 5 s

*Answer:* C. The child context and its timer stay alive until the 5 s timeout or until parent is canceled; go vet reports lostcancel. The docs say failing to call the CancelFunc leaks the child until the parent is canceled. Call cancel, normally with defer, on every path.

## Lesson 17: net/http: handlers that keep writing, unclosed bodies, no timeouts

A handler validates its input and replies with an error: `http.Error(w, "missing id", http.StatusBadRequest)`. It reads like an early exit, but it is an ordinary function call. Without a `return` after it, the handler carries on with the invalid input, runs whatever business logic follows, and writes a second response into the same connection. This lesson covers the net/http contracts that generated handlers and clients break most often. Each one compiles, and most pass a happy-path test.

**Predict:** The handler below gets a request with no id. It calls http.Error, forgets to return, then sets Content-Type to JSON, calls WriteHeader(200) and writes JSON. What status, Content-Type and body does the client receive?

*Answer:* Status 400, Content-Type `text/plain; charset=utf-8`, and the body `missing id` followed by `{"id":""}`. The first write fixed the status and headers. The later `Header().Set` had no effect, the `WriteHeader(200)` was ignored with a log line, and the JSON was appended to the error text. Meanwhile the handler ran its success path with an empty id.

```
func getItem(w http.ResponseWriter, r *http.Request) {
	id := r.URL.Query().Get("id")
	if id == "" {
		http.Error(w, "missing id", http.StatusBadRequest)
		// no return: the handler keeps going
	}
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	fmt.Fprintf(w, `{"id":%q}`, id)
}

func main() {
	srv := httptest.NewServer(http.HandlerFunc(getItem))
	defer srv.Close()
	resp, err := http.Get(srv.URL + "/item")
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	body, _ := io.ReadAll(resp.Body)
	fmt.Printf("status=%d type=%q\nbody=%q\n", resp.StatusCode, resp.Header.Get("Content-Type"), body)
}

$ go run .
2026/12/31 05:44:17 http: superfluous response.WriteHeader call from main.getItem (main.go:17)
status=400 type="text/plain; charset=utf-8"
body="missing id\n{\"id\":\"\"}"
```
*A real HTTP server (httptest.NewServer) on localhost. The first line is net/http's own log, written to stderr by the server.*

**Animation: One request, two responses written**
1. The client sends GET /item with no id. The server calls the handler with a ResponseWriter w.
2. http.Error sets Content-Type text/plain, calls WriteHeader(400) and writes "missing id". The status and headers are now fixed.
3. No return, so the handler continues. Header().Set after WriteHeader has no effect, and WriteHeader(200) is ignored; the server logs "superfluous response.WriteHeader call".
4. Fprintf appends the JSON to the body. The client gets status 400 with two documents glued together, and any side effects of the success path already happened.
5. With return after http.Error, the handler stops at the first response. The client gets one clean 400 and nothing else runs.

The [http.Error docs](https://pkg.go.dev/net/http#Error) say it plainly: "It does not otherwise end the request; the caller should ensure no further writes are done to w." The [ResponseWriter contract](https://pkg.go.dev/net/http#ResponseWriter) explains the rest: "Changing the header map after a call to WriteHeader (or Write) has no effect unless the HTTP status code was of the 1xx class or the modified headers are trailers", and "If WriteHeader is not called explicitly, the first call to Write will trigger an implicit WriteHeader(http.StatusOK)."

Two everyday shapes of the same rule:

- Middleware that sets `Cache-Control` or CORS headers *after* calling `next.ServeHTTP`. The handler has usually written already, so the headers never leave the server. Set them before calling `next`.
- A handler streams its body in several `Write` or `fmt.Fprintf` calls, hits an error half-way, and then calls `w.WriteHeader(500)`. The first write already sent 200, so the client sees a truncated 200. Build the body in a buffer first, then write status and body. (`json.NewEncoder(w).Encode(v)` marshals the whole value before writing, so a marshaling error writes nothing.)

No vet check or staticcheck rule reports a missing `return`. The review rule: every `http.Error`, `http.Redirect` or `WriteHeader` on an error path is followed by `return`. (In tests, read headers with `rec.Result().Header`, which is snapshotted at the first write; `rec.Header()` is the live map and can show a later Content-Type that a real client never receives.)

**Header names are canonicalised.** `Header` is a `map[string][]string`, but `Set`, `Add` and `Get` rewrite the key with [CanonicalHeaderKey](https://pkg.go.dev/net/http#CanonicalHeaderKey), which "converts the first letter and any letter following a hyphen to upper case; the rest are converted to lowercase". [Header.Get](https://pkg.go.dev/net/http#Header.Get) "assumes that all keys are stored in canonical form". Indexing the map directly with a lowercase name, a habit from languages whose header objects are case-insensitive, finds nothing:

```
func main() {
	h := http.Header{}
	h.Set("x-request-id", "abc") // stored under the canonical key
	fmt.Printf("map index: %q\n", h["x-request-id"])
	fmt.Printf("Get:       %q\n", h.Get("x-request-id"))
	for k := range h {
		fmt.Println("stored key:", k)
	}
}

$ go run .
map index: []
Get:       "abc"
stored key: X-Request-Id
```
*Incoming requests are canonicalised too: the Request.Header docs say "The request parser implements this by using CanonicalHeaderKey", so r.Header["x-request-id"] is empty whatever case the client sent. staticcheck SA1008 reports non-canonical keys in Header map indexing.*

**The client side.** This is the fetch helper an assistant writes when asked to "get a user from the API". It works against a healthy server. Look for three bugs before reading on:

```
func fetchUser(url string) (User, error) {
	var u User
	resp, err := http.Get(url)
	defer resp.Body.Close()
	if err != nil {
		return u, err
	}
	err = json.NewDecoder(resp.Body).Decode(&u)
	return u, err
}

// main calls it on /ok, on /missing (404 with a JSON error body),
// on /down (502 with an HTML page), then on a port where nothing listens
$ go run .
/ok      user={ID:1 Name:ana} err=<nil>
/missing user={ID:0 Name:} err=<nil>
/down    user={ID:0 Name:} err=invalid character '<' looking for beginning of value
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x2 addr=0x40 pc=0x102b55440]

goroutine 1 [running]:
...

$ go vet .
# example.com/fetchbad
# [example.com/fetchbad]
./main.go:18:8: using resp before checking for errors
```
*A 404 decoded into an empty User with a nil error; a 502 produced a confusing JSON syntax error; a refused connection dereferenced a nil resp. go vet's httpresponse check reports the last one.*

The contracts, from the [package docs](https://pkg.go.dev/net/http#Client.Do):

1. **Status codes are not errors.** "A non-2xx status code doesn't cause an error." Check `resp.StatusCode` before decoding, or a 404 error body decodes into a zero-valued result.
2. **Close the body, after checking err.** "On error, any Response can be ignored", so `resp` may be nil and `defer resp.Body.Close()` above the check panics. When err is nil, "resp always contains a non-nil resp.Body", and the caller must close it ([Get](https://pkg.go.dev/net/http#Get)).
3. **Read to EOF and close to reuse the connection.** "If the Body is not both read to EOF and closed, the Client's underlying RoundTripper (typically Transport) may not be able to re-use a persistent TCP connection." [Go 1.27](https://go.dev/doc/go1.27#nethttppkgnethttp) made `Close` drain unread content "up to a conservative limit", so closing matters most; an unclosed body still leaks.

vet's `httpresponse` catches the misplaced defer; golangci-lint's `bodyclose` checks that bodies are closed. Neither checks the status code.

```
// One client for the whole program: it pools connections and is safe for concurrent use.
var client = &http.Client{Timeout: 300 * time.Millisecond}

func fetchUser(ctx context.Context, url string) (User, error) {
	var u User
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return u, err
	}
	resp, err := client.Do(req)
	if err != nil {
		return u, err
	}
	defer resp.Body.Close() // only after err is known to be nil
	if resp.StatusCode != http.StatusOK {
		msg, _ := io.ReadAll(io.LimitReader(resp.Body, 512))
		return u, fmt.Errorf("GET %s: %s: %s", url, resp.Status, msg)
	}
	return u, json.NewDecoder(resp.Body).Decode(&u)
}

// against /missing (404), /slow (sleeps 2 s) and a closed port
$ go run .
/missing err=GET http://127.0.0.1:52447/missing: 404 Not Found: {"error":"user not found"}
/slow    err=Get "http://127.0.0.1:52447/slow": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
refused  err=Get "http://127.0.0.1:1/": dial tcp 127.0.0.1:1: connect: connection refused
```
*One shared client with a timeout, the caller's context on the request, Close only after err is nil, the status checked, and at most 512 bytes of an error body read into the message.*

**Timeouts are off by default.** [Client](https://pkg.go.dev/net/http#Client): "A Timeout of zero means no timeout", and `http.Get` uses `DefaultClient`, a zero `Client`. A server that accepts the connection and never answers holds such a call, and its goroutine, forever. The server side is the same: for [Server](https://pkg.go.dev/net/http#Server) `ReadTimeout` and `WriteTimeout`, "A zero or negative value means there will be no timeout", and `http.ListenAndServe` builds a zero Server. Set at least `ReadHeaderTimeout` on servers; the docs note that "most users will prefer" it to `ReadTimeout`. How to choose the values (budgets, retries, idempotency) is the subject of *RPC in practice: gRPC, deadlines, retries with backoff, hedging and idempotency keys*.

Three more client rules from the same docs:

- "Clients should be reused instead of created as needed. Clients are safe for concurrent use by multiple goroutines." A new `Client` or `Transport` per request throws away pooled connections.
- Pass the caller's context with `http.NewRequestWithContext`, so a cancelled request stops its outgoing calls (golangci-lint `noctx` finds requests without one).
- A hand-written retry that resends the same `*http.Request` can lose its body, because the first attempt consumed it: on Go 1.24.2 a second `Do` with a body from a custom `io.Reader` sent 0 bytes. The client rewinds a body only when `Request.GetBody` is set, which `NewRequest` does for `*bytes.Buffer`, `*bytes.Reader` and `*strings.Reader` bodies (a `strings.Reader` body was resent intact). Build a new request per attempt.

**Reading a body by hand.** The [io.Reader contract](https://pkg.go.dev/io#Reader) allows a `Read` to return data *and* an error in the same call: "Callers should always process the n > 0 bytes returned before considering the error err." A loop that checks `err` first drops the final chunk:

```
// readAllBuggy treats any error as "nothing was read".
func readAllBuggy(r io.Reader) []byte {
	var out []byte
	buf := make([]byte, 4)
	for {
		n, err := r.Read(buf)
		if err != nil {
			return out // drops the n bytes returned with the error
		}
		out = append(out, buf[:n]...)
	}
}

func main() {
	// DataErrReader returns the final bytes together with io.EOF,
	// which io.Reader explicitly allows.
	r := iotest.DataErrReader(strings.NewReader("hello world"))
	fmt.Printf("buggy:   %q\n", readAllBuggy(r))

	r = iotest.DataErrReader(strings.NewReader("hello world"))
	all, err := io.ReadAll(r)
	fmt.Printf("ReadAll: %q %v\n", all, err)
}

$ go run .
buggy:   "hello wo"
ReadAll: "hello world" <nil>
```
*testing/iotest.DataErrReader returns the last bytes together with io.EOF, as some real readers do. One Read also need not fill the buffer; use io.ReadFull for fixed-size headers.*

Prefer `io.ReadAll`, `io.Copy` or a decoder over hand-written loops, and bound what you read from the network with `io.LimitReader` or `http.MaxBytesReader`. An unbounded read of a request body lets one client exhaust the server's memory: a denial-of-service finding, the territory of *Secure code review: spot the bug in Python, Go, JS, C and Rust* and its gosec tool. One vet check from a newer toolchain also belongs here: Go 1.25's `hostport` "reports uses of fmt.Sprintf("%s:%d", host, port) to construct addresses for net.Dial, as these will not work with IPv6" ([release notes](https://go.dev/doc/go1.25#vet)); use `net.JoinHostPort`.

> **key:** Handlers: return after every http.Error or redirect, set headers before the first Write, and remember Write implies 200. Clients: check err, then defer Body.Close, then check StatusCode; reuse one Client with a Timeout and pass the request context. Servers: set ReadHeaderTimeout. Readers: process n bytes before err.

**Quiz:** resp, err := http.Get(url) returns err == nil and resp.StatusCode == 503. The code checks only err and then decodes the body into a struct. What happens?
A. http.Get returns an error for 5xx, so the decode never runs
B. The 503 body (often HTML or an error object) is decoded: either a decode error that hides the real cause, or a zero-valued struct with a nil error
C. Decode returns the status code as its error
D. The Transport retries until it gets a 200

*Answer:* B. The 503 body (often HTML or an error object) is decoded: either a decode error that hides the real cause, or a zero-valued struct with a nil error. A non-2xx status is not an error in net/http. Check resp.StatusCode before decoding, and include the status and a bounded piece of the body in the error.

**Quiz:** A logging middleware calls next.ServeHTTP(w, r) and then w.Header().Set("Cache-Control", "no-store"). Responses arrive without the header. Why?
A. Cache-Control is removed by the Transport
B. Header().Set only works on requests
C. The handler already wrote the response, and header changes after WriteHeader or Write have no effect
D. Headers must be set with Add, not Set

*Answer:* C. The handler already wrote the response, and header changes after WriteHeader or Write have no effect. The ResponseWriter contract says changes after WriteHeader (or the first Write, which implies it) have no effect except for 1xx codes and trailers. Set headers before calling next.

## Lesson 18: database/sql: rows that hold connections, NULLs and transactions

`*sql.DB` is not a connection. It is a pool of connections that database/sql opens, reuses and closes for you. Every query borrows a connection and must give it back. Most database/sql bugs in generated code are about that borrowing: a result set (`*sql.Rows`) holds its connection until it is closed, and a transaction (`*sql.Tx`) holds one until it commits or rolls back.

Tiny example: a helper that checks whether a user exists by calling `db.Query` and returning `rows.Next()`. The answer is right. The connection is never returned. SQL semantics themselves (NULL logic, isolation anomalies) are in *SQL pitfalls: NULL logic, isolation anomalies, implicit casts and ORM traps*; building queries with Sprintf is an injection bug, covered in *Injection: when data becomes code*. This lesson is the Go API.

**Predict:** userExists runs db.Query and returns rows.Next() without closing rows. The pool allows 2 open connections (SetMaxOpenConns(2)). What happens on the third call?

*Answer:* It blocks, with no error and no timeout. Calls 1 and 2 each left a `Rows` open, and each open `Rows` keeps its connection checked out. Call 3 asks the pool for a connection and waits for one to be returned, which never happens. `db.Query` uses `context.Background` internally, so nothing cancels the wait.

```
func userExists(db *sql.DB, name string) (bool, error) {
	rows, err := db.Query("SELECT id FROM users WHERE name = ?", name)
	if err != nil {
		return false, err
	}
	return rows.Next(), nil // rows never closed
}

// main: SetMaxOpenConns(2), then three calls, each given 2 s
$ go run .
call 1: exists=true inUse=1
call 2: exists=true inUse=2
call 3: still blocked after 2s, inUse=2 waitCount=1
```
*Run with the cgo SQLite driver github.com/mattn/go-sqlite3 v1.14.28 on an in-memory database. db.Stats() reports InUse (connections checked out) and WaitCount (callers that had to wait).*

**Animation: A pool of two connections and rows nobody closes**
1. Call 1 runs its query on conn A and returns rows.Next(). The Rows is never closed, so conn A stays checked out.
2. Call 2 cannot use conn A, so the pool opens conn B. Same leak: InUse is now 2, the pool limit.
3. Call 3 waits for a connection to come back. None will. After 2 s the harness gives up: inUse=2, waitCount=1. A real server would hang this request forever.
4. Fixed (QueryRow, or defer rows.Close()): each call returns its connection immediately and the next call reuses conn A. InUse is 0 between calls. Simplified: real durations are far below 1 ms.

Why tests miss it: [Rows.Close](https://pkg.go.dev/database/sql#Rows.Close) says "If Rows.Next is called and returns false and there are no further result sets, the Rows are closed automatically". A loop that runs to the end releases the connection by accident, so the leak appears only on early returns: a `return rows.Next()`, a `break` after the first match, or a `return err` from inside the loop. And with the default pool, [SetMaxOpenConns](https://pkg.go.dev/database/sql#DB.SetMaxOpenConns) says "The default is 0 (unlimited)", so instead of blocking, the program opens new connections until the database refuses them. The [Go tutorial](https://go.dev/doc/database/querying) gives the rule: "it is better to use defer to make sure rows is closed no matter what."

```
func userExists(ctx context.Context, db *sql.DB, name string) (bool, error) {
	var ok bool
	err := db.QueryRowContext(ctx,
		"SELECT EXISTS(SELECT 1 FROM users WHERE name = ?)", name).Scan(&ok)
	return ok, err // QueryRow's Scan closes its rows
}

func listUsers(ctx context.Context, db *sql.DB) ([]string, error) {
	rows, err := db.QueryContext(ctx, "SELECT name FROM users ORDER BY id")
	if err != nil {
		return nil, err
	}
	defer rows.Close() // runs on every return path
	var names []string
	for rows.Next() {
		var n string
		if err := rows.Scan(&n); err != nil {
			return nil, err
		}
		names = append(names, n)
	}
	return names, rows.Err() // an error that ended the loop early
}

$ go run .
call 1: exists=true err=<nil> inUse=0
call 2: exists=true err=<nil> inUse=0
call 3: exists=true err=<nil> inUse=0
[ana ana] <nil> inUse: 0
```
*QueryRow's Scan closes its result. In listUsers, defer rows.Close() covers every return, and rows.Err() reports an error that ended the loop early. Same pool limit of 2: InUse stays 0.*

**rows.Err() is not optional.** [Rows.Next](https://pkg.go.dev/database/sql#Rows.Next) "returns true on success, or false if there is no next result row or an error happened while preparing it. Rows.Err should be consulted to distinguish between the two cases." Without the check, a connection that drops in the middle of a large result returns a truncated list as success. The tutorial: "Be sure to check for an error from sql.Rows after looping over query results."

Two smaller rules. Use `Exec` for statements that return no rows (INSERT, UPDATE, DELETE); `Query` returns a `Rows` that must still be closed. And size the pool deliberately with `SetMaxOpenConns`. The golangci-lint linters `sqlclosecheck` ("Checks that sql.Rows, sql.Stmt, sqlx.NamedStmt, pgx.Query are closed") and `rowserrcheck` ("Checks whether Rows.Err of rows is checked successfully") encode both habits; `db.Stats().InUse` in a test catches the rest.

**NULL and missing rows.** A nullable column cannot be scanned into a plain `string` or `int`. Test databases seeded without NULLs hide it until the first real row with a missing value. And "no such row" is reported as an error, which generated code often treats as a server failure, or the reverse:

```
// in main, after sql.Open and inserting (ana, nick NULL) and (bo, "b")
var nick string
err = db.QueryRow(`SELECT nick FROM users WHERE name = 'ana'`).Scan(&nick)
fmt.Println("into string:    ", err)

var ns sql.NullString
err = db.QueryRow(`SELECT nick FROM users WHERE name = 'ana'`).Scan(&ns)
fmt.Printf("into NullString: %+v %v\n", ns, err)

var p *string
err = db.QueryRow(`SELECT nick FROM users WHERE name = 'ana'`).Scan(&p)
fmt.Println("into *string:   ", p, err)

var id int
err = db.QueryRow(`SELECT id FROM users WHERE name = 'zed'`).Scan(&id)
wrapped := fmt.Errorf("load user zed: %w", err)
fmt.Println("no row:         ", err)
fmt.Println("wrapped == ErrNoRows:", wrapped == sql.ErrNoRows, " errors.Is:", errors.Is(wrapped, sql.ErrNoRows))

$ go run .
into string:     sql: Scan error on column index 0, name "nick": converting NULL to string is unsupported
into NullString: {String: Valid:false} <nil>
into *string:    <nil> <nil>
no row:          sql: no rows in result set
wrapped == ErrNoRows: false  errors.Is: true
```
*The users table has nick NULL for ana. The comparison at the end is lesson 4 again: a repository layer that wraps errors breaks every == sql.ErrNoRows check above it.*

- [Row.Scan](https://pkg.go.dev/database/sql#Row.Scan): "If no row matches the query, Scan returns ErrNoRows." Map it to "not found" with `errors.Is`, and do not do the opposite either: `if err != nil && err != sql.ErrNoRows` followed by use of the zero-valued struct treats a missing row as found. The same doc adds a silent case: "If more than one row matches the query, Scan uses the first row and discards the rest."
- For NULL, scan into [sql.NullString](https://pkg.go.dev/database/sql#NullString) (`Valid` is false for NULL), the generic [`sql.Null[T]`](https://pkg.go.dev/database/sql#Null) added in Go 1.22, or a pointer such as `*string`, which stays nil. `COALESCE(nick, '')` in SQL also works, but then NULL and empty string become the same value; decide whether that is acceptable.

**Transactions.** The [Tx docs](https://pkg.go.dev/database/sql#Tx): "A transaction must end with a call to Tx.Commit or Tx.Rollback." Until then it holds its connection. The [transactions tutorial](https://go.dev/doc/database/execute-transactions) adds two rules generated code breaks: "take care not to call the non-transaction sql.DB methods directly, too, as those will execute outside the transaction, giving your code an inconsistent view of the state of the database or even causing deadlocks", and "Do not use transaction-related SQL statements such as BEGIN and COMMIT directly". Here is the deadlock, with a pool of one connection to make it certain:

```
func renameBuggy(db *sql.DB, id int, name string) (int, error) {
	tx, err := db.Begin()
	if err != nil {
		return 0, err
	}
	if _, err := tx.Exec(`UPDATE users SET name = ? WHERE id = ?`, name, id); err != nil {
		return 0, err // tx never ends: its connection stays checked out
	}
	var n int
	// db, not tx: this needs a second connection and runs outside the transaction
	err = db.QueryRow(`SELECT count(*) FROM users WHERE name = ?`, name).Scan(&n)
	if err != nil {
		return 0, err
	}
	return n, tx.Commit()
}

func renameFixed(db *sql.DB, id int, name string) (int, error) {
	tx, err := db.Begin()
	if err != nil {
		return 0, err
	}
	defer tx.Rollback() // no-op after a successful Commit
	if _, err := tx.Exec(`UPDATE users SET name = ? WHERE id = ?`, name, id); err != nil {
		return 0, err
	}
	var n int
	if err := tx.QueryRow(`SELECT count(*) FROM users WHERE name = ?`, name).Scan(&n); err != nil {
		return 0, err
	}
	return n, tx.Commit()
}

// main: SetMaxOpenConns(1), each version given 2 s
$ go run .
renameBuggy: still blocked after 2s, inUse=1 waitCount=1
renameFixed: n=1 err=<nil>
```
*The tx holds the only connection; db.QueryRow waits for it forever. The fixed version reads through tx and defers Rollback.*

The tutorial's pattern is the fix: "Defer the transaction's rollback. If the transaction succeeds, it will be committed before the function exits, making the deferred rollback call a no-op." It also covers every early `return err`, which in `renameBuggy` leaks the transaction and its connection exactly like an unclosed `Rows`. With a larger pool the `db` call does not hang; it runs on a different connection, outside the transaction, and may not see the transaction's uncommitted update. What it can see depends on the database's isolation rules, which is a SQL question for the SQL pitfalls course.

> **key:** Every Rows gets defer rows.Close() and a rows.Err() check after the loop; single rows use QueryRow. ErrNoRows is "not found", tested with errors.Is. Nullable columns scan into sql.Null types or pointers. Every Tx gets defer tx.Rollback(), and inside a transaction every statement goes through tx, never db.

**Quiz:** listOrders loops over rows and returns early on the first row with a bad status, without defer rows.Close(). Its unit test, with three good rows, passes and db.Stats().InUse is 0 afterwards. Why did the test miss the leak?
A. database/sql closes Rows when they are garbage collected
B. When Next returns false at the end of the results, the Rows close automatically, so only the early-return path leaks
C. InUse does not count connections held by Rows
D. SQLite has no connection pool

*Answer:* B. When Next returns false at the end of the results, the Rows close automatically, so only the early-return path leaks. Rows.Close documents the automatic close when Next returns false. Tests that read every row exercise that path. Add defer rows.Close() right after the error check, and add a test with a row that triggers the early return.

**Quiz:** Inside a transaction, the code updates a row with tx.Exec and then reads it back with db.QueryRow. What is wrong?
A. Nothing; the read sees the update
B. QueryRow cannot be used after Exec
C. tx.Exec commits immediately
D. db.QueryRow runs outside the transaction on another connection: it may not see the uncommitted update, and with a small pool it can wait forever for the connection the tx holds

*Answer:* D. db.QueryRow runs outside the transaction on another connection: it may not see the uncommitted update, and with a small pool it can wait forever for the connection the tx holds. The tutorial warns that sql.DB methods "execute outside the transaction". Use tx.QueryRow for reads that belong to the transaction.

## Lesson 19: Numbers: silent wraparound, truncation and float conversion

In C, signed integer overflow is undefined behaviour (*C and C++ undefined behavior: what the standard allows the optimizer to do*). Go chose the opposite: it is defined, and it is silent. The [spec](https://go.dev/ref/spec#Integer_overflow): "For signed integers, the operations +, -, *, /, and << may legally overflow and the resulting value exists and is deterministically defined by the signed integer representation ... Overflow does not cause a run-time panic." Conversions are just as quiet ([conversions](https://go.dev/ref/spec#Conversions)): a value is sign- or zero-extended and "then truncated to fit in the result type's size ... there is no indication of overflow."

```
// shard picks one of n shards for a key.
func shard(key string, n int) int {
	h := fnv.New32a()
	h.Write([]byte(key))
	return int(int32(h.Sum32())) % n // int32 conversion can make it negative
}

func main() {
	var views int32 = math.MaxInt32
	views++
	fmt.Println("MaxInt32 + 1 =", views)

	port, _ := strconv.Atoi("70000")
	fmt.Println("uint16(70000) =", uint16(port))

	fmt.Println("-7 / 2 =", -7/2, "  -7 % 3 =", -7%3)

	for _, k := range []string{"ana", "bo", "cy", "dee"} {
		fmt.Printf("shard(%q) = %d\n", k, shard(k, 8))
	}

	p, err := strconv.ParseUint("70000", 10, 16)
	fmt.Println(p, err)
}

$ go run .
MaxInt32 + 1 = -2147483648
uint16(70000) = 4464
-7 / 2 = -3   -7 % 3 = -1
shard("ana") = 5
shard("bo") = 6
shard("cy") = 1
shard("dee") = -3
65535 strconv.ParseUint: parsing "70000": value out of range
```

**Animation: What the bits do**
1. MaxInt32 is a 0 sign bit followed by 31 ones.
2. Adding 1 carries into the sign bit. In two's complement that pattern is the most negative int32. No panic, no error.
3. 70000 needs 17 bits. uint16(port) keeps the low 16 and drops the 1 above them: 4464. A port check written after this conversion validates the wrong number.
4. For "dee", FNV-1a (the 32-bit hash from hash/fnv) gives 3361309509, which has the top bit set. int32 reads that bit as a sign: -933657787.
5. Go's % takes the sign of the dividend (truncated division), so -933657787 % 8 is -3. Used as an index, shards[-3] panics at run time.

The `%` rule is in the spec's [arithmetic operators](https://go.dev/ref/spec#Arithmetic_operators): integer division truncates toward zero ("truncated division"), and the remainder takes the dividend's sign, so `-7 / 2` is `-3` and `-7 % 3` is `-1`. Generated hashing and bucketing code converts hashes to `int` and takes `%`, which works on most keys and fails on some. Keep hash arithmetic unsigned: `h.Sum32() % uint32(n)`.

For parsing, ask the parser for the size you need. `strconv.Atoi` "is equivalent to ParseInt(s, 10, 0), converted to type int" ([strconv](https://pkg.go.dev/strconv#Atoi)), so the later conversion to `uint16` truncates silently. `strconv.ParseUint(s, 10, 16)` returns a range error instead, because "The bitSize argument specifies the integer type that the result must fit into" (last line of the run above). Integer division also happens before any conversion: with ints 7 and 2, `float64(sum/count)` is 3, not 3.5; convert the operands first.

**Predict:** A form sends price = 0.29 (dollars) as a float64 variable. The code stores cents as int(price * 100). What is stored?

*Answer:* 28. In binary floating point, 0.29 times 100 is 28.999999999999996, and converting a float to an integer truncates: "the fraction is discarded (truncation towards zero)" ([spec](https://go.dev/ref/spec#Conversions)). Use `math.Round` before converting, and better, carry money as integer cents (or a decimal type) from the start.

```
func main() {
	vals := []float64{3.99, -3.99, 1e20, math.Inf(1), math.NaN()}
	for _, f := range vals {
		fmt.Printf("int64(%v) = %d\n", f, int64(f))
	}

	const c = 0.1 + 0.2 // untyped constants: exact arithmetic
	fmt.Println("constant:", c == 0.3)
	a, b := 0.1, 0.2 // float64 variables: binary floating point
	fmt.Println("variables:", a+b == 0.3, a+b)

	price := 0.29 // dollars, from a form field
	fmt.Println("cents:", int(price*100), " rounded:", int(math.Round(price*100)))
}

$ go run .
int64(3.99) = 3
int64(-3.99) = -3
int64(1e+20) = 9223372036854775807
int64(+Inf) = 9223372036854775807
int64(NaN) = 0
constant: true
variables: false 0.30000000000000004
cents: 28  rounded: 29
```
*The values 1e20, +Inf and NaN are outside int64. On arm64 the results saturate and NaN gives 0; the spec makes them implementation-dependent, so other platforms may print something else.*

Three rules from that run. First, float-to-integer conversion truncates toward zero. Second, the spec: "In all non-constant conversions involving floating-point or complex values, if the result type cannot represent the value the conversion succeeds but the result value is implementation-dependent." Never convert unchecked floats from input (JSON numbers, divisions) to integers. Third, the constant line printed `true` because "Constant expressions are always evaluated exactly" ([constant expressions](https://go.dev/ref/spec#Constant_expressions)): `0.1 + 0.2` as an untyped constant is exactly 0.3. The same arithmetic on `float64` variables is not, so a unit test written with constants can pass while the real code, using variables, fails.

**Two more quiet parses and loops.** With base 0, [strconv.ParseInt](https://pkg.go.dev/strconv#ParseInt) reads the base from the prefix: "2 for "0b", 8 for "0" or "0o", 16 for "0x", and 10 otherwise", and "for argument base 0 only, underscore characters are permitted". Generated code uses base 0 to "accept any format", and a zero-padded ID such as 010 becomes 8. And an unsigned loop counter can never be below zero, so a countdown with `i >= 0` never stops; it wraps to the largest uint64 instead (staticcheck SA4003, "Comparing unsigned values against negative values is pointless"):

```
func main() {
	for _, s := range []string{"10", "010", "0x10", "1_000"} {
		n, err := strconv.ParseInt(s, 0, 64) // base 0: the prefix decides
		fmt.Printf("ParseInt(%q, 0) = %d %v\n", s, n, err)
	}
	n, err := strconv.Atoi("010")
	fmt.Println("Atoi(\"010\") =", n, err)
}

$ go run .
ParseInt("10", 0) = 10 <nil>
ParseInt("010", 0) = 8 <nil>
ParseInt("0x10", 0) = 16 <nil>
ParseInt("1_000", 0) = 1000 <nil>
Atoi("010") = 10 <nil>

func main() {
	items := []string{"a", "b", "c"}
	steps := 0
	for i := uint(len(items)) - 1; i >= 0; i-- { // i >= 0 is always true for uint
		steps++
		if steps > 5 {
			fmt.Println("still looping, i =", i)
			break
		}
	}
}

$ go run .
still looping, i = 18446744073709551613
```
*Use base 10 for decimal input. Count down with a signed index, or loop for i := len(items); i > 0; i-- and use i-1.*

> **key:** Go integer overflow and narrowing conversions are defined, silent and common. In review, find every conversion to a smaller or signed type and every `%` on a value that could be negative, and check float-to-int conversions for rounding and range.

**Quiz:** n, _ := strconv.Atoi(r.FormValue("limit")); buf := make([]byte, int32(n)). A client sends limit=4294967297. What happens?
A. Atoi fails, so n is 0
B. A panic: integer overflow
C. int32(n) truncates 4294967297 to 1, so the buffer has 1 byte
D. The conversion saturates at MaxInt32

*Answer:* C. int32(n) truncates 4294967297 to 1, so the buffer has 1 byte. On a 64-bit platform Atoi succeeds (it fits in int). The conversion keeps the low 32 bits: 4294967297 is 2^32 + 1, so the result is 1. Parse with ParseInt(s, 10, 32) and validate the range.

**Quiz:** bucket := int(int32(hash)) % len(buckets), with hash a uint32. When can this panic?
A. When hash has its top bit set: int32 makes it negative, % keeps the sign, and a negative index panics
B. Never: % always returns a value below len(buckets)
C. Only when len(buckets) is 0
D. Only on 32-bit platforms

*Answer:* A. When hash has its top bit set: int32 makes it negative, % keeps the sign, and a negative index panics. Go's remainder takes the sign of the dividend. Keep the arithmetic unsigned: int(hash % uint32(len(buckets))). (len 0 would also panic, with integer divide by zero.)

## Lesson 20: Strings are bytes: slicing, runes, Trim and Split

A Go string is a read-only sequence of bytes, conventionally UTF-8 text. `len(s)` counts bytes, and `s[i]` is a byte. The Go blog post [Strings, bytes, runes and characters](https://go.dev/blog/strings) puts it plainly: "indexing a string yields its bytes, not its characters". A `for range` loop, by contrast, "decodes one UTF-8-encoded rune on each iteration", where a **rune** is a Unicode code point. Accented letters, most non-Latin scripts and emoji take 2 to 4 bytes each, so byte arithmetic on text cuts characters in half.

```
// preview cuts a title to at most 10 characters for a list view.
func preview(s string) string {
	if len(s) > 10 {
		return s[:10] + "..."
	}
	return s
}

func previewFixed(s string) string {
	r := []rune(s)
	if len(r) > 10 {
		return string(r[:10]) + "..."
	}
	return s
}

func main() {
	t := "Crème brûlée"
	fmt.Println(len(t), utf8.RuneCountInString(t))
	p := preview(t)
	fmt.Printf("%q valid UTF-8: %v\n", p, utf8.ValidString(p))
	fmt.Printf("%q\n", previewFixed(t))
	for i, r := range "né" {
		fmt.Printf("byte offset %d: %q (%d bytes)\n", i, r, utf8.RuneLen(r))
	}
	fmt.Println("t[2] =", t[2], " string(t[2]) =", string(t[2]))
	for _, r := range "a\xffb" {
		fmt.Printf("%q ", r)
	}
	fmt.Println()
}

$ go run .
15 12
"Crème br\xc3..." valid UTF-8: false
"Crème brûl..."
byte offset 0: 'n' (1 bytes)
byte offset 1: 'é' (2 bytes)
t[2] = 195  string(t[2]) = Ã
'a' '�' 'b' 
```

**Animation: The 15 bytes of "Crème brûlée"**
1. 12 characters, 15 bytes: è, û and é each take two bytes in UTF-8 (lead byte c3, then a continuation byte).
2. s[:10] keeps bytes 0 to 9. Byte 9 is the lead byte of û; its continuation byte 10 is cut off. The result is not valid UTF-8: a lone c3 byte that prints as garbage or as a replacement character.
3. []rune(s) decodes to 12 code points first, so the first 10 runes end cleanly after the l: "Crème brûl".

When `range` meets invalid UTF-8, the [spec](https://go.dev/ref/spec#For_range) says "the second value will be 0xFFFD, the Unicode replacement character, and the next iteration will advance a single byte in the string" (the last output line). So truncated strings do not crash; they silently corrupt text stored in databases, logs or JSON. Use `[]rune` conversion or the `unicode/utf8` functions for character counts and cuts. A rune is still not what a user sees as one character (an accent can be a separate combining code point); for those layers, and for the security side of Unicode, see *Encodings, parsers and Unicode attacks*.

**string(int) is not Itoa.** Converting an integer to a string yields the character with that code point. `go vet`'s `stringintconv` analyzer flags it:

```
package main

import "fmt"

func main() {
	id := 65
	key := "user:" + string(id)
	fmt.Println(key)
}

$ go vet .
# example.com/strconvbad
# [example.com/strconvbad]
./main.go:7:19: conversion from int to string yields a string of one rune, not a string of digits
```
*string(65) is "A". Use strconv.Itoa(id) or fmt.Sprint(id); write string(rune(x)) when a character really is intended.*

**Trim takes a cutset.** `strings.TrimLeft(s, cutset)` removes leading characters that appear *anywhere* in the cutset, not a prefix. Its [docs](https://pkg.go.dev/strings#TrimLeft) end with "To remove a prefix, use TrimPrefix instead." An assistant that writes `TrimLeft(url, "https://")` strips every leading h, t, p, s, colon and slash:

**Split never returns an empty slice** for a non-empty separator. The [docs](https://pkg.go.dev/strings#Split): "If s does not contain sep and sep is not empty, Split returns a slice of length 1 whose only element is s." Splitting an unset environment variable gives one empty string, so an allow-list built from it contains `""`.

```
func main() {
	u := "https://sports.example.com"
	fmt.Println(strings.TrimLeft(u, "https://"))   // cutset: removes any of h t p s : /
	fmt.Println(strings.TrimPrefix(u, "https://")) // removes the exact prefix once
	fmt.Println(strings.TrimRight("report.csv.csv", ".csv"))
	fmt.Println(strings.TrimSuffix("report.csv.csv", ".csv"))
}

$ go run .
orts.example.com
sports.example.com
report
report.csv

func main() {
	env := "" // ALLOWED_HOSTS is unset
	hosts := strings.Split(env, ",")
	fmt.Printf("%d %q\n", len(hosts), hosts)
	fmt.Printf("%q\n", strings.Split("a,,b,", ","))
	fmt.Printf("%q\n", strings.Fields("  a  b "))
}

$ go run .
1 [""]
["a" "" "b" ""]
["a" "b"]
```
*strings.Fields splits on runs of white space and drops empty fields; for comma lists, filter out empty strings after Split.*

**bufio.Scanner stops at 64 KiB and tells only Err.** Line-by-line readers use `bufio.Scanner`. Its [docs](https://pkg.go.dev/bufio#Scanner): "Scanning stops unrecoverably at EOF, the first I/O error, or a token too large to fit in the Scanner.Buffer", and the default maximum token is `MaxScanTokenSize = 64 * 1024`. A CSV, log or JSON-lines importer that never calls `sc.Err()` stops at the first long line and returns as if the file ended there:

```
func countLines(input string) (int, error) {
	sc := bufio.NewScanner(strings.NewReader(input))
	n := 0
	for sc.Scan() {
		n++
	}
	return n, nil // sc.Err() never checked
}

// main: a header line, one 70,000-byte line, then a last line
$ go run .
lines: 1 err: <nil>
lines: 1 sc.Err(): bufio.Scanner: token too long
lines: 3 sc.Err(): <nil>
```
*First line: the helper as generated. Second: the same loop with sc.Err() checked. Third: sc.Buffer raises the limit to 1 MiB and all three lines are read.*

**Scanner.Bytes is a view, not a copy.** [Bytes](https://pkg.go.dev/bufio#Scanner.Bytes) "returns the most recent token ... The underlying array may point to data that will be overwritten by a subsequent call to Scan. It does no allocation." Storing it is lesson 5's aliasing again. `Text()` allocates a new string each time. The same rule applies to [bytes.Buffer.Bytes](https://pkg.go.dev/bytes#Buffer.Bytes), which is valid "only until the next buffer modification":

```
func main() {
	input := "alpha\nbeta\ngamma\ndelta\n"
	sc := bufio.NewScanner(strings.NewReader(input))
	sc.Buffer(make([]byte, 8), 64) // tiny buffer: shows on short input what larger input does by default
	var keptBytes [][]byte
	var keptText []string
	for sc.Scan() {
		keptBytes = append(keptBytes, sc.Bytes()) // a view into the scanner's buffer
		keptText = append(keptText, sc.Text())    // a new string each time
	}
	fmt.Printf("Bytes kept: %q\nText kept:  %q\n", keptBytes, keptText)
}

$ go run .
Bytes kept: ["delta" "delt" "delta" "delta"]
Text kept:  ["alpha" "beta" "gamma" "delta"]
```
*With the default buffer the overwrite happens only once input outgrows the buffer, so unit tests with short input pass.*

**filepath.Join does not reset on an absolute part.** Python's `os.path.join("/srv/uploads", "/etc/passwd")` returns `/etc/passwd`; Go's [filepath.Join](https://pkg.go.dev/path/filepath#Join) joins and cleans: `filepath.Join("/srv/uploads", "/etc/passwd")` is `/srv/uploads/etc/passwd` and `filepath.Join("/srv/uploads", "../etc/passwd")` is `/srv/etc/passwd` (both run on Go 1.24.2). Code translated between the two languages inverts the assumption. Join does not keep a path inside a directory; path traversal is a security bug covered in *Secure code review: spot the bug in Python, Go, JS, C and Rust*. Finally, `strings.ToLower(a) == strings.ToLower(b)` allocates two strings; `strings.EqualFold(a, b)` compares case-insensitively without them (staticcheck SA6005).

> **key:** `len` and slicing work in bytes. Cut and count text with runes or `unicode/utf8`. `TrimLeft`/`TrimRight` take character sets; use `TrimPrefix`/`TrimSuffix`. `strings.Split("", ",")` has length 1.

**Quiz:** A username must be at most 20 characters. The check is len(name) <= 20. A Japanese name of 10 characters is rejected. Why?
A. len counts runes and Japanese characters count double
B. len counts grapheme clusters
C. Go strings are UTF-16
D. len counts bytes, and these characters take 3 bytes each in UTF-8, so len is 30

*Answer:* D. len counts bytes, and these characters take 3 bytes each in UTF-8, so len is 30. len returns bytes. utf8.RuneCountInString(name) counts code points, which is usually what a character limit means (graphemes are a further refinement).

**Quiz:** hosts := strings.Split(os.Getenv("ALLOWED_HOSTS"), ","), and the variable is unset. Then for each h in hosts, the code allows requests whose Host ends with h. What is allowed?
A. Nothing, hosts is empty
B. Every host, because hosts is [""] and every string ends with ""
C. Only localhost
D. It panics on the empty string

*Answer:* B. Every host, because hosts is [""] and every string ends with "". Split returns a one-element slice holding the empty string. strings.HasSuffix(x, "") is true for all x. Treat empty input explicitly and drop empty elements.

## Lesson 21: Time: Duration units, monotonic clocks and Parse in UTC

`time.Duration` is an integer. The [time docs](https://pkg.go.dev/time#Duration) define it as the elapsed time "as an int64 nanosecond count". Untyped constants convert implicitly, so `5 * time.Second` is five seconds. A variable does not: `time.Duration(cfg.TimeoutSeconds)` is five *nanoseconds*, a timeout that expires before any network call returns. And because a Duration is an integer, multiplying two durations compiles:

```

type Config struct {
	TimeoutSeconds int
}

func main() {
	cfg := Config{TimeoutSeconds: 5}
	d1 := time.Duration(cfg.TimeoutSeconds)               // 5 nanoseconds
	d2 := time.Duration(cfg.TimeoutSeconds) * time.Second // 5 seconds
	fmt.Println(d1, d2)
	fmt.Println(5*time.Second == time.Duration(5)*time.Second)
	retry := 2 * time.Second * time.Second // Duration * Duration compiles
	fmt.Println(retry)
}

$ go run .
5ns 5s
true
555555h33m20s
```
*The last line is 2 seconds times 1,000,000,000: a 2e18 ns "retry delay" of about 63 years.*

**Comparing times.** A `time.Time` can carry a monotonic clock reading (used for measuring elapsed time) besides the wall-clock reading, and it always carries a location. `==` compares all of that. The [docs](https://pkg.go.dev/time#Time): "In general, prefer t.Equal(u) to t == u, since t.Equal uses the most accurate comparison available and correctly handles the case when only one of its arguments has a monotonic clock reading." The same paragraph says Time values should not be used as map keys unless every value has the same Location and the monotonic reading has been stripped with `t.Round(0)`.

**Animation: Same instant, different Time values**
1. Simplified view of what a Time carries: a wall-clock instant (A), an optional monotonic reading, and a location. t2 is the same instant with the monotonic reading stripped.
2. t1 == t2 is false: the monotonic parts differ. t1.Equal(t2) is true: same instant.
3. 12:00 UTC and 17:30 IST are the same instant. == is false because the locations differ, Equal is true, and a map keyed by Time treats them as different keys.

```
func main() {
	t1 := time.Now()
	t2 := t1.Round(0) // same instant, monotonic clock reading stripped
	fmt.Println("==:", t1 == t2, " Equal:", t1.Equal(t2))

	utc := time.Date(2026, 12, 31, 12, 0, 0, 0, time.UTC)
	ist := utc.In(time.FixedZone("IST", 5*3600+1800))
	fmt.Println("==:", utc == ist, " Equal:", utc.Equal(ist))

	seen := map[time.Time]bool{utc: true}
	fmt.Println("map lookup by same instant:", seen[ist])
}

$ go run .
==: false  Equal: true
==: false  Equal: true
map lookup by same instant: false
```

**Parsing.** `time.Parse` uses a reference-time layout, `2006-01-02 15:04:05`, not `YYYY-MM-DD`. Two traps follow. The [Parse docs](https://pkg.go.dev/time#Parse): "In the absence of a time zone indicator, Parse returns a time in UTC." A booking time typed in New York and parsed with `Parse` is off by New York's UTC offset (four hours in summer, five in winter); `ParseInLocation` interprets it in the zone you name. And a swapped layout (`2006-02-01`) parses without error into the wrong date, which `go vet`'s `timeformat` analyzer catches.

**Calendar arithmetic normalises.** The [AddDate docs](https://pkg.go.dev/time#Time.AddDate): "adding one month to October 31 yields December 1, the normalized form for November 31". "Next billing date = AddDate(0, 1, 0)" skips February for anyone who signed up on January 31.

```
func main() {
	// A booking form sends local wall-clock time without an offset.
	t, _ := time.Parse("2006-01-02 15:04", "2026-03-08 09:30")
	fmt.Println(t, t.Location())

	ny, _ := time.LoadLocation("America/New_York")
	t2, _ := time.ParseInLocation("2006-01-02 15:04", "2026-03-08 09:30", ny)
	fmt.Println(t2, " difference:", t.Sub(t2))

	jan31 := time.Date(2026, 1, 31, 0, 0, 0, 0, time.UTC)
	fmt.Println("Jan 31 + 1 month:", jan31.AddDate(0, 1, 0).Format("2006-01-02"))

	// Layout typo: month and day swapped
	d, err := time.Parse("2006-02-01", "2026-03-04")
	fmt.Println(d.Format("January 2"), err)
}

$ go run .
2026-03-08 09:30:00 +0000 UTC UTC
2026-03-08 09:30:00 -0400 EDT  difference: -4h0m0s
Jan 31 + 1 month: 2026-03-03
April 3 <nil>

$ go vet .
# example.com/timeparse
# [example.com/timeparse]
./main.go:21:24: 2006-02-01 should be 2006-01-02
```
*March 8, 2026 is the day US daylight saving time starts, so New York is at UTC-4 by 09:30. February 2026 has 28 days, so January 31 plus one month normalises to March 3.*

**`Truncate(24 * time.Hour)` is not local midnight.** Daily reports group events by day with `t.Truncate(24 * time.Hour)`. The [docs](https://pkg.go.dev/time#Time.Truncate): "Truncate operates on the time as an absolute duration since the zero time; it does not operate on the presentation form of the time." The days it produces start at UTC midnight, which is 19:00 the previous evening in New York in winter. Adding 24 hours across a daylight saving change has the mirror problem: one calendar day is 23 or 25 hours long there, and `AddDate(0, 0, 1)` is what keeps the wall-clock time:

```
func main() {
	ny, err := time.LoadLocation("America/New_York")
	if err != nil {
		panic(err)
	}
	t := time.Date(2026, 12, 31, 15, 0, 0, 0, ny)
	fmt.Println("Truncate(24h):", t.Truncate(24*time.Hour))
	y, m, d := t.Date()
	fmt.Println("local midnight:", time.Date(y, m, d, 0, 0, 0, 0, ny))

	noon := time.Date(2026, 3, 7, 12, 0, 0, 0, ny) // DST starts 2026-03-08
	fmt.Println("Add(24h):     ", noon.Add(24*time.Hour))
	fmt.Println("AddDate(0,0,1):", noon.AddDate(0, 0, 1))
}

$ go run .
Truncate(24h): 2026-12-30 19:00:00 -0500 EST
local midnight: 2026-12-31 00:00:00 -0500 EST
Add(24h):      2026-03-08 13:00:00 -0400 EDT
AddDate(0,0,1): 2026-03-08 12:00:00 -0400 EDT
```
*Build local day boundaries with time.Date(y, m, d, 0, 0, 0, 0, loc). US daylight saving time started on March 8, 2026, so noon plus 24 hours is 13:00 local time.*

**An ignored LoadLocation error.** [LoadLocation](https://pkg.go.dev/time#LoadLocation) returns an error for an unknown name and a nil `*Location`. A nil Location prints as `UTC`, so logs look plausible, and [In](https://pkg.go.dev/time#Time.In) "panics if loc is nil". Valid names fail too in minimal containers without a time zone database: LoadLocation looks in `ZONEINFO`, the system directory, `$GOROOT/lib/time/zoneinfo.zip` and "the time/tzdata package, if it was imported", so a scratch or distroless image needs tzdata or `import _ "time/tzdata"`.

```
func main() {
	loc, err := time.LoadLocation("America/New_Yrok") // typo
	fmt.Printf("loc=%v err=%v\n", loc, err)
	fmt.Println(time.Date(2026, 1, 2, 3, 4, 5, 0, time.UTC).In(loc))
}

$ go run .
loc=UTC err=unknown time zone America/New_Yrok
panic: time: missing Location in call to Time.In
...
```
*The typo is in the zone name. Handle the error at startup, where a bad configuration can stop the program before it serves traffic.*

> **key:** Convert integer config to Duration by multiplying by a unit (`time.Duration(n) * time.Second`). Compare times with `Equal`, normalise before using them as keys, parse local input with `ParseInLocation`, and decide explicitly what "one month later" means at month ends.

**Quiz:** cfg.RetryMs is an int set to 250. Which expression is a 250 ms delay?
A. time.Duration(cfg.RetryMs)
B. time.Duration(cfg.RetryMs) * time.Millisecond
C. cfg.RetryMs * time.Millisecond
D. time.Millisecond / time.Duration(cfg.RetryMs)

*Answer:* B. time.Duration(cfg.RetryMs) * time.Millisecond. A Duration counts nanoseconds, so the conversion alone gives 250 ns. cfg.RetryMs * time.Millisecond does not compile (int times Duration). Multiply the converted count by the unit.

**Quiz:** A cache uses map[time.Time]Report keyed by the hour. Entries computed by one service in UTC and looked up by another in local time are never found. Why?
A. time.Time cannot be a map key
B. Maps cannot hold structs
C. Hours are rounded differently
D. Map keys compare with ==, which includes the Location (and any monotonic reading), so the same instant in two zones is two keys

*Answer:* D. Map keys compare with ==, which includes the Location (and any monotonic reading), so the same instant in two zones is two keys. The time docs warn about exactly this. Normalise keys with t.UTC().Round(0), or key by t.Unix().

## Lesson 22: encoding/json: silent field loss, float64 numbers and null

`encoding/json` works by reflection over struct fields, and almost every mistake fails silently. The [docs](https://pkg.go.dev/encoding/json#Marshal): "Each exported struct field becomes a member of the object". An unexported field (lowercase first letter) is invisible to the package, with or without a tag. Here are four mistakes in one struct:

```
type User struct {
	Name     string    `json:"name"`
	email    string    `json:"email"` // unexported: encoding/json ignores it
	Admin    bool      `json:"admin"`
	Nick     string    `json:"nick,omitempty"`
	Created  time.Time `json:"created,omitempty"` // omitempty never omits a struct
	Updated  time.Time `json:"updated,omitzero"`  // Go 1.24: omit the zero value
}

func main() {
	u := User{Name: "ana", email: "ana@example.com"}
	out, _ := json.Marshal(u)
	fmt.Println(string(out))

	var in User
	err := json.Unmarshal([]byte(`{"NAME":"bo","Admin":true,"role":"owner"}`), &in)
	fmt.Printf("%+v err=%v\n", in, err)
}

$ go run .
{"name":"ana","admin":false,"created":"0001-01-01T00:00:00Z"}
{Name:bo email: Admin:true Nick: Created:0001-01-01 00:00:00 +0000 UTC Updated:0001-01-01 00:00:00 +0000 UTC} err=<nil>

$ go vet .
# example.com/jsonfields
# [example.com/jsonfields]
./main.go:11:2: struct field email has json tag but is not exported
```
*email vanished from the output, created was printed as year 1 despite omitempty, and the input "NAME", "Admin" and "role" keys were matched or dropped without any error.*

Going through it:

- **Unexported fields** are skipped. `go vet`'s `structtag` analyzer flags a json tag on one, which is the best hint that the author expected it to be encoded.
- **omitempty** omits "false, 0, a nil pointer, a nil interface value, and any array, slice, map, or string of length zero" ([docs](https://pkg.go.dev/encoding/json#Marshal)). A struct such as `time.Time` is never empty by that definition. [Go 1.24](https://go.dev/doc/go1.24#encodingjsonpkgencodingjson) added `omitzero`, which omits zero values and uses an `IsZero()` method when the type has one, so `Updated` was omitted.

- **Matching is case-insensitive.** Unmarshal matches keys to fields "preferring an exact match but also accepting a case-insensitive match", so `"NAME"` filled `Name`.
- **Unknown keys are ignored**: "By default, object keys which don't have a corresponding struct field are ignored". `Decoder.DisallowUnknownFields` turns them into errors, which catches client typos. Accepting `"Admin": true` from a request body into a struct with an `Admin` field is a mass-assignment flaw; use separate input types (covered from the security side in *Secure code review: spot the bug in Python, Go, JS, C and Rust*).

**Animation: How Unmarshal matched the input**
1. The struct has tags name and admin and an unexported email field. The input uses different capitalisation and an extra key.
2. "NAME" has no exact match for tag name, so the case-insensitive match fills Name. Same for "Admin" and admin.
3. "role" matches nothing and is silently ignored. email can never be set or encoded. No error was returned for any of this.

**Numbers in any are float64.** Decoding into `any` or `map[string]any` stores "float64, for JSON numbers" ([Unmarshal docs](https://pkg.go.dev/encoding/json#Unmarshal)). A float64 has a 53-bit significand, so integers above 2^53 = 9007199254740992 are not all representable: ID 9007199254740993 becomes 9007199254740992, a different record. `Decoder.UseNumber` "causes the Decoder to unmarshal a number into an interface value as a Number instead of as a float64", which keeps the digits; a typed struct field (`int64`) is better still.

```
func main() {
	body := []byte(`{"id": 9007199254740993, "qty": 3}`)

	var m map[string]any
	json.Unmarshal(body, &m)
	fmt.Printf("%T %v\n", m["id"], m["id"])
	fmt.Printf("as int64: %d\n", int64(m["id"].(float64)))

	dec := json.NewDecoder(bytes.NewReader(body))
	dec.UseNumber()
	var m2 map[string]any
	dec.Decode(&m2)
	n, _ := m2["id"].(json.Number).Int64()
	fmt.Printf("%T %d\n", m2["id"], n)
}

$ go run .
float64 9.007199254740992e+15
as int64: 9007199254740992
json.Number 9007199254740993
```

**nil slices become null.** The docs: "a nil slice encodes as the null JSON value". A generated handler that returns `var items []Item` when nothing matches sends `"items": null`, and a JavaScript client calling `data.items.length` throws. Initialise to an empty slice when the API promises an array.

**Go 1.27 adds [encoding/json/v2](https://go.dev/doc/go1.27#jsonv2)** with different defaults: case-sensitive name matching, nil slices and maps encoded as `[]` and `{}`, duplicate object names rejected, and `omitempty` redefined by the JSON output (the [v1 docs](https://pkg.go.dev/encoding/json#hdr-Migrating_to_v2) list every difference). Plain `encoding/json` keeps the v1 behaviour shown in this lesson. Check which package a file imports before applying these rules; note too that v2 marshals maps in non-deterministic order, unlike v1.

```

type Page struct {
	Items []string `json:"items"`
}

func main() {
	var empty []string
	a, _ := json.Marshal(Page{Items: empty})
	b, _ := json.Marshal(Page{Items: []string{}})
	fmt.Println(string(a), string(b))
}

$ go run .
{"items":null} {"items":[]}
```

**Decoding fills in; it does not reset.** Unmarshal writes only the fields present in the input. A target reused across records keeps whatever the previous record set, so a JSON-lines importer that declares its struct once, outside the loop, mixes records:

```
type Rec struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func main() {
	input := `{"name":"ana","email":"ana@example.com"}
{"name":"bo"}`
	dec := json.NewDecoder(strings.NewReader(input))
	var r Rec // declared once, outside the loop
	for {
		if err := dec.Decode(&r); err == io.EOF {
			break
		} else if err != nil {
			panic(err)
		}
		fmt.Printf("%+v\n", r)
	}
}

$ go run .
{Name:ana Email:ana@example.com}
{Name:bo Email:ana@example.com}
```
*bo has no email in the input and inherits ana's. Declare var r Rec inside the loop, or reset r = Rec{} before each Decode.*

More decode rules from the [Unmarshal docs](https://pkg.go.dev/encoding/json#Unmarshal), each shown in the run below:

- Into a non-nil map, "Unmarshal reuses the existing map, keeping existing entries."
- "unmarshaling a JSON null into any other Go type has no effect on the value and produces no error", so `null` cannot clear a field. Use a pointer field to tell absent, null and zero apart.
- On a type mismatch, "Unmarshal skips that field and completes the unmarshaling as best it can", returning an error with a half-filled struct. Code that ignores the error keeps the half.
- A non-pointer target is an error (and go vet's `unmarshal` check, outside go test's subset).
- `Decoder.Decode` reads one value and stops, so trailing data in a request body is accepted, while `json.Unmarshal` rejects it.

```
type Payment struct {
	Amount int    `json:"amount"`
	Note   string `json:"note"`
}

func main() {
	m := map[string]int{"a": 1}
	json.Unmarshal([]byte(`{"b": 2}`), &m)
	fmt.Println("into existing map:", m)

	p := Payment{Amount: 7}
	err := json.Unmarshal([]byte(`{"amount": null}`), &p)
	fmt.Printf("null into int:     %+v %v\n", p, err)

	var q Payment
	err = json.Unmarshal([]byte(`{"amount": "12", "note": "rent"}`), &q)
	fmt.Printf("type mismatch:     %+v %v\n", q, err)

	var c Payment
	err = json.Unmarshal([]byte(`{"amount": 5}`), c) // not a pointer
	fmt.Printf("non-pointer:       %+v %v\n", c, err)

	var d Payment
	body := `{"amount": 5} {"amount": 500}`
	err = json.NewDecoder(strings.NewReader(body)).Decode(&d)
	fmt.Printf("Decoder:           %+v %v\n", d, err)
	var u Payment
	err = json.Unmarshal([]byte(body), &u)
	fmt.Printf("Unmarshal:         %+v %v\n", u, err)
}

$ go run .
into existing map: map[a:1 b:2]
null into int:     {Amount:7 Note:} <nil>
type mismatch:     {Amount:0 Note:rent} json: cannot unmarshal string into Go struct field Payment.amount of type int
non-pointer:       {Amount:0 Note:} json: Unmarshal(non-pointer main.Payment)
Decoder:           {Amount:5 Note:} <nil>
Unmarshal:         {Amount:0 Note:} invalid character '{' after top-level value

$ go vet .
# example.com/jsonmisc
# [example.com/jsonmisc]
./main.go:28:22: call of Unmarshal passes non-pointer as second argument
```
*Every line is accepted Go. Only the non-pointer call is reported by a tool, and only by an explicit go vet.*

```
// decodeOne accepts exactly one JSON value with known fields.
func decodeOne(r io.Reader, v any) error {
	dec := json.NewDecoder(r)
	dec.DisallowUnknownFields()
	if err := dec.Decode(v); err != nil {
		return err
	}
	if err := dec.Decode(&struct{}{}); !errors.Is(err, io.EOF) {
		return errors.New("unexpected data after the JSON value")
	}
	return nil
}

func main() {
	for _, body := range []string{`{"amount": 5}`, `{"amount": 5} {"amount": 500}`} {
		var p Payment // a fresh target for every body
		err := decodeOne(strings.NewReader(body), &p)
		fmt.Printf("%-32q %+v %v\n", body, p, err)
	}
}

$ go run .
"{\"amount\": 5}"                {Amount:5 Note:} <nil>
"{\"amount\": 5} {\"amount\": 500}" {Amount:5 Note:} unexpected data after the JSON value
```
*A strict request decoder: a fresh target per body, unknown fields rejected, and a second Decode that must hit io.EOF. golangci-lint's musttag and errchkjson cover missing tags and unchecked encoding errors.*

> **key:** In encoding/json (v1): only exported fields are encoded. omitempty never omits structs (use omitzero, Go 1.24). Unmarshal is case-insensitive and ignores unknown keys unless you call DisallowUnknownFields. Numbers in any become float64, so large IDs lose precision. nil slices encode as null.

**Quiz:** An API returns {"order_id": 12345678901234567}. The Go client decodes into map[string]any and calls int64(m["order_id"].(float64)). What can go wrong?
A. IDs above 2^53 may round to a neighbouring integer, so the client refers to the wrong order
B. Nothing; float64 holds any 64-bit integer
C. The type assertion panics
D. encoding/json rejects numbers above 2^53

*Answer:* A. IDs above 2^53 may round to a neighbouring integer, so the client refers to the wrong order. float64 represents every integer only up to 2^53. Decode into a struct with an int64 field (or a string if the API sends strings), or use Decoder.UseNumber.

**Quiz:** type Event struct { At time.Time `json:"at,omitempty"` }. What does json.Marshal(Event{}) produce?
A. {}
B. {"at":null}
C. {"at":"0001-01-01T00:00:00Z"}
D. An error

*Answer:* C. {"at":"0001-01-01T00:00:00Z"}. omitempty only applies to false, 0, nil pointers and interfaces, and empty arrays, slices, maps and strings. A struct is never empty, so the zero time is encoded. omitzero (Go 1.24) omits it.

## Lesson 23: Go tests that pass while the code is wrong

Generated code usually arrives with generated tests, and a green `go test` is the evidence offered that it works. Go's testing package has a few rules that let a test run, print the right complaint, and still pass. Tiny example: `Sum` below skips the last element, so `Sum([]int{1, 2, 3})` is 3. The test file has an example, an asynchronous test and a logged check, each of which looks like it verifies `Sum`. The language-independent version of this problem (assertions that test nothing, mocks that return the expected value) is in *Reviewing AI-generated code: the bugs that look right*; this lesson is the Go mechanics.

**Predict:** Sum([]int{1, 2, 3}) returns 3 and Sum([]int{4, 5}) returns 4. How many of the checks in the test file below fail?

*Answer:* Often none. The example is compiled but never run, the logged check only prints, and the asynchronous check reports after its test has already passed. What happens to that late report depends on scheduling: in 14 of 20 runs `go test` printed `ok`; a later batch of 20 gave 9 `ok`, 9 panics and 2 package FAILs with TestSumAsync still marked PASS. Either failure looks like a flaky test rather than a broken `Sum`.

```
// Sum returns the sum of xs.
func Sum(xs []int) int {
	s := 0
	for i := 0; i < len(xs)-1; i++ { // bug: skips the last element
		s += xs[i]
	}
	return s
}

// sum_test.go
func ExampleSum() {
	fmt.Println(Sum([]int{1, 2, 3}))
	// prints 6
}

func TestSumAsync(t *testing.T) {
	go func() {
		if got := Sum([]int{1, 2, 3}); got != 6 {
			t.Errorf("Sum = %d, want 6", got)
		}
	}()
}

func TestSumLogged(t *testing.T) {
	if got := Sum([]int{4, 5}); got != 9 {
		t.Logf("Sum = %d, want 9", got)
	}
}

$ go test -v -count=1 .
=== RUN   TestSumAsync
--- PASS: TestSumAsync (0.00s)
=== RUN   TestSumLogged
    sum_test.go:23: Sum = 4, want 9
--- PASS: TestSumLogged (0.00s)
PASS
ok  	example.com/sumtest	0.128s
```
*A passing run. ExampleSum does not even appear in the -v output, and TestSumLogged prints the right complaint above its own PASS line.*

Three different rules, one per test:

1. **Examples run only with an output comment.** The [testing docs](https://pkg.go.dev/testing#hdr-Examples): "Example functions without output comments are compiled but not executed." `// prints 6` is an ordinary comment. Only a comment starting `// Output:` (or `// Unordered output:`) makes the example a test that compares stdout. golangci-lint's `testableexamples` "checks if examples are testable (have an expected output)".
2. **Logging is not failing.** [T.Logf](https://pkg.go.dev/testing#T.Logf) "records the text in the error log"; it never marks the test failed. [T.Errorf](https://pkg.go.dev/testing#T.Errorf) "is equivalent to Logf followed by Fail". One letter apart, and an assistant converting print statements produces the first.
3. **A test ends when its function returns.** `TestSumAsync` starts a goroutine and returns at once, so the testing package records PASS before the check runs. When the goroutine finally calls `Errorf`, there is no running test to fail.

**Animation: Why TestSumAsync passes**
1. TestSumAsync starts a goroutine and returns immediately. Nothing waits for the goroutine.
2. The test function has returned and has not failed, so the testing package records PASS and moves on to TestSumLogged.
3. The goroutine computes Sum = 3 and calls t.Errorf on a test that has already completed. The error is lost if the binary exits first, Errorf panics ("Fail in goroutine after TestSumAsync has completed"), or the package fails while TestSumAsync still shows PASS.
4. Fixed: the goroutine sends its result on a channel and the test goroutine waits for it, then reports. Errorf runs while the test is still running, and the test fails as it should.

```
$ go test -v -count=1 .
=== RUN   TestSumAsync
--- PASS: TestSumAsync (0.00s)
=== RUN   TestSumLogged
    sum_test.go:23: Sum = 4, want 9
panic: Fail in goroutine after TestSumAsync has completed
FAIL	example.com/sumtest	0.136s
FAIL
```
*One of the 6 crashing runs out of 20 (stack trace removed). The panic names TestSumAsync but appears in the middle of TestSumLogged's output, which sends reviewers looking at the wrong test.*

The fixed file reports through the test goroutine, uses `Errorf`, and gives the example a real `// Output:` line. All three now fail, with the numbers that point at the bug:

```
func ExampleSum() {
	fmt.Println(Sum([]int{1, 2, 3}))
	// Output: 6
}

func TestSumAsync(t *testing.T) {
	got := make(chan int)
	go func() { got <- Sum([]int{1, 2, 3}) }()
	if g := <-got; g != 6 { // the test goroutine waits and reports
		t.Errorf("Sum = %d, want 6", g)
	}
}

func TestSumChecked(t *testing.T) {
	if got := Sum([]int{4, 5}); got != 9 {
		t.Errorf("Sum = %d, want 9", got)
	}
}

$ go test -v -count=1 .
=== RUN   TestSumAsync
    sum_test.go:17: Sum = 3, want 6
--- FAIL: TestSumAsync (0.00s)
=== RUN   TestSumChecked
    sum_test.go:23: Sum = 4, want 9
--- FAIL: TestSumChecked (0.00s)
=== RUN   ExampleSum
--- FAIL: ExampleSum (0.00s)
got:
3
want:
6
FAIL
FAIL	example.com/sumfix	0.221s
FAIL
```
*The same buggy Sum. Every check now fails and prints got/want.*

**What go test checks for you.** `go test` runs `go vet` first, but not all of it. From `go help test` (Go 1.24): "Only a high-confidence subset of the default go vet checks are used. That subset is: atomic, bool, buildtags, directive, errorsas, ifaceassert, nilfunc, printf, stringintconv, and tests." Go 1.27 adds `stdversion`. Everything else in this course that vet catches (`copylocks`, `lostcancel`, `loopclosure`, `httpresponse`, `unmarshal`, `defers`, `timeformat`, `testinggoroutine`) runs only when CI calls `go vet ./...` itself.

The `tests` analyzer is in the subset since [Go 1.24](https://go.dev/doc/go1.24#vet), whose notes say malformed names "may cause tests not to run". So a misnamed test now fails the build, while `t.Fatal` from a goroutine is only reported by a full `go vet`. [FailNow](https://pkg.go.dev/testing#T.FailNow) (which Fatal calls) "must be called from the goroutine running the test or benchmark function, not from other goroutines created during the test":

```
func Testsum(t *testing.T) { // lowercase after Test: not a test
	if Sum([]int{1, 2}) != 3 {
		t.Error("wrong")
	}
}

func TestSumParallel(t *testing.T) {
	go func() {
		if Sum([]int{1, 2}) != 3 {
			t.Fatal("wrong") // Fatal must run on the test goroutine
		}
	}()
}

$ go test -count=1 .
# example.com/sumvet
# [example.com/sumvet]
./sum_test.go:5:6: Testsum has malformed name: first letter after 'Test' must not be lowercase
FAIL	example.com/sumvet [build failed]
FAIL

$ go vet .
# example.com/sumvet
# [example.com/sumvet]
./sum_test.go:5:6: Testsum has malformed name: first letter after 'Test' must not be lowercase
./sum_test.go:14:4: call to (*testing.T).Fatal from a non-test goroutine
```
*go test stopped at the malformed name (tests is in its vet subset). Only go vet reported the Fatal in a goroutine (testinggoroutine is not). Neither reports Errorf in a goroutine, which is legal but useless after the test returns.*

More ways a suite stays green:

- **Cached results.** `go help test`: in package list mode "go test caches successful package test results"; a cached run prints `(cached)` and does not execute anything. "The idiomatic way to disable test caching explicitly is to use -count=1", which matters when chasing a flaky test like the one above.
- **Parallel subtests that share state.** Subtests that call `t.Parallel()` and write to a shared map or fixture race with each other; under a pre-1.22 go line they also share the loop variable (lesson 9). Uber's study of data races in its Go code (lesson 15) observed that "Running tests in parallel for Go's table-driven test suite idiom can often cause data races, either in the product or test code." Run tests with `-race`.

Two limits of the tools themselves:

- **The race detector sees only what runs.** It reports races in interleavings that actually happen during the run (lesson 15). In the ASPLOS 2019 study of real Go bugs by Tu, Liu, Song and Zhang ([paper](https://songlh.github.io/paper/go-study.pdf)), running each reproduced bug 100 times with `-race` "successfully detected 7/13 traditional bugs and 3/4 bugs caused by anonymous functions", and four of those needed around 100 runs.
- **Benchmarks the compiler optimised away.** [Go 1.24](https://go.dev/doc/go1.24#testingpkgtesting) added `testing.B.Loop`, which keeps "function call parameters and results ... alive, preventing the compiler from fully optimizing away the loop body". A `for range b.N` loop whose result is unused may measure nothing.

> **key:** In CI run go vet ./... and go test -race -count=1 ./... (go test alone runs only a vet subset). In review: every Example has // Output:, every check calls Errorf or Fatal (never just Log), every goroutine in a test is waited for before the test returns, and Fatal is called only on the test goroutine.

**Quiz:** func ExampleParse() { fmt.Println(Parse("1h")) } has no comment after the Println. Parse is broken and returns 0. What does go test do with the example?
A. Fails it, because the printed value does not match the function name
B. Runs it and prints the output, but cannot fail it
C. Compiles it but never runs it, so it cannot fail
D. Rejects the file at vet time

*Answer:* C. Compiles it but never runs it, so it cannot fail. The testing docs: example functions without output comments are compiled but not executed. Add a // Output: line with the expected text and go test runs it and compares stdout.

**Quiz:** A test starts go func() { if got != want { t.Fatal("mismatch") } }() and returns. Which statement is true?
A. go test reports it before running, because testinggoroutine is in its vet subset
B. Only go vet reports it (testinggoroutine); go test may pass, because the test can return before the goroutine runs
C. The test always fails, because Fatal stops the whole binary
D. It is a compile error

*Answer:* B. Only go vet reports it (testinggoroutine); go test may pass, because the test can return before the goroutine runs. testinggoroutine is not in go test's vet subset. FailNow must run on the test goroutine. Have the goroutine send its result on a channel (or use a WaitGroup) and report from the test goroutine.

## Lesson 24: Review drill and checklist: a generated concurrent function

Time to use everything at once. An assistant was asked for "a function that fetches prices for a list of ids concurrently and returns the total in cents, stopping if it goes over a budget". This is what came back, lightly trimmed. Read it like a reviewer and list every problem before going on. There are at least six.

```
// TotalCents fetches prices concurrently and returns the total in cents.
func TotalCents(ctx context.Context, ids []string, budget int) (int, error) {
	ctx, _ = context.WithTimeout(ctx, 2*time.Second)
	results := make(chan int)
	var wg sync.WaitGroup
	for _, id := range ids {
		go func() {
			wg.Add(1)
			defer wg.Done()
			p, err := fetchPrice(ctx, id)
			if err != nil {
				return
			}
			results <- int(p * 100)
		}()
	}
	go func() { wg.Wait(); close(results) }()
	total := 0
	for c := range results {
		total += c
		if total > budget {
			return total, errors.New("over budget")
		}
	}
	return total, nil
}
```
*fetchPrice sleeps 1 ms and returns a float64 price in dollars, or an error for an unknown id.*

**Predict:** List the bugs you found, and for each one, the lesson that explains it.

*Answer:* 1. `ctx, _ = context.WithTimeout(...)`: cancel discarded (lesson 16; vet's lostcancel).
2. `wg.Add(1)` inside the goroutine: Wait can return early, close(results) runs, and a late send panics with send on closed channel (lesson 14).
3. Errors are dropped with a bare `return`: an unknown id silently lowers the total (lesson 4, errors that turn into success).
4. `int(p * 100)` truncates: 0.29 becomes 28 cents (lesson 19).
5. Early `return` on over-budget leaves senders blocked on an unbuffered channel: leaked goroutines (lesson 13).
6. The closer goroutine also leaks when the loop exits early, because Wait never returns.

```
$ go run .
0 <nil>
0 <nil>
panic: send on closed channel

goroutine 27 [running]:
main.TotalCents.func1()
	.../final/main.go:36 +0xcc
created by main.TotalCents in goroutine 1
	.../final/main.go:29 +0xf4
exit status 2

$ go run .
208 <nil>
66 over budget
goroutines left: 4

$ go vet .
# example.com/final
# [example.com/final]
./main.go:25:7: the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
```
*Two real runs of main, which calls TotalCents twice (ids a, b, c, d plus an unknown x, budget 1000; then a, b, c, d with budget 50). The expected first answer is an error for x; the correct sum of a to d is 211 cents.*

**Animation: Where each bug lives**
1. Line 3: the cancel function is thrown away. go vet is the only tool that complained about this function.
2. Line 8: Add runs inside the goroutine. In the first run, Wait saw zero, results was closed, and a sender panicked: "send on closed channel".
3. Lines 11 to 13: the error for id x is dropped. The caller gets a total and nil instead of "unknown id x".
4. Line 14: `int(0.29*100)` is 28, `int(0.57*100)` is 56, `int(1.15*100)` is 114. 28+56+114+10 = 208, not 211.
5. Lines 21 and 22: over budget, the function returns while other goroutines are still sending on the unbuffered channel. They block forever; the closer at line 17 waits forever too.

```
// TotalCents fetches prices concurrently and returns the total in cents.
func TotalCents(ctx context.Context, ids []string, budget int) (int, error) {
	ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()
	type result struct {
		cents int
		err   error
	}
	results := make(chan result, len(ids)) // room for every sender
	var wg sync.WaitGroup
	for _, id := range ids {
		wg.Add(1) // before the go statement
		go func() {
			defer wg.Done()
			p, err := fetchPrice(ctx, id)
			results <- result{int(math.Round(p * 100)), err}
		}()
	}
	wg.Wait()
	close(results)
	total := 0
	for r := range results {
		if r.err != nil {
			return 0, r.err
		}
		total += r.cents
		if total > budget {
			return total, errors.New("over budget")
		}
	}
	return total, nil
}

$ go run .
0 unknown id x
115 over budget
goroutines left: 1

$ go run .
0 unknown id x
86 over budget
goroutines left: 1
```
*Add before go, a buffer for every sender, errors carried with results, rounding, and defer cancel(). go vet and go run -race are clean. The over-budget total differs between runs because results arrive in a different order.*

One limitation of the fix: carrying money as float dollars is itself the root problem, and `math.Round` only repairs this case. The fix also gives up the early stop: `wg.Wait()` lets every fetch finish before the budget is checked. To stop early, keep a closer goroutine (`go func() { wg.Wait(); close(results) }()`) and range without waiting; on over budget the deferred `cancel()` stops the remaining fetches, and the buffer means no sender blocks. The better change is to make `fetchPrice` return integer cents. For a production version, `golang.org/x/sync/errgroup` (outside the standard library) bundles WaitGroup, first-error and context cancellation.

**Checklist, part 1: language semantics.**
- `:=` inside `if`, `for` or closures: does it shadow an outer `err` or package variable? Does a goroutine assign to a shared `err` (lesson 2)?
- Interface results: any pointer variable returned where a literal `nil` was meant? Single-result type assertions on outside data (3)?
- Errors: `%w` where callers test the error, `errors.Is` or `errors.As` instead of `==`, no `==` on error types holding slices or maps, no `return nil` after `err != nil`, no `return nil, nil` (4).
- Slices: appends to shared or caller-owned slices, `make` with a length followed by `append`, variadic `f(s...)` writing its argument, stored sub-slices of big buffers, range variables modified, results of `append` and `slices.Delete` used (5, 6).
- Maps: anything depending on iteration order, values modified without write-back, float keys (7).
- Methods: value receivers that modify, struct copies sharing maps and slices, embedded types promoting MarshalJSON or String, pointer-receiver MarshalJSON, enums whose zero value is a real state (8).

**Checklist, part 2: versions, control flow and concurrency.**
- go.mod read first: the `go` line and any `godebug` lines decide loop variables, `panic(nil)`, ServeMux patterns, `rand.Seed` and (before Go 1.27) timers. Results used before their error is checked. APIs newer or older than the go line (9, 10).
- `defer`: arguments evaluated early, defers inside loops, writer flush and Close errors, `os.Exit` or `log.Fatal` skipping cleanup (11).
- Every goroutine has its own recover if it can panic, and an exit path on timeouts, errors and early returns (12, 13).
- Channels closed only by the sender, once; `wg.Add` before `go`; no copied mutexes or WaitGroups; no nested locking; `select` case order gives no priority; `break` inside `select` only leaves the select (14).
- Every shared variable has a happens-before edge: channel, lock, Once or atomic. No flag polling, no double-checked locking (15).
- `defer cancel()` for every derived context; request contexts not used for work that outlives the request, not replaced by Background, and not shadowed by `errgroup.WithContext` (16).

**Checklist, part 3: libraries and tests.**
- net/http: `return` after every `http.Error`; headers set before the first write; `err` checked before `defer resp.Body.Close()`; status code checked; one reused Client with a Timeout; server timeouts set (17).
- database/sql: `defer rows.Close()` and `rows.Err()`; `errors.Is(err, sql.ErrNoRows)`; nullable columns scanned into Null types or pointers; `defer tx.Rollback()` and every statement on `tx` (18).
- Tests: Examples with `// Output:`, `Errorf` not `Logf`, goroutines waited for, CI running `go vet ./...` and `-race -count=1` (23).

**Checklist, part 4: data at the edges.**
- Narrowing integer conversions, signed `%`, float-to-int truncation and range, base-0 parsing, money in floats (19).
- Byte versus rune lengths and cuts, `TrimLeft` with a prefix, `Split` of empty input, `string(int)`, `Scanner` errors and its 64 KiB limit, stored `Scanner.Bytes` (20).
- Durations from integers, Time equality and map keys, Parse without a zone, month arithmetic, `Truncate` for local days, ignored `LoadLocation` errors (21).
- JSON: unexported or mistagged fields, omitempty on structs, unknown keys, numbers into `any`, nil slices as null, reused decode targets, ignored Unmarshal errors, trailing data, and which package (v1 or v2) is imported (22).

> **key:** Automate what you can: `go vet ./...` and `go test -race -count=1 ./...` in CI (plain `go test` runs only a vet subset), plus staticcheck or golangci-lint. Then review by asking, for each line, what Go actually does with it: which variable `:=` binds, what a slice header shares, when a deferred argument is evaluated, how each goroutine ends, and what edge orders each shared write before its reads.

**Quiz:** Which of the six bugs in TotalCents did go vet report?
A. All of them
B. The WaitGroup misuse and the leak
C. Only the discarded cancel function (lostcancel)
D. None

*Answer:* C. Only the discarded cancel function (lostcancel). In Go 1.24, vet reported only lostcancel. The misplaced Add is caught by the waitgroup analyzer added in Go 1.25; the dropped errors, truncation and leak are found only by reading (and by tests that check goroutine counts and exact totals).

**Quiz:** Why does the fixed version call wg.Wait() before ranging over results, unlike the original's separate closer goroutine?
A. With a buffer for every sender, all sends complete without a reader, so waiting first is safe and the range ends when results is closed
B. It is faster
C. range requires Wait to be called first
D. It avoids the race detector

*Answer:* A. With a buffer for every sender, all sends complete without a reader, so waiting first is safe and the range ends when results is closed. Capacity len(ids) means no sender ever blocks, so Wait cannot deadlock. After close, the loop drains every buffered result and may return early without stranding anyone.

## Sources

- [The Go Programming Language Specification](https://go.dev/ref/spec)
- [The Go Memory Model](https://go.dev/ref/mem)
- [Go FAQ: Why is my nil error value not equal to nil?](https://go.dev/doc/faq#nil_error)
- [Go 1.22 release notes (per-iteration loop variables, slices zeroing)](https://go.dev/doc/go1.22)
- [Go 1.24 release notes (omitzero, Swiss-table maps)](https://go.dev/doc/go1.24)
- [Go 1.25 release notes (WaitGroup.Go, waitgroup vet check)](https://go.dev/doc/go1.25)
- [Go blog: Fixing For Loops in Go 1.22](https://go.dev/blog/loopvar-preview)
- [Go blog: Go Slices: usage and internals](https://go.dev/blog/slices-intro)
- [Package errors](https://pkg.go.dev/errors)
- [Package sync](https://pkg.go.dev/sync)
- [Package sync/atomic](https://pkg.go.dev/sync/atomic)
- [Package context](https://pkg.go.dev/context)
- [Package net/http (handler panics, request context)](https://pkg.go.dev/net/http)
- [Package time](https://pkg.go.dev/time)
- [Package encoding/json](https://pkg.go.dev/encoding/json)
- [Go 1.26 release notes (errors.AsType, experimental goroutine leak profile)](https://go.dev/doc/go1.26)
- [Command vet](https://pkg.go.dev/cmd/vet)
- [Data Race Detector](https://go.dev/doc/articles/race_detector)
- [Go 1.27 release notes (encoding/json/v2, goroutineleak profile, vet %w check)](https://go.dev/doc/go1.27)
- [Go, Backwards Compatibility, and GODEBUG](https://go.dev/doc/godebug)
- [Package database/sql](https://pkg.go.dev/database/sql)
- [Package testing](https://pkg.go.dev/testing)
- [Tu, Liu, Song, Zhang: Understanding Real-World Concurrency Bugs in Go (ASPLOS 2019)](https://songlh.github.io/paper/go-study.pdf)
- [Chabbi, Ramanathan: A Study of Real-World Data Races in Golang (PLDI 2022)](https://arxiv.org/abs/2204.00764)
