# Constraint solvers: propagation, CDCL, local search and CP-SAT

Model problems as variables, domains and constraints, then see how solvers find answers: backtracking, AC-3 and global constraints, CDCL internals and SAT encodings, local search, and CP-SAT modeling and debugging.

Applied AI · Core · 11 lessons · about 145 minutes · https://devdump.katkode.com/courses/constraint-solvers

## What you will learn

- Model a scheduling problem as variables, domains, constraints and an optional objective
- Trace backtracking search with forward checking, MRV and the degree heuristic on a small problem
- Run AC-3 by hand and explain why AllDifferent matching and time-tabling prune what arc consistency cannot
- Derive a first-UIP learned clause and explain how watched literals, VSIDS and restarts make CDCL fast
- Encode a CSP into CNF and compare pairwise at-most-one with a sequential counter by clause count
- Explain why min-conflicts and WalkSAT can find solutions fast but never prove infeasibility or optimality
- Build a CP-SAT model with optional intervals, enforcement literals and soft penalties, and read its gap
- Debug a slow or infeasible model with symmetry breaking, redundant constraints and assumption cores

## Lesson 1: Why scheduling explodes, and what a constraint model is

Suppose you run a tiny batch system. Four jobs, **A**, **B**, **C** and **D**, must each be placed in one of three one-hour slots: 1, 2 or 3. Two rules apply.

- Job B reads A's output, so A must run in an **earlier** slot than B.
- A and B each share a machine with C and with D, so the pairs A,C and A,D and B,C and B,D may **not** share a slot.

You could write a custom loop for this. But the moment someone adds a fifth job, a holiday, or a cost to minimize, the hand-written search has to be redesigned. Constraint solvers exist so that you only write down the rules.

Russell and Norvig, in their textbook *Artificial Intelligence: A Modern Approach* (AIMA), define a **constraint satisfaction problem** (CSP) by three parts:

- **Variables** $X_1,\dots,X_n$: here the slot of each job, A, B, C, D.
- **Domains**: the values each variable may take, here $\{1,2,3\}$ for every job.
- **Constraints**: relations that restrict which combinations are allowed.

An **assignment** gives values to some variables. It is **consistent** if it breaks no constraint and **complete** if every variable has a value. A **solution** is a consistent, complete assignment. If you also give an **objective** (a number to minimize, such as the slot of B), the task becomes constraint optimization.

$$
A < B,\quad A \neq C,\quad A \neq D,\quad B \neq C,\quad B \neq D,\qquad A,B,C,D \in \{1,2,3\}
$$
*The whole model: 4 variables, 4 domains of size 3, 5 binary constraints (each mentions exactly two variables).*

**Animation: Candidate schedules for the four jobs**
1. A first guess: A and B in slot 1, C in slot 2, D in slot 3. It breaks A < B, because B does not run after A. One violated constraint rejects the whole assignment.
2. Solution 1: A=1, B=2, C=3, D=3. C and D may share slot 3 because no rule links them. Every one of the five constraints holds.
3. Solution 2: A=1, B=3, C=2, D=2. A script that checks all 81 assignments finds exactly three solutions.
4. Solution 3: A=2, B=3, C=1, D=1. These three are the only solutions; the other 78 assignments each break at least one rule.

The naive method is **generate and test**: enumerate every complete assignment and check each one. With $n$ variables of domain size $d$ there are $d^n$ assignments. The counts multiply because the choices are independent: $d$ values for the first variable, times $d$ for the second, and so on. Here $3^4 = 81$. Walking them in order (A slowest, D fastest), the first solution is candidate number 18, and proving there are no others means checking all 81.

That is fine for 81. It is hopeless for 30 jobs and 10 slots, where $10^{30}$ assignments exist. To fit such huge counts on one chart, the plot below uses log base 10: $\log_{10}(d^n) = n \log_{10} d$, which is roughly the number of digits in the count. That is a straight line in $n$ with slope $\log_{10} d$, so every extra variable adds the same number of digits. The slider below shows how fast the count grows.

**Animation: Generate and test: number of assignments**
1. With 3 values per variable, 4 variables give about 1.9 digits (81 assignments). Every extra variable multiplies the count by d, so the log grows as a straight line.
2. With 10 values, 30 variables give 30 digits, that is $10^{30}$ assignments. No machine checks that many; a solver must avoid ever building most of them.

> **key:** A constraint solver separates **what** a solution is (the model) from **how** to find it (the search). You declare variables, domains and constraints; the solver chooses the order of guesses and the deductions. Adding a rule means adding one constraint, not rewriting a search loop.

> **warn:** Solvers do not escape the worst case. Finite-domain CSPs include NP-complete problems such as Boolean satisfiability (SAT, lesson 5: set each variable true or false so a formula holds). NP-complete means an answer is quick to check, and every problem with quick-to-check answers translates into it quickly, so a fast method for one would solve them all; none is known. Some instances still take exponential time. What solvers do well is prune: most real instances never get near the full $d^n$.

**Predict:** Add one more rule to the model: C and D must also use different slots ($C \neq D$). How many solutions remain?

*Answer:* **Zero.** Now every pair of jobs must differ: A and B differ because $A < B$, and the other five pairs are $\neq$ constraints. Four jobs that all need different slots cannot fit into three slots (the pigeonhole principle).

A solver must **prove** this, not just fail to find a solution. OR-Tools CP-SAT, Google's open-source constraint programming (CP) solver built on SAT techniques (lesson 9 uses it), reports this model with the status `INFEASIBLE`, meaning proven to have no solution, which is a proof, not a timeout.

**Quiz:** You add a fifth job E with the same three slots. How many complete assignments must generate and test consider now?
A. 84, since one variable adds three new values
B. 243, since the count multiplies by the domain size
C. 324, since it multiplies by the number of variables
D. 125, which is five jobs raised to three slots

*Answer:* B. 243, since the count multiplies by the domain size. The count is $d^n$. Going from $n=4$ to $n=5$ with $d=3$ multiplies it by 3: $81 \times 3 = 243$. Each new variable multiplies the space, which is why enumeration collapses so quickly.

## Lesson 2: Backtracking search with forward checking and MRV

**Backtracking search** builds an assignment one variable at a time. After each new value it checks only the constraints whose variables are all assigned. If one fails, it tries the next value; if no value is left, it undoes the previous choice and moves on there. It is depth-first search where a branch dies the moment it breaks a rule, instead of after it is complete.

Below is the plain version from Russell and Norvig's CSP chapter, run on our four jobs with the fixed order A, B, C, D and values tried in the order 1, 2, 3.

```
def backtrack(assignment, csp):
    if len(assignment) == len(csp.variables):
        return assignment                      # complete and consistent
    var = select_unassigned_variable(assignment, csp)
    for value in order_domain_values(var, assignment, csp):
        assignment[var] = value
        if csp.consistent(assignment):         # check constraints among assigned vars
            result = backtrack(assignment, csp)
            if result is not None:
                return result
        del assignment[var]                    # undo, try the next value
    return None                                # no value works: backtrack
```
*Backtracking search, following the AIMA pseudocode. The two hook functions are where the heuristics plug in.*

**Animation: Search tree of plain backtracking**
1. The search assigns A=1, the first value. No constraint involves only A, so nothing can fail yet.
2. B=1 violates A < B and is rejected at once. B=2 is consistent, so the search goes deeper under B=2.
3. C=1 clashes with A=1 and C=2 clashes with B=2. C=3 survives. Two more dead ends, both caused by choices made higher up.
4. D repeats the pattern: D=1 and D=2 fail, D=3 completes the solution A=1, B=2, C=3, D=3. Total: 9 nodes, 5 of them dead ends, against 18 candidates for generate and test.

Look at why C=1 failed: because A=1. That fact was known two levels earlier, yet the search only discovered it by trying C=1. **Forward checking** acts on it immediately: after assigning a variable, delete from every unassigned neighbor's domain the values that now conflict. A neighbor is a variable that shares a constraint with the one just assigned. After A=1, forward checking leaves B in $\{2,3\}$, C in $\{2,3\}$ and D in $\{2,3\}$. If any domain becomes empty, the branch is dead before any deeper guess.

Three heuristics fill the two hooks that decide the order of guesses.

- **Minimum remaining values (MRV)**, also called fail-first: pick the variable with the fewest legal values left. If some variable is close to impossible, find out now.
- **Degree heuristic**: break MRV ties by picking the variable involved in the most constraints with other unassigned variables. After A=1, B, C and D all have 2 values; B is linked to C and D (degree 2) while C and D each link only to B (degree 1), so B goes next.
- **Least constraining value (LCV)**: for the chosen variable, try first the value that rules out the fewest values in neighboring domains.

```
neighbors = {"A": "BCD", "B": "ACD", "C": "AB", "D": "AB"}
def ok(x, a, y, b):                      # is the pair x=a, y=b allowed?
    if (x, y) == ("A", "B"): return a < b
    if (x, y) == ("B", "A"): return a > b
    return a != b
nodes = 0
def select_unassigned_variable(assignment, domains):
    free = [v for v in domains if v not in assignment]
    # MRV first, then degree: constraints to other unassigned variables
    return min(free, key=lambda v: (len(domains[v]),
               -sum(n not in assignment for n in neighbors[v])))
def forward_check(var, value, assignment, domains):
    new = {v: list(d) for v, d in domains.items()}
    new[var] = [value]
    for n in neighbors[var]:
        if n not in assignment:
            new[n] = [b for b in new[n] if ok(var, value, n, b)]
            if not new[n]:
                return None              # a neighbor has no value left
    return new
def backtrack(assignment, domains):
    global nodes
    if len(assignment) == len(domains):
        return assignment
    var = select_unassigned_variable(assignment, domains)
    for value in domains[var]:
        nodes += 1
        new = forward_check(var, value, assignment, domains)
        if new is not None:
            result = backtrack({**assignment, var: value}, new)
            if result:
                return result
    return None
print(backtrack({}, {v: [1, 2, 3] for v in "ABCD"}), "nodes:", nodes)
# Output: {'A': 1, 'B': 2, 'C': 3, 'D': 3} nodes: 4
```
*The two hooks filled in: MRV with the degree tie-break, and forward checking after each value. At the root MRV ties all four at 3 values; A and B tie on degree 3, so A (listed first) goes first. Running it prints the 4 nodes of the bars below.*

**Animation: Work to find the first solution**
1. Generate and test checks 18 complete assignments to reach the first solution and all 81 to prove there are exactly three.
2. Backtracking with the fixed order A, B, C, D builds 9 partial assignments, rejecting 5 as soon as they break a rule.
3. Adding forward checking needs only 4 nodes (A=1, B=2, C=3, D=3) with no dead end: every bad value was deleted before it could be tried. Counts come from a script on this toy model.

> **key:** Choose the **variable** that is most likely to fail, and the **value** that is most likely to succeed. Every variable must be assigned eventually, so failing early on the hardest one costs nothing and prunes the most. But only one solution is needed, so values should keep the most options open.

> **warn:** Plain backtracking is **chronological**: on failure it returns to the most recent choice, even when the real cause is far above. It can then re-discover the same conflict in many sibling subtrees, called thrashing. Conflict-directed backjumping (on failure, jump straight back to the most recent choice that actually caused the conflict) and clause learning (remember that cause as a new constraint) fix this; lesson 5 shows both.

**Quiz:** Why does MRV pick the variable with the fewest remaining values first?
A. That variable is the most likely to cause a failure, so the search finds dead branches near the top of the tree
B. It makes each node cheaper to expand because there are fewer values to loop over
C. It guarantees the first solution found is optimal
D. It keeps more values available for the other variables

*Answer:* A. That variable is the most likely to cause a failure, so the search finds dead branches near the top of the tree. MRV is fail-first. Every variable must be assigned anyway, so tackling the most constrained one early exposes dead branches high up, where pruning removes the largest subtrees. Option D describes LCV, the value-ordering rule, which aims at success instead.

**Quiz:** After A=1 with forward checking, B, C and D all have domain {2,3}. Which variable does MRV with the degree tie-break choose?
A. C, because it comes first alphabetically after B
B. D, because it was assigned last in the plain search
C. B, because it constrains two unassigned variables (C and D)
D. Any of them; the degree heuristic only applies at the root

*Answer:* C. B, because it constrains two unassigned variables (C and D). MRV ties at 2 values each. The degree heuristic counts constraints to other unassigned variables: B has two (B,C and B,D), C and D have one each. Assigning B first fixes the most other domains, so B is picked.

## Lesson 3: Arc consistency: AC-3 prunes domains before guessing

Forward checking looks one step ahead. **Constraint propagation** keeps going: every deletion can make other values unsupported, so deletions ripple through the constraint network until nothing changes. The constraint network is the graph with one node per variable and one edge per binary constraint.

The workhorse is **arc consistency**. For a binary constraint between $X_i$ and $X_j$, the directed arc $(X_i, X_j)$ is consistent if every value in $X_i$'s domain has at least one **support**: a value in $X_j$'s domain that satisfies the constraint together with it. Each binary constraint gives two arcs, so our 5 constraints give 10.

**AC-3** (Mackworth, 1977) makes every arc consistent:

1. Put all arcs in a queue.
2. Pop an arc $(X_i, X_j)$ and **revise** it: delete each value of $X_i$ with no support in $X_j$.
3. If $X_i$'s domain became empty, stop: there is no solution.
4. If it shrank, push $(X_k, X_i)$ for every other neighbor $X_k$, since values of $X_k$ may have lost their only support.

When the queue empties, every arc is consistent.

```
from collections import deque

def ac3(domains, neighbors, ok, queue=None):
    queue = deque(queue or [(xi, xj) for xi in domains for xj in neighbors[xi]])
    while queue:
        xi, xj = queue.popleft()
        removed = [x for x in domains[xi]
                   if not any(ok(xi, x, xj, y) for y in domains[xj])]
        if removed:
            domains[xi] = [x for x in domains[xi] if x not in removed]
            if not domains[xi]:
                return False               # empty domain: no solution here
            for xk in neighbors[xi]:
                if xk != xj:
                    queue.append((xk, xi))  # xk's supports may be gone
    return True
```
*AC-3. The function ok(xi, x, xj, y) says whether the constraint between xi and xj allows the pair of values.*

**Predict:** Before running AC-3 on our model with no guesses made: which domains can it shrink? Remember that four of the five constraints are inequalities.

*Answer:* Only **A and B**. An inequality $X \neq Y$ removes a value from $X$ only when $Y$'s domain is a single value; with three slots each, every value always has a support. The ordering constraint $A < B$ is different: A=3 has no larger B and B=1 has no smaller A, so both go immediately.

**Animation: AC-3 deleting unsupported slots**
1. Start: every job may use any slot. The queue holds all 10 arcs, two per constraint: (A,B), (B,A), (A,C), (C,A) and so on.
2. Pop arc (A,B). For A=3, no value of B is larger, so 3 has no support and is deleted. A=1 and A=2 are supported by B=3.
3. Pop arc (B,A). B=1 has no smaller A, so it goes. The 8 remaining arcs are all inequalities and every value still has a support, so AC-3 stops here: 2 values pruned with zero guessing.
4. Suppose search now guesses A=2, the other value AC-3 left for A (in-order search would try A=1 first). Maintaining arc consistency (MAC) re-runs AC-3 from the arcs that point at A: (B,A), (C,A), (D,A).
5. Arc (B,A): B=2 is not above A=2, so it goes and B is fixed to 3. Because B changed, AC-3 queues (C,B) and (D,B).
6. Arcs (C,A) and (D,A) delete slot 2 from C and D. Forward checking would stop here, with C and D still undecided.
7. Arcs (C,B) and (D,B) delete slot 3. Every domain is now a single value: A=2, B=3, C=1, D=1, solution 3, found by propagation alone after one guess.

Interleaving propagation with search is called **maintaining arc consistency (MAC)**: after each guess, run AC-3 starting from the arcs that point at the variable just assigned. Forward checking is the first round of that propagation only. In the A=2 branch above, forward checking leaves C and D at $\{1,3\}$; MAC continues through B and finishes the schedule with no further guesses. With values tried in order, MAC reaches the first solution in 4 nodes on this model, with no dead ends.

$$
O(c\,d^3)
$$
*AC-3 worst case per AIMA, for c binary constraints (at most 2c arcs) and domain size at most d. An arc is re-queued only when its target loses a value, at most d times, so at most 2c times d revisions. Each revise compares at most d squared value pairs. Multiplied: 2c times d cubed, order c d cubed.*

> **warn:** Arc consistency is not the same as a solution. Three variables with domain $\{1,2\}$ and pairwise $\neq$ constraints are fully arc-consistent (every value has a support on every arc), yet no assignment satisfies all three. Propagation shrinks the search; it does not replace it.

This is also why real solvers offer **global constraints**. `AllDifferent(X, Y, Z)` sees all three variables at once and can tell that three variables cannot take distinct values from only two, which the three pairwise $\neq$ constraints cannot see arc by arc (lesson 4 shows how). OR-Tools CP-SAT exposes it as `add_all_different`, and also provides scheduling globals such as `add_no_overlap` and `add_cumulative` over interval variables. An interval variable bundles a task's start, size and end, with start plus size equal to end. No overlap says a set of intervals, such as the jobs on one machine, never run at the same time. Cumulative gives each interval a demand and says that at every moment the demands of the running intervals add up to at most a capacity, such as 3 workers.

> **key:** Search guesses; propagation deduces. Every modern CP solver alternates: make one decision, propagate to a fixpoint (repeat until no rule deletes anything more), and backtrack only when some domain becomes empty.

**Quiz:** X and Y have domain {1,2,3} and the only constraint is X < Y. What does AC-3 leave?
A. X {1,2}, Y {2,3}
B. X {1}, Y {3}
C. X {1,2,3}, Y {1,2,3}, because no value is fixed yet
D. X {1,2}, Y {1,2,3}, because only the arc (X,Y) is revised

*Answer:* A. X {1,2}, Y {2,3}. Revising (X,Y) deletes X=3 (no larger Y); revising (Y,X) deletes Y=1 (no smaller X). X=1 is supported by Y=2 or 3, and X=2 by Y=3, so nothing else goes. AC-3 keeps every value that appears in some solution of a single constraint; it does not pick a solution.

**Quiz:** AC-3 finishes on a problem and every domain still has at least one value. What can you conclude?
A. A solution exists: take any value from each domain
B. No solution exists unless every domain is a single value
C. Nothing definite yet: arc consistency is necessary but not sufficient, so search is still needed
D. The problem has exactly one solution

*Answer:* C. Nothing definite yet: arc consistency is necessary but not sufficient, so search is still needed. A non-empty arc-consistent network may still have no solution, as the triangle of pairwise inequalities over two values shows. An empty domain proves infeasibility, but a full one proves nothing. Search, with propagation at each node, settles the question.

## Lesson 4: Global constraints: AllDifferent by matching, NoOverlap by time

Three jobs share one machine and must use different slots. Jobs X and Y can only run in slot 1 or 2; job Z can run in slot 1, 2 or 3. Where must Z go?

You see it at once: X and Y use up slots 1 and 2 between them, so Z must take slot 3. Now write the rule as three pairwise constraints, $X \neq Y$, $X \neq Z$, $Y \neq Z$, and run AC-3 from lesson 3. It deletes nothing: Z=1 is supported by X=2 on arc (Z,X) and by Y=2 on arc (Z,Y), and every other value has a support too. Each arc looks at two variables, and the deduction needs all three at once.

A **global constraint** is one constraint over many variables, with its own **propagator**: the routine attached to one constraint that deletes the values it rules out. `AllDifferent(X, Y, Z)` says the same thing as the three inequalities but can reason about them together.

The strongest goal for a propagator is **generalized arc consistency**: keep a value only if some assignment of the other variables in the constraint satisfies the whole constraint with it. Regin (AAAI 1994) showed how to reach this for AllDifferent cheaply: for $p$ variables with domains of at most $d$ values, Regin's filtering takes $O(p^2 d^2)$ time and $O(pd)$ space, instead of listing the up to $d!/(d-p)!$ allowed tuples.

The trick is to see AllDifferent as **matching**. Build the **value graph**: one node per variable, one node per value, and an edge from a variable to each value in its domain. A **matching** is a set of edges where no two share a node. An assignment satisfies AllDifferent exactly when its edges form a matching that touches every variable.

Regin's Theorem 1 turns this into a filter: a value is consistent if and only if its edge belongs to some matching that covers all variables. So the propagator (1) finds a **maximum matching** (one with the most edges); if it has fewer edges than there are variables, the constraint is infeasible; otherwise (2) it deletes every edge that lies in no maximum matching.

**Animation: AllDifferent as a matching in the value graph**
1. The value graph: variables on the left, values on the right, one edge per value in a domain. A solution of AllDifferent picks one edge per variable with no value used twice: a matching that covers every variable.
2. A maximum matching has 3 edges: X=2, Y=1, Z=3. Its size equals the number of variables, so the constraint can be satisfied. If it were smaller, the constraint would be infeasible right here.
3. Swap along the cycle X-2-Y-1-X and you get another full matching, X=1 and Y=2. So the edges X-1 and Y-2 are each used by some solution and stay.
4. No full matching uses Z-1 or Z-2: if Z takes 1 or 2, X and Y have one value left between them. Once a maximum matching is known, Regin's rule finds exactly these edges in linear time and deletes them.
5. After filtering, Z = 3 is fixed without any search. Pairwise AC-3 on X != Y, X != Z, Y != Z deleted nothing on this same input, because every single value has a support on every arc.

Step (2) has a linear-time rule, from matching theory (Berge 1970, Property 1 in Regin's paper) as Regin applies it. Orient each matching edge from variable to value and every other edge from value to variable. A non-matching edge belongs to some maximum matching exactly when it lies on a directed cycle (equivalently, both ends sit in the same strongly connected component) or on a directed path that starts at a **free value**, one that no matching edge uses.

In the figure, X to 2 to Y to 1 to X is a cycle, so X-1 and Y-2 survive. Z points only to 3, and 3 has no way back, so Z-1 and Z-2 are on no cycle; with three variables and three values, no value is free. They go.

```
from itertools import product

def supported(dom):
    """Definition of full (generalized arc) consistency, by brute force:
    keep x=v only if some all-different assignment uses it."""
    sols = [s for s in product(*dom.values()) if len(set(s)) == len(s)]
    return {x: sorted({s[i] for s in sols}) for i, x in enumerate(dom)}

def max_matching(dom):          # augmenting paths: the fast way to test it
    owner = {}                  # maps a value to the variable using it
    def augment(x, seen):
        for v in dom[x]:
            if v not in seen:
                seen.add(v)
                if v not in owner or augment(owner[v], seen):
                    owner[v] = x
                    return True
        return False
    for x in dom:
        augment(x, set())
    return {x: v for v, x in owner.items()}

print(supported({"X": [1, 2], "Y": [1, 2], "Z": [1, 2, 3]}))
print(max_matching({"X": [1, 2], "Y": [1, 2], "Z": [1, 2, 3]}))
print(max_matching({"X": [1, 2], "Y": [1, 2], "Z": [1, 2]}))
# Output:
# {'X': [1, 2], 'Y': [1, 2], 'Z': [3]}
# {'Y': 1, 'X': 2, 'Z': 3}
# {'Y': 1, 'X': 2}    size 2 but 3 variables: infeasible
```
*Run as shown. The brute-force check states what full consistency means; the matching gives the same answer fast and proves the three-variable, two-value case infeasible.*

**Predict:** Lesson 3 showed three variables over $\{1,2\}$ and pairwise $\neq$: arc-consistent yet unsolvable. What does the AllDifferent propagator conclude before any search?

*Answer:* **Infeasible, at the root.** The largest matching has 2 edges, one per value, but there are 3 variables to cover. That is the pigeonhole principle, checked in polynomial time.

The same holds for lesson 1's model with $C \neq D$ added: all four jobs are pairwise different (A < B implies A differs from B), and four variables cannot be matched into three slots. Lesson 6 shows that for a SAT solver, which reasons by resolution (lesson 5), these pigeonhole formulas are provably hard.

Stronger propagation is not free. The CP-SAT Primer reports a graph-coloring example where plain `!=` constraints solved in seconds while `add_all_different` took significantly longer, and notes that mixing the two switches off a CP-SAT feature: by default (`infer_all_diffs` in its parameter file) CP-SAT searches for groups of `x != y` constraints that form a clique and adds an AllDifferent for them, but only when the model has none of its own. Its parameters also expand an AllDifferent into Boolean constraints when it is a permutation, with as many variables as values. Otherwise, the Primer's notes on CP-SAT internals say, it keeps AllDifferent as a native propagator on bounds, with Hall-interval pruning: it reasons only about each variable's smallest and largest value, which is cheaper than Regin's matching but can miss values inside a domain.

Lesson 3 also named the scheduling globals: `NoOverlap` (intervals on one machine never run at once) and `Cumulative` (the demands of running intervals never exceed a capacity). Their propagators use two simple ideas, both named in CP-SAT's parameter file.

- **Time-tabling with compulsory parts** (also called mandatory parts). If a task of length $p$ can start anywhere from its earliest start $e$ to its latest start $l$, and $l < e + p$, then it runs during $[l, e+p)$ in every schedule. Other tasks must avoid that stretch.
- **Energy (overload) checking.** Tasks that must all run inside one window need their total duration times demand to fit into window length times capacity.

**Animation: Time-table reasoning on one machine (NoOverlap)**
1. Task P lasts 3 hours and may start at 0 or 1, so it lies somewhere in 0 to 4. Task Q lasts 2 hours and may start anywhere from 0 to 4. Both use one machine. Simplified: real propagators combine several such rules.
2. Whether P starts at 0 or 1, it runs from 1 to 3. That overlap of the earliest and latest placement is P's compulsory part: hours P occupies in every schedule.
3. Q needs 2 free hours. Before hour 1 there is only 1, so Q cannot start at 0; any start below 3 hits the compulsory part. Q's earliest start rises from 0 to 3: P is now known to run before Q.

The energy rule needs no order at all. Two tasks of 3 hours each that must both run inside the same 5-hour window on one machine need 6 machine-hours where only 5 exist, so the propagator fails the branch immediately, without trying either order. On a Cumulative resource the same count uses demand times duration: three 1-hour tasks of demand 1 on two rooms during the same 1-hour window need 3 room-hours of the 2 available.

These are simplified versions. Real propagators (CP-SAT lists timetable edge finding and overload checking for Cumulative as optional extra reasoning) combine the two ideas over many tasks at once.

> **key:** One global constraint keeps the structure that a pile of small constraints loses. Matching sees the whole AllDifferent, compulsory parts and energy see the whole machine, and that propagation strength, not faster guessing, is the main reason good models solve quickly.

> **warn:** Common misconception: AllDifferent is just shorthand for pairwise $\neq$. The set of solutions is identical, but the deductions are not. Pairwise $\neq$ removes a value only when a neighbor is already fixed to it; the matching propagator also catches pigeonhole situations and values that would starve others.

**Quiz:** X and Y have domain {1,2}, Z has {1,2,3}, W has {1,2,3,4}, and all four must differ. What does each approach deduce before search?
A. Both fix Z = 3 and W = 4, since AC-3 on the pairwise constraints is just as strong here
B. Pairwise AC-3 fixes Z = 3 only; matching also fixes W = 4
C. Neither deduces anything until a variable is assigned
D. Pairwise AC-3 deletes nothing; matching fixes Z = 3 and W = 4

*Answer:* D. Pairwise AC-3 deletes nothing; matching fixes Z = 3 and W = 4. Every value has a support on every arc, because each neighbor has at least two values, so AC-3 deletes nothing. In the value graph, X and Y must use 1 and 2, which leaves only 3 for Z and then only 4 for W; our matching filter returns Z = {3}, W = {4}.

**Quiz:** On one machine, task P lasts 4 hours with start 0, 1 or 2. Task Q lasts 1 hour with any start from 0 to 6. Which starts of Q does time-table reasoning keep?
A. 0, 1, 4, 5 and 6: P surely runs from 2 to 4, so Q cannot start at 2 or 3
B. Only 4, 5 and 6: Q must come after P
C. All of 0 to 6, because P is not fixed yet
D. Only 0 and 1: Q must come before P

*Answer:* A. 0, 1, 4, 5 and 6: P surely runs from 2 to 4, so Q cannot start at 2 or 3. P's latest start is 2 and its earliest end is 4, so its compulsory part is [2, 4). A 1-hour Q overlaps it only when it starts at 2 or 3. Q fits before P (start 0 or 1) or after it, so no order is forced; only those two values go.

## Lesson 5: SAT solvers: DPLL, unit propagation and clause learning

Many solvers work on the simplest possible constraint language. In **Boolean satisfiability (SAT)** every variable is true (1) or false (0). A **literal** is a variable or its negation ($x$ or $\neg x$), a **clause** is an OR of literals, and a formula in **conjunctive normal form (CNF)** is an AND of clauses. Our slot problem can be encoded with one Boolean per (job, slot) pair, which is how CSPs are often handed to SAT solvers; lesson 7 writes out all 34 clauses.

The search is backtracking again, with a single propagation rule. **Unit propagation**: if every literal of a clause but one is false, the last one must be true. Backtracking plus unit propagation (the original also removed pure literals: a variable that appears with only one sign in all remaining clauses can be set to make those literals true) is the **DPLL** procedure (Davis, Putnam, Logemann and Loveland, early 1960s).

Solvers record this work in an **implication graph**: one node per assigned variable, with arrows into each forced value from the literals that forced it. Each guess, called a decision, opens a new **decision level**, numbered 1, 2, 3 along the current path, and every value it forces belongs to that level.

$$
\begin{aligned}c_1&:\ \neg x_1 \lor x_4 & c_2&:\ \neg x_3 \lor x_5 & c_3&:\ \neg x_4 \lor \neg x_5 \lor x_6\\ c_4&:\ \neg x_5 \lor x_7 & c_5&:\ \neg x_6 \lor \neg x_7 & c_6&:\ \neg x_2 \lor x_8\end{aligned}
$$
*A small CNF over 8 variables. A brute-force check finds 33 of its 256 assignments satisfy it, and none of them has x1, x2 and x3 all true.*

**Animation: Implication graph: decisions, unit propagation, conflict**
1. Decision level 1: the solver guesses x1=1. Clause c1 now has one non-false literal left, so unit propagation forces x4=1. Each forced literal records its reason clause.
2. Level 2: guess x2=1, which forces x8=1 through c6. Nothing here touches the rest of the formula.
3. Level 3: guess x3=1. Then c2 forces x5=1; with x4 and x5 both true, c3 forces x6=1; c4 forces x7=1. Clause c5 needs x6 or x7 false, so every literal in c5 is false: a conflict.
4. Every path from the level-3 decision x3 to the conflict passes through x5. That node is the first unique implication point (UIP). The cause is x4 together with x5; x2 and x8 played no part.
5. Learn the clause (not x4 or not x5) and jump back to level 1, undoing x2 entirely. The learned clause is now unit: x5=0, and then c2 forces x3=0. The search continues from there.

The learned clause comes from **resolution**: two clauses that contain a variable with opposite signs combine into one clause without it. Start from the conflicting clause and resolve away the most recently forced literals of the current level until only one literal of that level remains. That surviving literal is the **first unique implication point (UIP)**, first because it is the one closest to the conflict.

$$
\underbrace{(\neg x_6 \lor \neg x_7)}_{c_5},\ \underbrace{(\neg x_5 \lor x_7)}_{c_4} \;\Rightarrow\; (\neg x_5 \lor \neg x_6),\quad \text{with } \underbrace{(\neg x_4 \lor \neg x_5 \lor x_6)}_{c_3} \;\Rightarrow\; (\neg x_4 \lor \neg x_5)
$$
*Two resolution steps. Resolve c5 with c4 on x7: not x7 and x7 cancel, leaving not x5 or not x6. Resolve that with c3 on x6, leaving not x4 or not x5. The result has one literal from level 3 (not x5) and one from level 1 (not x4), so analysis stops.*

**Predict:** The learned clause mentions level 1 (x4) and level 3 (x5). To which decision level should the solver jump back, and what happens to the decision x2?

*Answer:* It jumps to **level 1**, the highest level in the clause other than the conflict level. Everything above is undone, including x2, which had nothing to do with the conflict. At level 1 the learned clause has one unassigned literal, so it propagates x5=0 immediately, and c2 then forces x3=0.

Chronological backtracking would only have flipped x3 and kept x2. The naive learned clause, the negation of all decisions $(\neg x_1 \lor \neg x_2 \lor \neg x_3)$, would drag x2 along too and prune far less.

This is **conflict-driven clause learning (CDCL)**. GRASP (Marques-Silva and Sakallah, 1996; journal version 1999) introduced conflict analysis on the implication graph, learned clauses, unique implication points and non-chronological backtracking. Learned clauses are implied by the original formula, so they never remove a solution: in our example all 33 satisfying assignments also satisfy $(\neg x_4 \lor \neg x_5)$.

> **key:** CDCL = DPLL + conflict analysis that learns a clause + backjumping to the level where the learned clause becomes unit and forces (asserts) its last literal + watched literals for cheap propagation + activity-based decisions and restarts (lesson 6). Each conflict teaches the solver something it never has to rediscover.

**Quiz:** In the example, what makes x5 the first UIP of the conflict?
A. It was the first literal assigned at level 3
B. It is the only level-3 node that every path from the decision x3 to the conflict passes through, closest to the conflict
C. It appears in the most clauses of the formula
D. It has the highest VSIDS activity

*Answer:* B. It is the only level-3 node that every path from the decision x3 to the conflict passes through, closest to the conflict. A unique implication point at the conflict level is a node every path from that level's decision to the conflict goes through. The decision x3 is always one; the first UIP is the one nearest the conflict, here x5. Cutting there gives (not x4 or not x5), which is shorter and more general than the decision-only clause.

## Lesson 6: Inside a CDCL solver: watched literals, VSIDS and restarts

Lesson 5 showed what a CDCL solver deduces. This lesson is about doing it fast. Picture a formula with a million clauses: after every assignment, a naive unit propagation would rescan all of them to look for new unit clauses.

Unit propagation is also called **Boolean constraint propagation (BCP)**. The Chaff authors (Moskewicz et al., 2001) report that for most SAT problems more than 90% of the solver's run time is spent in BCP, and on some difficult instances their solver spent about 80% in BCP, about 10% on decisions and about 10% on conflict analysis. So most of the engineering goes into making BCP cheap.

Chaff made CDCL fast with two engineering ideas.

- **Two watched literals**: a clause can only become unit or false after all but one of its literals are false, so the solver tracks just two non-false literals per clause and visits a clause only when one of those two becomes false. On backtracking, the watches need no update.
- **VSIDS** (variable state independent decaying sum): a counter per literal, bumped for literals in each new conflict clause and periodically divided by a constant; decide on the unassigned literal with the highest counter. Recent conflicts dominate. The name spells this out: the score is a sum of bumps, it decays through the periodic division, and it does not depend on the current assignment, so it is cheap to keep up to date.

**Animation: Two watched literals on clause c3**
1. Clause c3 watches two literals that are not false: W1 on not-x4 and W2 on not-x5. Only a change to x4 or x5 will make the solver look at this clause.
2. Level 1 forces x4=1, so not-x4 is false. The solver visits c3, finds x6 is not false, and moves W1 there. The clause is still neither unit nor false.
3. Level 2 sets x2 and x8. Neither is watched here, so c3 is not visited at all. Most clauses are skipped this way on most assignments.
4. Level 3 forces x5=1, so W2's literal is false. No other non-false literal is free to watch, so the clause is unit: the other watch, x6, must be true.
5. After the backjump to level 1, x5 and x6 are unassigned again. Both watched literals are non-false once more, so nothing in the watch lists has to change. Backtracking is cheap.

The same rules on two clauses at once, including a literal that is not watched. Clause A is $(x_1 \lor x_2 \lor x_3 \lor x_4)$ and clause B is $(\neg x_1 \lor x_3 \lor x_5)$. The trace below was produced by our own watched-literal solver, which counts every time a clause is looked at.

**Animation: Two watched literals on two clauses**
1. A = (x1 or x2 or x3 or x4) watches x1 and x2; B = (not x1 or x3 or x5) watches not-x1 and x3. Nothing is assigned and no clause has been visited.
2. Decision x1=0. A's watch x1 is now false, so A is visited once and the watch moves to x3, the first literal that is not false. B's watch not-x1 became true, which never triggers a visit. Visits so far: 1.
3. Decision x4=0. x4 is in A but not watched, so neither clause is touched. Visits so far: still 1.
4. Decision x3=0 hits a watch in both clauses. A finds no replacement (x1 and x4 are false), so A is unit and x2=1 is forced. B's other watch, not-x1, is true, so B is satisfied and left alone. Visits: 3.
5. Suppose a later conflict backjumps to level 1: x2, x3 and x4 become unassigned. The watches stay where they are, and both of A's watches are non-false again. Undoing costs nothing in the watch lists.

MiniSat (Een and Sorensson, 2003) distilled this design into a solver whose core is under 600 lines of C++, and it became a common base for research solvers. It keeps a decaying activity per variable (bumped in conflicts, multiplied by a constant below 1 for all variables), uses first-UIP learning, **restarts** the search periodically while keeping learned clauses (a restart undoes every decision and starts again from level 0, so an unlucky early choice is not kept forever), and periodically deletes inactive learned clauses so propagation stays fast.

The MiniSat paper prints its constants. Variable activities decay by a factor 0.95 per conflict and clause activities by 0.999. Rather than multiplying every activity, MiniSat grows the bump amount by dividing it by 0.95, which has the same effect on the ordering since only relative values matter, and rescales everything by $10^{-100}$ before the numbers overflow.

Restarts: the first one comes after 100 conflicts and the limit grows by 1.5 times after each. Learned clauses: the cap starts at one third of the problem clauses and grows by 1.1 times per restart; when it is reached, `reduceDB` deletes about half of the learned clauses, the least active ones, but never a **locked** clause, one that is the reason for a current assignment.

Later solvers changed this design in three ways. Glucose (Audemard and Simon, 2009) ranks learned clauses by their **literal block distance**, the number of decision levels a clause spans, and keeps clauses with a small distance instead of deleting by activity. **Phase saving** (Pipatsrisawat and Darwiche, 2007) gives a variable its last value when it is decided again, so after a restart the solver quickly rebuilds most of its old assignment. Restarts now follow the Luby sequence or fire when recently learned clauses span many levels, and solvers also simplify the formula between searches, for example by eliminating variables. Kissat and CaDiCaL, both by Armin Biere, are current reference solvers; PySAT can call CaDiCaL.

**Animation: VSIDS activity on a real run: bump, decay, pick**
1. Our CDCL solver, restarts off, on random 3-SAT seed 4 of our generator (8 variables, 36 clauses). Activities start at 0, so decisions take the lowest index: x1=0, then x2=0. Learning (x1 or x2) bumps both by 1, then all decay by 0.95.
2. The learned clause forces x2=1 at level 1. The next decision is x3=0, and the next conflict learns (not x2 or x3). x2 goes to (0.95 + 1) x 0.95 = 1.8525, x3 to 0.95, and x1 decays to 0.9025.
3. Propagation now fails at level 1 and the solver learns the unit clause (x1). x1 is bumped to (0.9025 + 1) x 0.95 = 1.8074; x2 decays to 1.7599. The solver jumps to level 0, where x1=1 is fixed for good.
4. Next decision: the unassigned variable with the highest activity is x2 (1.7599, above x3 at 0.9025), not x3 or the untouched x4 to x8. Recent conflicts steer the search. Two more conflicts then prove this formula unsatisfiable.

Chaff explains why restarts are safe: learned clauses survive the restart, so the solver does not simply repeat its earlier search, and completeness can be kept by restarting less and less often. MiniSat does exactly that with its growing limit.

Now build the core yourself. The code below is DPLL with unit propagation in about 30 lines, no learning, branching on the lowest free variable and trying true first. On lesson 5's clauses c1 to c6 it returns a satisfying assignment.

```
nodes = 0

def unit_propagate(clauses, assign):
    while True:
        changed = False
        for c in clauses:
            if any(assign.get(abs(l)) == (l > 0) for l in c):
                continue                          # clause already satisfied
            free = [l for l in c if abs(l) not in assign]
            if not free:
                return False                      # every literal false: conflict
            if len(free) == 1:                    # unit clause: forced value
                assign[abs(free[0])] = free[0] > 0
                changed = True
        if not changed:
            return True

def dpll(clauses, n, assign):
    global nodes
    nodes += 1
    assign = dict(assign)
    if not unit_propagate(clauses, assign):
        return None
    free = [v for v in range(1, n + 1) if v not in assign]
    if not free:
        return assign
    v = free[0]                                   # branch on the lowest free variable
    for value in (True, False):
        result = dpll(clauses, n, {**assign, v: value})
        if result is not None:
            return result
    return None

f = [[-1, 4], [-3, 5], [-4, -5, 6], [-5, 7], [-6, -7], [-2, 8]]   # c1..c6
print(dpll(f, 8, {}))
# Output: {1: True, 4: True, 2: True, 8: True, 3: False, 5: False, 6: True, 7: False}
```
*Run as shown. A real solver replaces the full rescan in unit_propagate with watch lists, and the recursion with a trail and conflict analysis.*

A family that hurts: the **pigeonhole formulas** PHP(n+1, n) say that n+1 pigeons sit in n holes, each pigeon somewhere and no two in the same hole. They are unsatisfiable for every n, and the reason is obvious to a person, yet hard for resolution.

```
def php(pigeons, holes):            # variable p*holes+h+1: pigeon p sits in hole h
    x = lambda p, h: p * holes + h + 1
    cnf = [[x(p, h) for h in range(holes)] for p in range(pigeons)]  # each pigeon somewhere
    cnf += [[-x(p, h), -x(q, h)] for h in range(holes)             # no two share a hole
            for p in range(pigeons) for q in range(p + 1, pigeons)]
    return cnf, pigeons * holes

for n in range(3, 8):
    nodes = 0
    cnf, nv = php(n + 1, n)
    r = dpll(cnf, nv, {})
    print(f"PHP({n+1},{n}): {nv} vars, {len(cnf)} clauses, "
          f"{'SAT' if r else 'UNSAT'}, {nodes} DPLL nodes")
# Output:
# PHP(4,3): 12 vars, 22 clauses, UNSAT, 17 DPLL nodes
# PHP(5,4): 20 vars, 45 clauses, UNSAT, 103 DPLL nodes
# PHP(6,5): 30 vars, 81 clauses, UNSAT, 749 DPLL nodes
# PHP(7,6): 42 vars, 133 clauses, UNSAT, 6491 DPLL nodes
# PHP(8,7): 56 vars, 204 clauses, UNSAT, 65561 DPLL nodes
```
*Appended to the DPLL script and run: the node count multiplies by roughly 6 to 10 per extra hole.*

**Animation: Pigeonhole PHP(n+1, n): search effort as n grows**
1. Plain DPLL from the code above: 17, 103, 749, 6491 and 65561 nodes. Each extra hole multiplies the work by roughly 6 to 10.
2. Our small CDCL solver (watched literals, first UIP, VSIDS-style activity, MiniSat-style restarts) needs 7, 27, 143, 720 and 3684 conflicts. Far fewer, yet it still grows about 5x per hole; at n=8 it took 19726.

Why does clause learning not rescue it? Every clause CDCL learns is derived by resolution, so an unsatisfiable run is, in effect, a resolution proof. Haken (1985) proved, as Buss's survey of proof complexity states it, that there is a constant $c > 0$ such that any resolution proof of the pigeonhole formulas needs at least $2^{cn}$ lines. No heuristic can beat that bound; only a different kind of reasoning can, such as the matching propagator from lesson 4, which refutes the same problem in polynomial time.

Off-the-shelf solvers hit the same wall, only later. PySAT's documentation shows its default solver refuting PHP with 5 holes in 201 conflicts with 2 restarts.

```
# Hand the 8-pigeon formula to a production solver.
# 1. Write the CNF in DIMACS format: a header "p cnf <variables> <clauses>",
#    then one clause per line, literals as signed integers, ending in 0.
cnf, nv = php(8, 7)
with open("php8_7.cnf", "w") as f:
    f.write(f"p cnf {nv} {len(cnf)}\n")
    for c in cnf:
        f.write(" ".join(map(str, c)) + " 0\n")

# 2a. Command line, as in the MiniSat README:   minisat php8_7.cnf
# 2b. From Python with PySAT (usage as in its documentation):
from pysat.solvers import Solver
with Solver(bootstrap_with=cnf) as s:      # default backend
    print(s.solve())                       # False: PHP is UNSAT
    print(s.accum_stats())                 # restarts, conflicts, decisions, propagations

# Output (PySAT 1.9, default backend MiniSat 2.2):
# False
# {'restarts': 49, 'conflicts': 11530, 'decisions': 14613, 'propagations': 169821}
```
*How to hand the same CNF to a production solver. Through PySAT, MiniSat refutes the 8-pigeon formula in 11,530 conflicts.*

What do current solvers look like? The yearly [SAT Competition](https://satcompetition.github.io/2025/output.html) gives a feel. Solvers read DIMACS CNF and must print `s SATISFIABLE` with value lines listing a model, `s UNSATISFIABLE`, or `s UNKNOWN`. In the main track an UNSATISFIABLE answer must come with a proof written in the DRAT format, which an independent checker verifies. A SAT answer is easy to check by plugging in the model; an UNSAT answer is only trusted with such a certificate.

> **key:** Fast CDCL is mostly bookkeeping. Two watched literals make propagation touch only clauses that might become unit and make backtracking free; decaying activities point decisions at recent conflicts; restarts undo early choices while learned clauses and saved phases keep the knowledge. None of it changes what can be proven, only how fast.

**Quiz:** With two watched literals, how many times is clause c3 visited when the solver assigns x2 and x8 at level 2?
A. Once for each of the two assignments
B. Once, to check that it is still satisfiable
C. Zero times
D. Three times, once per literal in the clause

*Answer:* C. Zero times. A clause sits only on the watch lists of its two watched literals. x2 and x8 are not in c3 at all, and even assignments to unwatched literals of a clause cost nothing. That is the point: work is proportional to watch events, not to clause count.

**Quiz:** A variation on the VSIDS run: activities are x2 = 1.7599 and x3 = 0.9025, and x5 has 0. Suppose the next conflict learns (not x3 or x5); bump each by 1, then multiply all by 0.95. If x2 is assigned, which unassigned variable is decided next?
A. x5, because it was just bumped from 0
B. x3, at about 1.81, ahead of x5 at 0.95
C. x2, because its activity is still the highest
D. x1, because it was learned as a unit clause

*Answer:* B. x3, at about 1.81, ahead of x5 at 0.95. x3 becomes (0.9025 + 1) x 0.95 = 1.8074 and x5 becomes 0.95; x2 decays to 1.6719 but is assigned, and x1 is fixed at level 0. Among unassigned variables x3 has the highest activity, so it is decided next.

## Lesson 7: Encoding problems into SAT: one-hot, at-most-one and counters

A SAT solver only knows Boolean variables and clauses, so an integer like "job A's slot" has to be spelled out. The usual way is **one-hot**: one Boolean per value, $A_1, A_2, A_3$, meaning A runs in slot 1, 2 or 3. Then "A gets exactly one slot" splits into two parts.

- **At least one**: the single clause $(A_1 \lor A_2 \lor A_3)$.
- **At most one**: no two at once, $(\neg A_1 \lor \neg A_2)$, $(\neg A_1 \lor \neg A_3)$, $(\neg A_2 \lor \neg A_3)$. This is the **pairwise** encoding: one clause per pair, $n(n-1)/2$ for $n$ values, here 3.

$$
\underbrace{4}_{\text{at least one}} + \underbrace{4 \times 3}_{\text{at most one}} + \underbrace{4 \times 3}_{A\neq C,\,A\neq D,\,B\neq C,\,B\neq D} + \underbrace{6}_{A<B} = 34 \text{ clauses over } 12 \text{ variables}
$$
*The four-job model from lesson 1 in CNF. Each inequality becomes 'not both in slot s' for the 3 slots; A < B forbids the 6 slot pairs with A at or above B.*

The constraints translate one by one. $A \neq C$ means the two jobs are never in the same slot: for each slot $s$, the clause $(\neg A_s \lor \neg C_s)$. $A < B$ lists the forbidden pairs: for every slot pair with $a \geq b$, the clause $(\neg A_a \lor \neg B_b)$, which gives 3 + 2 + 1 = 6 clauses. The script below builds all of them, counts them and checks every one of the $2^{12}$ assignments.

```
from itertools import product
jobs, slots = "ABCD", (1, 2, 3)
var = {(j, s): i + 1 for i, (j, s) in enumerate(product(jobs, slots))}
x = lambda j, s: var[(j, s)]                        # A1=1, A2=2, ..., D3=12

alo = [[x(j, s) for s in slots] for j in jobs]       # each job gets a slot
amo = [[-x(j, s), -x(j, t)] for j in jobs            # ... and at most one
       for s in slots for t in slots if s < t]
neq = [[-x(a, s), -x(b, s)] for a, b in ["AC", "AD", "BC", "BD"]
       for s in slots]                               # not both in slot s
order = [[-x("A", a), -x("B", b)] for a in slots     # A < B: forbid a >= b
         for b in slots if a >= b]
cnf = alo + amo + neq + order
print(len(alo), len(amo), len(neq), len(order), "total", len(cnf))

for bits in range(1 << 12):                          # all 4096 assignments
    val = lambda l: (bits >> (abs(l) - 1) & 1) == (l > 0)
    if all(any(val(l) for l in c) for c in cnf):
        print({j: [s for s in slots if val(x(j, s))][0] for j in jobs})
# Output:
# 4 12 12 6 total 34
# {'A': 2, 'B': 3, 'C': 1, 'D': 1}
# {'A': 1, 'B': 3, 'C': 2, 'D': 2}
# {'A': 1, 'B': 2, 'C': 3, 'D': 3}
```
*Run as shown: 34 clauses and exactly the 3 solutions found by brute force in lesson 1. Written in DIMACS format (lesson 6), the same list could go to any SAT solver.*

**Animation: One-hot encoding: 12 Booleans for 4 jobs and 3 slots**
1. Solution 1 from lesson 1 as 12 Booleans: a 1 means job j runs in slot s. Every row has exactly one 1, which is what at-least-one plus at-most-one enforce.
2. Without at-most-one, row A could hold two 1s and the job would claim slots 1 and 2. The clause (not A1 or not A2) is false here, so this assignment is rejected.
3. A and C in the same slot breaks the clause (not A1 or not C1), one of the 12 'not both in slot s' clauses that encode A != C and the other inequalities.
4. A=2 with B=2 breaks one of the 6 order clauses: for A < B we forbid every pair with A's slot at or above B's, here (not A2 or not B2).
5. Solution 3, A=2, B=3, C=1, D=1, satisfies all 34 clauses. Enumerating all 4096 assignments finds exactly the 3 solutions of lesson 1, no more and no fewer.

**Predict:** Delete the 12 at-most-one clauses and count the models again. More than 3?

*Answer:* **Still exactly 3, in this model, by luck.** With only 3 slots, a job that claimed two slots would leave too few for the others: if A took slots 1 and 2, B must be above both, so B=3, and then C has no slot left that avoids A and B.

Give every job a fourth slot and the luck runs out: the same script counts 24 models with at-most-one and 62 without it. The 38 extra models let some job sit in two slots at once, schedules that mean nothing. Never rely on other constraints to imply exactly-one.

Pairwise at-most-one grows quadratically: 1,000 values need 499,500 clauses. Sinz (CP 2005) gives a **sequential counter** with a linear size. Add auxiliary variables $s_1, \dots, s_{n-1}$, where $s_i$ means "some $x_j$ with $j \leq i$ is true", a running count capped at one. Three rules define it: $x_i$ implies $s_i$; $s_{i-1}$ implies $s_i$; and $x_i$ implies $\neg s_{i-1}$, since an earlier true $x$ forbids another. Written as clauses ($p$ implies $q$ is $\neg p \lor q$), that is $3n-4$ clauses and $n-1$ auxiliary variables, fewer clauses than pairwise for every $n > 5$ according to the paper.

$$
(\neg x_1 \lor s_1),\ (\neg x_2 \lor s_2),\ (\neg s_1 \lor s_2),\ (\neg x_2 \lor \neg s_1),\ (\neg x_3 \lor s_3),\ (\neg s_2 \lor s_3),\ (\neg x_3 \lor \neg s_2),\ (\neg x_4 \lor \neg s_3)
$$
*Sinz's at-most-one for n = 4: 8 clauses (3n - 4) and 3 auxiliary variables, against 6 pairwise clauses. A script tried all 16 assignments of x1..x4: some choice of s1..s3 satisfies all 8 exactly when at most one x is true.*

**Animation: At-most-one: pairwise versus sequential counter**
1. At n=5 the two are close: 10 pairwise clauses against 11 for the sequential counter, which also adds 4 auxiliary variables. Sinz notes the counter uses fewer clauses for every n above 5.
2. At n=40 pairwise needs 780 clauses and the counter 116. The gap is quadratic against linear: at n=1000 it is 499,500 against 2,996.

The counter also propagates well. Sinz shows that if more than $k$ variables are set true, unit propagation alone finds the conflict, and once $k$ are true it forces the rest false. For $n = 4$ we set $x_2 = 1$ and ran unit propagation: it derived $s_2 = 1$, $s_3 = 1$ and $s_1 = 0$, and from those $x_1 = 0$, $x_3 = 0$ and $x_4 = 0$, the same deductions the pairwise clauses give, at linear size. The paper's general version, at most $k$ of $n$, uses $O(nk)$ clauses.

Integers with an order, like start times, often use a different encoding. The **order encoding** has one Boolean per threshold, $[x \geq v]$, chained by clauses $\neg[x \geq v+1] \lor [x \geq v]$ (at least $v+1$ implies at least $v$). Then $A < B$ needs only clauses of the form $\neg[A \geq v] \lor [B \geq v+1]$. These are exactly the bound literals CP-SAT creates lazily, which lesson 9 uses to explain its propagators to the SAT core.

> **key:** Encoding is modeling. The same rule can cost $n(n-1)/2$ clauses or $3n-4$; one encoding can let unit propagation see a conflict that another hides. When a SAT model is slow or huge, look at the encoding of cardinality and of integers before blaming the solver.

> **warn:** Forgetting at-most-one is the classic encoding bug. The solver returns a model, and the decoder silently reads one of two true values, so the bug surfaces as an occasional wrong schedule rather than an error. Check decoded solutions against the original constraints.

**Quiz:** Three jobs each pick exactly one of 5 slots, encoded one-hot with pairwise at-most-one. How many clauses does exactly-one need in total, for all three jobs?
A. 15: one clause per Boolean
B. 33: per job 1 at-least-one clause plus 10 pairwise clauses
C. 30: per job 10 pairwise clauses, and at-least-one is implied
D. 75: per job all 25 pairs of slots

*Answer:* B. 33: per job 1 at-least-one clause plus 10 pairwise clauses. At-least-one is one clause per job. Pairwise at-most-one needs one clause per unordered pair of slots, 5 x 4 / 2 = 10. So each job costs 11 clauses and three jobs cost 33. At-least-one is not implied: without it, a job could take no slot.

**Quiz:** For at-most-one over n = 10 Booleans, how do the pairwise encoding and Sinz's sequential counter compare?
A. Pairwise 45 clauses; counter 26 clauses plus 9 auxiliary variables
B. Pairwise 26 clauses; counter 45 clauses
C. Both need 45 clauses; the counter only saves variables
D. Pairwise 100 clauses; counter 10 clauses and no auxiliary variables

*Answer:* A. Pairwise 45 clauses; counter 26 clauses plus 9 auxiliary variables. Pairwise needs 10 x 9 / 2 = 45 clauses and no extra variables. The sequential counter needs 3n - 4 = 26 clauses and n - 1 = 9 auxiliary variables. Above n = 5 the counter is smaller, and the gap grows quadratically.

## Lesson 8: Local search: min-conflicts, WalkSAT and what incompleteness costs

Every solver so far extends a partial assignment and backtracks. **Local search** works the other way round: start from a complete assignment that breaks some rules, then repair it one change at a time.

Take 8 queens on a chessboard, one per row, so a variable is the column of each row's queen. Place them at random and count, for each queen, how many others attack it along a column or diagonal. Then pick an attacked queen and slide it along its row to the column where it is attacked least. Repeat.

That loop is **min-conflicts**, given in AIMA's CSP chapter: start from a complete assignment; while it is not a solution, pick a conflicted variable at random and give it the value that minimizes the number of violated constraints, up to a step limit. AIMA notes the initial assignment may be random or greedy, choosing a minimal-conflict value for each variable in turn.

```
import random

def min_conflicts(csp, max_steps, rng=random):
    current = csp.initial_assignment()       # complete, usually inconsistent
    for _ in range(max_steps):
        conflicted = [v for v in csp.variables if csp.conflicts(v, current[v], current) > 0]
        if not conflicted:
            return current                   # a solution
        var = rng.choice(conflicted)         # a random conflicted variable
        costs = {val: csp.conflicts(var, val, current) for val in csp.domains[var]}
        best = min(costs.values())
        current[var] = rng.choice([v for v, c in costs.items() if c == best])
    return None                              # failure: says nothing about feasibility
```
*Min-conflicts following the AIMA pseudocode. The csp object supplies the variables, domains, a starting assignment and conflicts(var, value, assignment): constraints violated if var took that value.*

**Animation: Min-conflicts repairing 8 queens in 4 steps**
1. One queen per row; cell r of the top row is the column of row r's queen (a random start). Seven queens are attacked. Row 6 is picked at random; its costs per column are shown, and column 5 has 0.
2. Row 6 moves to column 5. Row 1 is picked next; column 1 attacks no queen, so it goes there. Each step takes the value with the fewest conflicts, breaking ties at random.
3. After that move only four queens are attacked. Row 3 is picked; column 4 costs 0.
4. Two attacked queens remain, rows 4 and 7, attacking each other. Row 4 is picked and column 0 costs 0.
5. Columns 3, 1, 6, 4, 0, 7, 5, 2: no queen is attacked, a solution after 4 repairs. Counts come from our script; we showed seed 26, the first seed that solves in exactly 4 repairs.

Min-conflicts is famous for large n-queens. We measured it with greedy starts: 1,000 queens took 54.9 repair steps on average over 20 runs, and 10,000 queens took 42.6 over 5 runs. From random starts, 1,000 queens took about 706 steps.

Small boards are not easier. On 8 queens, 75 of 1,000 random-start runs were still conflicted after 100,000 steps. They were stuck: every move for every conflicted queen made things no better. A **local minimum** is a state where no neighboring state is strictly better; a **plateau** is a region of neighbors with equal cost, crossed only by sideways moves.

The usual fixes add randomness. **Restarts** begin again from a new random assignment. **Noise** sometimes makes a move that is not the best, even an uphill one, so the search can leave a minimum.

For SAT, Selman, Kautz and Cohen (AAAI 1994) compared escape strategies for GSAT, a local search that flips the variable giving the largest drop in unsatisfied clauses. Mixing in a **random walk** worked best: with probability $p$ flip a variable from some unsatisfied clause, otherwise make the greedy move. In all their experiments the best $p$ was between 0.5 and 0.6. The same paper introduces **WSAT** (WalkSAT): pick a random unsatisfied clause first, then a variable in it, at random or by a greedy rule.

```
import random

def walksat(cnf, n, p, max_flips, rng=random):
    a = {v: rng.random() < 0.5 for v in range(1, n + 1)}       # random start
    sat = lambda c: any(a[abs(l)] == (l > 0) for l in c)
    def unsat_after_flip(v):
        a[v] = not a[v]
        k = sum(not sat(c) for c in cnf)
        a[v] = not a[v]
        return k
    for flip in range(max_flips):
        unsat = [c for c in cnf if not sat(c)]
        if not unsat:
            return a                                            # model found
        clause = rng.choice(unsat)                             # 1. a random broken clause
        if rng.random() < p:
            v = abs(rng.choice(clause))                         # 2a. random walk move
        else:
            v = min((abs(l) for l in clause), key=unsat_after_flip)  # 2b. greedy move
        a[v] = not a[v]
    return None                                                 # gave up: no verdict
```
*WalkSAT as two random choices: a broken clause, then a variable in it. Our version uses 'fewest unsatisfied clauses after the flip' as the greedy rule, the plainest reading of the paper's greedy heuristic. Our measured runs used the same rules with incrementally updated clause counts.*

Where do hard random formulas live? Mitchell, Selman and Levesque (AAAI 1992) generated random 3-SAT: each of $L$ clauses picks 3 of $N$ variables and negates each with probability 0.5. Formulas with few clauses are almost always satisfiable and easy; formulas with many are almost always unsatisfiable and also easy. The hardest lie where about 50% are satisfiable, at about 4.3 clauses per variable for 50 and 140 variables (4.55 for 20), and they conjectured that the ratio approaches about 4.25 for very many variables. We repeated the experiment with our DPLL from lesson 6.

**Animation: Random 3-SAT with 50 variables: the hard region**
1. Percent of 200 random formulas per clauses-to-variables ratio that are satisfiable, decided by our DPLL. Few clauses: almost all satisfiable. Many: none. The switch happens between 4.0 (88%) and 5.0 (5%).
2. Median DPLL nodes for the same formulas: 24 at ratio 3.0, a peak of 508 at 4.5, then down to 79 at 8.0. The hardest formulas sit where about half are satisfiable, as Mitchell, Selman and Levesque found.

Then we ran WalkSAT at ratio 4.26 with 200 variables and 852 clauses, on the first satisfiable and the first unsatisfiable formula our generator produced with seed 11. Our CDCL solver from lesson 6 decided two instances: one satisfiable (1,342 conflicts) and one unsatisfiable (19,375 conflicts, about 6 s).

- On the satisfiable one, WalkSAT with $p = 0.5$ found a model in 20 of 20 seeded runs, median 61,264 flips.
- Pure greedy ($p = 0$) found none in 20 runs of 200,000 flips: stuck in minima.
- On the unsatisfiable one, WalkSAT ran 200,000 flips and returned nothing, the same answer it gives for a satisfiable formula it has not cracked yet.

> **key:** Backtracking, CDCL and CP search are **complete**: given time, they find a solution or prove none exists. Local search is **incomplete**: it can find solutions, often fast, but can never prove INFEASIBLE or optimal. That is why CP-SAT runs local search only as some of the parallel workers in its portfolio (lesson 11). The Primer's published log lists them, such as rnd_var_lns (large neighborhood search) and violation_ls, under '9 incomplete subsolvers'.

> **warn:** Do not read a local-search timeout as evidence of infeasibility. A run that found nothing may just need more flips, a different noise level, or a restart. Only a complete method, or a propagator that fails at the root, proves a model has no solution.

**Quiz:** A local-search solver runs for 10 seconds on your scheduling model and returns no solution. What do you know?
A. The model is infeasible, since the search visited many assignments
B. The model is feasible but needs more time
C. Nothing about feasibility; a complete solver is needed to settle it
D. The model is infeasible unless the noise parameter was above 0.5

*Answer:* C. Nothing about feasibility; a complete solver is needed to settle it. Local search never proves infeasibility. In our run WalkSAT returned nothing on an unsatisfiable formula and equally nothing, for 20 runs, at p = 0 on a satisfiable one. Only a complete method can prove INFEASIBLE.

**Quiz:** With p = 0, WalkSAT always takes the greedy move inside a broken clause. In our run it solved 0 of 20 attempts at ratio 4.26, while p = 0.5 solved 20 of 20. Why?
A. Greedy moves are slower to compute than random ones
B. Without random moves the search gets stuck in local minima and plateaus; noise lets it climb out
C. The formula became unsatisfiable when p was 0
D. Random moves always reduce the number of unsatisfied clauses

*Answer:* B. Without random moves the search gets stuck in local minima and plateaus; noise lets it climb out. The formula is the same in both runs and is satisfiable. Greedy steps cannot leave a state where every move is no better, so the search circles. Random walk moves may go uphill, which lets the search leave such regions; Selman, Kautz and Cohen found the best p between 0.5 and 0.6.

## Lesson 9: CP-SAT in practice: lazy clauses, models and statuses

CP solvers are good at rich constraints over integers (orderings, sums, no-overlap of intervals) and at propagation. SAT solvers are good at learning from conflicts. **Lazy clause generation** (Ohrimenko, Stuckey and Codish, 2009) combines them: every **propagator** (lesson 4) also explains its deductions as clauses, so CDCL conflict analysis and backjumping work on integer models.

Google OR-Tools **CP-SAT** is built this way. Integer variables are tracked as bounds, and Boolean **bound literals** such as $[x \ge v]$ are created only when something needs to refer to them (the order encoding of lesson 7; $[x \le v]$ is just $\neg[x \ge v+1]$, since for integers x is at most v exactly when x is not at least v plus 1).

In our model, the propagator for $A < B$ deduces $B \ge 3$ the moment $A \ge 2$ holds. It does not write a clause for that eagerly. Only if this deduction later takes part in a conflict does the solver ask for its reason, which becomes the clause

$\neg[A \ge 2] \lor [B \ge 3]$

That is the rule 'if A is at least 2 then B is at least 3' written as a clause, since p implies q means the same as not p or q.

That clause enters conflict analysis exactly like the $c_1 \dots c_6$ of lesson 5, and the learned result can be kept as a new clause over bound literals.

Using CP-SAT from Python takes three parts: **variables** with integer domains, **constraints**, and an optional **objective**. Then a `CpSolver` with parameters solves it and reports a status. Among the parameters is the number of workers: a worker is one search thread, and the solver can run several in parallel. Step through the model of our four jobs, with the objective to put B as early as possible. The last step shows the output of a run with OR-Tools 9.15, and the model forces it, because only one of the three solutions has B = 2.

**Animation: Solving the four-job schedule with CP-SAT**
1. One integer variable per job with domain 1 to 3. Nothing is searched yet; the model is just data.
2. Constraints are written as ordinary comparisons. Propagating A < B alone yields A at most 2 and B at least 2, the same deletions AC-3 made.
3. The objective turns satisfaction into optimization. Of the 3 solutions, B is 2 in one and 3 in the other two.
4. Parameters: a time limit (the default is unlimited) and one worker. With 0, the default, CP-SAT uses all cores.
5. This is the printed output. OPTIMAL means a solution was found and proven best: no schedule has B earlier than slot 2. This is solution 1 from lesson 1.

```
class Printer(cp_model.CpSolverSolutionCallback):
    def __init__(self):
        super().__init__()
        self.n = 0
    def on_solution_callback(self):
        self.n += 1
        print([self.value(slot[j]) for j in "ABCD"])

solver = cp_model.CpSolver()
solver.parameters.enumerate_all_solutions = True
cb = Printer()
status = solver.solve(model, cb)   # same model, without the objective
print(solver.status_name(status), cb.n, "solutions")

# Output (OR-Tools 9.15; another version may list them in another order):
# [1, 2, 3, 3]
# [1, 3, 2, 2]
# [2, 3, 1, 1]
# OPTIMAL 3 solutions
```
*Appended to the same script with the minimize line removed: enumerate every solution through a callback. It prints the three solutions of lesson 1. With C != D the model is pigeonhole-infeasible, and the status is INFEASIBLE.*

Read the status before reading values. The CP-SAT docs define five:

- `OPTIMAL`: a solution was found and proven optimal, or proven within a gap limit you set, as lesson 11 shows (also returned as soon as a solution is found for a model with no objective).
- `FEASIBLE`: a solution was found, but optimality is not proven, typically because a limit hit.
- `INFEASIBLE`: proven to have no solution.
- `MODEL_INVALID`: the model failed validation.
- `UNKNOWN`: no solution found and infeasibility not proven, usually a time limit.

> **warn:** Common mistakes. **Constraints take integer coefficients only**: a coefficient like 0.5 must be scaled (multiply the constraint by 2); only the objective may use floats. A status of `FEASIBLE` after a time limit is not a proof of optimality, and `UNKNOWN` is not a proof of infeasibility. With more than one worker, runs are not guaranteed to be repeatable; tests and demos often set `num_workers = 1`.

The wider ecosystem uses the same ideas.

- **MiniZinc** is a free, solver-independent modeling language. Its compiler translates a model into FlatZinc, a simple flat form specialized for the chosen backend, such as CP, MIP (mixed integer programming: linear constraints over integer and real variables) or SAT solvers, so one model can be tried on several engines.
- **Z3** from Microsoft Research is an SMT (satisfiability modulo theories) solver: SAT where some atoms are facts in a theory, such as x + y < 5 in integer arithmetic, so a CDCL core cooperates with reasoning for theories such as arithmetic and bit-vectors (fixed-width machine integers that wrap around on overflow). It is common in program verification and symbolic execution (running a program on symbolic inputs to find inputs that reach a chosen path).

Pick CP-SAT for scheduling, rostering and assignment with integer objectives; an SMT solver when constraints are about program values like machine integers and arrays.

When does a **MIP** solver beat CP-SAT? The CP-SAT Primer's answer: CP-SAT often wins when a model is dominated by logical constraints, and MIP solvers have a distinct advantage only when a problem has a substantial number of continuous variables and benefits from a strong linear relaxation (defined in lesson 11), even though CP-SAT also runs a dual simplex propagator (also lesson 11).

So far every model here has had four variables. Lesson 10 builds a realistic schedule with intervals, optional tasks and soft rules, and lesson 11 shows how optimization is proven, read from a solver log, sped up and debugged.

> **key:** A solver turns a declarative model into search plus propagation plus learning. Your job is the model: tight domains, global constraints instead of many small ones, integer scaling, and a time limit with a status check.

**Quiz:** A CP-SAT run with max_time_in_seconds = 60 returns FEASIBLE with objective 140. What do you know?
A. 140 is the optimal objective, because the solver stopped
B. There is a valid solution with objective 140, but a better one may exist
C. The model is infeasible but a partial solution was returned
D. The solver crashed and the values are undefined

*Answer:* B. There is a valid solution with objective 140, but a better one may exist. FEASIBLE means a solution satisfying every constraint was found, but the search ended (here by the time limit) before proving no better one exists. Check the reported best bound (lesson 11) to see how far from optimal you might be, or raise the limit.

**Quiz:** A constraint says 0.3 x + 0.5 y <= 4 with x, y integers. How should it go into CP-SAT?
A. Pass it as written; CP-SAT converts floats internally to exact rationals
B. Round each coefficient to the nearest integer: 0 x + 1 y <= 4
C. Multiply through by 10: 3 x + 5 y <= 40
D. Replace it with x + y <= 4, which is equivalent

*Answer:* C. Multiply through by 10: 3 x + 5 y <= 40. The docs state CP-SAT works over the integers, so non-integer coefficients must be scaled by a large enough integer. Multiplying both sides by 10 keeps exactly the same feasible set. Rounding changes the constraint, and option D drops the weights entirely.

**Quiz:** You run the same CP-SAT model twice on an 8-core laptop with default parameters and get two different optimal schedules with the same objective. What is the most likely reason?
A. A bug: optimal solutions must be unique
B. The second run hit a time limit
C. Presolve removed constraints differently on the second run, making one schedule invalid
D. The default uses all cores, and parallel workers race, so which optimum is reported can vary between runs

*Answer:* D. The default uses all cores, and parallel workers race, so which optimum is reported can vary between runs. Several schedules can share the optimal objective. With num_workers at its default of 0, CP-SAT uses all cores, and whichever worker finds a solution first in a given run can differ. Both answers are correct; set num_workers = 1 (and a fixed seed) when you need repeatable output.

## Lesson 10: Modeling a real schedule: intervals, optional tasks and soft rules

Lesson 1 promised that adding a rule means adding one constraint. Time to test that on something realistic. Three candidates, C1, C2 and C3, each need three one-hour interviews on one day: coding, system design and behavioral, with behavioral last.

- Four interviewers. Kim does coding or design, 9:00 to 13:00. Lee does coding, all day. Ravi does design or behavioral, from 11:00. Sam does behavioral, 9:00 to 12:00.
- Two interview rooms, so at most two interviews run at once.
- Wishes, not rules: candidates should not sit idle between interviews, and mornings are preferred.

Three modeling tools carry this. An **interval variable** (lesson 3) bundles start, size and end. An **optional interval** adds a **presence literal**, a Boolean that says whether the interval exists at all; NoOverlap and Cumulative only constrain intervals that are present, as the CP-SAT Primer describes. An **enforcement literal** attached with `only_enforce_if(b)` makes a constraint apply only when `b` is true.

"Which interviewer takes this interview" becomes one optional interval per qualified person, all sharing the interview's start, with **exactly one** presence literal true. Each person's availability is a pair of bounds enforced only if that person is chosen. This is the alternative-resources pattern the Primer recommends for multiple resources or optional tasks.

```
# Part 1 of the interview model (OR-Tools 9.15).
from ortools.sat.python import cp_model

cands, kinds = ["C1", "C2", "C3"], ["coding", "design", "behav"]
skills = {"Kim": {"coding", "design"}, "Lee": {"coding"},
          "Ravi": {"design", "behav"}, "Sam": {"behav"}}
avail = {"Kim": (9, 13), "Lee": (9, 17), "Ravi": (11, 17), "Sam": (9, 12)}

model = cp_model.CpModel()
start, iv, alts = {}, {}, {}
for c in cands:
    for k in kinds:
        s = model.new_int_var(9, 16, f"start_{c}_{k}")      # hour the interview starts
        start[c, k] = s
        iv[c, k] = model.new_fixed_size_interval_var(start=s, size=1, name=f"iv_{c}_{k}")
        alts[c, k] = []
        for p in skills:
            if k in skills[p]:                               # one option per qualified person
                lit = model.new_bool_var(f"{p}_does_{c}_{k}")
                opt = model.new_optional_fixed_size_interval_var(
                    start=s, size=1, is_present=lit, name=f"opt_{p}_{c}_{k}")
                lo, hi = avail[p]
                model.add(s >= lo).only_enforce_if(lit)      # availability applies
                model.add(s + 1 <= hi).only_enforce_if(lit)  # only if p is chosen
                alts[c, k].append((p, lit, opt))
        model.add_exactly_one(lit for _, lit, _ in alts[c, k])
```
*Part 1: variables, one optional interval per qualified interviewer, availability as enforced bounds, and exactly one interviewer per interview. API names as in the OR-Tools docs and the CP-SAT Primer.*

The hard rules are now one line each. Per interviewer, `add_no_overlap` over their optional intervals; per candidate, `add_no_overlap` over their three interviews plus two precedences for "behavioral last". The two rooms are a `Cumulative` with demand 1 per interview and capacity 2, so no room variable is needed at all.

**Soft constraints** become penalty terms in the objective. A candidate's idle hours are (end of last interview) minus (start of first) minus 3, built with `add_min_equality` and `add_max_equality`, the same tool the OR-Tools job-shop example uses for the makespan. A morning preference becomes an afternoon Boolean per interview, forced true when the start is 12 or later.

```
for p in skills:                         # an interviewer does one interview at a time
    model.add_no_overlap([opt for a in alts.values() for q, _, opt in a if q == p])
for c in cands:
    model.add_no_overlap([iv[c, k] for k in kinds])      # one interview at a time
    for k in ("coding", "design"):
        model.add(start[c, "behav"] >= start[c, k] + 1)  # behavioral comes last
model.add_cumulative(list(iv.values()), [1] * len(iv), 2)  # two rooms

gaps, pm = [], []
for c in cands:                          # soft: idle hours inside a candidate's day
    first = model.new_int_var(9, 16, f"first_{c}")
    last = model.new_int_var(10, 17, f"last_{c}")
    model.add_min_equality(first, [start[c, k] for k in kinds])
    model.add_max_equality(last, [start[c, k] + 1 for k in kinds])
    gaps.append(last - first - 3)
for key, s in start.items():             # soft: prefer mornings
    b = model.new_bool_var(f"pm_{key}")
    model.add(s >= 12).only_enforce_if(b)
    model.add(s <= 11).only_enforce_if(~b)
    pm.append(b)
model.minimize(10 * sum(gaps) + sum(pm))

solver = cp_model.CpSolver()
solver.parameters.max_time_in_seconds = 10.0
status = solver.solve(model)
print(solver.status_name(status), solver.objective_value)
# Output: OPTIMAL 3.0
```
*Part 2: hard rules, soft penalties and a weighted objective. Weight 10 says one idle hour is worse than up to 9 afternoon interviews, which covers every possible afternoon count here.*

**Animation: One optimal interview day (objective 3)**
1. Each candidate's three interviews run back to back with behavioral last, so the gap penalty is 0. C3 starts at 12:00, because by then both rooms have been busy for three hours.
2. The same day per interviewer. The chosen presence literal of each interview puts its optional interval on one person's lane; nobody is double-booked and everyone works inside their hours (Ravi from 11, Sam until 12).
3. Three interviews start at 12:00 or later (C3's), the morning penalty of 3. That is the minimum: 2 rooms times 3 morning hours fit only 6 of the 9 interviews. Found by our exhaustive search; CP-SAT may print another optimum.

CP-SAT reports OPTIMAL 3.0, and an exhaustive search in plain Python confirms it. Exactly 1,062,384 schedules (a start hour and an interviewer for each interview) satisfy all the hard rules, which is why you need an objective. The best weighted objective is 3: zero idle hours and three afternoon interviews, and three is forced, because two rooms over the three morning hours hold only six interviews.

A weighted sum mixes goals with exchange rates you have to choose. **Lexicographic optimization** avoids the choice: optimize the most important goal, add a constraint that fixes it at its optimum, then optimize the next goal. The Primer shows this pattern; on this model it gives the same day, 0 idle hours and then 3 afternoon interviews.

```
# Lexicographic: gaps first, then mornings (pattern from the CP-SAT Primer).
model.minimize(sum(gaps))
solver.solve(model)
model.add(sum(gaps) == round(solver.objective_value))   # freeze the primary optimum
model.minimize(sum(pm))
solver.solve(model)

# Output: step 1 OPTIMAL, min gaps = 0;  step 2 OPTIMAL, min afternoon interviews = 3
# (the same optimum as an exhaustive search over all 1,062,384 hard-feasible schedules)
```

> **tip:** Habits from integer programming that CP-SAT does not need. Conditional rules use `only_enforce_if`, which the Primer calls typically more efficient than the Big-M method and free of choosing an M. Scaled integers replace floats (lesson 9). Keep domains tight but correct: the Primer warns that a wrong assumption about admissible values creates subtle bugs.

> **warn:** Intervals are not always the best tool. The Primer advises that a problem with a fixed number of discrete slots can often be modeled more efficiently with Booleans, one per (task, slot), like the encoding in lesson 7. With one-hour slots, this model could be written either way; intervals pay off once durations vary or time is fine-grained.

**Quiz:** Lee may do at most 4 interviews in the day. Which constraint expresses that?
A. add_no_overlap over Lee's optional intervals
B. add_cumulative over Lee's optional intervals with capacity 4
C. A linear constraint: the sum of Lee's presence literals is at most 4
D. only_enforce_if on each interview, with Lee's availability as the literal

*Answer:* C. A linear constraint: the sum of Lee's presence literals is at most 4. Each presence literal is 1 exactly when Lee takes that interview, so their sum counts Lee's interviews: model.add(sum(lits) <= 4). NoOverlap limits Lee to one interview at a time, and Cumulative with capacity 4 would allow four at the same moment; neither limits the daily total.

**Quiz:** Ravi is chosen for none of the design interviews, so all of Ravi's design presence literals are false. What do those optional intervals do inside Ravi's NoOverlap?
A. Nothing: absent intervals are ignored by NoOverlap and Cumulative
B. They still block Ravi's calendar at their start times
C. They make the model infeasible, because every interval must be scheduled
D. They are moved to the end of the day

*Answer:* A. Nothing: absent intervals are ignored by NoOverlap and Cumulative. An optional interval with a false presence literal does not exist for scheduling purposes; the no-overlap constraints apply only to present intervals. That is what makes one optional interval per alternative a clean way to model choosing a resource.

## Lesson 11: Optimization and debugging: bounds, gaps, symmetry, infeasible models

How does a solver prove that B = 2 is the best it can do in lesson 1's model? The simplest scheme is to **tighten and re-solve**: find any solution, then add the constraint "objective better than that" and solve again, until the model becomes infeasible.

Say the first solution found is A=1, B=3, C=2, D=2. Add $B \leq 2$: the solver finds A=1, B=2, C=3, D=3. Add $B \leq 1$: now A < B leaves no value for A, so INFEASIBLE, and the last solution is proven optimal. CP-SAT does this inside one search: each better solution tightens an objective cutoff shared by all its workers, as the figure below shows.

How does CP-SAT tell `OPTIMAL` from `FEASIBLE`? It tracks two numbers: the best solution found so far, and a **bound**, a value no solution can beat. Before searching, a **presolve** step simplifies the model, for example by fixing variables and removing redundant constraints. With several workers it then runs a **portfolio**: differently configured searches on the same model that share what they find. Some workers improve the best solution, for example by **large neighborhood search (LNS)**, which keeps most of the best solution fixed and re-solves a small part. Others supply the bound from a **linear relaxation**: drop the rule that variables are integers, and a model with linear constraints becomes a linear program (LP), which the simplex algorithm solves efficiently. The relaxation allows every integer solution and more, so its minimum is at least as low as the best integer schedule: a lower bound. **Dual simplex** is the simplex variant that re-solves quickly after a bound changes. When the best solution meets the bound, nothing better can exist.

Here is that relaxation on the toy. Minimizing B subject to A < B means, over the integers, $A + 1 \leq B$ with A and B between 1 and 3. Drop integrality and keep only the linear constraints: the $\neq$ rules are not linear inequalities, so a plain relaxation simply leaves them out. The smallest B with $A \geq 1$ and $B \geq A + 1$ is $B = 2$, at $A = 1$. The best solution also has B = 2, so the bound meets it and the status is OPTIMAL.

The bound is only a bound. Add $C \neq D$ and the model is infeasible, yet this relaxation still reports 2: it never saw the inequalities that cause the conflict.

**Animation: A portfolio of workers sharing what they learn**
1. Simplified: with several workers, CP-SAT mainly runs differently configured copies of the same core on the whole problem, plus helpers, rather than splitting one search tree.
2. A large neighborhood search (LNS) worker fixes most of the best solution and re-solves a small part. A better solution tightens the objective cutoff for every worker, but LNS alone never proves optimality.
3. Workers that maintain a linear relaxation (solved with dual simplex) contribute a bound on the best possible objective. When that bound meets the best solution, the status becomes OPTIMAL.

Real runs are read from the solver log, switched on with `log_search_progress = True`. The CP-SAT Primer prints a complete log of a maximization run: CP-SAT v9.10, 16 workers, a 30 s limit and `relative_gap_limit: 0.01`. Each event line gives the time, `best:` (the best solution so far) and `next:[lo,hi]`, the range where a better solution would have to lie. `#n` lines are new solutions with the worker that found them; `#Bound` lines are a tighter bound.

```
Starting CP-SAT solver v9.10.4067
Parameters: max_time_in_seconds: 30 log_search_progress: true relative_gap_limit: 0.01
Setting number of workers to 16
...
#1 0.06s best:-0 next:[1,7125] fj_short_default(...)
#2 0.07s best:1050 next:[1051,7125] fj_long_default(...)
#Bound 0.09s best:1051 next:[1052,1650] default_lp
#Bound 0.13s best:1063 next:[1064,1579] lb_tree_search
...
#Bound 8.73s best:1449 next:[1450,1528] lb_tree_search (...)
#132 16.69s best:1450 next:[1451,1523] rnd_var_lns (...)
#Bound 29.35s best:1450 next:[1451,1515] objective_lb_search

CpSolverResponse summary:
status: FEASIBLE
objective: 1450
best_bound: 1515
```
*Excerpt of the published log in the CP-SAT Primer: only selected lines are shown, and many event lines between them are left out (for example #3 to #14). The log is quoted to show the format.*

The gap is defined in CP-SAT's parameter file: with best objective $O$ and bound $B$, the absolute gap is $|O - B|$ and the relative gap is $|O - B| / \max(1, |O|)$. The search stops with status OPTIMAL once a gap limit is reached, even if the bound is not met; `relative_gap_limit` defaults to 0 and `absolute_gap_limit` to $10^{-4}$, so for an integer objective the default means truly optimal. The file warns that the relative gap depends on the objective offset: shift the objective by a constant and the percentage changes.

**Animation: Best solution and best bound in a published CP-SAT log**
1. A maximization run from the CP-SAT Primer's log chapter. At 0.09 s the best solution is 1051 and the LP worker proves nothing above 1650 exists: relative gap (1650 - 1051) / 1051, about 57%.
2. At 0.13 s: best 1063, bound 1579, gap about 48.5%. Early on, both numbers move fast; this is where local search and quick restarts find solutions and the relaxation tightens.
3. At 8.73 s: best 1449, bound 1528, gap about 5.45%. The solution has nearly stopped improving; most progress now comes from the bound side.
4. At the 30 s limit: best 1450, bound 1515, gap 65 / 1450, about 4.48%. That is above the 1% relative_gap_limit set for this run, so the status is FEASIBLE, not OPTIMAL.

Two levers help when the gap closes slowly. A **solution hint** (`model.add_hint(x, value)`) gives a good starting assignment, a warm start; the Primer recommends checking that hints are feasible by setting `fix_variables_to_their_hinted_value = True` once. A **redundant constraint** states something already implied by the model in a form propagation can use, like the room count below.

**Symmetry** means that renaming parts of a solution gives another solution with the same cost: identical rooms, interchangeable workers, identical machines. Search then explores every variant of every partial schedule and, worst of all, must refute every variant of a dead end.

We measured it by exhaustive search on the interview model of lesson 10 with two explicit, identical rooms instead of a capacity. The fix is a **symmetry-breaking** constraint that keeps one representative per group: here, interviews at the same hour fill rooms in a fixed task order. Lesson 1's toy cannot show this: C and D are interchangeable there, but every solution already has C = D, so there is nothing to break.

**Animation: Identical rooms: what symmetry costs a search**
1. Two candidates, six interviews, full day. With rooms as a capacity of 2 there are 30,456 schedules. Naming two identical rooms multiplies this to 1,288,864: each schedule reappears with rooms swapped hour by hour.
2. Search nodes to enumerate them: 51,327, then 1,751,497 with explicit rooms, back to 51,327 with the ordering rule. Breaking symmetry removed about 97% of the nodes without losing a distinct schedule.
3. Now all three candidates: proving that their 9 interviews cannot all end by 12:00 takes 103 nodes, 717 with explicit rooms, 103 with breaking. A redundant count, 9 interviews against 2 rooms x 3 hours = 6 slots, proves it in 1 node.

```
# Explicit, identical rooms plus a symmetry-breaking rule:
# among interviews that start at the same hour, rooms are filled in a fixed
# task order, so room 1 always goes to the earliest task in that order.
keys = list(start)
room = {key: model.new_int_var(1, 2, f"room_{key}") for key in keys}
for i, b in enumerate(keys):
    earlier = []
    for a in keys[:i]:
        same = model.new_bool_var(f"same_{a}_{b}")
        model.add(start[a] == start[b]).only_enforce_if(same)
        model.add(start[a] != start[b]).only_enforce_if(~same)
        earlier.append(same)
    model.add(room[b] == 1 + sum(earlier))   # first at this hour: room 1, second: room 2
```
*The ordering rule as CP-SAT constraints, matching the rule we measured. CP-SAT also detects symmetries itself: symmetry_level defaults to 2, which breaks some in presolve and some during search.*

The other everyday problem: the solver says INFEASIBLE, and you have fifty rules. CP-SAT can point at a culprit set. Put each suspect rule behind its own Boolean with `only_enforce_if`, add those Booleans as **assumptions** (literals the solver must take as true), and after an INFEASIBLE result ask `sufficient_assumptions_for_infeasibility()`. It returns a subset of the assumptions that is already infeasible on its own, an **unsatisfiable core**, often small but not guaranteed minimal. The Primer notes that not every constraint type supports enforcement literals, but linear ones do.

```
# The CP-SAT Primer's pattern for finding an infeasible core.
model = cp_model.CpModel()
slot = {j: model.new_int_var(1, 3, j) for j in "ABCD"}
rules = {"A<B": slot["A"] < slot["B"],
         "A!=C": slot["A"] != slot["C"], "A!=D": slot["A"] != slot["D"],
         "B!=C": slot["B"] != slot["C"], "B!=D": slot["B"] != slot["D"],
         "A in slot 3": slot["A"] == 3, "D in slot 1": slot["D"] == 1}
lits = []
for name, rule in rules.items():
    b = model.new_bool_var(name)
    model.add(rule).only_enforce_if(b)      # each rule can be switched off
    lits.append(b)
model.add_assumptions(lits)                 # ...but the solver must assume all are on
solver = cp_model.CpSolver()
if solver.solve(model) == cp_model.INFEASIBLE:
    for i in solver.sufficient_assumptions_for_infeasibility():
        print(model.proto.variables[i].name)

# Output (OR-Tools 9.15):
# A<B
# A in slot 3
```
*The pattern on lesson 1's model with two new business rules. CP-SAT returns A < B and A in slot 3, the same core a deletion check finds (drop one rule at a time and keep it out if the rest stay infeasible).*

**Predict:** Now use lesson 1's pigeonhole variant instead: the five original rules plus C != D, all as assumptions. What does a minimal core contain?

*Answer:* **All six rules.** Our brute-force check confirms that removing any single one of them, including A < B, makes the model feasible again: drop A < B and A and B may share a slot; drop any inequality and that pair may share one.

So the size of a core is itself a diagnosis. A small core, like A < B with "A in slot 3", points to one bad rule or bad data. A core that spans the whole model means the problem is over-subscribed as a whole, here four jobs in three slots, and the fix is more capacity, not a corrected rule.

> **key:** Optimization is two searches meeting in the middle: better solutions from above, tighter bounds from below, and the gap between them is the honest progress report. When a model misbehaves, read the log, break symmetries the solver cannot see, add redundant counts, and use assumptions to let the solver name the rules that conflict.

**Quiz:** A minimization run hits its time limit with status FEASIBLE, objective 40 and best bound 38. What is the relative gap, and does it meet a 10% target?
A. 2%, so it meets the target
B. 5%, so it meets the target
C. 5.3%, so it meets the target only if the bound is used as the denominator
D. 95%, so it misses the target

*Answer:* B. 5%, so it meets the target. The relative gap is |O - B| / max(1, |O|) = |40 - 38| / 40 = 5%. No solution better than 38 exists, so this schedule is at most 2 units worse than optimal, within a 10% target. Setting relative_gap_limit = 0.1 would have stopped the search and reported OPTIMAL, which then means within 10%, not proven best.

**Quiz:** Your model has 5 identical machines and an infeasible variant takes hours to prove. Which change is most likely to help, according to this lesson?
A. Raise num_workers so more search trees run in parallel
B. Add a solution hint from an earlier feasible run
C. Break the machine symmetry, for example by ordering how identical machines are filled, and add redundant capacity counts
D. Switch the objective from weighted to lexicographic

*Answer:* C. Break the machine symmetry, for example by ordering how identical machines are filled, and add redundant capacity counts. An infeasibility proof has to refute every symmetric variant of every dead end, so the work multiplies with the number of equivalent machine relabelings. Symmetry breaking removes those copies, and a redundant count can refute the whole model at once. A hint cannot help: an infeasible model has no feasible hint.

## Sources

- [Russell and Norvig, Artificial Intelligence: A Modern Approach (CSP chapter)](https://aima.cs.berkeley.edu/)
- [AIMA pseudocode: AC-3 and REVISE](https://github.com/aimacode/aima-pseudocode/blob/master/md/AC-3.md)
- [Mackworth (1977), Consistency in networks of relations](https://doi.org/10.1016/0004-3702(77)90007-8)
- [Marques-Silva and Sakallah (1999), GRASP: A Search Algorithm for Propositional Satisfiability](https://cs357.stanford.edu/SS99.pdf)
- [Moskewicz et al. (2001), Chaff: Engineering an Efficient SAT Solver](https://www.princeton.edu/~chaff/publication/DAC2001v56.pdf)
- [Een and Sorensson (2003), An Extensible SAT-solver (MiniSat)](http://minisat.se/downloads/MiniSat.pdf)
- [Ohrimenko, Stuckey and Codish (2009), Propagation via lazy clause generation](https://doi.org/10.1007/s10601-008-9064-x)
- [Google OR-Tools: CP-SAT solver guide](https://developers.google.com/optimization/cp/cp_solver)
- [OR-Tools sat_parameters.proto (parameter defaults)](https://github.com/google/or-tools/blob/stable/ortools/sat/sat_parameters.proto)
- [Krupke, The CP-SAT Primer: the search core](https://d-krupke.github.io/cpsat-primer/search_core.html)
- [MiniZinc documentation: introduction](https://docs.minizinc.dev/en/stable/intro.html)
- [de Moura and Bjorner (2008), Z3: An Efficient SMT Solver](https://doi.org/10.1007/978-3-540-78800-3_24)
- [Regin (1994), A filtering algorithm for constraints of difference in CSPs](https://cdn.aaai.org/AAAI/1994/AAAI94-055.pdf)
- [SAT Competition 2025: solver output format and UNSAT proofs](https://satcompetition.github.io/2025/output.html)
- [Buss, Propositional Proof Complexity: An Introduction (Haken's pigeonhole lower bound)](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/marktoberdorf97/paper.pdf)
- [PySAT documentation: SAT solvers API](https://pysathq.github.io/docs/html/api/solvers.html)
- [Sinz (2005), Towards an Optimal CNF Encoding of Boolean Cardinality Constraints](https://www.carstensinz.de/papers/CP-2005.pdf)
- [AIMA pseudocode: MIN-CONFLICTS](https://github.com/aimacode/aima-pseudocode/blob/master/md/Min-Conflicts.md)
- [Selman, Kautz and Cohen (1994), Noise Strategies for Improving Local Search](https://cdn.aaai.org/AAAI/1994/AAAI94-051.pdf)
- [Mitchell, Selman and Levesque (1992), Hard and Easy Distributions of SAT Problems](https://cdn.aaai.org/AAAI/1992/AAAI92-071.pdf)
- [Google OR-Tools: the job shop problem](https://developers.google.com/optimization/scheduling/job_shop)
- [Google OR-Tools: employee scheduling](https://developers.google.com/optimization/scheduling/employee_scheduling)
- [Krupke, The CP-SAT Primer (full text: modeling, intervals, parameters, assumptions, coding patterns)](https://d-krupke.github.io/cpsat-primer/print.html)
- [Krupke, The CP-SAT Primer: understanding the log](https://d-krupke.github.io/cpsat-primer/understanding_the_log.html)
