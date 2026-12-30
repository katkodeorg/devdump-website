# Memory reclamation: epochs, hazard pointers, RCU

When can a node removed from a lock-free structure be freed? Hazard pointers, epochs and RCU from first principles to real APIs, kernel internals, a hands-on reclaimer and the newer robust schemes.

Concurrency and memory · Advanced · 10 lessons · about 145 minutes · https://devdump.katkode.com/courses/memory-reclamation

Why it matters: Safe reclamation is the general fix for ABA and use-after-free.

Prerequisites: [The ABA problem and tagged pointers](https://devdump.katkode.com/courses/aba-problem.md)

## What you will learn

- Explain why freeing a node right after unlinking it is a use-after-free, even with tagged pointers
- Trace the hazard pointer publish, fence, validate loop and a Scan, and compute the N x R garbage bound
- Protect two nodes at once in a queue dequeue and a list traversal, and write them with the C++26 hazard_pointer API
- Apply the epoch rules, build a minimal epoch reclaimer and explain why pin needs a StoreLoad fence
- Use RCU lists, call_rcu, kfree_rcu and rcu_barrier correctly and explain which readers a grace period waits for
- Explain how Tree RCU, preemptible RCU, SRCU, expedited grace periods and liburcu flavors detect grace periods
- Choose between RCU, EBR and hazard pointers from read pattern, preemption and memory limits, and measure the backlog
- Explain how hazard eras, interval-based reclamation and DEBRA+ bound garbage when a thread stalls

## Lesson 1: Why freeing a removed node is the hard part

Recall the Treiber stack from the ABA course: `pop` loads `top`, reads `top->next`, then uses compare-and-swap (CAS) to swing `top` to that next node. Getting a node *out* of the structure is solved. This course is about the step after that: when may the thread that popped node A call `free(A)`?

The trouble is that other threads may have loaded the address of A a moment earlier and are about to read it. They hold a **private reference**: the address sits in a register or local variable, invisible to everyone else.

**Animation: Freeing a popped node while another thread still reads it**
1. T1 starts a pop and loads top. It now holds the address of node A in a local variable, but has not read A yet.
2. T2 pops A first. Its CAS succeeds, so A is unlinked: no shared pointer leads to A any more. T2 believes it owns A and frees it.
3. T1 resumes and reads the next field of A. A is freed memory: this is a use-after-free. The page may even have been returned to the OS, so the read can crash.
4. Worse, the allocator can hand A's memory to a new push. Now T1's CAS compares against the same address A and can succeed with a stale next pointer: the ABA problem from the previous course.

Three words will be used precisely from now on:

- **Remove** (or unlink): make the node unreachable from shared memory. New operations can no longer find it.
- **Retire**: hand the removed node to a reclamation scheme, saying "free this when it is safe".
- **Reclaim**: actually free or reuse the memory.

The whole subject is the gap between retire and reclaim. A removed node is *safe to reclaim* only once no thread can still hold a private reference obtained before the removal. Threads that start later cannot find the node, so they never matter.

**Predict:** Tagged pointers (a version counter next to the pointer) fixed ABA in the previous course, which also warned that a tag protects the CAS, not the read before it. Do they make `free(A)` right after the pop safe?

*Answer:* No. The tag makes T1's final CAS fail, which fixes ABA. But T1 still *reads* `A->next` before that CAS, and that read touches freed memory. If the allocator unmapped the page, the read faults; if it reused the block, T1 computes with garbage. Tagged pointers are only safe when nodes are never returned to the general allocator (for example a type-stable free list). Reclamation needs a separate mechanism.

The obvious fixes all fail:

- **Never free.** No crash, but memory grows without bound in a long-running server.
- **Free immediately.** The bug above.
- **Reference count each node.** Every traversed node's counter must be incremented and decremented, even by read-only operations, so readers write to shared cache lines. Valois's lock-free version has a further catch: a thread may still increment the counter of a node that another thread has just released, so that memory must stay a node of the same type forever (type-stable, as in the ABA course) and can never go back to the OS. In Michael's hash-table test (load factor 5, meaning 5 items per bucket on average, on four processors) hazard pointers delivered 573 percent of the reference-counting throughput.

So practical schemes avoid per-node counts and answer one question cheaply: *has every thread that might hold a reference to this retired node moved on?*

Why must that memory stay a node forever? A three-step trace with node X, whose count is 1 because the list points to it:

1. T1 loads the pointer to X from the list. It has not incremented X's count yet: loading a pointer and bumping a counter in another word are two separate atomic steps.
2. T2 unlinks X and decrements its count to 0, so X looks unused and goes back to the allocator.
3. T1 now increments X's count, a write into freed memory.

If freed nodes are only ever reused as nodes of the same type, step 3 at least lands on a real counter field instead of unrelated data. That is why Michael concludes these timing windows force nodes to keep their type and counter field forever, so their memory can never go back to the operating system.

There are two families of answers, and the rest of the course covers both:

1. **Track pointers.** Each reader publicly announces the exact few nodes it is using. A retired node is freed when no announcement matches it. This is **hazard pointers** (Michael, 2002 and 2004).
2. **Track time.** Readers announce only *that* they are inside an operation. A retired node is freed after every operation that was running at retire time has ended, a span called a **grace period**. This covers **epoch-based reclamation** (Fraser, 2004) and **RCU** in the Linux kernel.

> **warn:** As the ABA course noted, a garbage collector does not make ABA impossible in every case. Michael points out that if a program moves the same live node back and forth between two lists, ABA can still occur even with perfect GC. What a GC (and the schemes in this course) guarantees is narrower: a node's address is not reused while someone can still reach it.

> **key:** Removing a node and freeing it are different events. Every scheme in this course defers the free until no thread can still hold a reference taken before the removal.

**Quiz:** T2 pops node A from a lock-free stack and calls `free(A)` immediately. T1 had loaded `top == A` just before. Which statement is correct?
A. It is safe because T1's CAS will fail when it sees that top changed
B. It is safe if the stack uses tagged pointers
C. It is unsafe because T1 will dereference A to read its next field, even if its later CAS would fail
D. It is unsafe only on weakly ordered CPUs such as ARM

*Answer:* C. It is unsafe because T1 will dereference A to read its next field, even if its later CAS would fail. The CAS comes last. Before it, T1 reads `A->next`, which touches freed memory. A failing CAS or a tag check cannot undo a read that already happened. This is independent of the CPU memory model: it is a use-after-free in program order.

**Quiz:** Which threads can possibly hold a reference to a node that was unlinked at time t?
A. Any thread that will run in the future
B. Only the thread that unlinked it
C. Only threads whose current operation started before t and is still running
D. No thread, because unlinking is atomic

*Answer:* C. Only threads whose current operation started before t and is still running. After the unlink, the node is unreachable from shared memory, so an operation starting later cannot find it. Only operations already in progress at time t may have loaded its address. Every scheme here is a way to detect when those operations have finished, or that they do not point at this node.

## Lesson 2: Hazard pointers: announce exactly what you are reading

Maged Michael's **hazard pointers** (IEEE Transactions on Parallel and Distributed Systems, 2004) give each thread a few shared, single-writer pointer slots. A **hazard pointer** holds the address of a node its owner is about to dereference. Only the owner writes its slots; every thread may read them.

The rule, as the C++26 proposal states it: a retired object can be reclaimed only after it is determined that no hazard pointer has been pointing to it *continuously from a time before its retirement*. With $N$ threads and $K$ hazard pointers each there are $H = NK$ slots in total. A stack needs $K=1$; queues and linked lists need $K=2$. The count is how many nodes one operation must dereference at the same moment: a stack pop reads only the node at `top`, while a queue dequeue reads the head node and then the node after it, so both must be protected together. Lesson 3 works through the queue and a linked list.

Setting a hazard pointer is not enough on its own. Between loading `top` and publishing it, another thread may already have unlinked, retired and scanned past the node. So the reader **publishes, then validates**: after writing the slot it re-reads the source pointer. If the source still points to the node, the node was still in the structure *after* the hazard pointer became visible, so any later scan will see the slot. If not, it retries.

The publish must become visible before the re-read. That is a store followed by a load, an ordering that even x86 may reorder: the store can wait in the core's store buffer, unseen by other cores, while the later load already runs. So a full fence goes between them, which drains the store buffer before the load. Thomas Hart, Paul McKenney and Angela Demke Brown, whose 2006 comparison of these schemes is the subject of lesson 9 (Hart et al. from now on), point out the cost: one fence per visited node.

**Animation: Treiber stack pop with one hazard pointer**
1. Thread T0 loads top and gets node A. The address is only private so far: nothing stops another thread from freeing A.
2. T0 publishes A in its hazard pointer slot, then fences so the slot is globally visible before the next load.
3. Meanwhile T1 popped A and retired it. T0's reload sees top == B, so validation fails. T0 never touched A, and it retries.
4. Second attempt: T0 loads B, publishes B, fences, and validation succeeds. From here on B cannot be reclaimed, so reading the next field of B is safe.
5. The CAS swings top from B to C. T0 copies the data out, clears its slot and calls retire(B) instead of free(B). B will be freed by a later scan once no slot holds it.

Retiring is cheap. Each thread keeps a private **retired list**. When its length reaches a threshold $R$, the thread runs **Scan**:

1. Read every hazard pointer slot and collect the non-null values into a private set (Michael recommends a sorted array searched by binary search, or a hash table).
2. For each node in the retired list: if its address is not in the set, free it; otherwise keep it for the next scan.

Scan uses only ordinary reads of the slots, so it is **wait-free**: it finishes in a bounded number of its own steps no matter what other threads do, with no retry loop that another thread could make it repeat.

**Animation: One Scan by T0: 3 threads, K = 2, R = 8**
1. T0 has retired 8 nodes, reaching R = 8, so it scans. There are H = 3 x 2 = 6 hazard slots; T1 is protecting n3 and n7, T2 is protecting n5.
2. Stage 1: copy the non-null slots into a private set {n3, n5, n7}. The slots are read once; threads may change them during the scan without breaking safety.
3. Stage 2: look up each retired node. n3, n5 and n7 are in the set, so they stay in the list. The other 5 nodes have no hazard pointer and are freed.
4. After the scan T0's list holds 3 nodes. Since at most H = 6 slots can match, every scan of R = 8 nodes frees at least R minus H = 2, and here it freed 5.

Michael's analysis gives the two numbers that make the scheme practical:

- **Amortized constant cost.** Big Omega, written $\Omega(H)$, means an amount that grows at least in proportion to $H$. So $R = H + \Omega(H)$ says the threshold exceeds the number of slots by a fixed fraction of $H$, for example $R = 2H$. Each scan then does $O(R)$ expected work (expected because the set lookups are hash table lookups) and frees at least $R - H$ nodes, because at most $H$ slots can protect anything. With $R = 2H$ that is at least $H = R/2$ freed nodes, which is $\Omega(R)$. Dividing $O(R)$ work by $\Omega(R)$ freed nodes, each retired node costs $O(1)$ amortized.
- **Bounded garbage.** Each thread holds at most $R$ retired nodes, so at most $NR$ retired nodes are ever waiting, *even if some threads are delayed or have crashed*. With $N=4$, $K=2$, $H=8$ and $R=16$ that is 64 nodes.

$$
\text{work per freed node} \le \frac{H + R}{R - H}, \qquad \text{garbage} \le N R
$$
*Simplified cost model: a scan reads H slots and looks up R nodes, H plus R units of work, and frees at least R minus H of them. Dividing the work by the nodes freed gives at most H plus R over R minus H per freed node; with H equals 8 and R equals 16 that is 24 over 8, or 3.*

**Animation: Choosing the scan threshold R**
1. With H = 8 and R = 9, a scan may free only 1 node, so the worst case is 17 units of work per freed node. R barely above H wastes scans.
2. At R = 2H = 16 the bound drops to 3, and R = 32 gives about 1.67. Beyond 2H the gains are small, while the garbage bound N x R keeps growing linearly.
3. More threads means more slots: at H = 16 the same curve shifts right, so R must grow with the thread count to stay amortized.

**Predict:** A reader is preempted for 10 seconds while holding a hazard pointer to node X. Other threads keep popping and retiring nodes at full speed. How much unreclaimed memory piles up?

*Answer:* Only X stays pinned. Every other retired node has no matching slot and is freed at the next scan, so the waiting garbage stays below $NR$ no matter how long the reader sleeps. This robustness to stalled threads is what sets hazard pointers apart from the grace-period schemes in later lessons.

> **tip:** The per-node fence is the main read-side cost. Folly (Meta's open-source C++ library), the reference for C++26 `std::hazard_pointer`, uses an *asymmetric* fence: on Linux the reader has only a compiler barrier, which blocks compiler reordering but emits no CPU instruction, and the scanner pays with `membarrier`, a system call that forces a full barrier on every CPU running the process. The C++26 proposal reports protection under one nanosecond with a pre-constructed hazard pointer.

> **key:** Hazard pointers: publish the address, fence, re-validate, then dereference. Retire into a private list and scan when it reaches R. Garbage is bounded by N x R even if threads stall.

**Quiz:** A developer removes the re-validation step: after `hp[me] = t; full_fence();` the code reads `t->next` directly. What can go wrong?
A. Nothing, the fence already makes the hazard pointer visible
B. Another thread may have retired and freed t before the hazard pointer was published, so reading its next field touches freed memory
C. The CAS will always fail
D. The retired list will grow without bound

*Answer:* B. Another thread may have retired and freed t before the hazard pointer was published, so reading its next field touches freed memory. Publishing only protects a node that is still in the structure at the moment the slot becomes visible. If t was unlinked and a scan ran between the load and the publish, the scan saw no slot and freed t. The re-read proves t was still reachable after the publish, so every later scan must see the slot.

**Quiz:** N = 8 threads, K = 2 hazard pointers each, R = 2H. What is the maximum number of retired-but-unfreed nodes, and the minimum freed per scan?
A. 16 and 8
B. 32 and 16
C. 128 and 8
D. 256 and 16

*Answer:* D. 256 and 16. H = N x K = 16, so R = 32. The bound is N x R = 8 x 32 = 256 waiting nodes. Each scan checks 32 nodes and at most 16 can be protected, so it frees at least R minus H = 16.

## Lesson 3: Hazard pointers beyond the stack: queues, lists and the C++26 API

A stack pop dereferences one node, the one at `top`. A queue dequeue dereferences two. Take a queue holding D, A, B, where D is a **dummy** node: in Michael and Scott's lock-free queue, `Head` always points to a dummy, the first real item is the node after it, and a dequeue reads that item's value and then swings `Head` forward so the item's node becomes the new dummy. So a dequeue touches `D` (to read `D->next`) and `A` (to read its value) at the same time.

Michael's paper gives a recipe for any algorithm: for each pointer that will be dereferenced or used as a CAS expected value (a **hazardous reference**), find where it is created and where it is last used. References whose periods overlap need separate slots. In the dequeue, `h` is hazardous from the first load of `Head` to the final CAS and `next` from reading it to reading its value. The periods overlap, so $K = 2$.

**Animation: Michael-Scott dequeue with two hazard pointers**
1. The queue holds dummy D, then A (value 10), then B (20). protect(head) loads Head, publishes D in hp0, fences and re-reads Head until it matches, exactly the stack's publish-then-validate loop.
2. Reading D's next field is safe because D is protected. The result, A, is only a private pointer so far: nothing stops another thread from freeing A yet.
3. try_protect publishes A in hp1, fences and re-reads D.next, still A. That re-read proves little, since a removed D keeps its next; what matters is the fence, which makes hp1 visible before the Head check.
4. The second validation. Head still equals D, so D was still the head after hp1 became visible. A can only leave the queue after D does, so A was still in the queue then, and every later scan will see hp1.
5. Now A's value can be read. A is not empty and Tail is not lagging, so nothing else needs help.
6. The CAS swings Head from D to A, which becomes the new dummy. The thread clears both slots and retires D, the node it removed. A stays in the queue.

Why is checking `Head` enough to protect `next`? Michael's argument uses the algorithm's own rule: a node can only be removed from the queue after its predecessor has been removed first. The predecessor `h` is covered by `hp0` the whole time, so it cannot be freed and come back. If `Head` still equals `h` after `hp1` was published, then `next` was still in the queue at a moment when `hp1` already pointed to it.

The order is the whole point: publish `hp1`, fence, *then* re-check `Head`. A check made before the publish, or skipped, proves nothing about the node the thread is about to read.

**Predict:** Thread T1 drops the second check: it publishes `hp1 = next` and reads `next->value` straight away. Meanwhile two other threads each dequeue one item, and one of them scans. Where does it go wrong?

*Answer:* T1 read `next = A` while A was still unprotected. Before T1 publishes `hp1`, T2 dequeues (Head moves D to A, D is retired but stays, since T1's `hp0` holds it) and T3 dequeues (Head moves A to B, A is retired). T3's scan sees D in a slot but finds A in none, so it frees A. T1 then publishes `hp1 = A`, too late, and reads freed memory. The re-check would have seen `Head == B` and retried.

**Animation: Skipping the second validation frees next under T1**
1. T1 protects and validates h = D, then reads next = A from D. A is held only in a local variable: hp1 is still empty.
2. T2 dequeues 10: Head moves from D to A and D is retired. D survives every scan because T1's hp0 still holds it.
3. T3 dequeues 20: Head moves from A to B and A is retired. T3's scan collects the slots {D} and frees every retired node not in it, so A is freed.
4. T1 finally publishes hp1 = A. Publishing protects only nodes still in the structure, and A is already gone.
5. Without the re-check T1 reads A's value from freed memory. With it, T1 sees Head == B instead of D, retries and never touches A. The demo below runs both versions.

```
$ clang++ -std=c++20 -O1 -g -fsanitize=address hp_demo.cpp -o hp_demo
$ ./hp_demo uaf-queue validate
T1 holds h=D, next=A (value 10)
T2 dequeued 10, T3 dequeued 20
after scan: 1 retired node(s) still waiting
T1: head changed, retry (no access to A)

$ ./hp_demo uaf-queue
==25020==ERROR: AddressSanitizer: heap-use-after-free on address 0x6020000000f0 ...
READ of size 4 at 0x6020000000f0 thread T0
    #0 0x000100ddd124 in uaf_queue(bool) hp_demo.cpp:77
0x6020000000f0 is located 0 bytes inside of 16-byte region [0x6020000000f0,0x602000000100)
freed by thread T0 here:
    #1 0x000100dde0c8 in mini::scan() mini_hp.h:34
    #2 0x000100ddce08 in uaf_queue(bool) hp_demo.cpp:72
previously allocated by thread T0 here:
    #1 0x000100ddd2f8 in Queue::enqueue(int) hp_demo.cpp:30
SUMMARY: AddressSanitizer: heap-use-after-free hp_demo.cpp:77 in uaf_queue(bool)
```
*Real output (arm64, Apple clang 21), stack frames trimmed. The schedule is played out in one thread so it is deterministic. The 1 node still waiting is D, held by T1's hp0. Line 77 reads A's value; offset 0 of the 16-byte node is that field.*

A sorted linked list is harder, because a thread walks an unbounded number of nodes. In the Harris-Michael list, deleting a node takes two steps: first set the low bit of its `next` field (a **mark** meaning logically deleted), then unlink it with a CAS on the predecessor. The mark stops anyone from linking a new node after a node that is being removed.

A traversal protects at most two nodes, the current node `cur` and its predecessor `prev`, rotating two slots hand over hand. Each step publishes `cur`, then validates that `*prev` still equals `cur` **with the mark clear**. That single comparison proves both that `cur` is still linked and that `prev`'s node has not been deleted. If it fails, the thread restarts from the head, because no node it holds is known to still be in the list. When it moves forward it swaps the two slots' roles instead of re-publishing.

**Animation: Two threads on a 4-node list, one deleting where the other stands**
1. T0 searches for 35. It stands on 20 with prev = 10: its slots hold 10 (prev) and 20 (cur), and it validated that 10.next still equals 20, unmarked. Each thread owns two slots, prev then cur; T2 stays idle.
2. T1 deletes 20. Its own search ends at the same place, so its slots hold 10 and 20 too. Step 1: CAS 20.next from 30 to 30 with the mark bit set, shown 30*. 20 is now logically deleted.
3. Step 2: T1 swings 10.next from 20 to 30 and retires 20, then drops its slots. Nothing in the list points to 20 now, but 20.next still says 30, so a thread already standing on 20 can keep walking.
4. T0 reads 20.next, finds the mark, and re-checks prev: 10.next is 30, not 20. Validation fails, so T0 restarts from the head. A removed node's next field is frozen, so checking against it would prove nothing.
5. T1, which retired 20 into its own retired list, reaches its scan threshold and scans. T0's cur slot still holds 20, so 20 stays on T1's list although it is unlinked. Only retired nodes found in no slot are freed.
6. T0's new walk moves its slots to 10, then 30. T1's next scan finds 20 in no slot and frees it. No thread ever read freed memory, at the price of one restart.

A Harris-Michael list built this way, with `try_protect(cur, *prev)` at every step, and the queue from earlier were run under AddressSanitizer with the same small library, whose `reset_protection` has no fence, as in Folly: 4 threads doing 200,000 random inserts, deletes and lookups each on 32 keys finished with 160,113 inserts, 160,096 deletes and 17 keys left (consistent), and a 2-producer, 2-consumer queue moved 400,000 items with the right sum. No reports.

Restarts are why hazard pointers fit lists and hash tables but not every structure. Hart et al. know of no upper bound on $K$ for general trees or graphs, and the interval-based reclamation paper (Wen et al., 2018) gives the typical case: a balanced search tree whose update may rotate nodes may want to reserve every node on a path of arbitrary length.

C++26 standardizes the interface from Folly, Meta's C++ library, in the header `<hazard_pointer>` (proposal P2530R3):

- `make_hazard_pointer()` returns a `hazard_pointer` that owns one slot (it may throw `bad_alloc`).
- `try_protect(ptr, src)` publishes `ptr`, loads `src` with acquire and succeeds only if the value is unchanged; `protect(src)` loops on it until it succeeds.
- `reset_protection(p)` points the slot at `p`. The standard lets only a protection begun by `try_protect` win a race with `retire` through its validating load; in Folly `reset_protection` is a release store, no fence. So never follow it with a hand-written validating load: to validate, use `try_protect`, which is why the dequeue earlier protects `next` with it. `reset_protection()` clears the slot.
- `swap` exchanges two holders without ending either protection: exactly the hand-over-hand rotation.
- An object derives from `hazard_pointer_obj_base<T>` and calls `retire()`, optionally with a deleter.

The standard leaves the bound on unreclaimed objects unspecified, saying it can depend on the numbers of hazard pointers and threads.

```
struct Node : std::hazard_pointer_obj_base<Node> {
  long data;
  Node* next;
};
std::atomic<Node*> top;

long pop() {
  std::hazard_pointer h = std::make_hazard_pointer();
  for (;;) {
    Node* t = h.protect(top);       // load, publish, fence, validate
    if (!t) return -1;
    if (top.compare_exchange_weak(t, t->next)) {
      long d = t->data;
      h.reset_protection();         // stop protecting t
      t->retire();                  // freed once no slot holds t
      return d;
    }
  }
}
```
*Lesson 2's stack pop, rewritten in the C++26 API. Apple clang 21 ships no <hazard_pointer> header yet, so this exact code ran against mini_hp.h, a 106-line stand-in with the same names and the same fences: try_protect fences, reset_protection does not. Until standard libraries ship the header, Folly's hazptr_holder is the production equivalent.*

Folly adds what the standard leaves out. `hazptr_array<M>` and `hazptr_local<M>` give several slots at once, with construction and destruction around 2 ns for `hazptr_local` against about 5 ns for a holder, per Folly's own comments. Reclamation runs when a domain's retired count reaches `max(1000, 2 x H)` for $H$ hazard pointers, or when about 2 seconds have passed since the last run: the $R = 2H$ rule from lesson 2, with a floor.

> **warn:** Two classic bugs. Validating against a node that might itself be removed: its `next` is frozen, so the check passes forever. And assuming `next` is protected because `cur` is: every node gets its own slot and its own validation, ordered publish, fence, re-check.

> **key:** One slot per node you hold at the same time. Publish, fence, then validate against a pointer that is still part of the structure, and restart from a root when that fails. C++26 packages this as protect, try_protect, reset_protection, swap and retire.

**Quiz:** A traversal step does `hp_cur.reset_protection(cur); nx = cur->next.load(); prev = &cur->next; swap(hp_cur, hp_prev); cur = ptr(nx);` and then repeats. What is missing?
A. Publish cur with `try_protect(cur, *prev)`, which fences and re-checks that `*prev` still equals cur with the mark clear, and restart from the head if not
B. A second fence after the swap
C. Clearing hp_prev before the swap
D. Nothing, because marked nodes are skipped later anyway

*Answer:* A. Publish cur with `try_protect(cur, *prev)`, which fences and re-checks that `*prev` still equals cur with the mark clear, and restart from the head if not. Publishing protects only a node still in the list when the slot becomes visible. reset_protection only stores the slot: no fence, no re-check. try_protect adds both, publish, fence, then reload *prev and compare, as in P2530's own list example. A fence after the swap comes too late, and the swap ends no protection.

**Quiz:** In the dequeue, why does the thread not run a separate validation loop for next, like protect() does for h?
A. Because next is never freed
B. Because reset_protection includes its own validation
C. Because the CAS on Head would fail anyway
D. Because the re-check of Head after publishing hp1 already validates next: next can leave only after h does, and h is protected

*Answer:* D. Because the re-check of Head after publishing hp1 already validates next: next can leave only after h does, and h is protected. Michael's argument: the queue removes nodes in order, so next cannot be removed while h is still the head. Seeing Head == h after hp1 is visible proves next was in the queue at that point. A failing CAS later would not undo a read of freed memory.

## Lesson 4: Epoch-based reclamation: free garbage two epochs later

Hazard pointers track *which* nodes each reader holds. Keir Fraser's **epoch-based reclamation** (EBR), from Fraser's 2004 Cambridge thesis, tracks only *when* each reader started. It builds on older "limbo list" designs (Kung and Lehman, 1980): a limbo list holds removed nodes that are neither in the structure nor freed yet, waiting until no thread can still be using them.

The idea: a retired node is already unreachable, so the only threads that can reference it are those whose operation started before it was retired. If we know every thread has started a fresh operation since then, the node is safe. EBR detects this with a single global counter, the **epoch**.

The rules, in the form used by Rust's `crossbeam-epoch` (the epoch reclamation part of crossbeam, a widely used Rust library of concurrency tools):

1. **Pin.** Before touching shared nodes, a thread enters a critical section by copying the global epoch into its own slot and marking itself pinned. On exit it unpins.
2. **Retire.** Unlinked nodes go into garbage tagged with the current global epoch.
3. **Advance.** Any thread may move the global epoch from $e$ to $e+1$, but only if every *pinned* thread is pinned in epoch $e$. Unpinned threads never block it.
4. **Free.** Garbage tagged $b$ is freed once the global epoch is at least $b + 2$.

**Animation: Three threads, one global epoch**
1. Start: global epoch 0, no thread pinned, no garbage. Garbage will be tagged with the epoch in which it was retired.
2. T0 and T1 pin, recording epoch 0. T1 pops node A and retires it: A goes into the garbage tagged 0. T0 might still hold A, so A must wait.
3. T1 unpins. T2 pins at 0 and tries to advance: every pinned thread (T0, T2) is in epoch 0, so the global epoch becomes 1. Nothing is old enough to free yet.
4. T1 pins again, now recording epoch 1, and retires B and C, tagged 1. Pinned threads are now spread over epochs 0 and 1, which is the most spread the rule allows.
5. T1 tries to advance to 2 and fails: T0 and T2 are still pinned in epoch 0. They might hold A, B or C, so nothing is freed.
6. T0 and T2 finish and unpin. T1, the only pinned thread, is in epoch 1, so the epoch advances to 2. A was tagged 0 and 2 minus 0 is 2, so A is freed.
7. T0 pins at 2. T1 repins at 2 and retires D (tag 2). Both pinned threads are in epoch 2, so the epoch advances to 3 and B and C (tag 1) are freed.
8. Now T0 is descheduled while pinned. T1 repins at 3, retires E, F and H, and fails to advance. Until T0 runs again, nothing tagged 2 or later can ever be freed.

**Predict:** Why wait until the epoch reaches b + 2? When the epoch first moves past b to b + 1, are the nodes tagged b not already safe?

*Answer:* Not yet. Rule 3 only requires pinned threads to be in the *current* epoch, so at the moment the epoch becomes $b+1$ some threads are still pinned in $b$, and they may have loaded a node retired in $b$. As crossbeam's source puts it, a pinned thread can witness at most one epoch advance. The advance to $b+2$ requires every pinned thread to be in $b+1$, so all critical sections from epoch $b$ have ended. Fraser notes this is why only three limbo lists are ever needed: $e$, $e-1$ and the one being freed.

Reading is now cheap: pinning happens once per *operation*, not once per node, so a traversal of 1000 nodes pays the same as a traversal of 1. Hart et al. count two fences per operation, one on entry and one on exit, against one per visited node for hazard pointers. The entry fence is the one that matters: pin publishes "I am pinned in epoch e" and then loads shared pointers, and that store followed by a load needs a full fence, or an advancing thread could miss the pin and free a node this thread is about to load. Lesson 5 builds a reclaimer around that line.

The price is in the last scene. Lock-free means that some thread always makes progress, however the others are delayed. Fraser is explicit that the scheme is *not strictly lock-free*: a process that stalls inside an operation never observes later epochs, "the limbo lists will never be reclaimed and memory cannot be reused." Preemption is enough to cause this; operations still finish, but reclamation stops and memory grows until allocation fails.

```
use crossbeam_epoch::{self as epoch, Atomic};
use std::sync::atomic::Ordering::{Acquire, Relaxed, Release};

struct Node<T> { data: T, next: Atomic<Node<T>> }
pub struct Stack<T> { head: Atomic<Node<T>> }

impl<T: Copy> Stack<T> {
    pub fn pop(&self) -> Option<T> {
        let guard = epoch::pin(); // enter a critical section
        loop {
            let head = self.head.load(Acquire, &guard);
            let h = unsafe { head.as_ref() }?; // valid while pinned
            let next = h.next.load(Relaxed, &guard);
            if self.head
                .compare_exchange(head, next, Release, Relaxed, &guard)
                .is_ok()
            {
                // retire: destroyed once the epoch has moved on
                unsafe { guard.defer_destroy(head) };
                return Some(h.data);
            }
        }
    } // guard dropped here: the thread unpins
}
```
*A Treiber stack pop with crossbeam-epoch. `pin()` returns a Guard, an object that keeps the thread pinned until it is dropped at the end of its scope; `defer_destroy` retires the node. Compare with the hazard pointer version: no per-node publish or validate.*

crossbeam-epoch adds engineering on top of Fraser's rules (from its `internal.rs`):

- Retired objects first go into a thread-local **bag** of up to 64 deferred functions, so most retires touch no shared memory. A full bag is sealed with the current global epoch and pushed onto a global queue.
- Every 128th pin, the thread tries to advance the epoch and destroys up to 8 expired bags, so no background collector thread is needed.
- A bag is expired when the global epoch minus its tag is at least 2, which is rule 4.

> **warn:** Holding a guard is holding back everyone's garbage. Pinning across a blocking call, a lock wait or a long iteration stops the epoch from advancing for all threads. crossbeam provides `Guard::repin` to briefly unpin and pin again inside long loops; references loaded before the repin are no longer protected.

> **key:** EBR pays per operation, not per node, and needs no per-node announcement. In exchange, a single thread stalled while pinned blocks all reclamation, so garbage is unbounded.

**Quiz:** Thread T is pinned in epoch 5 and stays pinned. What is the highest value the global epoch can reach?
A. 6
B. 5
C. 7
D. Unbounded, since other threads keep advancing

*Answer:* A. 6. Advancing from 5 to 6 is allowed because T is pinned in 5, the current epoch. Advancing from 6 to 7 requires every pinned thread to be in 6, and T is still in 5. So the epoch stops at 6, and garbage tagged 5 or later (freeable at 7 or later) piles up.

**Quiz:** A request handler calls `epoch::pin()`, reads a node from a lock-free map, then makes a 2-second network call before dropping the guard. What is the main problem?
A. The node may be freed during the network call
B. The network call will deadlock
C. No memory retired by any thread during those 2 seconds can be reclaimed
D. The guard will be dropped automatically after 128 pins

*Answer:* C. No memory retired by any thread during those 2 seconds can be reclaimed. The node is safe; the guard guarantees that. The cost lands on everyone else: the pinned thread keeps the global epoch from advancing past its epoch plus one, so all garbage retired meanwhile waits. Copy what you need, drop the guard, then do the slow call.

## Lesson 5: Build it: a minimal epoch reclaimer, its fence, and AddressSanitizer

Lesson 4 gave the epoch rules. This lesson turns them into about 75 lines of C++ and breaks them on purpose. The pieces:

- a global epoch counter;
- one slot per thread holding "pinned in epoch e" or "not pinned", packed into one word as `(e << 1) | 1`, padded to 64 bytes so slots do not share a line on x86 (Apple M-series lines are 128 bytes, and crossbeam pads to 128 on both, so production code should too);
- three limbo lists per thread, each tagged with the epoch its garbage was retired in;
- `try_advance`, which bumps the epoch only if every pinned thread is in the current one;
- `collect`, which frees a list once the epoch is at least its tag plus 2.

The test bench is the Treiber stack from lesson 1: three threads loop pop, then push a fresh node, for a fixed time, built with AddressSanitizer (ASan), the compiler's memory-error detector, which reports a read of freed memory as `heap-use-after-free`.

```
std::atomic<uint64_t> global_epoch{0};
struct alignas(64) Slot { std::atomic<uint64_t> state{0}; };  // (epoch << 1) | pinned
Slot slots[16];
thread_local Local me;              // my id, three Limbo lists, a pin counter

void pin() {
  uint64_t e = global_epoch.load(relaxed);
  slots[me.id].state.store((e << 1) | 1, relaxed);  // "I am pinned in e"
  std::atomic_thread_fence(seq_cst);                // StoreLoad: before any shared load
  if (++me.pins % 64 == 0) { try_advance(); collect(global_epoch.load(relaxed)); }
}
void unpin() { slots[me.id].state.store(0, release); }

bool try_advance() {
  uint64_t e = global_epoch.load(relaxed);
  std::atomic_thread_fence(seq_cst);
  for (auto& s : slots) {
    uint64_t st = s.state.load(relaxed);
    if ((st & 1) && (st >> 1) != e) return false;   // pinned in an older epoch
  }
  std::atomic_thread_fence(acquire);
  return global_epoch.compare_exchange_strong(e, e + 1, release);
}

template <class T> void retire(T* p) {   // while pinned, after the unlink
  uint64_t e = global_epoch.load(seq_cst);
  Limbo& l = me.limbo[e % 3];
  if (l.tag != e) { free_all(l); l.tag = e; }      // its old tag is at most e - 3
  l.push(p);
}
void collect(uint64_t now) {             // free my lists tagged at most now - 2
  for (auto& l : me.limbo) if (l.tag + 2 <= now) free_all(l);
}
```
*The core of mini_ebr.h; memory orders are shortened to their names. Retire tags garbage with the global epoch read after the unlink, not with the epoch the thread pinned in, which may be one behind.*

One line needs care. `pin` stores "pinned in e" and then the caller loads `top`. That is a store followed by a load to a different location, the **store buffering** pattern from the memory-ordering course: without a full fence, the load may be satisfied while the store still sits in this core's store buffer, invisible to other cores. Even x86 allows that reordering.

The advancer runs the mirror image: it reads every slot after a fence. With both fences, one of two things must be true: the advancer sees the pin, or the pinned thread's load of `top` sees every unlink that happened before the advance. Either way, nothing this thread can reach gets freed under it.

**Animation: Remove the pin fence and an advance can miss a reader**
1. R stores "pinned in 7" but, with no fence, the store waits in R's store buffer. R's load of top runs first and returns node A.
2. W pops A and retires it with tag 7, the current epoch.
3. The advancer scans the slots. R's slot still reads "not pinned", so nothing blocks it: the epoch goes 7 to 8, then, after another scan, 8 to 9.
4. Epoch 9 is tag 7 plus 2, so A's list is freed.
5. R's store finally drains, but R already holds A and now reads A's next field: a use-after-free. With the fence, R's load could not run before its pin was visible.

crossbeam-epoch's `pin` says exactly this in its source: "Now we must store `new_epoch` into `self.epoch` and execute a `SeqCst` fence. The fence makes sure that any future loads from `Atomic`s will not happen before this store." On x86 it replaces the fence with a `SeqCst` compare-and-swap on the slot, which compiles to `lock cmpxchg` instead of `mfence`, because "benchmarks have shown that the second one makes pinning faster in this particular case." The same comment admits it is "not clear that this is permitted by the C++ memory model"; it relies on experimental evidence. Its `try_advance` loads the epoch and then runs a `SeqCst` fence before reading the slots, as above.

Now the experiment, three ways, on an 18-core arm64 machine, so 3 workers never oversubscribe it:

1. **Free immediately**: `pop` calls `delete` right after its CAS. ASan stops the program within 0.14 s of wall time in each of 3 runs, at the line `Node* n = t->next;`.
2. **Epoch reclaimer**: 3 runs of 2 seconds each, 17.6 to 18.7 million pop and push pairs per run, no report.
3. **Epoch reclaimer with the pin fence deleted**: 5 runs of 2 seconds, 14.8 to 18.2 million pairs each, no report either.

```
$ clang++ -std=c++20 -O1 -g -fsanitize=address ebr_demo.cpp -o ebr_asan
$ ./ebr_asan free 1000
==25015==ERROR: AddressSanitizer: heap-use-after-free on address 0x6020000195f8 ...
READ of size 8 at 0x6020000195f8 thread T3
    #0 0x00010027cee8 in pop(Mode) ebr_demo.cpp:47
    #1 0x000100283efc in main::$_0::operator()() const ebr_demo.cpp:68
0x6020000195f8 is located 8 bytes inside of 16-byte region [0x6020000195f0,0x602000019600)
freed by thread T1 here:
    #1 0x00010027ce0c in pop(Mode) ebr_demo.cpp:48
previously allocated by thread T1 here:
    #1 0x000100283f08 in main::$_0::operator()() const ebr_demo.cpp:69
SUMMARY: AddressSanitizer: heap-use-after-free ebr_demo.cpp:47 in pop(Mode)

$ ./ebr_asan ebr 2000
ebr: 17599969 pop+push pairs in 2000 ms, peak unreclaimed 108431, epoch 191907
```
*Real output, frames trimmed. Line 47 reads the popped node's next field, line 48 is the delete that another thread ran first; offset 8 in the 16-byte node is the next field. The ebr line is one of the three clean runs.*

**Predict:** The fence-free version survived about 80 million pops with no report. Does that show the fence is unnecessary on that machine?

*Answer:* No. The bad schedule needs R's pin store to stay invisible across *two* epoch advances, a window of a few instructions, and ASan does not model memory ordering at all: it only reports an access to memory that is already freed. A passing stress run is a sample, not a proof. The memory model allows the reordering, so the fence stays. A model checker explores schedules instead of sampling them: Rust's loom, for example, supports `fence(SeqCst)` and can walk store-buffering outcomes, and GenMC does the same for C and C++.

Last, the cost of EBR's weakness with real numbers: lesson 4's final scene, where one pinned thread stalls. A fourth thread pins, loads `top`, sleeps 300 ms and unpins, while the three workers keep going. The same run with hazard pointers instead has the fourth thread hold one hazard pointer for 300 ms. Both builds use -O2 without ASan, and the main thread samples the retired-but-unfreed count every 50 ms.

**Animation: Retired but not yet freed, sampled every 50 ms (one run each)**
1. Epoch reclaimer. The reader pins near 100 ms; from then on the epoch cannot pass its epoch plus 1 and every retire waits: 71 thousand, then up to 1,401 thousand at 350 ms. It unpins near 400 ms and the backlog drops to 126 nodes.
2. Hazard pointers, same workload and stall: 11 to 30 nodes at every sample, too small to see here. Only the one protected node is pinned; with at most H = 4 slots in use the scan threshold is R = max(16, 2H) = 16, so N x R = 4 x 16 = 64 bounds the total.

Two more epoch runs peaked at 1.99 and 2.11 million nodes, about 5 million retires per second piling up. Peak resident memory (the `maximum resident set size` reported by `/usr/bin/time -l`) was 83 to 128 MB across the three stalled runs, against 1.8 MB for the same workload with no stall and 2.1 MB for the stalled hazard pointer run. Nothing about the stalled thread was wrong; it was simply asleep while pinned.

crossbeam-epoch is this design plus the production engineering listed in lesson 4: thread-local bags, a global queue of sealed bags and `Guard::repin`.

> **warn:** Tag garbage with the global epoch read *after* the unlink. Tagging with the epoch the thread pinned in is a quiet bug: the global epoch may already be one ahead, and a reader pinned in that newer epoch, which loaded the node before the unlink, would still be running when the list is freed.

> **key:** An epoch reclaimer is small: pin is store, full fence, then loads; advance needs every pinned slot in the current epoch; free at tag plus 2. ASan catches the free-immediately bug in a fraction of a second, but no stress run proves the fence is optional.

**Quiz:** Without the fence in pin(), which interleaving lets a node be freed while this thread uses it?
A. The thread's load of top runs before its pin store is visible, and the epoch advances twice while the store is still buffered
B. The thread unpins before its last load
C. Two threads pin in the same epoch at the same time
D. The advancer reads a slot that is torn between two values

*Answer:* A. The thread's load of top runs before its pin store is visible, and the epoch advances twice while the store is still buffered. The pin store must be visible before any shared load. If the load overtakes it, advancers see the thread as unpinned, and two advances make the popped node's tag old enough to free. Pinning in the same epoch is the normal case, and the slot is one atomic word, so it cannot tear.

**Quiz:** A teammate's EBR passes a 10-minute stress test under ASan on x86 with the pin fence commented out. What do you tell them?
A. Ship it: 10 minutes covers every schedule
B. Keep the fence: x86 also lets a later load pass an earlier store, ASan cannot see ordering bugs, and the window is tiny, so passing proves nothing
C. Remove the fence in try_advance too, for symmetry
D. Switch to Relaxed everywhere, since x86 is strongly ordered

*Answer:* B. Keep the fence: x86 also lets a later load pass an earlier store, ASan cannot see ordering bugs, and the window is tiny, so passing proves nothing. x86 keeps most orders but not store-then-load: its store buffer lets a later load complete first, which is why crossbeam executes a full barrier there too. Stress tests sample schedules; a model checker such as Rust's loom explores them.

## Lesson 6: RCU: publish a new version, free the old after a grace period

**RCU** (read-copy update) is the Linux kernel's answer, added during 2.5 development and tuned for read-mostly data. The kernel documentation splits every update into two phases:

- **Removal**: replace or remove pointers so that new readers cannot reach the old data. This runs concurrently with readers.
- **Reclamation**: free the old data, but only after every reader that was active during removal has finished.

The wait in between is the **grace period**. It is the same idea as EBR's two epochs, and Fraser himself notes that RCU applies limbo lists to the Linux kernel.

**Animation: Read, copy, update on a single global pointer**
1. Reader 1 is inside rcu_read_lock() and has fetched gbl_foo with rcu_dereference(). It is reading the only version, where a = 1.
2. The updater allocates a new struct, copies the old one into it and changes a. Nobody can see the copy yet, so no reader is disturbed.
3. rcu_assign_pointer() publishes the copy with a release store, so the copy's fields become visible before the pointer: one aligned pointer write. Reader 2 now finds the new version; reader 1 keeps the old. Both are valid at once.
4. synchronize_rcu() waits for every read-side critical section that began before the publish. Reader 1 finishes. Reader 2 started later and cannot reach old, so it is not waited for.
5. The grace period is over, so no reader can hold old. kfree(old_fp) is now safe. Only one version remains.

The core API has five calls:

- `rcu_read_lock()` and `rcu_read_unlock()` bracket a **read-side critical section**. Blocking inside one is illegal (preemptible kernels may preempt it).
- `rcu_dereference(p)` loads a protected pointer for later use inside the section, ordered so that reads through it see the fields its publisher initialized.
- `rcu_assign_pointer(p, v)` publishes with store-release ordering, so the new struct's fields are initialized before any reader can see the pointer.
- `synchronize_rcu()` blocks until all *pre-existing* read-side critical sections complete. `call_rcu()` is the non-blocking form: it queues a callback to run after the grace period, and `kfree_rcu()` is the shortcut when the callback only frees (`kfree` is the kernel's version of `free`).

```
struct foo { int a; char b; long c; };
DEFINE_SPINLOCK(foo_mutex);
struct foo __rcu *gbl_foo;

int foo_get_a(void)                      /* reader */
{
        int retval;
        rcu_read_lock();
        retval = rcu_dereference(gbl_foo)->a;
        rcu_read_unlock();
        return retval;
}

void foo_update_a(int new_a)             /* updater */
{
        struct foo *new_fp = kmalloc_obj(*new_fp);
        struct foo *old_fp;

        spin_lock(&foo_mutex);           /* updaters still exclude each other */
        old_fp = rcu_dereference_protected(gbl_foo,
                        lockdep_is_held(&foo_mutex));
        *new_fp = *old_fp;               /* copy */
        new_fp->a = new_a;               /* update the copy */
        rcu_assign_pointer(gbl_foo, new_fp); /* publish */
        spin_unlock(&foo_mutex);
        synchronize_rcu();               /* wait for a grace period */
        kfree(old_fp);                   /* reclaim */
}
```
*Adapted from the kernel's whatisRCU.rst. The reader takes no lock and makes no shared write; the updater copies, publishes, waits, then frees. rcu_dereference_protected reads the pointer while the update lock is held, and lockdep, the kernel lock checker, verifies that lock.*

**Animation: synchronize_rcu() waits only for pre-existing readers**
1. Step 1: CPU 0 enters an RCU read-side critical section with rcu_read_lock().
2. Step 2: CPU 1 has removed an item and enters synchronize_rcu(). CPU 0's reader is pre-existing, so it must be waited for.
3. Step 3: CPU 2 starts a new reader. It began after the removal, so it cannot find the removed item, and synchronize_rcu() does not wait for it.
4. Step 4: CPU 0 calls rcu_read_unlock(). Every pre-existing reader is done, so the grace period can end.
5. Step 5: synchronize_rcu() returns, possibly a little later than step 4 because of batching, and CPU 1 frees the item. Step 6: CPU 2's reader ends whenever it likes.

How can the reclaimer know readers are done if `rcu_read_lock()` writes nothing? The documentation's "classic RCU" toy answers it. In a non-preemptive kernel, `rcu_read_lock()` and `rcu_read_unlock()` compile to *nothing*, and `synchronize_rcu()` just runs itself on each CPU in turn. Since blocking in a read-side section is illegal, a CPU that has context-switched has finished all its earlier read-side sections.

A point where a thread holds no references, such as a context switch, is a **quiescent state**. Hart et al. call this family **quiescent-state-based reclamation** (QSBR). It has zero read-side fences, the cheapest reads of any scheme.

That is the non-preemptible picture. Kernels built with CONFIG_PREEMPT_RCU let a reader be preempted, so there `rcu_read_lock()` does write: it increments a per-task nesting counter. Lesson 8 shows how real kernels detect grace periods, preempted readers included.

> **warn:** RCU protects readers from updaters, not updaters from each other. `rcu_assign_pointer()` does not make two concurrent updates safe; the example still takes `foo_mutex`. And a pointer from `rcu_dereference()` is valid only inside the critical section that fetched it.

Outside the kernel, the same model is available as **liburcu**, a userspace RCU library by Mathieu Desnoyers and Paul McKenney used by projects such as the DNS servers Knot DNS and BIND, and as the C++26 `<rcu>` header (proposal P2545). There a reader writes `std::scoped_lock l(std::rcu_default_domain());`, an object derived from `std::rcu_obj_base` is retired with `retire()`, and `std::rcu_synchronize()` waits for a grace period.

> **key:** RCU readers pay almost nothing; updaters copy, publish with one pointer store, and defer the free until a grace period has elapsed. A grace period waits only for readers that started before the removal.

**Quiz:** Spot the bug:
`rcu_read_lock(); p = rcu_dereference(head.next); rcu_read_unlock(); x = p->data;`
A. rcu_dereference should be rcu_assign_pointer
B. rcu_read_lock cannot be called on head.next
C. There is no bug because readers never block
D. p->data is read after rcu_read_unlock, so a grace period may have ended and p may be freed

*Answer:* D. p->data is read after rcu_read_unlock, so a grace period may have ended and p may be freed. Once the critical section ends, the reader no longer delays grace periods, so an updater's synchronize_rcu() can return and kfree(p). The kernel documentation shows exactly this pattern marked BUG. Read p->data before rcu_read_unlock(), or take a reference count to keep it longer.

**Quiz:** CPU 1 calls synchronize_rcu() at time 10. Reader X started at time 8 and ends at 12; reader Y starts at 11 and ends at 30. Ignoring batching delays, when may synchronize_rcu() return?
A. At 30, after both readers
B. At 12, after X; Y need not be waited for
C. At 10, immediately, because readers take no locks
D. At 11, when Y starts

*Answer:* B. At 12, after X; Y need not be waited for. Only pre-existing read-side critical sections count. X was running at time 10, so the grace period must cover it. Y started after the removal and cannot have obtained the removed pointer, so waiting for it would be wasted. Real implementations may return somewhat later because they batch requests.

## Lesson 7: RCU in practice: protected lists, call_rcu and rcu_barrier

Lesson 6 protected one global pointer. Most kernel RCU protects **lists**. The best-known case is the list of every process in the system: `for_each_process()` walks it under `rcu_read_lock()` while processes are created and exit in parallel, and an exiting task is unlinked under `tasklist_lock` and freed later with `call_rcu()`.

The tiny example for this lesson: a list A, B, C, D, a reader currently standing on B, and an updater that deletes B. The reader must be able to finish its walk, and B must not be freed until it has.

The kernel's RCU list API, from `rculist.h` and the kernel's listRCU guide:

- **Readers** use `list_for_each_entry_rcu()` inside `rcu_read_lock()`. It is the ordinary iterator plus `READ_ONCE()` loads and debug checks that complain when it is used outside a read-side critical section.
- **Updaters** use `list_add_rcu()`, `list_add_tail_rcu()`, `list_del_rcu()` and `list_replace_rcu()`, and still exclude each other with a lock (or another rule, such as a single updater). The `_rcu` forms add the memory barriers weakly ordered CPUs need.
- `list_add_rcu()` fills in the new entry's own pointers first and only then publishes it with `rcu_assign_pointer()`, so a reader that finds the entry sees it complete.
- `list_replace_rcu(old, new)` swaps a modified copy in for one entry: read, copy, update on a single element.

**Animation: list_del_rcu(B) while a reader stands on B**
1. A reader inside rcu_read_lock() walks the list with list_for_each_entry_rcu() and has just arrived at B. Its pointer to B is private: nothing in the list records it.
2. The updater takes its lock and calls list_del_rcu(B): A.next now skips to C (and C.prev back to A). New readers can no longer find B.
3. list_del_rcu poisons only B.prev. B.next still points to C, so the reader already on B steps to C and finishes a normal walk. Poisoning next would crash it.
4. The updater must not free B yet. It queues call_rcu on B's embedded rcu_head, which returns at once; the callback will run after a grace period, when every reader that might hold B has finished.
5. After the grace period the callback runs and frees B. The list is A, C, D.

```
static inline void __list_add_rcu(struct list_head *new,
		struct list_head *prev, struct list_head *next)
{
	if (!__list_add_valid(new, prev, next))
		return;

	new->next = next;
	new->prev = prev;
	rcu_assign_pointer(list_next_rcu(prev), new);
	next->prev = new;
}

/* ... we can not poison the forward pointers that may still be
 * used for walking the list. ... */
static inline void list_del_rcu(struct list_head *entry)
{
	__list_del_entry(entry);
	entry->prev = LIST_POISON2;
}
```
*From include/linux/rculist.h (Linux kernel source, not run). Insertion initializes before it publishes; deletion unlinks and poisons only the backward pointer.*

```
struct foo {
        struct list_head list;
        int key;
        struct rcu_head rcu;              /* handle for call_rcu */
};
static LIST_HEAD(foo_list);
static DEFINE_SPINLOCK(foo_lock);         /* updaters only */

bool foo_present(int key)                 /* reader: no lock, no writes */
{
        struct foo *p;
        bool found = false;

        rcu_read_lock();
        list_for_each_entry_rcu(p, &foo_list, list)
                if (p->key == key) { found = true; break; }
        rcu_read_unlock();
        return found;
}

static void foo_free_cb(struct rcu_head *rp)
{
        kfree(container_of(rp, struct foo, rcu));
}

void foo_del(struct foo *p)               /* updater */
{
        spin_lock(&foo_lock);
        list_del_rcu(&p->list);           /* readers may still be on p */
        spin_unlock(&foo_lock);
        call_rcu(&p->rcu, foo_free_cb);   /* same as: kfree_rcu(p, rcu); */
}
```
*Kernel code in the pattern of the kernel's whatisRCU, listRCU and rcubarrier documents; not run (it needs a kernel module build).*

Three details in that code are the asynchronous-free API:

- `struct rcu_head` is embedded in the object. `call_rcu(head, func)` queues it and returns immediately, so it is safe even in interrupt context; after a grace period RCU calls `func(head)`.
- The callback receives a pointer to the `rcu_head`, not to the object. `container_of(ptr, type, member)` subtracts the member's offset to recover the enclosing `struct foo`.
- Callbacks may run in softirq context (deferred interrupt work that runs outside any task, so it cannot sleep), so they must not block. When the callback would only call `kfree()`, `kfree_rcu(p, rcu)` does it for you; `kfree_rcu_mightsleep(p)` needs no `rcu_head` but may sleep, falling back to `synchronize_rcu()` if allocation fails.

Callbacks create a lifecycle problem. Suppose a module (kernel code that can be loaded and unloaded) has callbacks still queued when it is unloaded: when they run, they jump into code that no longer exists.

`synchronize_rcu()` does not fix this. It waits for a grace period, meaning for **readers**, not for queued callbacks to finish, and under heavy callback load RCU may defer callbacks, as real-time kernels must. `rcu_barrier()` is the opposite: it waits until every callback already queued has **run**, and it does not imply a grace period; with nothing queued it may return immediately. The documented module-exit recipe:

1. Stop posting new callbacks.
2. Call `rcu_barrier()`.
3. Allow the module to unload.

SRCU has its own `srcu_barrier()`, one call per `srcu_struct` the module used.

**Animation: synchronize_rcu waits for readers, rcu_barrier for callbacks**
1. Schematic, not to scale. At step 1 the module's last delete queues call_rcu(cb). cb lives in the module's code. The grace period it waits for starts.
2. Exit calls synchronize_rcu() at step 2. It must wait for a full grace period that starts after the call, ending at step 7. Meanwhile cb is ready at 4 but deferred under callback load.
3. synchronize_rcu() returns at 7 and the module unloads. cb finally runs at 8 and jumps into freed module code: a crash.
4. The fix: stop new call_rcu, then rcu_barrier(), which returns only after every queued callback has run, here just after step 8. Unloading after that is safe.

> **warn:** `rcu_barrier()` and `synchronize_rcu()` answer different questions and neither implies the other: "have all readers that might see the old data finished?" versus "have all my queued callbacks finished?". The C++26 RCU proposal keeps the same pair, `std::rcu_synchronize()` and `std::rcu_barrier()`, and says the same.

> **key:** Readers walk with list_for_each_entry_rcu under rcu_read_lock. Updaters serialize among themselves, unlink with list_del_rcu (which keeps next intact) and free with call_rcu or kfree_rcu. Before unloading code that owns callbacks, call rcu_barrier.

**Quiz:** An updater does `list_del_rcu(&e->list); e->key = 99; list_add_rcu(&e->list, &other_list);` with no grace period in between. What can a concurrent reader see?
A. Nothing unusual, because list_add_rcu publishes with release order
B. Only a stale key, which is harmless
C. A deadlock, because the reader holds rcu_read_lock
D. A reader standing on e may see key 99 and follow e's next pointer into other_list, finishing its walk in the wrong list

*Answer:* D. A reader standing on e may see key 99 and follow e's next pointer into other_list, finishing its walk in the wrong list. Reuse is a form of reclamation. Readers that reached e before the delete may still be on it until a grace period ends. Changing it in place breaks the copy-then-publish rule and its next field now leads into the other list. Wait with synchronize_rcu() (or copy) before reusing an element.

**Quiz:** A reader walks the list with plain `list_for_each_entry()` instead of the `_rcu` form, inside `rcu_read_lock()`. What does it lose?
A. Nothing, since rcu_read_lock already orders every load
B. The protection from reclamation: entries may be freed under it
C. The READ_ONCE loads and the debug checks, so each next pointer is no longer guaranteed to be loaded exactly once, and misuse is not reported
D. The update-side lock

*Answer:* C. The READ_ONCE loads and the debug checks, so each next pointer is no longer guaranteed to be loaded exactly once, and misuse is not reported. Reclamation protection comes from the critical section. The _rcu iterator adds READ_ONCE() so each pointer is loaded exactly once, plus lockdep-style diagnostics. The same applies to a single pointer read without rcu_dereference().

**Quiz:** A notifier callback sometimes needs to sleep on a mutex while it walks an RCU-protected list. What should it use?
A. rcu_read_lock(), since sleeping is only discouraged
B. SRCU: srcu_read_lock() on a dedicated srcu_struct, where sleeping is allowed
C. rcu_barrier() before sleeping
D. kfree_rcu_mightsleep()

*Answer:* B. SRCU: srcu_read_lock() on a dedicated srcu_struct, where sleeping is allowed. Blocking inside rcu_read_lock() is illegal. Sleepable RCU was introduced for exactly this case, readers that almost never sleep but sometimes must, and the next lesson covers how it works.

## Lesson 8: How RCU detects grace periods: Tree RCU, preemption, SRCU, liburcu

Lesson 6's toy `synchronize_rcu()` ran itself on every CPU in turn: once each CPU has context-switched, its old readers are done. The real kernel keeps the idea and drops the visiting. Each CPU *reports* a **quiescent state** (a point where it holds no RCU references, such as a context switch or idle) for the current grace period, and the grace period ends when every CPU has reported. Grace periods are numbered in a `gp_seq` counter.

The naive version is one global bitmask that every CPU clears under one lock. On a machine with hundreds of CPUs that lock becomes the bottleneck. **Tree RCU** spreads the reports over a combining tree of `rcu_node` structures: each CPU's per-CPU `rcu_data` reports to a leaf, and each leaf to its parent.

**Animation: Tree RCU: 16 CPUs, fanout 4, one grace period**
1. A test-size tree: fanout 4 at the leaves and at the root, possible because both fanouts can be set as low as 2. A grace period starts: each node's qsmask gets a bit for every child that must still report.
2. CPUs pass quiescent states at their own pace and clear their bit in their leaf, under that leaf's lock. CPUs 0 to 2 have reported; leaf 0 still waits for CPU 3.
3. CPU 3 reports last in leaf 0, so the leaf's mask reaches zero and CPU 3 alone carries the report up to the root. The other three CPUs never touched the root's lock.
4. The other leaves finish the same way. 16 reports went into leaves, but only 4 reached the root, one per leaf. The grace period ends at the root and the news propagates back down.

The real defaults on 64-bit kernels are a fanout of 16 at the leaves and 64 above them, so a two-level tree covers 64 x 16 = 1,024 CPUs. The kernel documentation explains the asymmetry: more kinds of events touch the leaves, and 16 avoided excessive lock contention there. Larger machines get more levels, up to four (4,194,304 CPUs on 64-bit), and a distribution kernel built for `NR_CPUS=4096` gets three levels, which RCU shrinks at boot to fit the CPUs actually present: a 16-CPU machine ends up with a single `rcu_node`.

The point of the tree is the number of reports that reach the top: only the last reporter in each node moves up, so no matter how many CPUs there are, at most 64 reports per grace period reach the root.

**Quiz:** A kernel built with a leaf fanout of 32 (the root fanout stays at its default of 64) boots on 768 CPUs, so the tree has two levels. In one grace period, how many quiescent-state reports reach the root rcu_node?
A. 768
B. 64
C. 24
D. 1

*Answer:* C. 24. 768 CPUs over leaves of 32 gives 24 leaves, which all fit under the root. Only the last CPU to report in each leaf carries the report upward, so the root receives one report per leaf: 24. The root's fanout of 64 is only its upper limit.

Where do quiescent states come from? A context switch, or being idle: an idle or offline CPU already counts as quiescent. In a non-preemptible kernel that is enough, because a reader cannot be switched out in the middle of its critical section.

**Preemptible RCU** (`CONFIG_PREEMPT_RCU`) allows exactly that, so a CPU's context switch no longer proves its readers are done. Two mechanisms fix it:

- `rcu_read_lock()` increments the current task's `rcu_read_lock_nesting` counter and `rcu_read_unlock()` decrements it. Reads are no longer free, though still cheap: one per-task counter.
- A task preempted inside a reader is queued on the `blkd_tasks` list of its CPU's leaf `rcu_node`. The CPU can then report its quiescent state, because the blocking has moved from the CPU to the task, and the grace period also waits for queued tasks. A task leaves the list at its outermost `rcu_read_unlock()`.

**Animation: One leaf's blkd_tasks list and its two pointers**
1. Three tasks pinned to the same CPU. T1 is preempted inside a read-side critical section and is added at the head of the leaf's blkd_tasks list.
2. An expedited grace period starts. T1 is a pre-existing reader, so the leaf's exp_tasks pointer is set to T1: that grace period must wait for T1.
3. T2 is preempted in a reader and goes on the head of the list. It began after the expedited grace period, so it does not block it.
4. A normal grace period starts and gp_tasks points at T2. The list is in reverse time order, so one pointer covers T2 and everything after it: T2 and T1 both block the normal grace period.
5. T3 is preempted in a reader. It started after both grace periods, so it blocks neither, matching the kernel documentation's own example of this list.
6. T1 runs again and reaches its outermost rcu_read_unlock(), leaving the list. exp_tasks has no later task to move to, so it becomes NULL and the expedited grace period can end. gp_tasks still waits on T2.

Preemption creates one more hazard: a CPU-bound real-time task can preempt a low-priority reader and keep it off the CPU indefinitely. The grace period then never ends, callbacks pile up and the system can run out of memory. **RCU priority boosting** (`CONFIG_RCU_BOOST`, managed per `rcu_node`) raises the priority of such blocked readers.

**SRCU** (sleepable RCU) is for readers that sometimes must sleep, first needed by the kernel's notifiers. Each use defines its own domain, an `srcu_struct`, so a slow reader delays only that domain's grace periods. `idx = srcu_read_lock(&ss)` returns a cookie that must be passed to `srcu_read_unlock(&ss, idx)`. The price of sleeping is responsibility: a reader that waits, directly or indirectly, for its own domain's grace period deadlocks itself.

**Expedited grace periods** trade CPU time for latency. `synchronize_rcu_expedited()` sends an inter-processor interrupt (IPI) to every CPU that is neither idle nor offline and has not yet reported. The handler reports a quiescent state at once if the CPU is not in a reader; otherwise it sets a flag so the outermost `rcu_read_unlock()` reports. The kernel documentation's numbers: a few tens of microseconds of CPU time to cut a grace period from milliseconds to tens of microseconds. Real-time applications dislike those IPIs; building with `CONFIG_NO_HZ_FULL=y` lets RCU see the CPU running your application as idle and skip it.

**Animation: Normal versus expedited grace period (schematic)**
1. Normal: the grace period starts at 0 and waits for each busy CPU's next natural quiescent state, here at 3, 6 and 9. CPU 3 is idle, already quiescent. Cheap, but the grace period lasts until 9.
2. Expedited: IPIs at 0 to the three busy CPUs. CPUs 0 and 2 are not in readers and report at once; CPU 1 is in a reader and reports at its outermost unlock. The idle CPU gets no IPI. Done near 2.

User space has no scheduler hooks, so liburcu offers **flavors** that differ in how readers make themselves visible. Every reader thread must first call `urcu_<flavor>_register_thread()`:

- **memb**, the preferred flavor: uses the `sys_membarrier()` system call when the kernel supports it, and otherwise falls back to the mb scheme, whose reads are slower.
- **qsbr**: the fastest reads, at the price of intrusiveness. Each reader thread must call `rcu_quiescent_state()` periodically, and `rcu_thread_offline()` and `rcu_thread_online()` around long idle periods, or grace periods stall.
- **mb**: memory barriers on both sides, giving faster grace-period detection but slower reads.
- **bp** ("bulletproof"): registration is optional, for tracing libraries that hook into unmodified applications, at a cost on both sides.

All provide `synchronize_rcu()`, `call_rcu()` and a polling API. C++26's `<rcu>` (lesson 6) hides the choice behind one default domain, `std::rcu_default_domain()`.

When a grace period does stall, the kernel says so. If one has not ended after `CONFIG_RCU_CPU_STALL_TIMEOUT`, normally 21 seconds, RCU prints an **RCU CPU stall warning** such as `INFO: rcu_sched detected stalls on CPUs/tasks:` (the flavor name depends on the kernel configuration). The documented causes include a CPU looping in a read-side critical section or with preemption or interrupts disabled, and the real-time task starving a preempted reader. It is the kernel's view of the unbounded backlog in lessons 5 and 9: grace periods stop, callbacks queue, and memory runs out. SRCU has no stall warnings.

> **warn:** `rcu_read_lock()` is free only in non-preemptible kernels. With CONFIG_PREEMPT_RCU it writes a per-task nesting counter, and a preempted reader is tracked on a blocked-tasks list. Still cheap, but not zero, and not a license to stay preempted forever.

> **key:** Grace periods end when every CPU, and in preemptible kernels every blocked reader task, has passed a quiescent state. Tree RCU combines the reports so only a few reach the root. SRCU adds per-domain sleepable readers, expedited grace periods buy latency with IPIs, and liburcu flavors pick a read-side cost.

**Quiz:** On a CONFIG_PREEMPT_RCU kernel, task X is preempted inside rcu_read_lock() on CPU 5, and CPU 5 then runs other tasks for a long time. What does the current grace period wait for?
A. Task X, through the leaf rcu_node's blocked-tasks list, until X runs its outermost rcu_read_unlock()
B. CPU 5's next context switch
C. Nothing, because preempted readers are ignored
D. An expedited IPI to CPU 5

*Answer:* A. Task X, through the leaf rcu_node's blocked-tasks list, until X runs its outermost rcu_read_unlock(). The CPU reports its quiescent state right after queuing X, since the CPU no longer holds the reader. The grace period instead waits on X via gp_tasks. Priority boosting exists for the case where X cannot get CPU time.

**Quiz:** A C service has reader threads in a third-party event loop you cannot modify to add quiescent-state calls, and it wants cheap reads on Linux. Which liburcu flavor fits?
A. qsbr, because its reads are fastest
B. mb, because it has the fastest grace periods
C. memb, the preferred flavor, which uses sys_membarrier when available
D. No flavor, since all need quiescent-state calls

*Answer:* C. memb, the preferred flavor, which uses sys_membarrier when available. qsbr needs every reader to call rcu_quiescent_state periodically, which you cannot add. memb needs only registration and read-lock calls and uses the kernel's membarrier to keep the read side light; mb puts barriers in every read.

## Lesson 9: Choosing a scheme: read cost versus bounded garbage

Hart, McKenney and Brown ran the first side-by-side comparison of these schemes (IPDPS 2006, the International Parallel and Distributed Processing Symposium) and concluded that **there is no globally optimal scheme**. Two axes decide the choice:

- **Read-side cost**: what a reader pays per operation and per node it visits.
- **Robustness**: how much garbage can pile up when a thread is slow, preempted or dead.

**Animation: Fences per lookup in a list, by nodes visited**
1. Visiting 1 node: hazard pointers need one fence (publish then validate), EBR two (pin and unpin), QSBR none. Simplified count from Hart et al.; it ignores the CAS of updates.
2. Visiting 5 nodes: hazard pointers pay a fence per node, so 5. EBR still pays 2 per operation, QSBR still 0.
3. Visiting 20 nodes: 20 fences against 2. On Hart et al.'s 2006 machines a fence cost about 76 to 78 ns, so that is roughly 1520 ns of fences against 152 ns. With lesson 2's asymmetric fence, a reader's per-node cost drops to a plain store and the scanner pays a membarrier call instead.

Hart et al. measured exactly this shape: per-element fences degrade hazard pointers on long traversals, while QSBR and EBR do much better, and QSBR is cheapest in the base case. Update-heavy workloads flip part of the picture, because every hazard-pointer scan must search the hazard array.

The second axis goes the other way. Michael proves hazard pointers keep at most $NR$ retired nodes waiting, even when threads are delayed or crashed. Grace-period schemes have no such bound: one thread stalled inside a critical section stops every free.

**Animation: Garbage waiting while one reader is stalled**
1. Simplified model: the other threads keep retiring 10 nodes per ms. With grace periods, nothing retired after the stall can be freed, so the backlog grows linearly: 1000 nodes after 100 ms.
2. With hazard pointers only the stalled reader's own protected node stays. Each thread holds at most R retired nodes, so the backlog flattens at N x R = 64 after 6.4 ms.
3. Raising R to 64 with 8 threads lifts the cap to N x R = 512, reached after 51.2 ms. This is the tradeoff from lesson 2: larger R means cheaper scans but more memory held.

Putting it together:

- **RCU / QSBR**: near-zero read cost, but it needs natural quiescent states (the kernel has context switches) and reclamation stalls with any stuck reader. Updaters must still synchronize with each other. Best for read-mostly data such as lookup tables or configuration.
- **EBR** (crossbeam-epoch): automatic, cheap per operation, simple to use as long as guards stay short. Unbounded garbage if a pinned thread stalls.
- **Hazard pointers** (Folly, C++26 `<hazard_pointer>`): bounded garbage and tolerant of stalls and preemption, at a per-node publish-and-validate (with a fence, or an asymmetric fence as in Folly). Each algorithm must work out which references are hazardous; Hart et al. know of no upper bound on $K$ for general tree or graph traversals.

Measuring a scheme in your own program comes down to three signals, each tied to a failure mode:

- **Retired but not yet freed.** This count is the backlog itself. crossbeam-epoch has no API for it, so wrap your `defer` calls with a counter incremented on retire and decremented in the destructor. Folly keeps the count per domain: it reclaims when it reaches `max(1000, 2 x H)` or about every 2 seconds, so a count far above that threshold means objects stay protected for a long time.
- **Resident memory under a forced stall.** Oversubscribe the machine and make one thread sleep while protected. Lesson 5 did this: an epoch backlog of 1.4 to 2.1 million nodes and 83 to 128 MB, against 30 nodes and 2.1 MB with hazard pointers.
- **RCU CPU stall warnings** in a kernel log, after 21 seconds by default (lesson 8): a reader or a CPU is blocking grace periods.

Lesson 10 shows schemes designed to keep the first two flat.

> **warn:** Do not benchmark a reclamation scheme with one thread on an idle machine. The cost differences that matter, garbage growth under preemption and fence cost on long traversals, only appear with oversubscribed threads (more runnable threads than cores, so some are always preempted), update-heavy workloads and long data structures.

> **key:** Grace periods (EBR, RCU) make reads cheap but let one stalled reader block all reclamation. Hazard pointers bound garbage at N x R but charge every visited node. Pick by read pattern and by how much you trust threads to keep moving.

**Quiz:** A user-space service runs 200 threads on 16 cores and frequently preempts threads mid-operation. Updates are frequent and memory is tight. Which scheme fits best?
A. Hazard pointers, because garbage stays bounded even when threads are preempted
B. Classic QSBR, because reads are free
C. EBR, because pinning is cheaper than a fence per node
D. No reclamation, because the process restarts nightly

*Answer:* A. Hazard pointers, because garbage stays bounded even when threads are preempted. Oversubscription means many threads are descheduled mid-operation. Under EBR or QSBR any one of them stalls all reclamation, and Hart et al. showed that preemption plus write-heavy workloads can make QSBR and EBR exhaust memory. Hazard pointers cap the backlog at N x R.

**Quiz:** A kernel subsystem keeps a routing table read millions of times per second and updated a few times per minute. Readers never sleep while holding entries. What is the best choice?
A. Hazard pointers on every table entry
B. A reader-writer lock
C. Reference counting each entry
D. RCU: readers use rcu_read_lock, updaters publish a copy and free with call_rcu or kfree_rcu

*Answer:* D. RCU: readers use rcu_read_lock, updaters publish a copy and free with call_rcu or kfree_rcu. This is RCU's design point: read-mostly data, non-sleeping readers and natural quiescent states. Readers make no shared writes, while hazard pointers would fence per visited entry and a reader-writer lock makes every reader write to the lock word. Rare updates make the grace-period wait cheap.

**Quiz:** A Rust program uses crossbeam-epoch. Memory grows steadily, and a profiler shows one thread blocked on a channel receive inside a function that holds an `epoch::Guard`. What fixes it?
A. Increase the bag size from 64
B. Drop the guard (or call repin) before blocking on the channel
C. Switch the CAS to SeqCst (sequentially consistent) ordering
D. Call `pin()` more often on other threads

*Answer:* B. Drop the guard (or call repin) before blocking on the channel. The blocked thread stays pinned in an old epoch, so the global epoch cannot advance past it and every thread's garbage waits. Bag size and memory ordering do not change that. Holding guards only for short, non-blocking sections is the rule for any grace-period scheme.

## Lesson 10: Robust and fast: schemes that bound garbage without a fence per node

Lesson 9 ended with a two-way choice: hazard pointers bound garbage but fence for every node, grace periods read cheaply but one stalled reader blocks everything. The interval-based reclamation paper (Wen, Izraelevitz, Cai, Beadle and Scott, PPoPP 2018) names the property we want: a scheme is **robust** if a stalled thread can prevent the reclamation of only a bounded number of blocks.

A tiny example shows the gap. A thread starts an operation in epoch 1, reads two nodes, then sleeps. Under EBR every node retired from then on is stuck. But the sleeping thread can only hold nodes that *existed* while it was reading. Nodes created and retired later, while it slept, are unreachable from anything it held. The schemes below make that observation precise.

**Hazard eras** (Ramalhete and Correia, SPAA 2017) merge the two families. As in EBR, a global era (epoch) counter advances. As in hazard pointers, a thread makes a reservation before accessing a block, but the reservation is the *era* in which it read the pointer, not the address. Every block records its **birth era** at allocation and its **retire era** when retired. A retired block can be freed if no reservation falls inside its lifetime, the span from birth era to retire era. The key observation, credited to them by Wen et al.: block lifetimes can stand in for reachability.

**Interval-based reclamation** (IBR) pushes this further. Each thread reserves one interval `[lower, upper]`: `lower` is the epoch when its operation began, and `upper` is raised when it reads a pointer in a later epoch. A block is freed when no thread's interval overlaps its `[birth, retire]`. In the paper's experiments each of n threads bumps the epoch once every 150 x n of its own allocations, about once per 150 allocations overall, so it keeps moving however long anyone sleeps.

**Animation: Which blocks can a stalled thread still hold? (IBR)**
1. Epochs 0 to 7 on the axis. Each block's bar runs from its birth epoch to its retire epoch: A lived in 0 to 1, B in 1 to 3, C in 3 to 5, D in 4 to 6. All four are retired; the global epoch is now 7.
2. T0 began an operation in epoch 1, read pointers through epoch 2, and stalled: its reservation is the interval 1 to 2. T1 is in an operation that began in epoch 7: interval 7 to 7.
3. IBR frees a block when no interval overlaps its lifetime. A and B overlap T0's interval, so they stay. C and D were born after T0's last read, so T0 cannot hold them: both are freed. T1 overlaps nothing retired.
4. Classic EBR on the same history keeps all four: T0 has been pinned since epoch 1, so nothing retired in epoch 1 or later is freed. Under lesson 4's rules the epoch could not even pass 2, let alone reach 7.

**Predict:** T0 stays asleep for another 1,000 epochs while other threads keep allocating and retiring. Under IBR, how many retired blocks can T0 keep alive?

*Answer:* Only blocks whose lifetime overlaps epochs 1 to 2, the ones alive while T0 was reading. Blocks born after epoch 2 are never covered by its interval, however long it sleeps, and the epoch keeps advancing because allocations drive it. So the stuck set is bounded by what was allocated up to epoch 2, which is why IBR is robust. Under EBR the stuck set grows for all 1,000 epochs.

What does a read cost? In the two-global-epochs variant (2GEIBR), reading a pointer loads it, raises the thread's `upper` to the current global epoch, and retries until the global epoch is seen unchanged. Epochs change rarely compared with pointer reads, so the reservation usually needs no new write. The paper's summary is that IBR, "unlike hazard pointers, avoids a memory fence on most pointer-following operations". Like EBR there is no per-pointer unreserve, only `start_op` and `end_op`. The costs: every block carries a 64-bit birth epoch in a header, and the paper's variants trade precision, pointer size and contention against each other. The paper also requires that no thread find a block by way of another block after it was retired, a rule shared with hazard pointers and hazard eras; overwriting all shared pointers to a block before retiring it is enough.

**DEBRA** (distributed epoch-based reclamation; Trevor Brown, PODC 2015) attacks EBR from another side. It is a distributed variant: each process keeps three private limbo bags, a quiescent bit and an announced epoch. Instead of reading every announcement at the start of each operation, a process checks *one* other process's announcement and quiescent bit per operation, cycling through them, which makes the cost $O(1)$ amortized per operation and $O(1)$ worst case per retire. On its own DEBRA is still not robust: a crashed or slow process can stay non-quiescent indefinitely.

**DEBRA+** adds fault tolerance with POSIX **signals**, which interrupt a thread and run a handler function in it. A process that finds another one blocking the epoch **neutralizes** it: it sends a signal, and the handler, if the target is in a non-quiescent state, makes it quiescent and jumps with `siglongjmp` to recovery code at the start of its operation (`sigsetjmp` saved that point). Brown's design relies on Linux running the handler before the target's next step, so the sender may treat the target as quiescent right away.

**Animation: DEBRA+: neutralizing a process that blocks the epoch**
1. q saved its state with sigsetjmp at the start of its operation, then was descheduled in the middle of it. p, checking one announcement per operation, reaches q's.
2. p sends q a signal. Brown's design relies on Linux running q's handler before q takes any other step, so p can proceed as if q were quiescent without waiting.
3. When q next runs, its handler sees it was interrupted while non-quiescent: it marks itself quiescent and performs siglongjmp to recovery code.
4. Recovery: if q had announced a descriptor for its operation, another process may have started helping it, so q calls the idempotent help routine; otherwise it simply restarts the operation's body.

The bound and the cost, from Brown's paper: with DEBRA+, at most $O(mn^2)$ records wait to be freed, for $n$ processes and $m$ a small constant for most data structures. On a balanced binary search tree the overhead was 10 percent on average and 28 percent at worst across thread counts, operation mixes and contention levels, and it outperformed a highly tuned hazard pointer implementation by 75 percent on average. The catch is the recovery code: operations must be split into a quiescent preamble (allocation and other non-reentrant work), a body that may be interrupted at any point, and a quiescent postamble that retires records.

**Reference counting, done properly.** Lesson 1 traced why Valois's lock-free counts need type-stable memory: the counter can be incremented after the node is released, so that memory must stay a node forever. Detlefs et al. fixed the race with DCAS, a compare-and-swap on two independent words that most hardware lacks, updating a pointer and a count together so the count never falls below the true number of references; freed memory still cannot go back to the operating system. And every scheme of this kind makes readers write a counter on every node they visit, which Michael names its most important disadvantage. Folly's answer is to combine: its hazard pointers add link counting for linked structures, with no extra overhead for readers. Folly's own header summarizes atomic `shared_ptr`: automatic and independent of thread-local data, but with high reader and writer overhead and contention.

The whole course in one list, per scheme: read-side cost, garbage held by one stalled thread, what the programmer must write, and where it ships.

- **RCU / QSBR**: nothing, or a per-task counter in preemptible kernels; unbounded; read-lock calls plus quiescent states; the Linux kernel, liburcu, C++26 `<rcu>`.
- **EBR**: fences per operation, not per node; unbounded; pin and unpin; crossbeam-epoch.
- **Hazard pointers**: a fence per node, or an asymmetric fence; at most $NR$ nodes; protect and validate every node; Folly, C++26 `<hazard_pointer>`.
- **Hazard eras, IBR**: a fence only when the epoch moved; blocks alive during the stalled interval; operation brackets and read wrappers, plus a birth epoch per block; research papers.
- **DEBRA+**: $O(1)$ amortized per operation; $O(mn^2)$; signal-safe recovery code; research paper.

> **warn:** Robust is not free. Hazard eras and IBR need a birth epoch in every block and wrappers around every pointer read; DEBRA+ needs recovery code that is correct when interrupted anywhere in an operation's body, and signals delivered to your threads. None of these appear in the mainstream libraries above.

> **key:** The stalled-thread weakness of EBR is a partly solved problem. Reserve time intervals instead of single epochs (hazard eras, IBR) and a stalled thread holds only what existed while it read; neutralize the staller (DEBRA+) and the epoch moves on. Each pays with more API burden or recovery code.

**Quiz:** Under IBR, thread T reserved the interval [4, 6] and stalled. Which retired block can be freed?
A. Born 2, retired 5
B. Born 5, retired 9
C. Born 7, retired 8
D. Born 6, retired 6

*Answer:* C. Born 7, retired 8. A block is kept if its lifetime overlaps [4, 6]. Born 2 retired 5, born 5 retired 9 and born 6 retired 6 all overlap. Born 7 retired 8 was created after T's last reserved epoch, so T cannot hold a reference to it, and it is freed.

**Quiz:** What does DEBRA+ need from the data structure that plain EBR does not?
A. A double-width CAS for every pointer
B. A birth epoch stored in every node
C. Hazard pointer slots for every node it visits
D. Recovery code, so a neutralized operation can help or restart, with allocation and retiring kept in quiescent sections

*Answer:* D. Recovery code, so a neutralized operation can help or restart, with allocation and retiring kept in quiescent sections. Neutralizing jumps a thread out of the middle of its operation with siglongjmp. That is only safe if the body can be abandoned at any point and resumed by recovery code, which is why non-reentrant work moves to the quiescent preamble and postamble. Birth epochs belong to hazard eras and IBR.

**Quiz:** A C++ library team wants bounded garbage under preemption, reads that rarely fence, and no signal handlers in user threads. Of these four, which scheme matches best?
A. Interval-based reclamation
B. Classic EBR
C. DEBRA+
D. QSBR

*Answer:* A. Interval-based reclamation. IBR is robust (a stalled thread holds only blocks alive in its interval) and fences only when the epoch moved since the last read. EBR and QSBR are not robust, and DEBRA+ is robust only by signalling threads, which the team rules out. Outside these four, hazard pointers with Folly's asymmetric fence would also fit.

## Sources

- [Michael: Hazard Pointers, IEEE TPDS 2004 (PDF)](https://web.archive.org/web/20241126235718/https://www.cs.otago.ac.nz/cosc440/readings/hazard-pointers.pdf)
- [Fraser: Practical lock-freedom, sec. 5.2.3 (PDF)](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.pdf)
- [Hart, McKenney, Brown: Making Lockless Synchronization Fast (PDF)](http://www.rdrop.com/users/paulmck/RCU/hart_ipdps06.pdf)
- [P2530R3: Hazard Pointers for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2530r3.pdf)
- [cppreference: header <hazard_pointer>](https://en.cppreference.com/w/cpp/header/hazard_pointer.html)
- [Folly Hazptr.h: hazard pointer overview and API](https://github.com/facebook/folly/blob/main/folly/synchronization/Hazptr.h)
- [Folly HazptrDomain.h: reclamation thresholds](https://github.com/facebook/folly/blob/main/folly/synchronization/HazptrDomain.h)
- [Folly AsymmetricThreadFence.h](https://github.com/facebook/folly/blob/main/folly/synchronization/AsymmetricThreadFence.h)
- [crossbeam-epoch documentation](https://docs.rs/crossbeam-epoch/latest/crossbeam_epoch/)
- [crossbeam-epoch source: internal.rs](https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-epoch/src/internal.rs)
- [Clang: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
- [kernel.org: What is RCU?](https://docs.kernel.org/RCU/whatisRCU.html)
- [kernel.org: Using RCU to protect read-mostly linked lists](https://docs.kernel.org/RCU/listRCU.html)
- [Linux source: include/linux/rculist.h](https://github.com/torvalds/linux/blob/master/include/linux/rculist.h)
- [kernel.org: RCU and unloadable modules (rcu_barrier)](https://docs.kernel.org/RCU/rcubarrier.html)
- [kernel.org: A tour through TREE_RCU's data structures](https://docs.kernel.org/RCU/Design/Data-Structures/Data-Structures.html)
- [kernel.org: A tour through RCU's requirements](https://docs.kernel.org/RCU/Design/Requirements/Requirements.html)
- [kernel.org: TREE_RCU expedited grace periods](https://docs.kernel.org/RCU/Design/Expedited-Grace-Periods/Expedited-Grace-Periods.html)
- [kernel.org: Using RCU's CPU stall detector](https://docs.kernel.org/RCU/stallwarn.html)
- [Userspace RCU (liburcu)](https://liburcu.org/)
- [liburcu README: flavors and API](https://github.com/urcu/userspace-rcu)
- [P2545R4: Read-Copy Update (RCU) for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2545r4.pdf)
- [Wen et al.: Interval-Based Memory Reclamation, PPoPP 2018 (PDF)](https://www.cs.rochester.edu/u/scott/papers/2018_PPoPP_IBR.pdf)
- [Brown: Reclaiming memory for lock-free data structures: there has to be a better way (DEBRA)](https://arxiv.org/abs/1712.01044)
