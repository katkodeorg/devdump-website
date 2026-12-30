# The ABA problem and tagged pointers

Why a CAS that sees the same value can still corrupt a lock-free structure, where ABA hides beyond the stack, a lab that reproduces and fixes it, and the defenses: tags, wide CAS, LL/SC, reclamation.

Concurrency and memory · Advanced · 7 lessons · about 88 minutes · https://devdump.katkode.com/courses/aba-problem

Why it matters: ABA is a bug that shows up in CAS-based lock-free stacks.

Prerequisites: [Lock-free stacks and queues: Treiber, Michael-Scott, Vyukov](https://devdump.katkode.com/courses/lock-free-stacks-queues.md)

## What you will learn

- Explain step by step how an A to B to A interleaving makes a Treiber pop corrupt the stack
- Spot ABA in queues, node pools, index rings, state words and descriptors, and name designs that rule it out
- Trace a tagged-pointer CAS and compute when a b-bit tag can wrap at a given update rate
- Choose between 128-bit CAS, spare pointer bits and array indices for storing the tag
- Reproduce ABA deterministically with a stall hook, then verify that a lock-free 16-byte tagged CAS fixes it
- Explain why LL/SC avoids ABA in principle and why constrained loops limit it in practice
- Pick an ABA defense for a type-stable pool, a malloc-backed node, an index ring or a kernel list

## Lesson 1: How a stale CAS corrupts a lock-free stack

Recall the Treiber stack from the previous course: one shared word, `Top`, points at the first node, and every operation is a retry loop around **compare-and-swap** (CAS). CAS takes an address, an expected value and a new value. It writes the new value only if the location still holds the expected value, and reports whether it did.

Pop reads `Top` into a local `t`, reads `n = t->next`, then tries `CAS(&Top, t, n)`. If another thread changed `Top` in between, the CAS fails and the loop retries.

```
struct Node { int value; std::atomic<Node*> next; };
std::atomic<Node*> top{nullptr};

Node* pop() {
  Node* t = top.load();
  while (t != nullptr) {
    Node* n = t->next.load();          // read the successor
    if (top.compare_exchange_weak(t, n))
      return t;                        // we removed t
    // on failure, t now holds the current top; retry
  }
  return nullptr;
}
```
*The naive pop. It looks correct, and under most interleavings it is.*

The hidden assumption is in the CAS. It answers "does `Top` hold the same *value* I read?", not "has nobody touched `Top` since I read it?". Those questions differ when a value can leave and come back.

That is the **ABA problem** from the previous course, in the words of Maged Michael and Michael Scott's 1996 paper on their lock-free queue: a thread reads value A from a shared location, other threads change it to B and then back to A, and the first thread's CAS succeeds when it should not. With pointers, "back to A" happens whenever a node's memory is reused at the same address: pushed again from a free list (a list of popped nodes kept for reuse instead of being freed), or handed out again by the allocator after a free.

**Predict:** The previous course freed B in this trace; here T2 keeps it. Stack: Top, A, B, C. T1 reads t = A and n = B, then stalls. T2 pops A, pops B, and pushes A back (reusing node A). T1 wakes up and runs CAS(&Top, A, B). Does it succeed, and what does the stack look like afterwards?

*Answer:* It **succeeds**, because `Top` holds A again. T1 installs B as the new top and returns node A. Getting A is harmless by itself: T1 simply takes the item T2 just pushed. The damage is B. T2 popped it and still owns it, yet it is back on the stack, so the stack reads Top, B, C and B will be handed out a second time. Nothing crashed; the structure is silently wrong. Keeping B removes the previous course's use-after-free and leaves the pure logic bug, which is what the lab in lesson 5 reproduces.

**Animation: The A to B to A interleaving on a Treiber stack**
1. Initial stack Top, A, B, C. T1 has read t = A and n = B and is about to CAS, but it gets descheduled.
2. T2 pops A: its CAS moves Top from A to B. Node A now belongs to T2 (row below = off the stack).
3. T2 pops B as well. Top now points at C. Both A and B are off the stack.
4. T2 pushes node A again (same address, new contents), so A.next = C and Top = A. The value in Top is back to A.
5. T1 resumes. CAS(&Top, A, B) compares only the value, sees A, and succeeds. T1 returns A, but Top now points at B, which T2 still owns, so B will be popped twice.

Notice what the bug needs: T1 must stall in a window of a few instructions, between reading `t->next` and its CAS, while other threads pop at least twice and recycle the very address T1 holds. That is why ABA is rare in tests and real in production, where threads get preempted at arbitrary instructions.

Also notice which operation is at risk. Michael's hazard pointer paper points out that in this stack only **pop's** CAS is ABA-prone. Push writes `node->next` into a node the pushing thread owns, so a stale `Top` just makes its CAS fail or link correctly.

> **key:** CAS checks *equality of value*, not *absence of change*. Any algorithm that reads a pointer, computes from what it points to, and then CASes on that pointer is wrong if the pointed-to node can be recycled in between.

**Quiz:** In the naive pop, which step makes the algorithm ABA-prone?
A. Reading Top with an atomic load instead of a lock
B. Using the successor n, read from t before the CAS, as the new value of a CAS that only compares t
C. Calling compare_exchange_weak, which can fail spuriously
D. Returning t to the caller after the CAS

*Answer:* B. Using the successor n, read from t before the CAS, as the new value of a CAS that only compares t. The CAS validates only that Top still equals t. The value n was computed from t's contents earlier and may be stale if t was popped and pushed back. Spurious failures of the weak form just cause a retry; they never cause a wrong success.

**Quiz:** Suppose your stack never frees or reuses a popped node (it just leaks them). Can the interleaving above still corrupt it?
A. Yes, because CAS always compares values
B. Yes, because Top can wrap around
C. No, because Top can hold address A again only if node A is pushed again, which never happens

*Answer:* C. No, because Top can hold address A again only if node A is pushed again, which never happens. After A is popped, the only way Top can equal A again is to push the node at address A. With no reuse, a stale CAS expecting A always fails. This is the observation behind safe memory reclamation in the last lesson. Leaking is not a real solution, but it shows that reuse is the trigger.

## Lesson 2: ABA beyond the stack, and designs that rule it out

The first lesson's bug had three ingredients. A thread **reads** a shared word, **computes** something from what it read (there, `t->next`), and then **CASes**, expecting the word to be unchanged. Dechev, Pirkelbauer and Stroustrup's 2010 paper on ABA defines it in those terms: a *false positive* CAS, one that succeeds although the location was changed in between. They call a design **ABA-free** when that cannot corrupt it, either because it cannot happen or because it is harmless.

Any code with the read, compute, CAS shape can have ABA. This lesson finds it in four more places, then looks at designs that avoid the shape altogether.

**1. The Michael-Scott queue.** Recall from the previous course that `Head`, `Tail` and every node's `next` are counted pointers `<ptr, count>`, because each is the target of some CAS. Here is the CAS a missing count would let through. A dequeuer reads `head` and `next`, copies the value out of `next` (line D12), and only then CASes `Head` from `head` to `next` (D13). The paper lets dequeued nodes be reused by later enqueues, so if `Head` returns to the same node, that CAS installs a stale successor.

**Animation: Michael-Scott dequeue with and without counts (simplified)**
1. Queue: H (the dummy), N holding x, M holding y. T1 dequeues: it reads head = H and next = N, copies x (line D12), then stalls before its CAS on Head (D13).
2. T2 dequeues twice and gets x and y. M is the new dummy; H and N go to the free list (a Treiber stack in the paper, so last in, first out: N on top).
3. T2 enqueues z and w. The free list hands back N, then H, so the same two addresses rejoin the queue.
4. T2 dequeues z and w. H is the dummy again and Head points at it. The pointer matches what T1 read; only the count (0 then 4) records the four CASes.
5. Without counts, T1's CAS(Head, H, N) succeeds. Head now points at N, a node on the free list, and T1 returns x, which T2 already returned.
6. With counts, T1 expects {H, 0} but finds {H, 4}, so the CAS fails. T1 retries, sees that H is the only node, and correctly reports the queue empty.

**2. Node pools.** A common answer to reuse is to keep popped nodes in a pool instead of freeing them. But a lock-free pool is itself a stack of free nodes with a CAS on its head, so it has exactly the Treiber pop's ABA, moved into the allocator. Boost.Lockfree's freelist shows the consequence: its pool head is a `tagged_ptr`, and allocating pops it with `compare_exchange_weak` to `{next, tag + 1}`.

**3. Index-based structures.** Indices do not remove ABA: an index that comes back is the same as an address that comes back. Take a ring of 8 slots whose consumer position is stored modulo 8. A consumer reads `head = 3` and slot 3's item, then stalls. Others consume 8 items, so `head` is 3 again with a new item in slot 3. The stale `CAS(head, 3, 4)` succeeds: the old item is returned twice and the new one is skipped. Boost's array-based freelist pairs its 16-bit index with a 16-bit tag for this reason.

**4. ABA without pointers.** The word need not be a pointer. A worker slot's state goes IDLE, BUSY, IDLE. T1 reads IDLE and the slot's buffer, builds a job for that buffer and stalls. T2 claims the slot, swaps in another buffer, finishes and sets IDLE. T1's `CAS(state, IDLE, BUSY)` succeeds, and its job targets a buffer that is gone. Had T1 read nothing else before the CAS, the same A to B to A would be harmless: ABA hurts only when the CAS's success vouches for data read earlier. The fix is a generation counter beside the state, in the same word.

**Descriptors.** To change two locations, designs such as Dechev and colleagues' lock-free vector publish a *descriptor*, a record saying "change location L from A to B" that any thread can find and complete (helping, from the previous course).

Their Table 2 traces the ABA. A helper reads the descriptor while its write is pending. The owner completes it, so L goes from A to B. Another thread writes A back into L. The late helper's `CAS(L, A, B)` then succeeds and applies the write a second time, overwriting the other thread's update.

Their fix makes the expected value unique. Step 1 first stores a pointer to the descriptor object itself into L. No other thread can ever write that value there, because descriptors are memory-managed and never reused while referenced, so a helper's CAS on it cannot be fooled.

> **warn:** "We use indices, not pointers" and "it is only a state flag" are not ABA defenses. Ask the general question instead: between my read and my CAS, can the word leave and come back while something I computed from it goes stale?

**Designs that rule ABA out.** The cheapest fix is an API where the shape cannot be fooled. The Linux kernel's `llist.h`, a lock-less singly linked list, states the rules in a table. `llist_add` (push with a loop around `cmpxchg`, the kernel's CAS) never needs a lock. `llist_del_all` takes the whole list with one `xchg` and needs no lock against adds or other `llist_del_all` calls. `llist_del_first` (pop one with a CAS loop) is safe alongside any number of adds, but needs a lock against `llist_del_first` or `llist_del_all` in another consumer. The header gives the reason: a `del_first, add, add` sequence in another consumer can change `first->next` while leaving `first` the same.

**Animation: The llist.h trace on a 3-node list**
1. List A, B, C. Consumer T1 is inside llist_del_first: it has read entry = A and next = B and is preempted before its cmpxchg.
2. A second consumer, T2, runs llist_del_first and removes A. first now points at B.
3. A producer adds D: first = D and D.next = B.
4. T2 is done with A and adds it again: first = A, A.next = D. first holds A, as T1 saw, but A's next is now D, not B.
5. T1 resumes. cmpxchg(first, A, B) succeeds, so first = B. T1 returns A, and D, which a producer added, is no longer reachable.
6. Same start with one consumer: only T1 removes nodes, so A stays on the list and A.next cannot change. Producers add D and E; first becomes E, T1's cmpxchg expecting A fails, and it retries.

**Pop-all by exchange.** `llist_del_all` is `xchg(&head->first, NULL)`: it swaps in an empty list and returns whatever was there. It compares nothing, so there is no expected value to fool, and the consumer then walks its private chain. Michael and Scott note the same of Mellor-Crummey's queue: it needs no ABA precautions because its CAS follows a fetch-and-store (an atomic exchange) instead of a plain read, though that also makes it blocking.

**Counters that only grow.** A value that never repeats cannot come back. Chase and Lev's deque never decrements `top`, so it needs no tag. Vyukov's bounded queue uses positions that only increase and per-cell sequence numbers that advance each lap (see lock-free-stacks-queues). A 64-bit counter bumped once per operation at 4 billion operations per second wraps in about 146 years ($2^{64} / (4 \times 10^9)$ s). Chase and Lev quote at least 64 years: resizing can advance their indices by up to 2 per operation, so they count $2^{63}$ operations at $2^{32}$ per second, with a year as $2^{25}$ s.

> **key:** ABA needs a read, a computation from it, and a CAS on a value that can return. Remove any one and it is gone: a single remover, an exchange that compares nothing, or a value that never repeats (a growing counter, a unique descriptor pointer).

**Quiz:** Many producers push onto a Treiber-style list with a CAS loop. Which consumer setup needs a tag, or a lock, on its pop CAS?
A. One consumer thread that pops one node at a time
B. Any number of consumers that each take the whole list with exchange(nullptr)
C. No consumer runs until every producer has joined, then one thread drains the list
D. Two consumer threads that each pop one node at a time with a CAS

*Answer:* D. Two consumer threads that each pop one node at a time with a CAS. With two one-at-a-time consumers, one can remove the node another is looking at and a producer can add it back, which is the llist.h del_first, add, add trace. A single remover keeps its node on the list, so the node's next cannot change while it is first. Exchange compares nothing, and a drain after the producers join has no concurrency at all.

**Quiz:** A bounded ring stores its consumer position modulo the capacity (8) and claims slots with a CAS on that position. Which change removes the ABA without adding a separate tag?
A. Keep the position as a 64-bit counter that only increases, and compute the slot as position mod 8
B. Make the capacity a power of two
C. Use compare_exchange_strong instead of compare_exchange_weak
D. Put a memory fence before the CAS

*Answer:* A. Keep the position as a 64-bit counter that only increases, and compute the slot as position mod 8. A position that only grows never returns to a value a stalled thread read, so the stale CAS fails; the slot is still found with a modulo. This is how Vyukov's queue and Chase-Lev's top work. Capacity, CAS strength and fences do not change the fact that 3 can come back as 3.

## Lesson 3: Tagged pointers: a version counter beside the pointer

The previous course met this fix as counted pointers; this lesson pins down its rules and limits. It comes from IBM's System/370 documentation, which is also where Michael says ABA was first reported. Make the shared word a pair, **{pointer, tag}**, where the tag is a counter. Michael and Scott describe the rule: always read the counter together with the pointer, compare both in the CAS, and increment the counter in every successful CAS.

Now "the same value" means "the same pointer *and* the same version". A recycled address comes back with a larger tag, so the stale CAS fails.

```
struct Node { int value; std::atomic<Node*> next; };
struct TaggedPtr { Node* ptr; std::uint64_t tag; };   // 16 bytes
std::atomic<TaggedPtr> top{TaggedPtr{nullptr, 0}};

Node* pop() {
  TaggedPtr old = top.load();                 // pointer and tag together
  while (old.ptr != nullptr) {
    TaggedPtr desired{old.ptr->next.load(), old.tag + 1};
    if (top.compare_exchange_weak(old, desired))
      return old.ptr;
    // failure reloaded old (both fields); retry
  }
  return nullptr;
}
```
*Tagged pop. Push also writes {node, old.tag + 1}. compare_exchange compares the whole 16-byte object.*

**Animation: Replaying the same interleaving with a tag**
1. T1 reads Top = {A, 0} and n = B, then stalls. Its CAS will expect exactly {A, 0}.
2. T2 pops A. Its successful CAS writes {B, 1}: the tag goes up by one.
3. T2 pops B: Top = {C, 2}.
4. T2 pushes node A again. The pointer is back to A, but the push CAS also bumped the tag: Top = {A, 3}.
5. T1 resumes and runs CAS(Top, {A, 0}, {B, 1}). Pointers match, tags do not (0 vs 3), so the CAS fails. Nothing is corrupted.
6. The failed CAS reloads {A, 3}. T1 rereads n = C and CASes to {C, 4}, correctly popping A.

$$
\text{CAS succeeds} \iff (p_{\text{now}} = p_{\text{seen}}) \land (g_{\text{now}} = g_{\text{seen}}), \qquad g_{\text{now}} = (g_{\text{seen}} + k) \bmod 2^{b}
$$
*p is the pointer, g the tag, k the number of successful CASes since the read, b the tag width. A stale CAS can only succeed if k is a multiple of 2^b.*

The tag does not need to be unique forever. It only needs to differ from the value a stalled thread is holding. With a $b$-bit tag, that fails only if exactly a multiple of $2^b$ successful updates happen while the thread is stalled *and* the same pointer is on top again. Michael and Scott are careful here: counters do "not guarantee that the ABA problem will not occur, but it makes it extremely unlikely". The next lesson puts numbers on "extremely".

> **warn:** A tag protects the CAS, not the read before it. In the pop above, `old.ptr->next` is read from a node that may already have been popped by someone else. That is safe only if popped nodes stay mapped and readable, for example on a type-stable free list (nodes reused only as nodes, never freed). Michael notes that the IBM tag method "hinders memory reclamation for arbitrary reuse": you cannot return such nodes to the OS while a thread may still dereference them.

> **key:** Tagged pointer = pointer plus a counter compared and swapped as one unit, bumped on every successful CAS. It turns "same value" into "same value and same version".

**Quiz:** A thread reads Top = {A, 7} and stalls. Meanwhile other threads perform 5 successful CASes, and the last one leaves node A on top again. What does the stalled thread's CAS see, and what happens?
A. {A, 12}: it fails, then reloads and retries
B. {A, 7}: it succeeds, because the pointer matches
C. {A, 8}: it fails, because only pushes bump the tag

*Answer:* A. {A, 12}: it fails, then reloads and retries. Every successful CAS bumps the tag, so after 5 of them the word holds {A, 12}. The expected {A, 7} no longer matches, the CAS fails, and compare_exchange reloads the current {A, 12} for the retry.

**Quiz:** Spot the bug: the shared word is {ptr, tag}, 16 bytes. To avoid a 16-byte instruction, a developer's pop runs a 64-bit CAS on the pointer half only, then writes tag + 1 into the tag half with a separate atomic store. What goes wrong?
A. Nothing: the tag is still bumped on every successful pop
B. The CAS never looks at the tag, so a recycled pointer passes it exactly as in the untagged stack; the tag is written but never checked
C. The tag now wraps twice as fast

*Answer:* B. The CAS never looks at the tag, so a recycled pointer passes it exactly as in the untagged stack; the tag is written but never checked. Michael and Scott's rule is to read the counter with the pointer and compare both in the same CAS. A tag that is only written protects nothing: the A to B to A interleaving fools the pointer-only CAS. Between the two writes, other threads can also see the new pointer paired with the old tag.

## Lesson 4: Finding room for the tag: wide CAS, spare bits, indices

The tag must be compared in the same atomic instruction as the pointer, so it has to live in the same machine word. On a 64-bit machine a pointer already fills a word. Michael and Scott list the two classic answers: use a **double-word CAS**, or replace pointers with **array indices** small enough to share a word with a counter. A third, common in practice, is to hide the tag in pointer bits the hardware does not use.

**Double-width CAS.** On x86-64 the instruction is `CMPXCHG16B`, short for compare and exchange 16 bytes, and the `LOCK` prefix in front makes it atomic with respect to other cores. Its operands live in 64-bit registers used in pairs: RDX:RAX means one 128-bit value whose high half is in register RDX and low half in RAX. `LOCK CMPXCHG16B` compares the 16-byte memory operand with RDX:RAX and, if equal, stores RCX:RBX; otherwise it loads the memory into RDX:RAX. The operand must be 16-byte aligned. This gives a full 64-bit pointer plus a 64-bit tag. In C++, a 16-byte `std::atomic` may or may not compile to this instruction depending on compiler and flags, so check `is_lock_free()` rather than assuming: it reports whether the atomic is guaranteed lock-free (with GCC and libatomic it can be false even when the instruction is used), and false means assume a hidden lock, which would make the stack no longer lock-free.

**Array indices.** Allocate nodes from a fixed array and link them by 32-bit index. A 32-bit index plus a 32-bit counter fit in one 64-bit word, so an ordinary 64-bit CAS suffices.

**Spare pointer bits.** The Linux x86-64 memory map says the architecture defines 64-bit virtual addresses, but implementations support 48 or 57 bits, and the bits above are copies of the top implemented bit. The 48 and 57 come from paging, the way the CPU translates a virtual address: the low 12 bits are the offset inside a 4 KB page (2 to the 12 is 4096), and each level of the page-table tree consumes 9 more bits to pick one of 512 entries. Four levels give 12 + 4 times 9 = 48 bits, and five levels give 12 + 5 times 9 = 57 bits. User space gets the lower half of that range. With 4-level paging, user space is the lowest 128 TB (addresses below $2^{47}$), so the top 16 bits of a user pointer are zero. Boost.Lockfree (the lock-free containers in C++'s Boost libraries) has a compressed `tagged_ptr` that uses exactly this: a 16-bit tag in the top bits and the mask `0xffffffffffff` (48 bits) for the pointer. Alignment frees low bits too: a 16-byte aligned node always has 4 zero low bits.

**Animation: Packing a tag into a 64-bit user pointer (one cell = 4 bits)**
1. A 16-byte aligned user pointer, 0x7f3a5c1e40a0, under 4-level paging. The top 4 hex digits (16 bits) are always zero for user space.
2. Store tag 3 in the top 16 bits. The word is now 0x00037f3a5c1e40a0. One 64-bit CAS compares pointer and tag together.
3. Before dereferencing, mask with 0xffffffffffff to recover the pointer. The low hex digit is always 0 here because the node is 16-byte aligned: 4 more spare bits.
4. Tag 0xffff plus one wraps to 0x0000. After 65,536 successful CASes the word can repeat exactly.
5. With 5-level paging, user space can grow to 56 bits. A pointer like 0x00ab12cd5c1e40a0 uses bits the tag scheme assumed were free; only the top 8 remain.

> **warn:** Spare-bit tricks depend on the address space. The kernel's 5-level paging notes say some JIT compilers store information in high pointer bits, which collides with valid pointers once 56-bit addresses exist. So Linux does not hand out user addresses above 47 bits unless a program asks with a high `mmap` hint, an address above 47 bits passed to `mmap`, the system call that maps memory. A library that packs a 16-bit tag silently breaks in a process that opts in.

**Hardware that ignores the tag byte.** On AArch64, Linux sets Top Byte Ignore (TBI) for user space: the CPU ignores bits 63 to 56 of a user data address when it translates it. A program can keep a tag in that byte and dereference the pointer without masking it, which x86-64 does not allow by default (Intel's opt-in Linear Address Masking is a newer exception); there the mask-before-use rule above applies.

The kernel is stricter than the CPU. Pointers passed to system calls must have a zero top byte unless the thread opts in to the tagged address ABI with `prctl(PR_SET_TAGGED_ADDR_CTRL, ...)`, and even then `mmap`, `brk` and a few others need untagged pointers. The byte is also not free for everyone: the Memory Tagging Extension (MTE) takes its tag from bits 59 to 56, and the HWASan sanitizer uses the top byte too, so a library cannot assume the bits are unclaimed.

**How fast does a tag wrap?** Use a simple model: the contended word sees $r$ successful CASes per second. A $b$-bit tag returns to the same value every $2^b / r$ seconds. A stalled thread is fooled only if it sleeps through an exact multiple of that period and finds the same pointer on top, but the period tells you how long a stall must be before that is even possible.

$$
T_{\text{wrap}} = \frac{2^{b}}{r}, \qquad b = 16,\ r = 10^{7}\,\text{s}^{-1} \;\Rightarrow\; T_{\text{wrap}} = \frac{65536}{10^{7}}\,\text{s} \approx 6.6\ \text{ms}
$$
*r = 10 million successful CASes per second is an assumed, heavily contended rate for illustration.*

**Predict:** Keep r = 10 million CASes per second. How long until a 32-bit tag wraps? And a 64-bit tag?

*Answer:* 32-bit: $2^{32} / 10^7 \approx 429.5$ s, about 7.2 minutes. 64-bit: $2^{64} / 10^7 \approx 1.84 \times 10^{12}$ s, roughly 58,000 years. A 16-bit tag wraps in 6.6 ms, which is within reach of an ordinary preemption or page fault. That is why 128-bit CAS with a full 64-bit tag is the conservative choice.

**Animation: Time until a b-bit tag repeats**
1. At 10 million CASes per second, a 16-bit tag repeats every 6.6 ms. A thread preempted for longer could in principle see its old tag again.
2. 32 bits stretch that to about 7 minutes, still conceivable for a stopped or swapped-out thread.
3. A 64-bit tag in a 128-bit CAS needs about 58,000 years at the same rate. Drag the slider to see how each bit doubles the period.

**Quiz:** You build a lock-free stack for a long-running x86-64 Linux server that may map memory above 47 bits and runs millions of operations per second. Which tagging scheme fits best?
A. 16-bit tag in the top pointer bits, as in a compressed tagged_ptr
B. A 4-bit tag in the low alignment bits
C. No tag: ABA is too rare to matter
D. A 64-bit tag beside a full pointer, swapped with CMPXCHG16B on a 16-byte aligned word

*Answer:* D. A 64-bit tag beside a full pointer, swapped with CMPXCHG16B on a 16-byte aligned word. High bits may hold real address bits once the process uses addresses above 47 bits, and a 4-bit or 16-bit tag wraps within microseconds to tens of milliseconds at millions of CASes per second. A full 64-bit tag in a double-width CAS keeps all pointer bits and makes wraparound practically impossible.

**Quiz:** Your nodes come from a pool of at most 4 billion entries. Which layout lets you avoid both double-width CAS and spare pointer bits?
A. 32-bit array index and 32-bit tag in one 64-bit word
B. 64-bit pointer and 64-bit tag
C. 48-bit pointer and 16-bit tag

*Answer:* A. 32-bit array index and 32-bit tag in one 64-bit word. This is the array-index option from Michael and Scott: an index into a node array needs only 32 bits for up to 2^32 nodes, leaving 32 bits for the counter, and an ordinary 64-bit CAS covers both.

## Lesson 5: Build it: reproduce ABA, then fix it with a 16-byte tagged pointer

ABA hides from stress tests because it needs a stall inside a window a few instructions wide while other threads recycle the exact node the stalled thread holds. So this lab does not wait for the bad interleaving; it forces it. A **test hook**, a call placed between reading `t->next` and the CAS, parks the popping thread on a semaphore until a second thread has run a fixed script. Every run then takes the same path, so the bug reproduces every time, and so does the fix.

The program (about 140 lines of C++20) has four versions of one stack: no tag, a 4-bit and a 16-bit tag packed into a 64-bit word, and a 64-bit tag beside the pointer in a 16-byte word.

```
struct Node { int value; std::atomic<Node*> next{nullptr}; };

// Test hook: the thread with stall_me set parks between reading
// t->next and its CAS, until the main thread lets it go.
std::binary_semaphore stalled{0}, resume{0};
thread_local bool stall_me = false;
void maybe_stall() {
  if (stall_me) { stall_me = false; stalled.release(); resume.acquire(); }
}

struct Naive {
  std::atomic<Node*> top{nullptr};
  void push(Node* n) {
    Node* t = top.load();
    do { n->next.store(t); } while (!top.compare_exchange_weak(t, n));
  }
  Node* pop() {
    Node* t = top.load();
    while (t) {
      Node* n = t->next.load();
      maybe_stall();                    // the ABA window, held open
      if (top.compare_exchange_weak(t, n)) return t;
    }
    return nullptr;
  }
};
```
*The naive stack plus the hook. C++20's std::binary_semaphore gives a two-step handshake: T1 signals that it is parked, then waits to be released.*

The main thread plays T2. It runs the first lesson's interleaving: pop A and return it to the pool, pop B and keep it, then push a new item, for which the pool hands back node A. Script 16 adds a node D and six pop-push pairs of A, so T2 makes exactly 16 successful CASes and leaves A on top.

Then comes the check that makes the bug visible: every item still owed must come out exactly once, through T1's pop or by draining the stack afterwards. A duplicate or a missing item prints CORRUPT.

```
// Stack A(1), B(2), C(3). T1 pops and parks inside the window.
s.push(&C); s.push(&B); s.push(&A);
std::thread t1([&] { stall_me = true; t1_got = s.pop(); });
stalled.acquire();             // T1 now holds t = A, n = B

Node* a = s.pop();             // T2 pops A (item 1), returns it to the pool
Node* b = s.pop();             // T2 pops B (item 2) and keeps it
if (script == 16) { D.value = 5; s.push(&D); }
a->value = 4; s.push(a);       // the pool hands A out again for item 4
if (script == 16)              // 12 more CASes; A ends on top each time
  for (int i = 0; i < 6; ++i) { Node* x = s.pop(); s.push(x); }

resume.release(); t1.join();   // T1 runs its stale CAS now
// Check: T1's item plus everything drained must equal the items
// still owed, {4, 3} (script 3) or {5, 4, 3} (script 16).
while (Node* n = s.pop()) out.push_back(n->value);
```
*The T2 script, condensed from the full program (which also counts CASes and retries and runs each stack type).*

**Predict:** Script 3 is the first lesson's trace, with three CASes by T2. Script 16 makes 16 CASes and ends with A on top. For each script, which of the four stacks (no tag, 4-bit, 16-bit, 128-bit) end CORRUPT?

*Answer:* Script 3: only the naive stack. Script 16: the naive stack **and** the 4-bit tag. The three initial pushes leave the tag at 3, so T1 expects tag 3. Script 3 moves it to 6, and every tag catches that. Script 16 moves it to 19, and a 4-bit tag stores 19 mod 16 = 3: the same pointer with the same tag. The output below shows it.

```
$ clang++ -std=c++20 -O2 aba_lab.cpp -o aba_lab && ./aba_lab
naive      script  3: T2 made  3 CASes; T1 retries 0, got 4; drained: 2 3  CORRUPT
4-bit tag  script  3: T2 made  3 CASes; T1 retries 1, got 4; drained: 3  OK
16-bit tag script  3: T2 made  3 CASes; T1 retries 1, got 4; drained: 3  OK
128-bit    script  3: T2 made  3 CASes; T1 retries 1, got 4; drained: 3  OK
naive      script 16: T2 made 16 CASes; T1 retries 0, got 4; drained: 2 3  CORRUPT
4-bit tag  script 16: T2 made 16 CASes; T1 retries 0, got 4; drained: 2 3  CORRUPT
16-bit tag script 16: T2 made 16 CASes; T1 retries 1, got 4; drained: 5 3  OK
128-bit    script 16: T2 made 16 CASes; T1 retries 1, got 4; drained: 5 3  OK
```
*Real output on arm64, identical in 50 consecutive runs. In every CORRUPT line item 2 comes out again although T2 still holds node B; in script 16 item 5 (node D) is also lost.*

**Animation: The 4-bit stack under script 16**
1. T1 loads top: node A with tag 3, because the three initial pushes each bumped the tag once.
2. T1 computes its new word from A's successor B, with tag 4, then parks in the hook.
3. T2 makes 16 successful CASes. The full tag would be 3 + 16 = 19, but only 4 bits are stored, and 19 mod 16 = 3.
4. T1's CAS compares 64 bits, finds {A, 3}, and succeeds. Top becomes B, which T2 still owns, and D drops off the stack.

$$
g_{\text{now}} = (3 + 16) \bmod 2^{4} = 3 = g_{\text{seen}}, \qquad (3 + 16) \bmod 2^{16} = 19 \ne 3
$$
*The tagged-pointer lesson's rule in action: with the same pointer back on top, a stale CAS passes exactly when the number of intervening CASes is a multiple of 2^b.*

**Making the 16-byte CAS real.** The tagged pointer lesson used `std::atomic<TaggedPtr>`, the same pattern as the previous course's counted pointers in the Michael-Scott queue; three details decide whether it is lock-free. `alignas(16)` meets the 16-byte alignment that CMPXCHG16B requires. A `static_assert` on `is_always_lock_free` makes the build fail rather than silently fall back to a lock. On x86-64, `-mcx16` lets clang use CMPXCHG16B at all: it is an optional feature with its own CPUID bit, and the instruction faults on a CPU without it, so the baseline target does not assume it. These flags are clang's. GCC is stricter: GCC 14 and 16 hand every 16-byte `std::atomic` to libatomic's `__atomic_compare_exchange_16`, so `is_always_lock_free` is false and this `static_assert` fires even on arm64, where clang emits `casp`. Build the lab with clang. The atomics-cas course covers the fallback rules.

```
struct alignas(16) TaggedPtr { Node* ptr; std::uint64_t tag; };
static_assert(std::atomic<TaggedPtr>::is_always_lock_free,
              "16-byte CAS is not lock-free here (x86-64: build with -mcx16)");

struct Tagged128 {
  std::atomic<TaggedPtr> top{TaggedPtr{nullptr, 0}};
  Node* pop() {
    TaggedPtr t = top.load();                 // pointer and tag together
    while (t.ptr) {
      TaggedPtr d{t.ptr->next.load(), t.tag + 1};
      maybe_stall();
      if (top.compare_exchange_weak(t, d)) return t.ptr;
    }
    return nullptr;
  }
  // push: d = {n, t.tag + 1}, same CAS loop as before
};

// Packed<TAG_BITS>: one 64-bit word, 48-bit pointer, tag in the top bits
// PTR_MASK = 2^48 - 1, TAG_MASK = 2^TAG_BITS - 1
static std::uint64_t pack(Node* p, std::uint64_t tag) {
  return (std::uint64_t)p | ((tag & TAG_MASK) << 48);
}
static Node* ptr(std::uint64_t w) { return (Node*)(w & PTR_MASK); }
```
*The 128-bit and packed variants, condensed. Only the type of top and the pack and unpack helpers change; the pop logic is the same.*

```
// try_swap: top.compare_exchange_weak(expected, {n, expected.tag + 1})
// on the 16-byte TaggedPtr, clang -O2 -S

// arm64, Apple default (ARMv8.1 LSE available): one instruction
    caspal  x4, x5, x2, x3, [x0]

// arm64, -mcpu=cyclone (ARMv8.0): an exclusive-pair loop
LBB0_1:
    ldaxp   x9, x8, [x0]          // load both halves, start watching
    cmp     x9, x11
    cset    w13, ne
    cmp     x8, x10
    cinc    w13, w13, ne
    cbz     w13, LBB0_3           // both equal: store the new pair
    stlxp   w13, x9, x8, [x0]     // not equal: write back what was read
    cbnz    w13, LBB0_1
    b       LBB0_4
LBB0_3:
    stlxp   w13, x2, x12, [x0]    // store {n, tag + 1}
    cbnz    w13, LBB0_1           // lost the exclusive: retry

// x86-64, -march=x86-64 -mcx16
    lock cmpxchg16b xmmword ptr [rdi]

// x86-64, -march=x86-64 without -mcx16
    call    ___atomic_compare_exchange_16
// and aba_lab.cpp stops at its static_assert:
// error: static assertion failed due to requirement
//   'std::atomic<TaggedPtr>::is_always_lock_free'
```
*Compiled with clang -O2 -S; the x86-64 lines are compile-only, not run. caspal is CASP with acquire and release semantics, the default sequentially consistent order.*

Two details in that listing. On ARMv8.1 and later the whole compare-and-swap is one `casp`-family instruction. On ARMv8.0 the compiler builds it from `ldaxp` and `stlxp`, and even when the compare fails it writes back the pair it read: Arm's pseudocode notes that only the 32-bit-pair form of the exclusive load is single-copy atomic by itself, and a successful store-exclusive is what makes the 16-byte read count as one snapshot.

Neither version uses LL/SC's write detection to defeat ABA: the exclusive load starts inside the CAS, after the program's own load of `top`. The LL/SC lesson next explains why that window matters.

> **warn:** ThreadSanitizer and AddressSanitizer report nothing on this program, although 3 of its 8 stack-and-script runs end CORRUPT. Every shared access is atomic, so there is no data race, and no memory is freed, so there is no use-after-free. ABA is a logic bug: you catch it with an invariant check and a forced schedule, not a sanitizer.

**In Rust.** The standard library's fixed-width atomics stop at `AtomicU64`; there is no stable 128-bit atomic. So the Rust version uses the array-index layout from the room-for-the-tag lesson: nodes live in a `Vec`, linked by 32-bit index, and the top word packs the index and a 32-bit tag into one `AtomicU64`. An ordinary 64-bit CAS then compares both. Two channels replace the semaphores as the hook, with the same two scripts and the same result.

```
// Rust: index in the low 32 bits, tag in the high 32, one AtomicU64.
struct Stack<const TAG_MASK: u64> { top: AtomicU64, next: Vec<AtomicU32> }

impl<const TAG_MASK: u64> Stack<TAG_MASK> {
    fn pack(idx: u32, tag: u64) -> u64 { ((tag & TAG_MASK) << 32) | idx as u64 }
    fn pop(&self, stall: &mut dyn FnMut()) -> Option<u32> {
        let mut t = self.top.load(SeqCst);
        while t as u32 != NIL {
            let n = self.next[t as u32 as usize].load(SeqCst);
            stall();                               // the test hook
            let d = Self::pack(n, (t >> 32) + 1);
            match self.top.compare_exchange_weak(t, d, SeqCst, SeqCst) {
                Ok(_) => return Some(t as u32),
                Err(cur) => t = cur,
            }
        }
        None
    }
}

// rustc -O aba.rs && ./aba   (same two scripts, two channels as the hook)
// no tag      script  3: T1 retries 0, got 4; drained [2, 3]  CORRUPT
// 4-bit tag   script  3: T1 retries 1, got 4; drained [3]  OK
// 32-bit tag  script  3: T1 retries 1, got 4; drained [3]  OK
// no tag      script 16: T1 retries 0, got 4; drained [2, 3]  CORRUPT
// 4-bit tag   script 16: T1 retries 0, got 4; drained [2, 3]  CORRUPT
// 32-bit tag  script 16: T1 retries 1, got 4; drained [5, 3]  OK
```
*Condensed from aba.rs (helpers inlined, retry counter left out); rustc 1.90 on the same machine. TAG_MASK = 0 removes the tag, 0xF keeps 4 bits, 0xFFFF_FFFF keeps 32.*

**Quiz:** Your clang x86-64 build of aba_lab.cpp fails at static_assert(std::atomic<TaggedPtr>::is_always_lock_free). What is the right fix?
A. Compile with -mcx16 so the compiler may use LOCK CMPXCHG16B, keeping the static_assert
B. Delete the static_assert; the code still compiles and runs
C. Remove alignas(16) so the struct packs tighter
D. Switch to compare_exchange_strong

*Answer:* A. Compile with -mcx16 so the compiler may use LOCK CMPXCHG16B, keeping the static_assert. Without -mcx16, the compiler calls a library routine for the 16-byte CAS, which may take a lock, so the stack would no longer be lock-free; the static_assert exists to catch exactly that. Removing the alignment breaks CMPXCHG16B's 16-byte alignment rule, and strong versus weak does not change the width.

**Quiz:** Using the 4-bit stack, T1 reads {A, tag 3} and parks. Which T2 script makes T1's stale CAS succeed?
A. 8 successful CASes, ending with A on top
B. 16 successful CASes, ending with D on top
C. 17 successful CASes, ending with A on top
D. 32 successful CASes, ending with A on top

*Answer:* D. 32 successful CASes, ending with A on top. The CAS succeeds only if both the pointer and the stored tag match. 32 is a multiple of 16, so the tag reads 3 again, and A is on top. 8 and 17 leave tags 11 and 4. 16 CASes restore the tag, but D is on top, so the pointer differs and the CAS fails.

## Lesson 6: LL/SC: watching the location instead of its value

Some architectures offer a different primitive pair: **load-linked / store-conditional** (LL/SC). Load-linked (LL) reads a location and starts watching it. Store-conditional (SC) writes a new value only if no other thread has written the location since the LL, and reports success or failure. On RISC-V (RV64 is its 64-bit version) the pair is called load-reserved (LR) and store-conditional, and the 64-bit instructions are `lr.d` and `sc.d`: LR registers a *reservation set* covering the loaded bytes, and an SC may succeed only if no store from another hart (RISC-V's word for a hardware thread) to that set can be observed between the LR and the SC. SC writes 0 to its result register on success and a nonzero value on failure.

The key difference from CAS: SC fails on *any* intervening write, even one that restores the old value.

**Animation: The same A to B to A, seen by LL/SC**
1. T1 executes LR on Top and gets A. The hardware records a reservation on the bytes of Top.
2. T2 pops A: a store to Top. That store breaks T1's reservation, whatever value it writes.
3. T2 pops B and pushes A back. Top's value is A again, exactly as T1 saw it.
4. T1 attempts SC. A CAS expecting A would succeed here; the SC fails because Top was written. T1 retries with fresh values.

The RISC-V designers cite this directly: they chose LR/SC over CAS partly because "CAS suffers from the ABA problem, which LR/SC avoids because it monitors all writes to the address". They also note the alternative, a double-wide CAS with a counter, needs an instruction that reads five registers and writes two.

So why is ABA still a topic? Because real LL/SC is restricted. Michael's 2004 paper notes that no LL/SC machine of the time (Alpha, MIPS, PowerPC) allowed nesting (starting a second LL before the first pair finished), most prohibited any memory access between LL and SC, and all could fail spuriously. RISC-V spells out a modern version: only a **constrained** LR/SC loop is guaranteed to eventually succeed. It must be at most 16 instructions, and the code between LR and SC may not contain loads, stores, backward jumps or several other instruction kinds. Unconstrained sequences "might never succeed" on some implementations.

```
# RV64 Treiber pop with LR/SC. a0 = &top; Node.next at offset 0.
retry:
    lr.d   t0, (a0)        # t = top, reserve the top word
    beqz   t0, empty
    ld     t1, 0(t0)       # n = t->next  (a load between LR and SC)
    sc.d   t2, t1, (a0)    # top = n only if no store hit the reservation
    bnez   t2, retry       # nonzero = SC failed
    mv     a0, t0          # return t
    ret
empty:
    li     a0, 0
    ret
```
*ABA-free in principle, but the ld between lr.d and sc.d makes this an unconstrained sequence with no forward-progress guarantee.*

**On Arm.** Most LL/SC code in practice runs on Arm. ARMv8.0 has only the exclusive pair, `ldxr` (load exclusive) and `stxr` (store exclusive), so the compiler builds `compare_exchange` from them: load exclusive, compare, store exclusive if equal, with a retry loop for the strong form (for one word; the 16-byte pair in the build-it listing loops even for the weak form, since only a successful store-exclusive makes it atomic). ARMv8.1 added the Large System Extensions (FEAT_LSE), with a single-instruction `cas` and `casp`, a compare-and-swap on a register pair, which the build-it lesson before this one compiles to. Either way the C++ code gets a *value* comparison, as the warning below explains.

Watching is also coarser than one word. RISC-V lets an implementation register an arbitrarily large reservation set as long as it includes the loaded bytes, and Mara Bos notes that hardware may track a chunk of 64 bytes or more. So a store to a nearby word, such as a counter on the same cache line, can also make SC fail: a spurious failure, not ABA, but one more reason pops retry.

> **warn:** Portable C and C++ code does not get LL/SC semantics. `compare_exchange` is defined as a value comparison; on an LL/SC machine the compiler builds it from an LL/SC loop that starts *after* your earlier, separate load of `top`. The window where ABA strikes (between that load and the CAS) is outside the reservation, so ABA is back.

> **key:** LL/SC detects *writes*, so it is immune to A to B to A in principle. In practice the pop needs a load between LL and SC, which hardware does not guarantee to support, and languages expose CAS anyway.

**Quiz:** T1 does LR on Top and reads A. T2 then stores A into Top (the same value it already held). What happens to T1's SC?
A. It succeeds, since the value never changed
B. It succeeds only if T2's store was atomic
C. It may not succeed: a store by another hart to the reservation set, even of the same value, means the SC fails

*Answer:* C. It may not succeed: a store by another hart to the reservation set, even of the same value, means the SC fails. The SC condition is about stores, not values: it may succeed only if no store from another hart to the reservation set occurred between LR and SC. That is precisely what defeats ABA.

**Quiz:** Why can't a portable lock-free stack on RISC-V simply rely on LR/SC to avoid ABA in pop?
A. RISC-V has no LR/SC instructions on RV64
B. Pop must load t->next between LR and SC, which falls outside a constrained loop, so eventual success is not guaranteed
C. SC never fails, so it behaves exactly like CAS

*Answer:* B. Pop must load t->next between LR and SC, which falls outside a constrained loop, so eventual success is not guaranteed. Constrained LR/SC loops forbid loads between LR and SC. The pop's dependent load makes the loop unconstrained, and the spec says such sequences might never succeed on some implementations, so portable code needs a fallback.

## Lesson 7: Stop reuse while anyone looks, then choose the right fix

Lesson 1 showed the trigger: node A was **reused** while T1 still held its address. Michael's hazard pointer paper makes this the general fix: if no node can be reused while some thread may still use its address, pointer ABA from reuse cannot happen, and memory can be freed to the OS safely. Garbage collection gives this for free; hazard pointers and epochs give it in C, C++ and Rust.

Both schemes split removal into two steps. **Retire**: unlink the node so no new thread can find it. **Reclaim**: free it later, once no thread can still be holding it.

**Hazard pointers** (Michael, PODC 2002; journal version 2004): before using a node, a thread publishes its address in a slot that other threads can read, re-checks that the node is still reachable, and only then dereferences it. Removed nodes wait on a retired list and are freed only when no slot holds their address.

**Epoch-based reclamation** (Fraser, 2004): threads note a global epoch when they start an operation, the epoch advances once every active thread has caught up, and a node retired in one epoch is freed two epochs later, when nobody can still hold it. Rust's `crossbeam-epoch` works this way.

The tradeoff in brief: hazard pointers bound the garbage even if a thread stalls, but every protected access pays for an announcement that must be visible to other cores before the read. Epochs make reads cheap, but Fraser notes the scheme is "not strictly lock-free": one thread stalled inside an operation stops reclamation for everyone. The memory-reclamation course builds both, derives Michael's bounds and adds RCU.

What this course needs is the effect: a node that is announced, or was retired in a recent epoch, cannot come back at the same address, so reuse ABA cannot happen and a plain untagged CAS is safe.

**Animation: Which ABA defense fits which structure**
1. Type-stable pool: nodes are reused only as nodes and never returned to the OS, so the stale read of the node's next field is safe. A tag with a 16-byte CAS stops the stale CAS.
2. Nodes freed with free or delete: a tag would stop the CAS but not the read of the next field from freed memory. Hazard pointers or epochs stop the reuse itself.
3. Array ring or index pool: an index that comes back is a pointer that comes back. Use positions that only grow (Vyukov, Chase-Lev) or put a tag beside the index in one 64-bit word.
4. Kernel-style list with many producers: no tag at all. Keep one del_first consumer, or let consumers take everything with del_all, an exchange that compares nothing.

The same choices as a table:

- **Type-stable pool** (nodes reused only as nodes): a tagged pointer, ideally a 64-bit tag in a 16-byte CAS.
- **Nodes from the general allocator**: hazard pointers or epochs. A tag alone leaves the read of `t->next` from freed memory.
- **Index ring or array pool**: monotonic positions or sequence numbers, or an index plus tag in one 64-bit word.
- **Many producers, one consumer**: the llist rules; no tag needed. Several consumers: take the whole list by exchange, or lock between the consumers.

> **warn:** "Garbage collection solves ABA" is a common misconception that Michael calls out. GC prevents ABA caused by *reuse*, but if a program moves the same nodes back and forth between two lock-free stacks, a node can leave and return to the same position with perfect GC. Ask whether the algorithm is ABA-safe under GC first; only then do hazard pointers or epochs make it ABA-safe without GC.

> **key:** Choose by failure mode. Tagged pointers: cheap, but need wide CAS or spare bits and type-stable nodes. LL/SC: ABA-free in principle, rarely usable directly. Hazard pointers: bounded garbage under stalls, cost per access. Epochs: cheapest per access, but one stalled thread blocks all reclamation. Cheapest of all: a design that cannot be fooled.

**Quiz:** A thread can be suspended for minutes inside a data structure operation (for example, it is stopped by a debugger or swapped out). You must keep memory bounded. Which scheme fits?
A. Hazard pointers, because a stalled thread can block reclamation of only the nodes it has announced
B. Epoch-based reclamation, because it has the lowest per-access cost
C. A 16-bit tagged pointer with nodes freed immediately

*Answer:* A. Hazard pointers, because a stalled thread can block reclamation of only the nodes it has announced. Hazard pointers bound the garbage even when a thread stalls: a stalled thread pins only the few nodes it has announced. Epochs stop advancing while the stalled thread sits inside an operation, so all garbage is retained. Freeing tagged nodes immediately lets the stale read of next touch freed memory, and 16-bit tags can wrap.

**Quiz:** Your MPMC stack takes nodes from malloc and returns popped nodes with free right away. Which defense is enough on its own?
A. A 64-bit tag beside the pointer in a 16-byte CAS
B. compare_exchange_strong instead of compare_exchange_weak
C. Hazard pointers (or epochs) protecting the node a pop is about to read
D. A 4-bit tag in the low alignment bits

*Answer:* C. Hazard pointers (or epochs) protecting the node a pop is about to read. Stopping reuse fixes both halves of the problem: a protected node cannot be freed, so reading its next field is safe, and it cannot come back at the same address, so the CAS cannot be fooled. A tag fixes only the CAS; the earlier read can still touch freed memory. Strong versus weak changes spurious failures, not ABA, and 4 bits wrap after 16 updates.

## Sources

- [Michael and Scott: Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms (PODC 1996)](https://www.cs.rochester.edu/~scott/papers/1996_PODC_queues.pdf)
- [Michael: Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects (IEEE TPDS 2004)](https://web.archive.org/web/20241126235718/https://www.cs.otago.ac.nz/cosc440/readings/hazard-pointers.pdf)
- [Fraser: Practical lock-freedom (Cambridge TR-579, 2004)](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.pdf)
- [x86 CMPXCHG8B/CMPXCHG16B instruction reference](https://www.felixcloutier.com/x86/cmpxchg8b:cmpxchg16b)
- [RISC-V ISA manual: Zalrsc (load-reserved / store-conditional)](https://github.com/riscv/riscv-isa-manual/blob/main/src/unpriv/zalrsc.adoc)
- [Linux kernel: x86-64 memory map](https://docs.kernel.org/arch/x86/x86_64/mm.html)
- [Linux kernel: x86-64 5-level paging](https://docs.kernel.org/arch/x86/x86_64/5level-paging.html)
- [Boost.Lockfree: tagged_ptr with pointer compression (source)](https://github.com/boostorg/lockfree/blob/develop/include/boost/lockfree/detail/tagged_ptr_ptrcompression.hpp)
- [crossbeam-epoch documentation](https://docs.rs/crossbeam-epoch/latest/crossbeam_epoch/)
- [cppreference: std::atomic compare_exchange](https://en.cppreference.com/w/cpp/atomic/atomic/compare_exchange.html)
- [Linux: include/linux/llist.h (lock-less list rules)](https://github.com/torvalds/linux/blob/master/include/linux/llist.h)
- [Linux: lib/llist.c (llist_del_first)](https://github.com/torvalds/linux/blob/master/lib/llist.c)
- [Dechev, Pirkelbauer, Stroustrup: Understanding and Effectively Preventing the ABA Problem in Descriptor-based Lock-free Designs (ISORC 2010)](https://www.stroustrup.com/isorc2010.pdf)
- [Vyukov: Bounded MPMC queue (1024cores)](https://sites.google.com/site/1024cores/home/lock-free-algorithms/queues/bounded-mpmc-queue)
- [Chase and Lev: Dynamic Circular Work-Stealing Deque (SPAA 2005)](https://www.dre.vanderbilt.edu/~schmidt/PDF/work-stealing-dequeue.pdf)
- [Boost.Lockfree: freelist.hpp (tagged pool head, tagged_index)](https://github.com/boostorg/lockfree/blob/develop/include/boost/lockfree/detail/freelist.hpp)
- [Linux kernel: Tagged virtual addresses in AArch64 Linux (TBI)](https://docs.kernel.org/arch/arm64/tagged-pointers.html)
- [Linux kernel: AArch64 Tagged Address ABI](https://docs.kernel.org/arch/arm64/tagged-address-abi.html)
- [Linux kernel: Memory Tagging Extension (MTE) in AArch64 Linux](https://docs.kernel.org/arch/arm64/memory-tagging-extension.html)
- [Clang: Hardware-assisted AddressSanitizer design](https://clang.llvm.org/docs/HardwareAssistedAddressSanitizerDesign.html)
- [Arm A64 reference: CASP (compare and swap pair)](https://www.scs.stanford.edu/~zyedidia/arm64/casp.html)
- [Arm A64 reference: LDXP (load exclusive pair)](https://www.scs.stanford.edu/~zyedidia/arm64/ldxp.html)
- [Mara Bos: Rust Atomics and Locks, ch. 7 Understanding the Processor](https://mara.nl/atomics/hardware.html)
- [Rust std::sync::atomic module documentation](https://doc.rust-lang.org/std/sync/atomic/)
