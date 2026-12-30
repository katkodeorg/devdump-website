# Formal methods for security: protocol proofs and verified systems

Find protocol attacks with Dolev-Yao models, ProVerif and Tamarin, read the TLS 1.3, 5G and MLS analyses, and see how verified crypto, seL4, CompCert, Zelkova and TLA+ work and where they stop.

Security · Advanced · 15 lessons · about 190 minutes · https://devdump.katkode.com/courses/formal-methods-security

Why it matters: CyBOK Formal Methods for Security KA; graduate security syllabi; specialist roles at AWS, Microsoft, Galois.

Prerequisites: [Formal verification of systems code (TLA+, Verus)](https://devdump.katkode.com/courses/formal-verification-systems.md), [TLS and PKI in practice](https://devdump.katkode.com/courses/tls-pki.md)

## What you will learn

- Explain the Dolev-Yao intruder and derive what it can learn from a set of captured messages
- Find Lowe's attack on Needham-Schroeder by state search, and show why the NSL fix passes
- State secrecy, agreement and equivalence goals and read ProVerif and Tamarin results correctly
- Contrast symbolic and computational proofs, including advantage and the birthday bound
- Explain what HACL*, Fiat-Crypto, seL4 and CompCert prove, and what each one assumes
- Use an SMT solver to check an IAM-style policy property and TLA+ to check a revocation invariant
- Audit a "formally verified" claim by its artefact, properties, assumptions and exclusions

## Lesson 1: Three messages, seventeen years: Lowe's attack on Needham-Schroeder

A **security protocol** is a short script of messages that two or more parties exchange to reach a security goal: agree on a key, or become sure who is on the other end. Protocols look easy because they are short. This course is about the tools that check them, and the code and systems they protect, by mathematical proof rather than by testing.

The classic example is three messages long. In 1978 the computer scientists Roger Needham and Michael Schroeder published a public-key authentication protocol in Communications of the ACM. In 1995 Gavin Lowe, a computer scientist at Oxford University's Computing Laboratory, published an attack on it, and in a 1996 paper showed a model checker finding it automatically. In Lowe's words: the protocol "appeared 17 years before it was eventually broken".

You know public-key encryption from the TLS and PKI in practice course: anyone can encrypt to Bob's public key $pk_B$, and only Bob, who holds the private key, can decrypt. Write $\{m\}_{pk_B}$ for message $m$ encrypted to Bob. A **nonce** ("number used once") is a fresh random value that marks one run of a protocol.

The core of the protocol, as Lowe analysed it (the full version adds steps to fetch public keys from a server):

1. A to B: $\{N_a, A\}_{pk_B}$
2. B to A: $\{N_a, N_b\}_{pk_A}$
3. A to B: $\{N_b\}_{pk_B}$

The reasoning sounds right. Only B can open message 1, so a reply containing $N_a$ must come from B. Only A can open message 2, so a reply containing $N_b$ must come from A. Each side ends convinced it is talking to the other, and $N_a, N_b$ are shared secrets.

**Predict:** A also talks to other people, and one of them, I, is dishonest. A starts a normal run with I by sending $\{N_a, A\}_{pk_I}$. Can I use that to make B believe it is talking to A? Think about which messages I can open and which it can only forward.

*Answer:* **Yes.** I decrypts A's message, learns $N_a$, and re-encrypts $\{N_a, A\}$ to B. B answers with $\{N_a, N_b\}_{pk_A}$, which I cannot open but can forward to A as if it were I's own reply. A expects exactly that shape from I, so A decrypts it and sends $\{N_b\}_{pk_I}$ back to I. Now I knows $N_b$ and can finish the run with B. B believes it ran the protocol with A, and B's "secret" $N_b$ is known to I. A is used as a decryption service and never notices.

**Animation: Lowe's attack: two interleaved runs**
1. Run alpha: A deliberately starts a session with I, a party it knows. I can decrypt this message and learns Na.
2. Run beta: I re-encrypts the same content for B. B sees a well-formed message 1 that names A, so B believes A wants to talk.
3. B replies to A's key with its fresh nonce Nb. I intercepts it but cannot read it: I lacks A's private key.
4. I forwards B's ciphertext to A unchanged. For A it looks exactly like I's reply in run alpha: it contains A's own Na.
5. A completes run alpha honestly, sending Nb encrypted to its partner I. A has just decrypted B's secret for the intruder.
6. I re-encrypts Nb for B. B's run completes: B is sure it talked to A and that Nb is secret. Both beliefs are false.

Nothing here breaks the encryption. Every ciphertext is opened only by the holder of the right private key. The flaw is in the **logic**: message 2 does not say who sent it, so A cannot tell a reply from B apart from a reply from I. Lowe's fix adds the responder's identity inside message 2:

2. B to A: $\{N_a, N_b, B\}_{pk_A}$

In the attack, A expects a reply from I but finds B's name inside, so A aborts. The repaired protocol is called **NSL** (Needham-Schroeder-Lowe).

Two lessons from this history shape the whole course. First, informal reasoning failed for years, and so did an earlier formal argument: Lowe notes that "an incorrect proof of the protocol" had appeared in the BAN logic paper (BAN for its authors Michael Burrows, Martin Abadi and Roger Needham: a logic of authentication, 1989). Second, a tool found the attack mechanically. Lowe used **FDR** (Failures-Divergences Refinement), a model checker for **CSP** (Communicating Sequential Processes, Tony Hoare's language for processes that talk over channels), with the intruder written as one more process.

([Lowe 1996, TACAS](https://rd.springer.com/content/pdf/10.1007/3-540-61042-1_43.pdf))

> **key:** Protocol attacks rarely break cryptography. They abuse the logic: a message that can be replayed, forwarded or reinterpreted in another run. The defence is to bind every message to its context (who sent it, to whom, in which run) and to check that binding by machine, not by eye.

**Defender view.** Before deployment: model the protocol and its goals, and run a protocol verifier against an attacker who controls the network. In design review, ask of every message "could this be accepted in a different run or by a different party?" Names and session context belong inside the cryptographic protection. After deployment, this class of flaw leaves no crash or malformed packet in logs: every message is well formed. That is why it has to be prevented by design and proof rather than detected.

**Quiz:** In Lowe's attack, which cryptographic assumption does the intruder break?
A. It decrypts {Na, Nb} pk(A) without A's private key
B. None: every ciphertext is opened only by the holder of the matching private key
C. It guesses Nb by brute force
D. It forges A's signature on message 3

*Answer:* B. None: every ciphertext is opened only by the holder of the matching private key. The intruder only decrypts messages encrypted to its own key and forwards the rest. A does the critical decryption for it. Protocol-level attacks of this kind are invisible to anyone checking only the strength of the algorithms.

**Quiz:** Why does adding B inside message 2 stop the attack?
A. It makes message 2 longer, so it cannot be forwarded
B. It adds a second nonce
C. A, expecting a reply from I, sees B's name inside the ciphertext and aborts
D. It lets B detect that I is lying

*Answer:* C. A, expecting a reply from I, sees B's name inside the ciphertext and aborts. In the attack, A is running with I and receives a message 2 that B created. With the responder's name inside the encryption, A sees B where it expected I. The intruder cannot change the name because it cannot open or rebuild a ciphertext under A's key with B's nonce inside.

## Lesson 2: The Dolev-Yao intruder: owns the network, not the mathematics

To check a protocol by machine, you need a precise attacker. The standard one is named after the computer scientists Danny Dolev and Andrew Yao, whose 1983 paper "On the security of public key protocols" defined it. The CyBOK (Cyber Security Body of Knowledge) Formal Methods for Security knowledge area, by David Basin of ETH Zurich, summarises it: an active adversary who "controls all network traffic" and can take messages apart and put them together, but cannot break cryptography.

In plain terms: the intruder reads, deletes, delays, replays and injects any message, and may also be a legitimate user with its own keys. What it cannot do is decrypt without the key or forge without the key.

This is the **symbolic model** (the name comes from treating messages as symbols, not bits). A message is a **term** built from atoms (names like A, nonces like Na, keys) with function symbols: pairing $\langle m_1, m_2 \rangle$, encryption $\mathsf{aenc}(m, pk)$ and so on. Cryptography is described by equations such as

$\mathsf{adec}(\mathsf{aenc}(m, \mathsf{pk}(k)), k) = m$

and nothing else holds. Decrypting with the wrong key gives no information at all, and two fresh nonces never collide. That idealisation is the price of automation; lesson 7 shows what it hides.

$$
\frac{\langle m_1, m_2\rangle}{m_1 \quad m_2} \qquad \frac{\mathsf{aenc}(m, \mathsf{pk}(k)) \quad k}{m} \qquad \frac{m_1 \quad m_2}{\langle m_1, m_2\rangle} \qquad \frac{m \quad pk}{\mathsf{aenc}(m, pk)}
$$
*Deduction rules: from what is above the line, the intruder derives what is below. The first two take messages apart (analysis), the last two build new ones (synthesis).*

The intruder's **knowledge** is a set of terms: public names and keys, its own private key, and every message it has seen. Deciding whether it can produce a given term splits into two steps:

1. **Analysis (saturation)**: repeatedly split pairs and decrypt anything encrypted to a key it holds, until nothing new appears. This terminates because analysis only produces subterms of what is already known.
2. **Synthesis**: a term is derivable if it is already known, or if it can be built by pairing and encrypting derivable parts.

The code below implements exactly these two steps in about thirty lines.

```
# dy.py: a tiny Dolev-Yao intruder. Terms are atoms (str) or tuples:
# ('tup', t1, t2, ...)  ('enc', msg, ('pk', X))  ('pk', X)  ('sk', X)
def analyse(knowledge):
    """Saturate: split tuples, decrypt with private keys we hold."""
    K, changed = set(knowledge), True
    while changed:
        changed = False
        for t in list(K):
            parts = []
            if isinstance(t, tuple) and t[0] == 'tup':
                parts = t[1:]
            elif isinstance(t, tuple) and t[0] == 'enc' and ('sk', t[2][1]) in K:
                parts = [t[1]]
            for p in parts:
                if p not in K: K.add(p); changed = True
    return K

def derivable(t, K):
    """Can the intruder build t from analysed knowledge K?"""
    if t in K: return True
    if isinstance(t, tuple) and t[0] in ('tup', 'enc'):
        return all(derivable(p, K) for p in t[1:])
    return False

def atoms(K):
    """Every atom that occurs anywhere inside known terms."""
    out, todo = set(), list(K)
    while todo:
        t = todo.pop()
        if isinstance(t, str): out.add(t)
        else: todo.extend(t[1:])
    return out

if __name__ == '__main__':
    K = analyse({'A', 'B', 'I', ('pk', 'A'), ('pk', 'B'), ('pk', 'I'),
                 ('sk', 'I'), ('enc', ('tup', 'Na', 'A'), ('pk', 'I')),
                 ('enc', ('tup', 'Na', 'Nb'), ('pk', 'A'))})
    print('Na' in K, 'Nb' in K)
    print(derivable(('enc', ('tup', 'Na', 'A'), ('pk', 'B')), K))
    print(derivable(('enc', 'Nb', ('pk', 'B')), K))
```
*Save as dy.py and run with python3 (no dependencies). Terms are nested tuples; a public key is ('pk', X) and its private key is ('sk', X).*

```
$ python3 dy.py
True False
True
False
```
*Real output. The intruder holds sk(I) and has seen the two ciphertexts of the attack: it learns Na but not Nb, can build B's message 1 posing as A, but cannot yet build {Nb} pk(B).*

**Animation: Saturating the intruder's knowledge**
1. Start: public names and keys, the intruder's own private key skI, and two captured ciphertexts c1 = {Na, A} pk(I) and c2 = {Na, Nb} pk(A).
2. Analysis: c1 is encrypted to pk(I) and skI is known, so decrypt it. The pair <Na, A> is added.
3. Analysis: split the pair. Na is now known. A was known already. Nothing else can be opened: c2 needs skA.
4. Synthesis: build {Na, A} pk(B) from Na, A and pkB. That message is what lets the intruder pose as A to B.
5. Saturated. Nb is not derivable from this knowledge alone. It becomes known only after A is tricked into sending {Nb} pk(I), a protocol step, not a deduction step.

> **warn:** "Perfect cryptography" is a modelling assumption, not a claim about real algorithms. A symbolic proof says: if the primitives behave like these equations, the protocol logic is sound. It says nothing about weak parameters, nonce collisions or timing leaks. Those need the computational model or code-level verification, covered later.

**Quiz:** The intruder knows sk(I), pk(B), A and c = {Na, Nb} pk(A). Which term is derivable?
A. c itself, which it can forward unchanged
B. Nb
C. {Na, Nb} pk(B)
D. sk(A)

*Answer:* A. c itself, which it can forward unchanged. Anything already known is derivable, so c can be replayed or forwarded as is. Nb and Na sit inside c, which needs sk(A) to open; private keys of honest agents are never derivable. Forwarding opaque ciphertexts is exactly what Lowe's attack uses.

**Quiz:** Why does knowledge saturation (the analysis step) always terminate?
A. Because the intruder only has finitely many keys
B. Because the solver times out
C. Because encryption is excluded
D. Because analysis only adds subterms of terms already known, and a finite set has finitely many subterms

*Answer:* D. Because analysis only adds subterms of terms already known, and a finite set has finitely many subterms. Splitting and decrypting only ever produce parts of existing terms. Synthesis can build infinitely many terms, which is why it is checked on demand (is this specific term derivable?) instead of being saturated.

## Lesson 3: Searching every interleaving: finding Lowe's attack in Python

With a precise intruder, finding an attack becomes a search problem. A **state** records where each honest participant is in its role and what the intruder knows. A **step** is an honest participant receiving a message the intruder can derive and sending its reply, which goes straight into the intruder's knowledge (the intruder is the network). An **attack** is a reachable state that violates the goal.

This is the same breadth-first search over states that TLC performs in the Formal verification of systems code course, with one twist: the environment is an adversary, so at every receive step the search tries every message the intruder could produce.

To keep the toy finite, the search fixes a small scenario like the one Lowe checked: one initiator run for A, one responder run for B, and the intruder I as a legitimate user with its own key pair. A may open its run with B or with I. At each receive, the candidate values for unknown fields are the atoms visible anywhere in the intruder's knowledge, and a candidate is accepted only if the whole message is derivable.

The goal checked is authentication for B: if B finishes believing its peer is A, then A must have run the protocol with B.

**Animation: ns_search.py: breadth-first search for a violating state**
1. The initial state: both honest agents at step 0, intruder knowledge saturated from public names, public keys and sk(I).
2. One branch: A opens a run with I. Message 1 joins the intruder's knowledge, and saturation decrypts it at once with sk(I).
3. B accepts message 1 "from A": Na is an atom the intruder knows, and {Na, A} pk(B) is derivable by synthesis.
4. A accepts B's message 2 as I's reply: y = Nb appears inside a ciphertext, and the whole message is derivable because it is already known.
5. B's final check passes: {Nb} pk(B) is now derivable. B commits while A's peer is I: the goal is violated.
6. With any argument, FIX puts B's name in message 2. A now insists on its own peer's name, the forwarded message no longer matches, and every reachable state is safe.

```
$ python3 ns_search.py
ATTACK
 A->I ('enc', ('tup', 'Na', 'A'), ('pk', 'I'))
 B->A ('enc', ('tup', 'Na', 'Nb'), ('pk', 'A'))
 A->I ('enc', 'Nb', ('pk', 'I'))
 B commits: peer is A
 Nb leaked: True
$ python3 ns_search.py fix
no attack in 35 states
```
*Real output (needs dy.py from the previous lesson in the same folder). The three lines are the honest agents' sends; the intruder's own sends are implicit in each receive.*

The search found Lowe's attack in its shortest form: three honest messages, the intruder doing the rest. Compare with the sequence diagram in lesson 1: the same two runs, interleaved the same way.

Notice the label `B->A` on the second line. B addresses its reply to A, but in this model every send lands in the intruder's hands. Which recipient a message is "for" is only a label; who can **use** it depends on keys.

**Predict:** The fixed protocol passes in this toy. Does that prove NSL secure for any number of agents and parallel sessions?

*Answer:* **No, not by itself.** The toy has one run per role and a fixed set of three agents. An attack might need two parallel runs of B, or A acting as initiator and responder at once. Lowe handled this with a hand proof that any attack on a system of any size implies an attack on the small system, so checking the small system was enough for NSL. General tools avoid the hand proof: ProVerif and Tamarin (next lessons) reason about an **unbounded** number of sessions directly.

> **tip:** Bounded search is still valuable: it finds real attacks quickly and its counterexamples are concrete traces you can read. Treat "no attack found" from a bounded tool as evidence for that bound only, and say so in reports.

Real tools need more than this toy: Diffie-Hellman algebra, hashes, signatures, compromised keys, sessions that run in parallel without limit. The CyBOK knowledge area records that checking protocol security in the symbolic model is undecidable in general (no algorithm answers every instance), yet practical tools are effective. The price is that a tool may fail to terminate on some inputs, or (ProVerif, next lesson) may answer "don't know"; when it does give a verdict, it is a proof or a concrete attack trace.

**Quiz:** In ns_search.py, why does the receive step try every atom that appears anywhere inside the intruder's knowledge, not only atoms it can derive?
A. To speed up the search
B. Because atoms inside ciphertexts are always known
C. Because an honest agent can accept a value the intruder never learned, when the intruder forwards a whole ciphertext that contains it
D. It is a bug that causes false attacks

*Answer:* C. Because an honest agent can accept a value the intruder never learned, when the intruder forwards a whole ciphertext that contains it. A accepts Nb inside a ciphertext the intruder merely forwards. The candidate y = Nb must be tried even though the intruder cannot derive Nb at that moment; the derivable() check on the whole message decides whether the step is possible.

**Quiz:** The bounded search reports "no attack in 35 states" for the fixed protocol. What is the honest conclusion?
A. No attack exists with one initiator run, one responder run and these three agents; a separate argument or an unbounded tool is needed beyond that
B. NSL is secure
C. The search must be buggy because protocols always have attacks
D. NSL is secure only against passive attackers

*Answer:* A. No attack exists with one initiator run, one responder run and these three agents; a separate argument or an unbounded tool is needed beyond that. Bounded exploration covers only the configurations it explored. Lowe added a hand proof that the small system suffices for NSL; ProVerif and Tamarin give unbounded results directly.

## Lesson 4: Saying what secure means: secrecy, agreement and equivalence

A verifier checks a property, so "secure" has to be written down precisely. Most protocol goals fall into three families.

**Secrecy**: the intruder never learns a value, such as a session key. In the symbolic model this is reachability: is there any execution after which the term is derivable from the intruder's knowledge?

**Authentication**: when one party finishes, the party it thinks it talked to really took part, in the same run, with the same data. This is a **correspondence** property, written over events that honest parties emit.

**Equivalence**: an observer cannot tell two situations apart, such as a vote for yes versus a vote for no. This is the basis of privacy, anonymity and unlinkability goals.

Correspondence uses two events. When a role reaches a point where it believes something, the model emits an event: `Running(A, B, data)` when A is engaged with B, `Commit(B, A, data)` when B finishes believing A was its partner. The property then reads: every `Commit(B, A, d)` is preceded by a matching `Running(A, B, d)`.

The CyBOK knowledge area describes these as properties where "one event s always precedes another event s'". In linear temporal logic notation the shape is the same as "withdrawing funds requires first entering a PIN": a bad event never happens without its required predecessor.

Gavin Lowe also organised authentication goals into a hierarchy, used by today's tools. The 5G analysis you will meet in lesson 9 summarises it, from weakest to strongest, from A's point of view about B:

1. **Aliveness**: B has been running the protocol, not necessarily with A.
2. **Weak agreement**: B has been running the protocol with A.
3. **Non-injective agreement**: B ran it with A and they agree on the data (nonces, keys, roles).
4. **Injective agreement**: everything in non-injective agreement, and each run of A matches a unique run of B, which rules out replays.

**Animation: Lowe's hierarchy, and where Needham-Schroeder stops**
1. Each level implies the ones below it. A protocol is judged by the highest level it achieves for each role, under a stated attacker.
2. Lowe's attack from B's side: A was alive. It really did run the protocol in that time window, so aliveness of A holds for B.
3. But A ran it with I, not with B. Weak agreement fails, and with it every stronger level. B's authentication of A is broken.
4. For NSL the tools prove injective agreement on the nonces (the Tamarin lemma in lesson 6), so all four levels hold.

Secrecy and authentication are **trace properties**: you can decide them by looking at one execution at a time. Equivalence is different. "An observer cannot tell a yes ballot from a no ballot" compares two worlds, so it is a property of pairs of executions. CyBOK calls such properties **hyperproperties** (properties of sets of traces). Noninterference, timing side channels and privacy are all of this kind.

A classic trap: a value can be secret yet still leak. If a ballot is encrypted deterministically, the intruder never learns the vote by decryption, but it can encrypt "yes" itself and compare ciphertexts. The vote is secret as a term, yet the two worlds are distinguishable. Lesson 5 runs exactly this example in ProVerif.

Goals also come with an **attacker model** that says which compromises are allowed. Common additions:

- **Key compromise**: the intruder learns some long-term private keys (`Reveal_ltk` in the Tamarin model of lesson 6). Properties are then stated "unless A or B was compromised".
- **Forward secrecy**: a session key stays secret even if long-term keys leak *after* the session ends.
- **Post-compromise security**: security recovers after a compromise once fresh randomness is mixed in (the ratchet idea in secure messaging).

Without these clauses, a goal is either trivially false (the intruder holds every key) or too weak to matter.

> **key:** A protocol proof is a statement of the form: under attacker model X, property P holds for every execution. Read both halves. A strong proof of the wrong property, or under an attacker who cannot do what real attackers do, is a strong proof of something you do not need.

**Quiz:** A responder B finishes a run believing it talked to A. A did run the protocol at that time, but with a different responder. Which level of Lowe's hierarchy holds for B?
A. Injective agreement
B. Non-injective agreement
C. Weak agreement
D. Aliveness only

*Answer:* D. Aliveness only. A was running the protocol, so aliveness holds. Weak agreement needs A to have been running it with B specifically, which is false. This is precisely B's situation in Lowe's attack.

**Quiz:** Which goal is an equivalence (hyperproperty) rather than a trace property?
A. The session key is never derivable by the intruder
B. An observer cannot tell whether a ballot contained yes or no
C. Every Commit is preceded by a matching Running
D. The responder never accepts a replayed message 3

*Answer:* B. An observer cannot tell whether a ballot contained yes or no. Ballot privacy compares two executions that differ only in the vote. The others can be checked on each execution alone: derivability of a key, the order of events, uniqueness of matching runs.

## Lesson 5: ProVerif: protocols as processes, proofs by Horn clauses

**ProVerif** is an automatic protocol verifier by Bruno Blanchet of Inria (the French national research institute for digital science), Vincent Cheval and Marc Sylvestre. Its manual states what it proves: "reachability properties, correspondence assertions, and observational equivalence", for "an unbounded number of sessions and an unbounded message space", and it tries to reconstruct an attack trace when a property fails.

You write the protocol in the **applied pi calculus**: a small language of processes that send `out(c, m)` and receive `in(c, x)` on channels, generate fresh names with `new`, and branch on pattern matches. The "applied" part is that messages are terms with user-defined functions and equations, the symbolic model of lesson 2.

```
(* Needham-Schroeder public key, 3-message core (Lowe 1995/1996) *)
free c: channel.
type skey. type pkey. type host.
fun pk(skey): pkey.
fun aenc(bitstring, pkey): bitstring.
reduc forall m: bitstring, k: skey; adec(aenc(m, pk(k)), k) = m.
fun senc(bitstring, bitstring): bitstring.
reduc forall m: bitstring, k: bitstring; sdec(senc(m, k), k) = m.

free A, B, I: host.
free secretB: bitstring [private].
event beginI(host, host, bitstring).  (* A starts a run with peer *)
event endR(host, host, bitstring).    (* B accepts a run from A *)

query x: host, y: host, n: bitstring;
  inj-event(endR(x, y, n)) ==> inj-event(beginI(x, y, n)).
query attacker(secretB).

(* Initiator A talks to peer x whose public key is pkX *)
let initiator(skA: skey, x: host, pkX: pkey) =
  new na: bitstring;
  out(c, aenc((na, A), pkX));
  in(c, m2: bitstring);
  let (=na, nb: bitstring) = adec(m2, skA) in
  event beginI(A, x, nb);
  out(c, aenc(nb, pkX)).

(* Responder B accepts a run that claims to come from A *)
let responder(skB: skey, pkA: pkey) =
  in(c, m1: bitstring);
  let (na: bitstring, =A) = adec(m1, skB) in
  new nb: bitstring;
  out(c, aenc((na, nb), pkA));
  in(c, m3: bitstring);
  let (=nb) = adec(m3, skB) in
  event endR(A, B, nb);
  out(c, senc(secretB, nb)).   (* B now uses nb as a shared key *)

process
  new skA: skey; new skB: skey; new skI: skey;
  out(c, (pk(skA), pk(skB), skI));   (* attacker owns I's private key *)
  ( !initiator(skA, B, pk(skB)) | !initiator(skA, I, pk(skI))
  | !responder(skB, pk(skA)) )
```
*The Needham-Schroeder core written for this course in ProVerif's typed language. The attacker owns channel c and I's private key; B uses Nb as a key afterwards, so secrecy of secretB stands for secrecy of Nb.*

Reading the model: `fun` declares a constructor, `reduc` a destructor with its rewrite rule (decrypting with the right key returns the plaintext). `let (=na, nb: bitstring) = ...` succeeds only if the first component equals A's own nonce. The `!` before a process means unboundedly many copies run in parallel, which is how ProVerif covers any number of sessions.

The two queries are the goals of lesson 4. `inj-event(endR(x, y, n)) ==> inj-event(beginI(x, y, n))` is injective agreement: each time B ends a run with A on nonce n, A began a distinct run with B on n. `attacker(secretB)` asks whether the intruder can derive the secret.

```
$ proverif ns.pv
...
event beginI(A,I,nb_4) at {23} in copy a
out(c, ~M_5) with ~M_5 = aenc(nb_4,pk(skI_1)) at {24} in copy a
in(c, aenc(adec(~M_5,~M_2),~M_1)) with aenc(adec(~M_5,~M_2),~M_1)
   = aenc(nb_4,pk(skB_2)) at {32} in copy a_1
event endR(A,B,nb_4) at {34} in copy a_1 (goal)
...
Verification summary:
Query inj-event(endR(x_2,y,n)) ==> inj-event(beginI(x_2,y,n)) is false.
Query not attacker(secretB[]) is false.

$ proverif nsl.pv      # message 2 carries B, A checks it
Verification summary:
Query inj-event(endR(x_2,y,n)) ==> inj-event(beginI(x_2,y,n)) is true.
Query not attacker(secretB[]) is true.
```
*Real output from ProVerif 2.05, built from source inside a scratch folder (trimmed with ...). The trace shows A beginning a run with I while B ends one with A: Lowe's attack, reconstructed. Each file runs in well under a second.*

**Animation: How ProVerif reaches a verdict**
1. ProVerif first translates the processes into Horn clauses: rules like "if the attacker has m and k, it has aenc(m, k)". Each protocol output becomes a rule too.
2. Resolution combines clauses until no new facts appear. Fresh names are abstracted and each action may repeat, an over-approximation that keeps the search finite in practice.
3. If the bad fact (attacker(secretB), or an end event without its begin) cannot be derived, the property holds for unboundedly many sessions.
4. If it can, ProVerif tries to rebuild a concrete execution from the derivation. Success gives "is false" plus a trace, as for Needham-Schroeder.
5. If the derivation does not replay as a real run (an artefact of the abstraction), the answer is "cannot be proved": a don't-know, not an attack.

> **warn:** ProVerif "is sound, but not complete" (its manual): "true" really means the model guarantees the property, but a property that holds may still come back as "cannot be proved". The manual explains that this is unavoidable, since verifying protocols for unbounded sessions is undecidable. Never report "cannot be proved" as either an attack or a proof.

ProVerif also checks **equivalence**, the third family. You write one biprocess with `choice[L, R]` where the two worlds differ, and ProVerif tries to show an observer cannot tell which side ran. Here are two ballot encryptions, one deterministic and one randomized.

```
(* Can an observer tell a "yes" ballot from a "no" ballot? *)
free c: channel.
type skey. type pkey.
fun pk(skey): pkey.
fun aenc(bitstring, pkey): bitstring.          (* no randomness *)
reduc forall m: bitstring, k: skey; adec(aenc(m, pk(k)), k) = m.
free yes, no: bitstring.

process
  new sk: skey; out(c, pk(sk));
  out(c, aenc(choice[yes, no], pk(sk)))

(* Same ballot, but encryption takes a fresh random value r *)
free c: channel.
type skey. type pkey.
fun pk(skey): pkey.
fun aenc(bitstring, bitstring, pkey): bitstring.
reduc forall m: bitstring, r: bitstring, k: skey; adec(aenc(m, r, pk(k)), k) = m.
free yes, no: bitstring.

process
  new sk: skey; out(c, pk(sk));
  new r: bitstring;
  out(c, aenc(choice[yes, no], r, pk(sk)))
```
*Two separate files. In the second, aenc takes a fresh random value r, as real public-key encryption does.*

```
$ proverif vote_det.pv
...
The attacker tests whether
aenc(yes,~M) = aenc(yes,pk(sk_1))
is equal to
~M_1 = aenc(choice[yes,no],pk(sk_1)).
The result in the left-hand side is different from the result in the right-hand side.
A trace has been found.
RESULT Observational equivalence cannot be proved.

$ proverif vote_rand.pv
RESULT Observational equivalence is true.
```
*Real output (trimmed). With deterministic encryption the attacker encrypts yes itself and compares; with fresh randomness the two ballots become indistinguishable.*

Look closely at the first verdict. ProVerif found a concrete distinguishing test (re-encrypt "yes" and compare), yet the summary line still says "cannot be proved", not "false". For equivalence, ProVerif proves a stronger property (diff-equivalence, per CyBOK), so a failure of the stronger property is not automatically a failure of the real one. Here the trace is a genuine attack, and you confirm it by reading the test. This is the general skill: read the trace, decide whether it is real.

**Quiz:** ProVerif reports "RESULT ... cannot be proved" for a secrecy query and shows a derivation that you cannot turn into a real run. What should the report say?
A. The protocol is broken
B. The protocol is proven secure
C. Unknown: the tool's abstraction found a possible derivation but no attack; refine the model or try another tool
D. ProVerif crashed

*Answer:* C. Unknown: the tool's abstraction found a possible derivation but no attack; refine the model or try another tool. "Cannot be proved" is ProVerif's don't-know answer. The usual next steps are to inspect the derivation, adjust the model (for example where fresh values are generated) or cross-check with Tamarin.

**Quiz:** Why does the deterministic ballot fail equivalence even though the intruder can never decrypt it?
A. The intruder can compute aenc(yes, pk) itself from public values and compare it with the ballot
B. ProVerif assumes the private key leaks
C. Deterministic encryption is decryptable without the key in the symbolic model
D. Because yes and no have different lengths

*Answer:* A. The intruder can compute aenc(yes, pk) itself from public values and compare it with the ballot. Public-key encryption without randomness lets anyone test a guess: encrypt each candidate plaintext and compare. With a small set of possible messages (yes or no) that reveals the vote. Real public-key encryption is randomized for exactly this reason.

## Lesson 6: Tamarin: rules, facts, lemmas and backward search

**Tamarin** is a protocol verifier developed by David Basin, Cas Cremers, Jannik Dreier, Simon Meier, Ralf Sasse and Benedikt Schmidt (the names its own version banner prints). Its manual says it models protocols "using an expressive language based on multiset rewriting rules" and states properties as formulas over traces, or as observational equivalence.

A **multiset** is a bag: like a set, but it can hold several copies of the same item. Tamarin's global state is a multiset of **facts** such as `Fr(~n)` (a fresh value), `In(m)` and `Out(m)` (the network), `!Ltk(A, k)` (A's long-term key), or a role's local state `St_I_1(A, B, ni)`. A **rule** consumes facts on its left, produces facts on its right, and records **action facts** in the middle that properties talk about.

Facts with a `!` are **persistent**: a rule may read them any number of times (a published public key). Facts without it are **linear**: consumed when used (a role's state, so each step happens once). `Fr` facts are always new values, `Out` puts a message under the intruder's control and `In` takes one from it; the built-in intruder rules connect them with the deduction rules of lesson 2.

The excerpt below is from `NSPK3.spthy`, the three-message Needham-Schroeder model shipped in Tamarin's own examples folder (modeller: Simon Meier). The fixed `NSLPK3.spthy` differs only in adding the responder name to message 2.

```
rule I_1:
  let m1 = aenc{'1', ~ni, $I}pkR
  in
    [ Fr(~ni), !Pk($R, pkR) ]
  --[ OUT_I_1(m1) ]->
    [ Out( m1 ), St_I_1($I, $R, ~ni) ]

rule R_1:
  let m1 = aenc{'1', ni, I}pk(ltkR)
      m2 = aenc{'2', ni, ~nr}pkI          // NSLPK3 adds $R here
  in
    [ !Ltk($R, ltkR), In( m1 ), !Pk(I, pkI), Fr(~nr) ]
  --[ IN_R_1_ni( ni, m1 ), OUT_R_1( m2 ),
      Running(I, $R, <'init',ni,~nr>) ]->
    [ Out( m2 ), St_R_1($R, I, ni, ~nr) ]

lemma injective_agree:
  " All actor peer params #i.
        Commit(actor, peer, params) @ i
      ==>
          (Ex #j. Running(actor, peer, params) @ j & j < i
            & not(Ex actor2 peer2 #i2.
                    Commit(actor2, peer2, params) @ i2 & not(#i = #i2)))
        | (Ex #r. RevLtk(actor) @ r)
        | (Ex #r. RevLtk(peer)  @ r)
  "
```
*Excerpt from examples/classic/NSPK3.spthy in the tamarin-prover repository. let binds a message pattern; the lemma is injective agreement, with an escape clause when the actor's or peer's long-term key was revealed.*

**Animation: Firing rule I_1 on Tamarin's multiset state**
1. Before: a fresh nonce fact and the persistent public-key and long-term-key facts (shortened labels). The trace of actions is empty.
2. Rule I_1 fires. It consumes the linear fact Fr(~ni), reads the persistent !Pk($R, pkR) without consuming it, and logs the action OUT_I_1(m1).
3. It produces Out(m1), which the intruder now controls, and the initiator's state St_I_1 for the next step.
4. Later, R_1 consumes In(m1) and its own fresh nonce, and logs Running(...). Lemmas are formulas over these trace actions and their time points.

How the proof works, in CyBOK's description: Tamarin searches **backwards**. It starts from the negation of the property (a trace with a Commit and no matching Running) and solves constraints about which rules must have produced each fact, case by case. If every branch ends in a contradiction, no counterexample exists and the property is proved for unboundedly many sessions; if a branch can be completed, it is an attack trace. The reduction rules are sound and complete, but the search may not terminate, so the manual describes an interactive mode where you guide it.

Tamarin has built-in support for Diffie-Hellman exponentiation and, in contrast to ProVerif according to CyBOK, supports protocols with persistent global state such as counters and shared memory cells.

```
$ tamarin-prover --prove NSPK3.spthy
  types (all-traces): verified (32 steps)
  nonce_secrecy (all-traces): falsified - found trace (16 steps)
  injective_agree (all-traces): falsified - found trace (14 steps)
  session_key_setup_possible (exists-trace): verified (5 steps)

$ tamarin-prover --prove NSLPK3.spthy
  types (all-traces): verified (32 steps)
  nonce_secrecy (all-traces): verified (54 steps)
  injective_agree (all-traces): verified (92 steps)
  session_key_setup_possible (exists-trace): verified (5 steps)
```
*Real output from Tamarin 1.12.0 with Maude 3.5.1 (the rewriting engine Tamarin calls for its equational reasoning), both run from a scratch folder; about 1.7 s and 1.3 s of processing on a laptop. "steps" counts proof steps, not protocol messages.*

Two lemma kinds appear. **all-traces** lemmas must hold for every execution (the security goals). **exists-trace** lemmas ask for at least one execution, used as a **sanity check**: `session_key_setup_possible` shows that honest parties can actually complete a run. Without it, a model with a typo that blocks every run would "verify" every security property vacuously.

The `types` lemma is a **sources** lemma, a helper invariant that tells Tamarin where received nonces can come from; the example's comments explain that it is needed for the proofs to finish.

> **tip:** Always include an exists-trace lemma showing the honest protocol can complete. A security property that holds because nothing can ever happen is the most common silent failure in protocol models.

**Quiz:** In a Tamarin rule, the role's state St_I_1(...) is a linear fact while the public key !Pk(...) is persistent. What would go wrong if the state fact were persistent?
A. Nothing, it only affects performance
B. The same protocol step could fire again and again from one state, allowing replays that real implementations do not permit
C. Tamarin would reject the file
D. The intruder could read the state

*Answer:* B. The same protocol step could fire again and again from one state, allowing replays that real implementations do not permit. Linear facts are consumed, so each step of a role instance happens once. A persistent state fact would let the next rule fire repeatedly from the same state, modelling a wrong system and possibly reporting fake attacks.

**Quiz:** Tamarin reports every security lemma verified, but the exists-trace lemma session_key_setup_possible is falsified. What is the most likely conclusion?
A. The protocol is extremely secure
B. The intruder is too weak
C. Tamarin's search did not terminate
D. The model is broken: honest runs cannot complete, so the security results are vacuous

*Answer:* D. The model is broken: honest runs cannot complete, so the security results are vacuous. If no honest execution reaches the end, no Commit or Secret event ever happens, and every property about them holds trivially. Fix the model until the sanity lemma is verified, then trust the security lemmas.

## Lesson 7: Symbolic versus computational proofs: what perfect crypto hides

The symbolic model treats ciphertexts as opaque boxes. Cryptographers prove things in a different model. CyBOK describes it: "agents manipulate bit strings rather than terms and the adversary's capabilities are modelled by a probabilistic polynomial-time Turing machine", and security is a bound on probability rather than "the attacker can never".

**Probabilistic polynomial-time** (PPT) means an attacker that may flip coins and whose running time grows at most polynomially with the security parameter (the key length). A **negligible** probability shrinks faster than one over any polynomial; in practice, a bound like $2^{-128}$.

Security is defined as a **game**. In the IND-CPA game (indistinguishability under chosen-plaintext attack) a challenger picks a key and a secret bit $b$. The adversary may ask for encryptions of messages it chooses, then submits two messages $m_0, m_1$ and receives an encryption of $m_b$. It wins if it guesses $b$. Guessing at random wins half the time, so what matters is the **advantage**: how much better than a coin flip the adversary does.

$$
\mathrm{Adv}^{\text{ind-cpa}}(\mathcal{A}) = \left| \, 2 \cdot \Pr[\mathcal{A} \text{ guesses } b] - 1 \, \right|
$$
*0 means no better than guessing; 1 means always right (some texts define advantage as the win probability minus 1/2, which halves every value). A scheme is IND-CPA secure if every PPT adversary's advantage is negligible.*

```
# ind_game.py: the IND-CPA game, played 20,000 times against two toy schemes.
# Toy schemes for teaching only: do not build encryption like this.
import hashlib, os, random
H = lambda *parts: hashlib.sha256(b''.join(parts)).digest()
xor = lambda a, b: bytes(x ^ y for x, y in zip(a, b))

def enc_det(k, m):                 # same message, same ciphertext
    return xor(H(k), m)
def enc_rand(k, m):                # fresh r each time, sent in the clear
    r = os.urandom(16)
    return r + xor(H(k, r), m)

def play(enc):
    k = os.urandom(32)
    m0, m1 = b'attack at dawn'.ljust(32), b'attack at dusk'.ljust(32)
    b = random.randrange(2)                    # challenger's secret bit
    challenge = enc(k, (m0, m1)[b])
    guess = 0 if enc(k, m0) == challenge else 1   # adversary: one oracle query
    return guess == b

for name, enc in (('deterministic', enc_det), ('randomized', enc_rand)):
    wins = sum(play(enc) for _ in range(20_000))
    p = wins / 20_000
    print(f'{name:13}  Pr[win] = {p:.3f}   advantage = {abs(2 * p - 1):.3f}')
```
*Runs with plain python3. The schemes are toys built from SHA-256 to make the game concrete; do not use them as encryption.*

```
$ python3 ind_game.py
deterministic  Pr[win] = 1.000   advantage = 1.000
randomized     Pr[win] = 0.502   advantage = 0.004
```
*Real output of one run. The randomized line varies slightly from run to run around 0.5 and 0.0; the deterministic line is always exactly 1.*

This is the same weakness ProVerif found with equivalence in lesson 5, now measured as a probability. The computational model shows more that the symbolic one hides. Symbolically, two fresh nonces never collide. Computationally, $q$ random $n$-bit values collide with probability at most $q^2/2^{n+1}$ (the birthday bound), so a proof must budget for it. Drag the slider to see how nonce length controls that budget.

**Animation: Birthday bound: chance any two of q random n-bit nonces collide**
1. n = 32: the bound reaches one half at 2^16 (about 65,000) nonces, so collisions become likely. The symbolic model would still say "fresh values never collide".
2. n = 64: the bound stays under 1% up to about 2^29 nonces, reaches one half at 2^32 (four billion), then climbs to 1. Long-lived systems can reach that.
3. n = 96: the curve looks flat, but at a trillion nonces the bound is still about 1 in 160,000, far from negligible. Computational proofs carry terms like this explicitly; symbolic proofs drop them.

Proofs in this model are **game hops**: rewrite the real game step by step into one where the adversary's advantage is zero by inspection, bounding how much each hop can change the winning probability. Each hop is justified by a hardness assumption (for example, that a hash or a Diffie-Hellman problem is hard), giving a **reduction**: an attacker on the protocol would yield an attacker on the assumption.

Tools mechanise this. **CryptoVerif** (also by Bruno Blanchet), per CyBOK "the first tool developed to support game-based proofs", finds game sequences largely automatically and proves secrecy and correspondence. **EasyCrypt** checks game-hopping proofs that the user sketches, using a probabilistic program logic and SMT solvers.

The trade-off, in CyBOK's words: computational models "are more detailed and accurate, but substantially more effort is involved". Practice combines them. The TLS 1.3 work in the next lesson used ProVerif for broad symbolic attack search and CryptoVerif for computational proofs of the same design. The PQXDH analysis (first reported in October 2023, full paper at USENIX Security 2024) did too, and it surfaced a requirement that idealised models hide: the proof of Signal's implementation needed an extra **binding** property of the KEM (key encapsulation mechanism), which the authors defined and proved for Kyber (the KEM standardised as ML-KEM).

> **key:** Symbolic tools ask: can the logic of the protocol be abused, assuming ideal primitives? Computational tools ask: how small is the attacker's advantage, given precise assumptions about real primitives? Serious analyses of deployed protocols now do both.

**Quiz:** A symbolic proof says the session key is secret. Which risk does it NOT cover?
A. A 32-bit nonce colliding across many sessions so that two sessions share state
B. The intruder forwarding messages between two sessions
C. An intruder that is a legitimate user
D. Replaying message 1 later

*Answer:* A. A 32-bit nonce colliding across many sessions so that two sessions share state. In the symbolic model fresh values are distinct by definition, so collisions cannot be expressed. Forwarding, insider intruders and replays are exactly what the Dolev-Yao intruder models.

**Quiz:** In the IND-CPA game an adversary wins 75% of the time. What is its advantage?
A. 0.25
B. 0.75
C. 0.5
D. 1.5

*Answer:* C. 0.5. Advantage is |2 x 0.75 - 1| = 0.5. Winning half the time is the baseline of random guessing, so only the excess over 0.5, doubled, counts (with the win-probability-minus-1/2 convention used in some textbooks, the same adversary has advantage 0.25).

## Lesson 8: TLS 1.3: how symbolic and computational analyses shaped the RFC

TLS up to 1.2, and SSL 3.0 before it, collected attacks for years after shipping (the TLS and PKI in practice course covered POODLE, Logjam and others). In the 2014 **triple handshake** attack, described in RFC 7627, a malicious server sits between a client and an honest server and "synchronize[s] two TLS sessions so that they share the same master secret". The fix, a session hash bound into the master secret, became the Extended Master Secret extension. RFC 9846 (July 2026, the current TLS 1.3 standard) obsoletes RFC 7627 and renames it `extended_main_secret`.

For TLS 1.3 the working group changed process. The 2016 Tamarin paper describes an "analysis-before-deployment" design paradigm: researchers modelled drafts while they were still changeable.

**Animation: TLS 1.3 drafts and the analyses that changed them**
1. Simplified timeline, not to scale. Drafts evolve while several teams model them. The positions show order, not dates.
2. Bhargavan, Blanchet and Kobeissi (Inria) found an unknown key share attack on Diffie-Hellman-based 0-RTT client authentication. On their suggestion draft 7 bound the cached server certificate into the client signature and 0-RTT keys.
3. Cremers, Horvat, Scott and van der Merwe modelled draft 10 in Tamarin and found that delayed client authentication let an adversary impersonate a client in PSK resumption. The working group fixed it in draft 11.
4. The same Inria paper gave ProVerif models of draft 18 run alongside TLS 1.2, checked against Logjam and triple-handshake style attacks, and a CryptoVerif computational proof of draft 18.
5. Cremers and colleagues modelled all handshake modes of draft 21 and found that a client cannot tell whether the server accepted its certificate. The group chose to document, not fix, this.
6. RFC 9846 (2026), which replaced RFC 8446 (2018), lists these analyses in Appendix F, and section F.1.2 states the client-authentication caveat, citing the Tamarin paper.

**The 0-RTT unknown key share.** An **unknown key share** (UKS) attack leaves a party sharing a key with someone other than the party it believes. In the early DH-based 0-RTT design (dropped in draft 13 for the PSK-based 0-RTT that TLS 1.3 now uses), the client used the server's semi-static key (a DH key reused across many connections and published in a signed server configuration) "without having any proof that the server knows" the matching secret. A dishonest server M could present S's key under its own certificate and forward the client's first flight to S. If the client also authenticated its 0-RTT data with a certificate, M could forward that too, so S would process a request "as if it came from C". The authors note the flaw "remained undiscovered" in earlier analyses of QUIC (Google's transport protocol with its own 0-RTT handshake) and OPTLS (the Krawczyk and Wee proposal that DH-based 0-RTT came from) "because these works did not consider client authentication, and hence did not formulate an authentication goal that exposed the flaw."

**The draft 10 Tamarin attack.** The 2016 analysis by Cas Cremers, Marko Horvat, Sam Scott and Thyla van der Merwe showed that draft 10 met its authenticated key exchange goals, but extending the model with the proposed delayed client authentication uncovered "a potential attack in which an adversary is able to successfully impersonate a client during a PSK-resumption handshake". The fix was to include more of the session in the client's signature, and "the IETF TLS Working Group updated revision 11" based on their report. Recall from TLS and PKI in practice that the CertificateVerify signature covers a hash of the handshake transcript; this attack is a reason it covers enough of it.

**The draft 21 authentication gap.** The 2017 model (with Jonathan Hoyland added) covered every handshake mode of draft 21 with an annotated copy of the specification mapping each modelling choice to RFC text. The surprise: "the client does not receive any explicit confirmation that the server has successfully received the client's response" to a certificate request, and a server may even reject a client certificate and continue. Their example is a server that stores data from mutually authenticated connections in a secure database and everything else in an insecure log; a client that assumes it was authenticated sends sensitive data into the log. RFC 9846 Appendix F.1.2 now says the client "cannot be sure whether the server afterwards considers the client to be authenticated or not" and that this "has to be provisioned by the application layer".

> **warn:** Defender view for mutual TLS: never infer from "I sent a client certificate and the server kept talking" that the server authenticated you. If the application needs that assurance, have the server confirm the authenticated identity at the application layer, and on the server side, make the certificate decision explicit and logged so a reject-and-continue path cannot happen silently.

Why this mattered: the analyses ran **during** design, when a change cost an edit to a draft rather than a patch to every TLS stack on the Internet. The Inria paper also notes a limit: protocols changed so fast that "many of the cryptographic proofs cited above are already obsolete" by draft 18, which is an argument for machine-checked models that can be re-run on each draft. The 2017 Tamarin paper reports that some lemmas still needed manual guidance in Tamarin's interactive mode.

**Quiz:** Why did earlier analyses of QUIC and OPTLS miss the 0-RTT unknown key share attack?
A. They used the computational model
B. They did not model client authentication, so no stated goal could fail
C. The attack needs a quantum computer
D. Their tools had bugs

*Answer:* B. They did not model client authentication, so no stated goal could fail. A verifier only checks the properties you state. Without a client-authentication goal in the model, forwarding the client's credentials violates nothing. Choosing goals is part of the analysis, not a formality.

**Quiz:** A TLS 1.3 server requests a client certificate, the client sends one, and the server continues the session. What does TLS 1.3 itself guarantee the client about the server's view?
A. The server considers the connection mutually authenticated
B. The server stored the certificate
C. The server will close the connection if it rejects the certificate
D. Nothing about whether the server accepted the certificate; the application must confirm it if needed

*Answer:* D. Nothing about whether the server accepted the certificate; the application must confirm it if needed. This is the documented caveat in RFC 9846 Appendix F.1.2, from the draft 21 Tamarin analysis. A server may reject the certificate and continue, and the client receives no explicit signal.

## Lesson 9: 5G AKA, Signal and MLS: analyses that changed standards

Mobile networks authenticate a phone with **5G AKA** (Authentication and Key Agreement), standardised by the 3GPP (3rd Generation Partnership Project, the body that writes mobile standards). Three parties take part: the **UE** (user equipment: the phone with its USIM, the Universal Subscriber Identity Module on the SIM card), the **SN** (serving network: the operator whose radio you are using, maybe roaming) and the **HN** (home network: your own operator, which holds your long-term key).

In 2018 David Basin, Jannik Dreier, Lucca Hirschi, Saša Radomirović, Ralf Sasse and Vincent Stettler published "the first comprehensive formal model of a protocol from the AKA family", checked with Tamarin ([arXiv 1806.10360](https://arxiv.org/abs/1806.10360)). Just extracting the goals meant interpreting "722 pages across 4 documents" of 3GPP specification.

**Animation: 5G AKA parties and the assumptions that matter**
1. The radio link between UE and SN is attacker controlled: in the 5G model an active attacker can run a fake base station. The SN to HN link is modelled as an authenticated channel.
2. Basin et al. found that some critical authentication properties are violated before key confirmation, which the standard does not clearly mandate, and that an active attacker can trace a phone.
3. Cremers and Dehnel-Wild (NDSS 2019) modelled all parties and found security relies on unstated assumptions about the core channel. An operator can implement the standard "correctly" yet be open to a race condition.
4. Both teams proposed formally verified fixes. Cremers and Dehnel-Wild report working with 3GPP to get their fixes adopted.

Two findings carry general lessons. First, Basin and colleagues found that "some critical security goals are not met, except under additional assumptions missing from the standard". The verifier could tell them exactly which assumption each goal needs, a precision prose standards rarely have. Second, Cas Cremers and Martin Dehnel-Wild showed that 5G-AKA's security "critically relies on unstated assumptions on the inner workings of the underlying channels", so "a provider can easily and 'correctly' implement the standard insecurely, leaving the protocol vulnerable to a security-critical race condition" ([NDSS 2019](https://www.ndss-symposium.org/ndss-paper/component-based-formal-analysis-of-5g-aka-channel-assumptions-and-session-confusion/)). In both, the bug is in what the standard leaves unsaid.

**Signal.** Katriel Cohn-Gordon, Cas Cremers, Benjamin Dowling, Luke Garratt and Douglas Stebila proved Signal's X3DH (Extended Triple Diffie-Hellman, its initial key agreement) and Double Ratchet (its per-message key update) core secure in a computational model and "found no major flaws in the design" ([eprint 2016/1013](https://eprint.iacr.org/2016/1013)). For PQXDH (Post-Quantum Extended Diffie-Hellman: X3DH plus a KEM), Karthikeyan Bhargavan, Charlie Jacomme, Franziskus Kiefer and Rolfe Schmidt analysed its revision 1 in ProVerif and CryptoVerif. Their October 2023 report found no serious issues in the core design; their USENIX Security 2024 paper calls the same specification-level findings (key-encoding confusion, KEM re-encapsulation) "several flaws and potential vulnerabilities in the PQXDH specification", none exploitable in the Signal app. The fixes went into revision 2, and each change "was formally verified" ([paper](https://www.usenix.org/conference/usenixsecurity24/presentation/bhargavan)). The End-to-end encrypted messaging course explains X3DH and PQXDH in depth.

**MLS** (Messaging Layer Security, IETF RFC 9420) is a group protocol built on a tree of keys called TreeKEM. Analyses during its design:

- Joël Alwen, Sandro Coretti, Yevgeniy Dodis and Yiannis Tselekounis showed TreeKEM achieves post-compromise security but "does not provide an adequate form of" forward secrecy, and proposed improvements ([eprint 2019/1189](https://eprint.iacr.org/2019/1189)).
- Cas Cremers, Britta Hale and Konrad Kohbrok found that when a user belongs to several groups, tree-based designs "never fully heal authentication" if new users can be created dynamically ([USENIX Security 2021](https://www.usenix.org/conference/usenixsecurity21/presentation/cremers)).
- Théophile Wallez, Jonathan Protzenko, Benjamin Beurdouche and Karthikeyan Bhargavan specified MLS's group-state layer (TreeSync) in `F*` (lesson 10), proved its integrity and authentication with the Dolev-Yao `DY*` tool, found "a new attack", and their fixes "have been incorporated in the latest MLS draft" ([USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/wallez)).

> **key:** The pattern across TLS 1.3, 5G, PQXDH and MLS: formal analysis is most valuable while the standard can still change, and its most common output is not "broken" but "secure only if this unstated assumption holds". Turning unstated assumptions into requirements is a security fix.

**Quiz:** Cremers and Dehnel-Wild found a race condition in 5G-AKA that an operator could introduce while following the standard. Where was the root cause?
A. Unstated assumptions about the channels between network components
B. A weak cipher on the radio link
C. A bug in Tamarin
D. Users choosing weak PINs

*Answer:* A. Unstated assumptions about the channels between network components. Their abstract: security "critically relies on unstated assumptions on the inner workings of the underlying channels". The specification allowed an insecure but conforming implementation; the fix was to make the requirement explicit.

**Quiz:** The PQXDH analysis found flaws in the specification that were not exploitable in the Signal app. What is the right reading?
A. The flaws did not matter
B. Signal's implementation was formally verified end to end
C. The specification allowed insecure implementations; Signal's implementation choices happened to avoid them, and the spec was updated so other implementers would too
D. The flaws were in Kyber

*Answer:* C. The specification allowed insecure implementations; Signal's implementation choices happened to avoid them, and the spec was updated so other implementers would too. Other implementers follow the specification, not Signal's code. The authors worked with the designers to update the specification, verifying each change, so the guarantee no longer depends on one implementation's choices.

## Lesson 10: Verified cryptographic code: HACL*, EverCrypt, Fiat-Crypto, libcrux

A protocol proof assumes the primitives are correct. They are written by people, often in C or assembly, with hand-tuned arithmetic on 64-bit limbs (a **limb** is one machine word of a big number; a 255-bit field element is stored as four or five limbs). Bugs there are often rare-input bugs: wrong only for a tiny fraction of inputs, so testing almost never hits them.

CyBOK lists what code-level verification of crypto must establish: **memory safety** (only valid memory is touched), **functional correctness** (the code computes the mathematical function in the standard), freedom from **side channels** (secrets do not affect timing or memory access), and ideally cryptographic security.

`HACL*` (its repository title: "A High-Assurance Cryptographic Library") is written in `Low*`, a subset of the `F*` verification language, and compiled to readable C by a tool called KaRaMeL. Each primitive is "verified for memory safety, functional correctness, and secret independence" against a spec derived from the standard; per CyBOK, cryptographic security itself was not in scope. **ValeCrypt** proves hand-written assembly the same way, and **EverCrypt** packages both behind one API with **agility** (choose among algorithms) and **multiplexing** (pick the fastest verified implementation for the CPU). The EverCrypt paper reports "over 124K verified lines of specs, code, and proofs". The project site lists deployments in Firefox's NSS, the Linux kernel, mbedTLS and WireGuard, and Python 3.12 replaced its built-in SHA-1, SHA-2-384/512, SHA-3 and MD5 fallbacks with `HACL*` code.

**Animation: From standard to deployed C: two verified pipelines**
1. Both pipelines start from the mathematical definition in the standard. Everything trusted afterwards is the spec, the proof checker and the tool chain.
2. `HACL*`: the `F*` spec is executable (checked against test vectors). `Low*` code is proven memory safe, correct against the spec and secret independent, then KaRaMeL prints C.
3. Fiat-Crypto: one generic field-arithmetic algorithm is proved correct in Coq once, then specialised by partial evaluation into straight-line C for each prime.
4. The C ships inside ordinary libraries. Proofs cover the verified functions only; the glue around them and the C compiler are trusted, unless a verified compiler is used.

**Fiat-Crypto** (Andres Erbsen, Jade Philipoom, Jason Gross, Robert Sloan and Adam Chlipala at MIT) takes the opposite route: write field arithmetic once as short, generic, proven code in the Coq proof assistant (since renamed Rocq), then specialise it per prime into fast C. Their 2019 paper reports that the generated Curve25519 and P-256 code went into BoringSSL (Google's fork of OpenSSL), that "Chrome version 65 is the first release to use our P-256 code", and that the two curves together then accounted for "over 99% of ECDH connections" in BoringSSL. Its trusted computing base "includes a simple pretty-printer and the C language toolchain".

**libcrux** (from Cryspen, a company that builds formally verified cryptography and co-authored the PQXDH analysis) is a Rust library that includes `HACL*`-generated code and Rust code verified with the **hax** toolchain, where indicated "panic free and functionally correct against a mathematical spec". OpenSSH's portable tree extracts its ML-KEM code from libcrux (script `mlkem_mldsa.sh`).

Why proofs beat tests here: the final reduction of a field element modulo $p = 2^{255}-19$ must subtract $p$ exactly when the value lies in $[p, 2^{255})$, a range of 19 values out of $2^{255}$. The toy below hides a classic shortcut bug in that check (it ignores the two middle limbs). Z3, an SMT solver (Satisfiability Modulo Theories: a SAT solver extended with theories such as fixed-width bit vectors), checks the claim for all $2^{255}$ inputs at once. A million random tests are also run against the buggy version.

```
# freeze.py: final reduction mod p = 2^255 - 19 on four 64-bit limbs.
# Spec: for 0 <= x < 2^255, return x mod p.  Toy bug, real bug class.
import random
from z3 import BitVec, BitVecVal, Extract, And, If, ULT, UGE, URem, Solver, sat
P = 2**255 - 19
ONES, TOP = 2**64 - 1, 2**63 - 1      # p's limbs: TOP, ONES, ONES, 2^64-19

def ge_p(limb, buggy):                 # is x >= p ?  limb(i): 64-bit word i
    mids = [] if buggy else [limb(1) == ONES, limb(2) == ONES]
    return And(limb(3) == TOP, *mids, UGE(limb(0), 2**64 - 19))

def freeze(x, buggy):
    limb = lambda i: Extract(64 * i + 63, 64 * i, x)
    return If(ge_p(limb, buggy), x - P, x)

x = BitVec('x', 256)
for buggy in (True, False):
    s = Solver()
    s.add(ULT(x, BitVecVal(2**255, 256)))          # input precondition
    s.add(freeze(x, buggy) != URem(x, BitVecVal(P, 256)))
    if s.check() == sat:
        print('buggy: counterexample x =', hex(s.model()[x].as_long()))
    else:
        print('fixed: proved equal to x mod p for all 2^255 inputs')

def ge_p_int(v, buggy):               # the same buggy check on Python ints
    w = [(v >> (64 * i)) & ONES for i in range(4)]
    mids = buggy or (w[1] == ONES and w[2] == ONES)
    return w[3] == TOP and mids and w[0] >= 2**64 - 19
random.seed(1)
fails = 0
for _ in range(1_000_000):
    v = random.getrandbits(255)
    got = v - P if ge_p_int(v, True) else v
    fails += got != v % P
print('random tests of the buggy version: 1,000,000 run,', fails, 'failures')
```
*Toy example written for this course (the bug is invented, the bug class is real). Run in a venv with pip install z3-solver.*

```
$ python freeze.py
buggy: counterexample x = 0x7fffffffffffffffdabdbe7fffcfeffffffffffffff7ffffffffffffffffffef
fixed: proved equal to x mod p for all 2^255 inputs
random tests of the buggy version: 1,000,000 run, 0 failures
```
*Real output (z3-solver 5.4.1). The counterexample has the top limb all ones and the bottom limb at least 2^64 - 19; a random input hits that top limb with probability about 2^-63. The exact hex value may differ between Z3 versions.*

> **key:** Verified crypto changes what you trust: from "the authors and the tests were careful" to "the specification is right and the proof checker is sound". Specs are short and read like the standard, so reviewers can check them. That trade is why browsers and kernels now ship verified primitives.

**Quiz:** HACL*'s C code is verified for memory safety, correctness and secret independence. Which statement is still an assumption, not a proven fact?
A. The code computes the function in its F* specification
B. The F* specification matches the intended standard and the C compiler preserves the verified behaviour
C. The code never reads out of bounds
D. Branches never depend on secret data in the Low* source

*Answer:* B. The F* specification matches the intended standard and the C compiler preserves the verified behaviour. Proofs connect code to a spec. Whether the spec matches the standard is checked by review and test vectors, and the compiler is trusted: a verified compiler such as CompCert (lesson 12) removes that trust for correctness, but not for constant time.

**Quiz:** Why do random tests almost never find a wrong final-reduction check like the one in freeze.py?
A. The wrong outputs occur only for inputs in a tiny region (here the top limb must be all ones), which uniform sampling essentially never hits
B. Python's random generator is weak
C. The bug only appears on ARM CPUs
D. The tests use the wrong modulus

*Answer:* A. The wrong outputs occur only for inputs in a tiny region (here the top limb must be all ones), which uniform sampling essentially never hits. With uniform 255-bit inputs, the top 64-bit limb equals 2^63 - 1 with probability about 2^-63. A solver reasons symbolically about all inputs and goes straight to the region where the code and the spec disagree.

## Lesson 11: Constant-time code: secret independence, checked by tools

A **timing side channel** leaks a secret through how long code takes. The textbook case is comparing a received authentication tag with the correct one byte by byte and stopping at the first mismatch. Each extra correct byte makes the comparison slightly slower, so an attacker who can submit guesses and time the answers recovers the tag one byte at a time instead of guessing it whole.

**Constant-time** programming (better named **secret-independent**) forbids three things: branching on a secret, using a secret as a memory index (cache lines reveal which address was touched), and instructions whose duration depends on their operands, such as division on many CPUs.

```
#include <stdio.h>
#include <stddef.h>

/* Leaky: returns at the first differing byte, so the run time
   tells an attacker how many leading bytes of a guess are right. */
int tag_equal_leaky(const unsigned char *a, const unsigned char *b, size_t n) {
    for (size_t i = 0; i < n; i++)
        if (a[i] != b[i]) return 0;
    return 1;
}

/* Fixed: always touches every byte and never branches on secret
   data; only the final yes/no answer depends on the tags. */
int tag_equal_ct(const unsigned char *a, const unsigned char *b, size_t n) {
    unsigned char diff = 0;
    for (size_t i = 0; i < n; i++)
        diff |= a[i] ^ b[i];
    return diff == 0;
}

int main(void) {
    unsigned char tag[4] = {0xde, 0xad, 0xbe, 0xef};
    unsigned char g1[4]  = {0xde, 0xad, 0x00, 0x00};
    unsigned char g2[4]  = {0xde, 0xad, 0xbe, 0xef};
    printf("leaky: %d %d   ct: %d %d\n", tag_equal_leaky(tag, g1, 4),
           tag_equal_leaky(tag, g2, 4), tag_equal_ct(tag, g1, 4),
           tag_equal_ct(tag, g2, 4));
    return 0;
}
```
*Compile with cc -Wall -O2 ctcmp.c -o ctcmp and run ./ctcmp. Both functions give the same answers; only the leaky one returns early.*

```
$ ./ctcmp
leaky: 0 1   ct: 0 1
```
*Real output. Functional tests cannot tell the two versions apart, which is exactly why timing leaks survive testing.*

**Animation: Early exit leaks how many leading bytes match**
1. Leaky compare, byte 0: equal, keep going. The attacker controls the guess and measures the total time.
2. Byte 1: equal again. One more loop iteration means a little more time.
3. Byte 2 differs: return 0 after 3 steps. A guess with 3 correct bytes would run 4 steps, so timing reveals the length of the correct prefix.
4. Constant-time compare: always 4 steps, OR-ing a ^ b into diff. Only the final yes or no depends on the secret, and that answer is public anyway.

Reviewing by eye does not scale, so verified libraries enforce the rule mechanically. `HACL*` calls it **secret independence**, enforced by types in its integer library ([Lib.IntTypes.fsti](https://github.com/hacl-star/hacl-star/blob/main/lib/Lib.IntTypes.fsti)): every machine integer is labelled SEC or PUB. Comparisons that return a boolean (`eq`, `lt`) and division exist only for PUB integers; secret values get `eq_mask` and `lt_mask`, which return an all-ones or all-zeros secret mask. Buffer indices have the public type `size_t`. Leaky code simply does not type-check. CyBOK describes tools that work closer to the machine: **Vale** reasons about assembly whose semantics include timing and memory access, and **Jasmin** checks portable assembly (CyBOK mentions **CT-Verif**, a separate constant-time checker, alongside it), since a C compiler is free to turn branch-free source into a branch.

The toy checker below captures the `HACL*` idea as taint tracking on Python source: mark the secret inputs, propagate through assignments, and reject secret-dependent branches and indices.

```
# ct_check.py: a toy constant-time checker in the spirit of HACL*'s
# secret integers: secrets may flow into arithmetic, never into a
# branch condition, a loop condition or an array index.
import ast

def check(src, secrets):
    tainted, problems = set(secrets), []
    uses = lambda e: {n.id for n in ast.walk(e) if isinstance(n, ast.Name)}
    for node in ast.walk(ast.parse(src)):
        if isinstance(node, (ast.Assign, ast.AugAssign)):   # taint flows
            value_names = uses(node.value)
            if isinstance(node, ast.AugAssign):
                value_names |= uses(node.target)
            if value_names & tainted:
                targets = node.targets if isinstance(node, ast.Assign) else [node.target]
                for t in targets: tainted |= uses(t)
        if isinstance(node, (ast.If, ast.While)) and uses(node.test) & tainted:
            problems.append(f'line {node.lineno}: branch on secret')
        if isinstance(node, ast.Subscript) and uses(node.slice) & tainted:
            problems.append(f'line {node.lineno}: secret array index')
    return problems or ['ok: no secret-dependent branch or index']

leaky = '''
for i in range(16):
    x = mac[i]
    if x != tag[i]:
        return False
return True'''

fixed = '''
diff = 0
for i in range(16):
    diff |= mac[i] ^ tag[i]
return diff == 0'''

print(check(leaky, {'mac', 'tag'}))
print(check(fixed, {'mac', 'tag'}))
```
*Toy written for this course: a static taint check over Python's ast module. Python itself is never constant time; the point is the rule, not the runtime.*

```
$ python3 ct_check.py
['line 4: branch on secret']
['ok: no secret-dependent branch or index']
```
*Real output. In the leaky version x is tainted by mac[i] and then used in an if; in the fixed version secrets only flow through OR and XOR.*

**Real case: Dragonblood (2019).** WPA3's (Wi-Fi Protected Access 3) Dragonfly handshake (SAE, Simultaneous Authentication of Equals) converts the Wi-Fi password into a curve point with a loop called "hunting and pecking" whose iteration count depends on the password. Mathy Vanhoef and Eyal Ronen showed timing and cache side channels in this encoding that "enable offline dictionary attacks"; even after the first disclosure, "patched software was still affected by a novel side-channel leak" ([paper](https://papers.mathyvanhoef.com/dragonblood.pdf)). The open-source Wi-Fi daemons' (hostapd, wpa_supplicant) [advisory](https://w1.fi/security/2019-1/sae-side-channel-attacks.txt) describes the fix: run the derivation loop "using operations that use constant time and memory access pattern". The authors' design changes went into a new draft of the protocols. The paper notes that a different variant of Dragonfly has a formal security proof, while a close variant drew criticism during standardisation; a proof in a model without execution time cannot rule out timing leaks.

> **warn:** Constant-time verification covers the leakage model it states. CyBOK notes that most current work "stops at the level of intermediate representation languages" and that models are not detailed enough "to say what happens under speculative or out-of-order execution". Spectre-class leaks need their own defences, and Hertzbleed (2022) and GoFetch (2024) leaked keys from code that was already constant time (both in the Side channels and hardware security course).

**Defender view.** Prevent: use library primitives for secret comparisons (`CRYPTO_memcmp` in OpenSSL, `hmac.compare_digest` in Python) and prefer verified implementations. Detect: timing leaks rarely show in logs; look for many near-identical failed requests from one source, which is what a byte-by-byte timing attack needs. Respond: rate-limit and lock out after repeated failed MAC or password attempts, which turns a feasible timing attack into an impractically slow one.

**Quiz:** Which change makes tag_equal_leaky secret-independent?
A. Add a random sleep before returning
B. Compare the bytes in reverse order
C. Compile with -O3
D. Accumulate diff |= a[i] ^ b[i] over all bytes and return diff == 0

*Answer:* D. Accumulate diff |= a[i] ^ b[i] over all bytes and return diff == 0. Random delays add noise but averaging removes it. Reversing order still exits early. Optimisation flags can even introduce branches. Touching every byte with branch-free operations removes the secret-dependent timing.

**Quiz:** A function only does arithmetic on secrets, but uses a secret byte as an index into a 256-entry lookup table. Is it constant time under HACL*'s rules?
A. Yes, there is no branch
B. Yes, if the table fits in one page
C. No: secret-dependent memory addresses can leak through cache timing
D. Only on CPUs without caches

*Answer:* C. No: secret-dependent memory addresses can leak through cache timing. Which cache line is loaded depends on the index, and cache attacks can observe that. Table lookups indexed by secrets are why many older AES implementations leaked keys.

## Lesson 12: Verified kernels and compilers: seL4's security proofs and CompCert

The Formal verification of systems code course introduced seL4: a microkernel (a minimal operating-system kernel that leaves drivers and services to user space) whose C code has a machine-checked proof, in the Isabelle/HOL proof assistant, that it refines an abstract specification, plus a proof that the compiled binary matches the C on some architectures. CyBOK records the effort: "roughly 20 person-years", about 11 of them for the seL4-specific proof.

For security, functional correctness is the foundation, not the goal. The goal is isolation: one component cannot read or tamper with another unless the configuration allows it. seL4's [proofs page](https://sel4.systems/Verification/proofs.html) lists three security properties proved on top of correctness.

- **Integrity**: a component cannot modify data without authorisation.
- **Availability**: a component cannot interfere with other components' access to resources.
- **Confidentiality**: a component cannot learn information it is not authorised to see. This is an information-flow (noninterference) property, the hyperproperty kind from lesson 4.

Each holds only for a correctly set-up system: the page notes that "for integrity to hold, isolated components cannot be given write access to each other", and confidentiality holds "between security domains of seL4's domain scheduler, not between arbitrary threads". The proof covers the kernel's enforcement; your capability configuration is part of what you must get right.

**Animation: What the seL4 proofs connect, and what they assume**
1. Refinement chain: C refines the executable spec, which refines the abstract spec. Properties proved about the abstract spec therefore hold of the C code.
2. The security properties are proved on the abstract spec and carried down the chain. In the configurations that support it, a further proof shows the binary implements the C.
3. Stated assumptions: about 340 lines of assembly, boot code, cache and TLB (address cache) management, the hardware model, and that DMA (direct memory access) devices are absent or do not interfere.
4. Confidentiality assumes the hardware model captures all information channels, which seL4's own page says is not the case: the proof covers in-kernel storage channels but not timing channels.

The [assumptions page](https://sel4.systems/Verification/assumptions.html) is unusually frank. On side channels it says the confidentiality conclusion "holds only for the channels visible in the model", that "information flow proofs ... can never be absolute", and that "in practice the proof covers all in-kernel storage channels but does not cover timing channels". A **storage channel** leaks through state one component can read (a shared variable, a queue length); a **timing channel** leaks through how long things take. This is the same boundary that constant-time verification ran into in lesson 11.

**CompCert** is a C compiler that, in its [project's](https://compcert.org/) words, comes with "a mathematical, machine-checked proof that the generated executable code behaves exactly as prescribed by the semantics of the source program". The proof is checked in the Rocq prover (formerly Coq). That matters for security because a proof about C code, such as `HACL*`'s, is only as good as the compiler that produces the binary. CyBOK notes that `HACL*`'s `F*` code is written in a subset "that can be translated to C and subsequently to assembler using either conventional or verified compilers".

The best evidence for what such a proof buys came from people trying to break it. Xuejun Yang, Yang Chen, Eric Eide and John Regehr built Csmith, a random C program generator, and reported "more than 325 previously unknown bugs" in compilers ([PLDI 2011](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf)).

```
#include <stdio.h>
/* From Yang et al., PLDI 2011: CompCert 1.6 for PowerPC returned 0 here. */
int bar(unsigned x) {
    return -1 <= (1 && x);   /* (1 && x) is an int, 0 or 1; -1 <= 0 or 1 */
}
int main(void) {
    printf("bar(0) = %d, bar(7) = %d\n", bar(0), bar(7));
    return 0;
}
```
*One of the CompCert bugs Csmith found, as printed in the paper. (1 && x) has type int and value 0 or 1, so -1 <= it is always true.*

```
$ cc -Wall -O2 promo.c -o promo && ./promo
promo.c:4:15: warning: result of comparison of constant -1 with boolean
      expression is always true [-Wtautological-constant-out-of-range-compare]
bar(0) = 1, bar(7) = 1
```
*Real output with Apple clang 21 (the warning's source excerpt and summary line trimmed). The paper reports that CompCert 1.6 for PowerPC returned 0 for this function.*

That bug and five like it were in CompCert's **unverified front-end**; partly in response, the main developer "expanded the verified portion of CompCert to include C's integer promotions and other tricky implicit casts". Two more bugs came from a gap in CompCert's PowerPC semantics: the width of the 16-bit displacement field used to allocate a large stack frame was not constrained, "on the assumption that the assembler would catch out-of-range values", which, the authors note, it did, so these two showed up as rejected assembly rather than wrong code. The headline result: "the middle-end bugs we found in all other compilers are absent" from CompCert, and after "about six CPU-years" of testing it was "the only compiler we have tested for which Csmith cannot find wrong-code errors". The authors' own conclusion: "verification does not obviate testing, but rather complements it".

> **key:** A verified system is a chain: properties, specification, code, compiler, hardware. Every link that is proved is strong; every link that is assumed or unverified (front-end, assembly, hardware model, timing) is where the remaining bugs live. When you read "formally verified", ask for the list of assumptions; good projects publish one.

**Quiz:** seL4's confidentiality proof holds. Which leak can still occur between two isolated components?
A. A timing channel, such as one component modulating cache usage while the other measures its own run time
B. One component writing to the other's memory
C. A kernel buffer overflow
D. One component reading the other's capability table through a system call

*Answer:* A. A timing channel, such as one component modulating cache usage while the other measures its own run time. The proof covers storage channels in the kernel but explicitly not timing channels, because the hardware model has no notion of time. Memory writes, buffer overflows and unauthorised reads through system calls are excluded by the proofs.

**Quiz:** Csmith found bugs in CompCert 1.6. Why does this not contradict CompCert's correctness proof?
A. The proof was wrong
B. The bugs were in parts outside the verified core (the front-end, and an assumption about the assembler), which the proof did not cover
C. Csmith generated invalid C
D. PowerPC is not supported

*Answer:* B. The bugs were in parts outside the verified core (the front-end, and an assumption about the assembler), which the proof did not cover. The proof covers the verified passes against the semantics they assume. Bugs sat in the unverified front-end and in a gap in the PowerPC specification. In the verified middle-end, where other compilers had many bugs, Csmith found none.

## Lesson 13: Automated reasoning at cloud scale: Zelkova, s2n and Cedar

Many cloud incidents start with configuration, not exotic exploits. An access policy is a small program that decides who may do what to which resource, and a misread wildcard can make a bucket public. In a case reported in May 2022, a misconfigured AWS bucket tied to Pegasus Airlines' electronic flight bag software exposed 6.5 TB, including crew personal data and source code with plain-text passwords and secret keys ([Infosecurity Magazine](https://www.infosecurity-magazine.com/news/turkish-airline-exposes-flight/)).

**Zelkova** is AWS's policy analysis engine, described in a 2018 paper by John Backes, Byron Cook, Neha Rungta and colleagues at AWS. It "encodes the semantics of policies into SMT, compares behaviors, and verifies properties", is "invoked many millions of times daily", and backs services including Amazon S3, AWS Config, Amazon Macie, Trusted Advisor and GuardDuty ([paper](https://d1.awsstatic.com/Security/pdfs/Semantic_Based_Automated_Reasoning_for_AWS_Access_Policies_Using_SMT.pdf)).

The encoding follows the policy language's semantics. A request is a principal $p$, an action $a$ and a resource $r$. Each statement becomes a formula over them, and the policy allows a request when some Allow statement matches and no Deny statement does:

$\text{Allowed} = \bigvee_{S \in \text{Allow}} [\![S]\!] \;\wedge\; \neg \bigvee_{S \in \text{Deny}} [\![S]\!]$

Questions then become logic. "Does policy X allow nothing that Y does not?" is the claim $X \Rightarrow Y$; Zelkova asks an SMT solver for a request where $X \wedge \neg Y$ holds. If none exists, the claim is proved for every possible request; if one does, the solver hands back that request as a counterexample. Wildcards turn into string and regular-expression constraints, which makes the problem PSPACE-complete, yet the paper reports 99% of real questions answered in under 160 ms.

```
# zelkova_toy.py: the two S3 policies from the Zelkova paper (FMCAD 2018),
# encoded as formulas over a request (principal p, action a, resource r).
from z3 import String, StringVal, PrefixOf, And, Or, Not, Implies, Solver, sat

p, a, r = String('p'), String('a'), String('r')
S = StringVal
# Policy X: students read the exam; TAs read the exam and the answers.
X = Or(And(a == S('getObject'), p == S('students'), r == S('cs240/Exam.pdf')),
       And(a == S('getObject'), p == S('tas'),
           Or(r == S('cs240/Exam.pdf'), r == S('cs240/Answer.pdf'))))
# Policy Y: allow anyone getObject on cs240/*, deny students the answers.
Y_allow = And(a == S('getObject'), PrefixOf(S('cs240/'), r))
Y_deny = And(a == S('getObject'), p == S('students'), r == S('cs240/Answer.pdf'))
Y = And(Y_allow, Not(Y_deny))   # some allow matches and no deny matches

def holds_for_all(claim):
    s = Solver(); s.add(Not(claim))      # look for a counterexample
    if s.check() == sat:
        m = s.model()
        return f'NO, e.g. p={m[p]} a={m[a]} r={m[r]}'
    return 'yes, for every possible request'

print('Everything X allows, Y allows?   ', holds_for_all(Implies(X, Y)))
print('Everything Y allows, X allows?   ', holds_for_all(Implies(Y, X)))
known = Or(p == S('students'), p == S('tas'))
print('Only students and TAs get in (Y)?', holds_for_all(Implies(Y, known)))
```
*The two S3 policies from the paper's Figure 2, encoded with Z3's string theory (pip install z3-solver in a venv). PrefixOf stands in for the cs240/* wildcard.*

```
$ python zelkova_toy.py
Everything X allows, Y allows?    yes, for every possible request
Everything Y allows, X allows?    NO, e.g. p="!0!" a="getObject" r="cs240/"
Only students and TAs get in (Y)? NO, e.g. p="" a="getObject" r="cs240/"
```
*Real output (z3-solver 5.4.1). The counterexample strings are whatever the solver finds first; any principal other than students and tas works.*

**Animation: From a policy to a proof or a counterexample**
1. Policy X lets students read Exam.pdf and TAs read Exam.pdf and Answer.pdf. Policy Y allows anyone getObject on cs240/* and denies students Answer.pdf.
2. Is X at most as permissive as Y? The solver looks for a request X allows and Y denies, finds none, and so proves it for every possible request.
3. Does Y allow only students and TAs? The solver returns a request from some other principal: Y makes the bucket publicly readable, exactly the paper's point.
4. Simplified: the real engine also encodes conditions (source IP, VPC, prefixes), case-insensitive matching and many policy types, and asks a sequence of refining questions.

You meet Zelkova through **IAM Access Analyzer** (IAM: AWS Identity and Access Management, the service that holds these policies). Its documentation says it "uses a technology called Zelkova" that "translates IAM policies into equivalent logical statements" and "applies Zelkova repeatedly to a policy, using increasingly specific queries" to describe what external access a policy grants ([AWS docs](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-concepts.html)). The same docs note it does not examine access logs: a finding says what is possible, not what happened.

**s2n-tls** is AWS's open-source TLS library. Galois, a formal methods company, proved its HMAC and DRBG (deterministic random bit generator) implementations equivalent to specifications in Cryptol, Galois's specification language, using its Software Analysis Workbench (SAW), and wired the proofs into continuous integration so they re-run on every code change ([Galois](https://galois.com/project/amazon-s2n/)).

**Cedar** is an open-source authorisation policy language from AWS (policies are permit and forbid rules over principals, actions and resources). Its design paper says the language was "finely balanced to allow for a sound and complete logical encoding", so policy changes can be checked to not alter permissions, and that Cedar is "modeled ... in the Lean programming language" with key properties proved in Lean's proof assistant ([arXiv 2403.04651](https://arxiv.org/abs/2403.04651)).

The companion paper names the process **verification-guided development**: prove properties of an executable model, then use differential random testing (run model and production Rust on the same random inputs and compare) to check the code matches. Proofs found "4 bugs in Cedar's policy validator"; differential and property-based testing found "21 additional bugs" ([arXiv 2407.01688](https://arxiv.org/abs/2407.01688)).

> **tip:** Defender use: run Access Analyzer (or an equivalent policy checker) in CI so a pull request that makes a resource externally accessible fails before deployment, and alert on new external-access findings in production. Treat a finding as "this access is possible"; confirm actual use from CloudTrail logs (AWS's record of API calls).

**Quiz:** A Zelkova-style check of "policy Y allows only students and TAs" returns unsat. What does that mean?
A. The solver ran out of time
B. Some request from another principal is allowed
C. The policy is syntactically invalid
D. No request from anyone else is allowed by Y, for every possible principal, action and resource

*Answer:* D. No request from anyone else is allowed by Y, for every possible principal, action and resource. The question is encoded as: find a request Y allows whose principal is neither students nor tas. Unsat means no such request exists, so the property holds for all requests, not only the ones someone thought to test.

**Quiz:** How did Cedar's team check that the production Rust matches the Lean model they proved properties about?
A. They proved the Rust code correct line by line in Lean
B. Differential random testing: run the model and the Rust on the same random inputs and compare results
C. Code review only
D. They compiled Lean to Rust

*Answer:* B. Differential random testing: run the model and the Rust on the same random inputs and compare results. Proofs cover the model; differential random testing connects the model to the production code, and property-based testing covers unmodelled parts. Together these found 21 bugs beyond the 4 found by proofs.

## Lesson 14: Model checking a distributed security protocol with TLA+

Not every security protocol involves cryptography. Revoking a stolen session token across several servers is a distributed protocol with a security invariant: once the administrator is told "revoked", no server accepts the token again. The Formal verification of systems code course taught TLA+ (Temporal Logic of Actions) and TLC (its explicit-state model checker) on consensus; here the same tools check a security property.

The design: an admin service sends the revocation to every replica, each replica keeps its own copy of the revocation list, and the admin sees "revoked" when the service confirms. The attacker holds the stolen token and keeps presenting it to any replica it likes.

```
---------------------------- MODULE Revoke ----------------------------
\* An admin revokes a stolen token; replicas check their own copy of
\* the revocation list. Safety: after "revoked", no replica accepts it.
EXTENDS Naturals
CONSTANTS Replicas, WaitForAcks, Durable

VARIABLES sent, known, acks, done, badAccept
vars == <<sent, known, acks, done, badAccept>>

Init == /\ sent = FALSE            \* revoke message sent?
        /\ known = [r \in Replicas |-> FALSE]
        /\ acks = {}
        /\ done = FALSE            \* admin sees "revoked"
        /\ badAccept = FALSE

SendRevoke == /\ ~sent /\ sent' = TRUE
              /\ UNCHANGED <<known, acks, done, badAccept>>

Deliver(r) == /\ sent /\ ~known[r]
              /\ known' = [known EXCEPT ![r] = TRUE]
              /\ acks' = acks \cup {r}
              /\ UNCHANGED <<sent, done, badAccept>>

Confirm == /\ sent /\ ~done
           /\ (WaitForAcks => acks = Replicas)
           /\ done' = TRUE
           /\ UNCHANGED <<sent, known, acks, badAccept>>

Accept(r) == /\ ~known[r]           \* replica still thinks token is valid
             /\ badAccept' = (badAccept \/ done)
             /\ UNCHANGED <<sent, known, acks, done>>

Restart(r) == /\ known' = [known EXCEPT ![r] = Durable /\ known[r]]
              /\ UNCHANGED <<sent, acks, done, badAccept>>

Next == \/ SendRevoke \/ Confirm
        \/ \E r \in Replicas : Deliver(r) \/ Accept(r) \/ Restart(r)

Spec == Init /\ [][Next]_vars
NoAcceptAfterRevoke == ~badAccept
=========================================================================
```
*Written for this course. WaitForAcks and Durable are design choices, set as constants in the model configuration. Restart models a replica process restarting and reloading its list.*

Read the actions as the attacker and the environment see them. `Accept(r)` can happen at any time: the attacker presents the token, and if replica r has not heard of the revocation it accepts, which is a violation if the admin was already told "revoked". `Restart(r)` models a crash and restart: with `Durable = FALSE` the replica's in-memory list is lost. `Confirm` is the moment the admin sees success. TLC explores every interleaving of these steps for two replicas.

```
$ java -cp tla2tools.jar tlc2.TLC -config buggy.cfg Revoke.tla   # WaitForAcks=FALSE
Error: Invariant NoAcceptAfterRevoke is violated.
State 2: <SendRevoke ...>   State 3: <Confirm ...>   State 4: <Accept ...>
7 distinct states found

# WaitForAcks=TRUE, Durable=FALSE
Error: Invariant NoAcceptAfterRevoke is violated.
State 2: <SendRevoke>  3: <Deliver>  4: <Restart>  5: <Deliver>
State 6: <Confirm>  7: <Accept>
14 distinct states found

# WaitForAcks=TRUE, Durable=TRUE
Model checking completed. No error has been found.
6 distinct states found
```
*Real TLC 2.19 results (tla2tools.jar v1.7.4 from the tlaplus releases page, run with Java from a scratch folder), condensed to the action names of each counterexample. Each config also sets Replicas = {r1, r2} and CHECK_DEADLOCK FALSE.*

**Animation: TLC's second counterexample: an acknowledged revocation forgotten**
1. The admin service sends the revocation to both replicas. WaitForAcks is on: it will only confirm after every replica has acknowledged.
2. r1 stores the revocation in memory and acknowledges. Its ack is now counted.
3. r1 restarts. Durable is off, so its in-memory list is gone, but the ack it already sent stays counted.
4. r2 receives the revocation and acknowledges. All acks are in, so the service confirms and the admin is told "revoked".
5. The attacker presents T to r1, which no longer knows about the revocation and accepts it. The invariant is broken after a confirmed revocation.

The first bug is the obvious one: confirming before replicas know. The second is the kind TLC is good at: acknowledgement plus volatile state. Each step is reasonable in isolation, and the bad order needs a restart in a narrow window, which tests rarely produce. The fix the model checker accepts is to make the revocation **durable before acknowledging** (write it to disk or a replicated log, then ack), so a restart cannot undo it.

The same exploration in Python, as a check that nothing magic happens inside TLC:

```
# revoke.py: the Revoke spec as a Python breadth-first state explorer.
from collections import deque
R = ('r1', 'r2')

def next_states(s, wait_for_acks, durable):
    sent, known, acks, done, bad = s
    if not sent:
        yield 'SendRevoke', (True, known, acks, done, bad)
    for i, r in enumerate(R):
        if sent and not known[i]:
            k = known[:i] + (True,) + known[i+1:]
            yield f'Deliver({r})', (sent, k, acks | {r}, done, bad)
        if not known[i]:                       # replica accepts the token
            yield f'Accept({r})', (sent, known, acks, done, bad or done)
        k = known[:i] + (durable and known[i],) + known[i+1:]
        yield f'Restart({r})', (sent, k, acks, done, bad)
    if sent and not done and (not wait_for_acks or acks == frozenset(R)):
        yield 'Confirm', (sent, known, acks, True, bad)

def check(wait_for_acks, durable):
    init = (False, (False, False), frozenset(), False, False)
    todo, seen = deque([(init, [])]), {init}
    while todo:
        s, trace = todo.popleft()
        if s[4]:                               # invariant ~badAccept broken
            return 'VIOLATED: ' + ' -> '.join(trace)
        for label, n in next_states(s, wait_for_acks, durable):
            if n not in seen:
                seen.add(n); todo.append((n, trace + [label]))
    return f'holds in all {len(seen)} reachable states'

for w, d in ((False, False), (True, False), (True, True)):
    print(f'WaitForAcks={w!s:5} Durable={d!s:5}', check(w, d))
```
*A breadth-first explorer mirroring Revoke.tla: same actions, same invariant. Plain python3.*

```
$ python3 revoke.py
WaitForAcks=False Durable=False VIOLATED: SendRevoke -> Confirm -> Accept(r1)
WaitForAcks=True  Durable=False VIOLATED: SendRevoke -> Deliver(r1) -> Restart(r1) -> Deliver(r2) -> Confirm -> Accept(r1)
WaitForAcks=True  Durable=True  holds in all 6 reachable states
```
*Real output: the same two counterexamples as TLC, and the same 6 reachable states for the fixed design.*

> **warn:** The model is small on purpose: two replicas, one token, no message loss or duplication. A real design review would add those environment actions (the Formal verification of systems code course shows how) and a liveness property (the revocation eventually completes). A passing check is only as strong as the environment you allowed.

**Quiz:** TLC finds no violation with WaitForAcks = TRUE and Durable = TRUE. Which change to the model would most likely bring a new counterexample worth investigating?
A. Add an action that lets a replica restore its list from an old backup
B. Rename the replicas
C. Remove the Accept action
D. Reduce to one replica

*Answer:* A. Add an action that lets a replica restore its list from an old backup. Restoring an old snapshot re-creates the volatile-state problem through a different door. Removing Accept or replicas makes the model weaker and hides bugs; renaming changes nothing.

**Quiz:** Why is the second counterexample hard to find by testing the real system?
A. It needs a quantum attacker
B. It only happens with more than 100 replicas
C. It needs a restart in a narrow window between acknowledging and confirming, an interleaving tests rarely produce
D. TLC invents behaviours the real system cannot have

*Answer:* C. It needs a restart in a narrow window between acknowledging and confirming, an interleaving tests rarely produce. The failure needs a specific order of independent events. Exhaustive exploration tries every order of the modelled steps; tests sample a few.

## Lesson 15: Where proofs stop: models, side channels and wrong specs

Every lesson so far has shown a boundary. This one collects them, because the most common way verified systems fail is at a boundary nobody wrote down. CyBOK names the two central limits: "one verifies properties of models, not the actual systems used", and "one may simply fail to specify all relevant system requirements". To which you can add: the tools and their assumptions are trusted, and side channels are usually outside the model.

**Real case: KRACK (2017).** Wi-Fi's WPA2 four-way handshake had security proofs. Mathy Vanhoef and Frank Piessens showed that by manipulating and replaying handshake messages, so that message 3 arrives again, an attacker makes a client **reinstall** a key it is already using, which resets the packet number (the nonce) and replay counter of the encryption layer; nonce reuse then lets traffic be decrypted or forged depending on the cipher. Their paper is precise about why the proofs did not help: "our attacks do not violate the security properties proven in formal analysis", because "the proofs do not model key installation" ([CCS 2017](https://papers.mathyvanhoef.com/ccs2017.pdf)). Matthew Green, a cryptographer at Johns Hopkins University, put it this way: the handshake and the encryption protocol were each studied in isolation, and "apparently nobody looked closely at the two components as they were connected together" ([blog](https://blog.cryptographyengineering.com/2017/10/16/falling-through-the-kracks/)).

**Animation: Where verified systems have failed**
1. The chain from intent to running system. Only the model to proof step is machine-checked in a typical protocol analysis.
2. Requirement gap: the goal was never stated. QUIC's analyses lacked a client-authentication goal; TLS 1.3 clients cannot tell if the server accepted their certificate.
3. Model gap: the model omits behaviour that matters. KRACK: the handshake proofs did not model when keys are installed.
4. Unverified parts: CompCert's front-end bugs, the C glue around verified primitives, an implementation mistake like goto fail.
5. Physical gap: timing and cache channels below the model. Dragonblood's password leaks; seL4's confidentiality proof excludes timing.

Lining up the course's cases against that chain:

- **Missing or wrong goal**: the QUIC 0-RTT unknown key share went unnoticed because no analysis "formulate[d] an authentication goal that exposed the flaw"; the TLS 1.3 client-certificate gap is a goal the standard chose not to provide.
- **Missing assumption**: 5G-AKA's dependence on unstated channel properties, which let an operator conform and still be insecure.
- **Model omits behaviour**: KRACK's key reinstallation.
- **Unverified component**: CompCert's front-end; goto fail (from TLS and PKI in practice), a duplicated line that skipped signature checking in code no protocol proof touches.
- **Below the model**: Dragonblood's timing and cache leaks; seL4's excluded timing channels.

Vanhoef and Piessens add a social warning: "formal proofs may in fact be counterproductive: once a protocol is formally verified, the community may become less interested in auditing actual implementations". The response is not to distrust proofs but to read them like contracts. For any "formally verified" claim, ask:

1. **Which artefact?** Design model, source code, or binary?
2. **Which properties?** Exact secrecy, agreement or equivalence statements, and under which attacker and compromise model.
3. **Which assumptions?** Primitives, channels, compiler, hardware, configuration.
4. **What is excluded?** Timing, unverified glue, liveness, denial of service.
5. **Does it still match?** Proofs re-run in CI on every change, as for s2n, or a one-off result on an old draft?

> **key:** A proof moves risk from "did we test enough" to "did we state the right thing, and do the assumptions hold". Put your review effort where the proof stops: the goals, the model's omissions, the trusted components and the side channels.

**Where to practise.** Everything here runs on a laptop with no special hardware:

- The [Tamarin manual](https://tamarin-prover.com/manual/) walks through writing and proving protocol models; the repository's `examples/classic` folder holds NSPK3 and NSLPK3 from lesson 6.
- The [ProVerif manual](https://bblanche.gitlabpages.inria.fr/proverif/manual.pdf) has a tutorial chapter and many example models.
- [Learn TLA+](https://learntla.com/) teaches specification and model checking for designs like lesson 14.
- The [Z3 guide](https://microsoft.github.io/z3guide/) teaches SMT queries in the browser, a good next step from lessons 10 and 13.

A good first exercise: model a protocol you use at work, state its goals as lemmas, and add an exists-trace sanity lemma before trusting any result.

**Quiz:** The WPA2 four-way handshake had security proofs, yet KRACK broke WPA2 in practice. According to the KRACK paper, why?
A. The proofs contained a mathematical error
B. KRACK broke AES
C. The proofs assumed a passive attacker
D. The proven properties (key secrecy, authentication) still held; the models did not include when keys are installed, so reinstallation and nonce reset were outside them

*Answer:* D. The proven properties (key secrecy, authentication) still held; the models did not include when keys are installed, so reinstallation and nonce reset were outside them. KRACK does not leak the session key and does not violate the proven properties. The gap was in the model: key installation was not part of it, and reinstalling a key resets nonces used by the encryption layer.

**Quiz:** A vendor says their protocol library is "formally verified". Which question best exposes the most likely gap?
A. Which artefact was verified (model, source or binary), against which stated properties, and under what assumptions and exclusions?
B. Which proof assistant did you use?
C. How many lines of proof are there?
D. Was the proof peer reviewed?

*Answer:* A. Which artefact was verified (model, source or binary), against which stated properties, and under what assumptions and exclusions?. Tool choice and proof size say little. The useful answer pins down the artefact, the exact properties, and what is assumed or excluded, which is where the KRACK, CompCert and Dragonblood cases all sit.

**Quiz:** Which pairing of case and gap is correct?
A. Dragonblood: missing authentication goal
B. KRACK: unverified compiler front-end
C. QUIC 0-RTT UKS: no client-authentication goal in earlier analyses
D. seL4: timing channels are covered by the confidentiality proof

*Answer:* C. QUIC 0-RTT UKS: no client-authentication goal in earlier analyses. The Inria paper says earlier QUIC analyses did not formulate the authentication goal that exposed the flaw. Dragonblood is a side channel, KRACK a model omission, and seL4 explicitly excludes timing channels.

## Sources

- [Lowe, Breaking and Fixing the Needham-Schroeder Public-Key Protocol Using FDR (TACAS 1996)](https://rd.springer.com/content/pdf/10.1007/3-540-61042-1_43.pdf)
- [Basin, CyBOK Formal Methods for Security Knowledge Area v1.0.1 (2026)](https://www.cybok.org/wp-content/uploads/CyBOK-Formal_Methods_for_Security-v1.0.1.pdf)
- [ProVerif 2.05 manual (Blanchet, Smyth, Cheval, Sylvestre)](https://bblanche.gitlabpages.inria.fr/proverif/manual.pdf)
- [Tamarin prover manual](https://tamarin-prover.com/manual/)
- [Tamarin example model NSPK3.spthy (Needham-Schroeder, 3 messages)](https://github.com/tamarin-prover/tamarin-prover/blob/develop/examples/classic/NSPK3.spthy)
- [CryptoVerif: protocol verifier in the computational model](https://bblanche.gitlabpages.inria.fr/CryptoVerif/)
- [Cremers, Horvat, Scott, van der Merwe, Automated Analysis of TLS 1.3 (draft 10, S&P 2016)](https://tls13tamarin.github.io/TLS13Tamarin/tls13-draft10.html)
- [Cremers et al., A Comprehensive Symbolic Analysis of TLS 1.3 (CCS 2017)](https://tls13tamarin.github.io/TLS13Tamarin/docs/tls13tamarin-draft21.pdf)
- [Bhargavan, Blanchet, Kobeissi, Verified Models and Reference Implementations for the TLS 1.3 Standard Candidate (S&P 2017)](https://www.ieee-security.org/TC/SP2017/papers/234.pdf)
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846.html)
- [RFC 7627: TLS Session Hash and Extended Master Secret Extension](https://www.rfc-editor.org/rfc/rfc7627.html)
- [Basin et al., A Formal Analysis of 5G Authentication (CCS 2018)](https://arxiv.org/abs/1806.10360)
- [Bhargavan, Jacomme, Kiefer, Schmidt, Formal verification of the PQXDH Post-Quantum key agreement protocol (USENIX Security 2024)](https://www.usenix.org/conference/usenixsecurity24/presentation/bhargavan)
- [Wallez et al., TreeSync: Authenticated Group Management for Messaging Layer Security (USENIX Security 2023)](https://www.usenix.org/conference/usenixsecurity23/presentation/wallez)
- [HACL*, ValeCrypt and EverCrypt project site](https://hacl-star.github.io/)
- [Protzenko et al., EverCrypt: A Fast, Verified, Cross-Platform Cryptographic Provider](https://eprint.iacr.org/2019/757)
- [Erbsen et al., Simple High-Level Code For Cryptographic Arithmetic (Fiat-Crypto, S&P 2019)](https://adam.chlipala.net/papers/FiatCryptoSP19/FiatCryptoSP19.pdf)
- [libcrux: Cryspen's verified cryptographic library](https://github.com/cryspen/libcrux)
- [seL4 verification assumptions](https://sel4.systems/Verification/assumptions.html)
- [Yang, Chen, Eide, Regehr, Finding and Understanding Bugs in C Compilers (PLDI 2011)](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf)
- [Backes et al., Semantic-based Automated Reasoning for AWS Access Policies using SMT (Zelkova, FMCAD 2018)](https://d1.awsstatic.com/Security/pdfs/Semantic_Based_Automated_Reasoning_for_AWS_Access_Policies_Using_SMT.pdf)
- [Disselkoen et al., How We Built Cedar: A Verification-Guided Approach](https://arxiv.org/abs/2407.01688)
- [Vanhoef and Piessens, Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2 (CCS 2017)](https://papers.mathyvanhoef.com/ccs2017.pdf)
- [Vanhoef and Ronen, Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd (S&P 2020)](https://papers.mathyvanhoef.com/dragonblood.pdf)
