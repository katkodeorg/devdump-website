# Smart contract and blockchain security

How blockchains and the EVM run contracts. Then it covers each major bug class with vulnerable and fixed toy code, the real incidents behind it, and how auditors and responders find and contain it.

Security · Core · 18 lessons · about 230 minutes · https://devdump.katkode.com/courses/smart-contract-blockchain-security

Why it matters: Web3 audit roles; CyBOK Distributed Systems Security KA otherwise uncovered.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Python for security work: parsing, automating and calling APIs](https://devdump.katkode.com/courses/python-for-security.md)

## What you will learn

- Explain how hash chaining, proof of work and proof of stake resist Sybil, 51 percent and eclipse attacks
- Trace calls, msg.sender and delegatecall through EVM storage, and predict which contract's state changes
- Spot reentrancy, access-control, arithmetic, unchecked-call and DoS bugs, and write the fixed version
- Explain why spot prices fail under flash loans, and how TWAPs, feeds, commit-reveal and slippage limits help
- Check signed messages for replay protection: nonce, chain id, EIP-712 domain and deadline
- Explain proxy storage collisions and how they made the Bybit theft possible
- Retell the DAO, Parity, Poly Network, Ronin, Wormhole, Nomad, Euler, Curve and Bybit incidents as a cause and a fix
- Write an invariant, fuzz a toy contract against it, and plan monitoring and incident response

## Lesson 1: What a blockchain is: a shared ledger that nobody owns

Start with the plain idea. Ana wants to pay Bo 5 tokens online. With a bank, the bank's database is the truth. The bank checks that Ana has the money, and it records the move. A **blockchain** removes that single record keeper. Many computers, called **nodes**, each keep a full copy of the same **ledger** (a list of who paid whom).

The nodes follow shared rules to agree on which payments happened and in what order. The design comes from the Bitcoin paper, *Bitcoin: A Peer-to-Peer Electronic Cash System*, by the pseudonymous Satoshi Nakamoto. Its abstract names the problem: signatures alone are not enough "if a trusted third party is still required to prevent double-spending". **Double-spending** means paying the same coins to two people. With no bank, the network itself must agree on the order of payments.

You will use three words throughout this course:

- **Transaction**: a signed instruction such as "Ana pays Bo 5". The signature proves that Ana's private key approved the transaction. (Recall digital signatures from *Cryptography for engineers*.)
- **Block**: a batch of transactions plus the **hash** of the previous block. The hash is the SHA-256-style fingerprint from the same course.
- **Chain**: blocks linked by those hashes. The name *blockchain* is literally a chain of blocks.

Every block contains the hash of the block before it. So a change to an old transaction changes the hash of its block. The new hash no longer matches the copy stored in the next block. Below is a toy chain of three blocks in Python. We cut each digest to 6 hex digits so it fits on screen.

```
import hashlib

def h(text):                  # first 6 hex digits of SHA-256, to fit on screen
    return hashlib.sha256(text.encode()).hexdigest()[:6]

def check(chain):
    prev, result = "000000", []
    for p, tx, d in chain:
        result.append("ok" if p == prev and h(p + tx) == d else "BROKEN")
        prev = d
    return result

txs = ["Ana pays Bo 5", "Bo pays Cy 2", "Cy pays Di 1"]
prev, chain = "000000", []
for tx in txs:
    digest = h(prev + tx)     # each block commits to the previous digest
    chain.append([prev, tx, digest])
    prev = digest
print([b[2] for b in chain], check(chain))

chain[0][1] = "Ana pays Bo 50"           # rewrite history in block 0
print(check(chain))
chain[0][2] = h(chain[0][0] + chain[0][1])  # recompute block 0's digest too
print([b[2] for b in chain], check(chain))
```
*Toy hash chain (Python 3, standard library only). Real chains hash a structured block header, not a string.*

```
['e7a83d', '22f688', '5db658'] ['ok', 'ok', 'ok']
['BROKEN', 'ok', 'ok']
['b3efbf', '22f688', '5db658'] ['ok', 'BROKEN', 'ok']
```
*Real output: first a valid chain, then a rewrite detected at block 0. Last, a 'repaired' block 0 breaks the link in block 1 instead.*

**Animation: Rewriting history breaks a link**
1. Three valid blocks. Each block stores the previous block's digest (top row) and its own digest (bottom row); every link matches.
2. Someone edits block 0 to say 'Ana pays Bo 50'. Recomputing its hash no longer gives e7a83d, so block 0 fails the check.
3. They overwrite block 0's digest with the new value b3efbf. Now block 1 still points to e7a83d: the break simply moves one block later.
4. To hide the edit they must recompute every later block, and on a real network also outpace honest nodes doing the same work. That race is the next lesson.

A **smart contract** is a program stored on a blockchain. Every node runs the program in the same way. [ethereum.org](https://ethereum.org/en/smart-contracts/) credits the term to Nick Szabo, who introduced the concept in 1994. The page borrows Szabo's metaphor of a vending machine: with the right inputs, a certain output is guaranteed, with no shopkeeper.

**Ethereum** is the blockchain that this course focuses on. Its docs describe Ethereum as a distributed state machine, not only a ledger. The shared state holds every account, balance and program. The state changes block by block according to fixed rules.

These facts make contract bugs severe. The code is public and runs exactly as written. The code often holds money, and it usually cannot be edited after deployment.

> **warn:** "Private" does not mean secret. The Solidity docs warn that "everything you use in a smart contract is publicly visible, even local variables and state variables marked private". Every node stores the full state. So never put passwords, keys or unrevealed answers in a contract.

> **key:** A blockchain makes recorded history very hard to rewrite. It also makes execution public and deterministic. It does **not** make the code correct, the inputs true, or the keys safe. Almost every incident in this course comes from one of those three gaps.

**Quiz:** In the toy chain, an attacker edits block 0. The attacker also recomputes the digest of block 0. What does the checker report?
A. Every block is ok, because the digest of block 0 is correct again
B. Block 1 is broken, because it still stores the old digest of block 0
C. Only block 2 is broken
D. The checker cannot check anything once a digest changes

*Answer:* B. Block 1 is broken, because it still stores the old digest of block 0. Block 1 stores the previous digest e7a83d, but block 0 now hashes to b3efbf. The attacker would have to rewrite block 1, then block 2, and so on to the tip (the newest block).

**Quiz:** Which of these does a working blockchain guarantee by itself?
A. That a contract's code has no bugs
B. That a price fed into a contract is true
C. That an agreed history of transactions is very costly to rewrite
D. That the private key signing a transaction is held by its rightful owner

*Answer:* C. That an agreed history of transactions is very costly to rewrite. Hash linking plus consensus (the rules that nodes use to agree) protects recorded history. Code bugs, false inputs (the oracle problem) and stolen keys are outside that guarantee. These three cause most losses.

## Lesson 2: Consensus under attack: Sybil, 51 percent and eclipse attacks

Who decides the order of transactions when anyone may join? A rule of one vote per node fails at once. John Douceur of Microsoft Research named the problem in *The Sybil Attack* (2002): "if a single faulty entity can present multiple identities, it can control a substantial fraction of the system". A **Sybil attack** is exactly that: one party runs thousands of fake identities.

Nakamoto's answer: "If the majority were based on one-IP-address-one-vote, it could be subverted by anyone able to allocate many IPs. Proof-of-work is essentially one-CPU-one-vote." In **proof of work** (PoW), miners (the nodes that build blocks) vote by spending computation. They search for a block whose hash meets a target. Nodes follow the chain with the most work. Identities are free, but computation is not.

Ethereum today uses **proof of stake** (PoS). In PoS, locked money weights the votes, not computation. To run a **validator**, you deposit 32 ETH (ether, the currency of Ethereum). The protocol splits time into **slots** of 12 seconds and **epochs** of 32 slots. It randomly chooses one validator to propose each block. The first block of each epoch is a **checkpoint**.

A pair of checkpoints can get votes from at least two-thirds of all staked ETH. When that happens, the earlier checkpoint becomes **finalized**. To reverse it, an attacker would have to destroy a huge amount of stake. The protocol **slashes** validators that sign conflicting votes: it destroys part of their stake.

Both systems turn "how many identities" into "how much scarce resource". That change is the general cure for Sybil attacks.

$$
q_z = \begin{cases} 1 & p \le q \\ (q/p)^{z} & p > q \end{cases}
$$
*Nakamoto, section 11. The formula gives the probability that an attacker with share q of hash power ever catches up from z blocks behind. p = 1 - q is the honest share. The math is a gambler's ruin problem.*

**Animation: Chance a minority attacker ever catches up**
1. With 10 percent of the power, the chance of ever overtaking falls by about 9x per block: after 6 blocks it is about 2 in a million.
2. At 30 percent the curve falls far more slowly: 6 blocks behind still leaves about 0.6 percent, which matters for a large payment.
3. At 45 percent, 12 blocks still leaves about 9 percent. Waiting longer is the only defence when the attacker is strong.
4. At 50 percent or more the attacker eventually wins with certainty: the formula is 1. This is the classic 51 percent attack.

```
# Nakamoto (2008), section 11: chance an attacker with share q of the
# hash power EVER catches up from z blocks behind is (q/p)^z, p = 1 - q.
for q in (0.10, 0.30, 0.45):
    p = 1 - q
    row = [f"{(q / p) ** z:.2g}" for z in (1, 2, 6, 12)]
    print(f"q={q:.2f}  z=1,2,6,12:", row)
```
*Computes the same formula for a few points.*

```
q=0.10  z=1,2,6,12: ['0.11', '0.012', '1.9e-06', '3.5e-12']
q=0.30  z=1,2,6,12: ['0.43', '0.18', '0.0062', '3.8e-05']
q=0.45  z=1,2,6,12: ['0.82', '0.67', '0.3', '0.09']
```
*Real output of the script above.*

The ethereum.org page on PoS attacks lists what each share of total stake gives an attacker:

- **33%**: finality delay (the attacker stops checkpoints from finalizing).
- **34%**: also double finality (two conflicting checkpoints finalized). Double finality would get the attacker's validators slashed.
- **51%**: also censorship and "control over blockchain future". The attacker decides which blocks the chain grows from.
- **66%**: also control over the past, because a two-thirds supermajority can finalize the attacker's own history.

The last line of defence on the page is social. The community can coordinate out of band (outside the protocol) to reject a dishonest chain. The attacker would then hold stake on a chain that nobody uses.

The catch-up formula has a practical result for proof-of-work chains. On some chains, an attacker can cheaply rent a large share of the hash power. There, a recipient needs many more **confirmations** before treating a payment as settled. A confirmation is a block built on top of the block that holds the payment.

**Animation: An eclipse attack isolates one node**
1. Normally a node keeps several connections, mostly to honest peers, so it sees the real chain tip.
2. The attacker fills the victim's peer tables with addresses it controls, waiting for the node to restart or rotate peers.
3. Every connection now goes to the attacker. The victim sees only the blocks the attacker relays: a filtered view of the chain.
4. Defence: more outbound slots, harder-to-poison peer tables and anchor connections, so at least one honest link survives.

An **eclipse attack** does not beat the whole network. Instead, it cuts one node off from the network. Ethan Heilman, Alison Kendler, Aviv Zohar and Sharon Goldberg published a paper on this attack at USENIX Security 2015. They showed that an adversary who controls enough IP addresses can "monopolize all connections to and from a victim bitcoin node". That control enables double spends against the victim node.

Yuval Marcus, Ethan Heilman and Sharon Goldberg (2018) did the same against Ethereum nodes "using only two hosts, each with a single IP address". Several countermeasures shipped in geth 1.8 on 14 February 2018. (geth is the Go Ethereum client.)

**Defender view.**

- Prevent: run patched clients, keep diverse outbound peers, and do not trust a single node.
- Detect: compare the chain tip of your node with independent sources. Alert on deep reorgs. A reorg (reorganization) happens when your node switches to another branch and drops blocks that it had accepted.
- Respond: credit large deposits only after finality (or after many confirmations on PoW chains).

> **key:** Open networks defeat Sybil attacks because each vote costs a scarce resource (work or stake). The attacker's share sets the odds. Recipients buy safety with confirmations and finality.

**Quiz:** An attacker with 30 percent of the hash power is 6 blocks behind the honest chain. Use the catch-up formula. Roughly how likely is the attacker to ever catch up?
A. About 0.6 percent
B. About 30 percent
C. About 2 in a million
D. Zero, because 6 blocks is final

*Answer:* A. About 0.6 percent. (0.3/0.7)^6 is about 0.0062. That number is the chance from a fixed deficit of 6 blocks. A recipient who waits 6 confirmations faces worse odds, because the attacker mines in secret during the wait. Nakamoto's full calculation gives about 13 percent at 30 percent, and about 0.02 percent at 10 percent. So exchanges raise the number of confirmations where hash power is cheap to rent.

**Quiz:** Why does proof of stake resist Sybil attacks, even though validator identities are free to create?
A. Each identity must pass a know-your-customer check
B. The protocol chooses validators by IP address
C. Proof of stake uses longer hashes
D. Voting weight comes from staked ETH, so a thousand identities with no stake have no weight

*Answer:* D. Voting weight comes from staked ETH, so a thousand identities with no stake have no weight. Weight follows the scarce resource, not the count of identities. If you split 32 ETH into many identities, you do not get more votes. Also, misbehaviour costs stake through slashing.

## Lesson 3: Ethereum accounts, transactions and gas

Ethereum has two kinds of **account**. A 20-byte **address** identifies each account.

- **Externally owned account (EOA)**: whoever holds its private key controls it. Only EOAs can start transactions.
- **Contract account**: its code controls it, and it has no private key. A contract account acts only when something calls it.

Every account has four fields:

- **nonce**: for an EOA, the number of transactions it has sent.
- **balance**.
- **codeHash**: the hash of the account's code. For an EOA, the codeHash is the hash of empty code, unless the EOA has delegated to a contract under EIP-7702.
- **storageRoot**: a hash that commits to the account's storage.

An EIP (Ethereum Improvement Proposal) is one of the numbered documents that define protocol changes. EIP-7702 lets an EOA point at contract code.

ethereum.org notes that only one transaction with a given nonce can run per account. This nonce rule protects against replaying a signed transaction. Nobody can change a contract's code after deployment.

**Units.** Balances are in **wei**, named after Wei Dai, the creator of b-money (an early digital cash proposal). 1 ETH = $10^{18}$ wei. People quote gas prices in **gwei** (giga-wei), $10^9$ wei.

**The life of a transaction.**

1. Ana's **wallet** (software that holds Ana's private key) signs the transaction and broadcasts it.
2. The transaction lands in the **transaction pool** of pending transactions, usually called the **mempool**.
3. A validator takes the transaction and includes it in a block.
4. The block later becomes justified and then finalized.

Note the security result: pending transactions are public before they run. Lesson 11 builds on this fact.

**Animation: From signature to finality**
1. Ana's wallet signs the transaction with Ana's private key, including the account nonce and the gas price offered.
2. The transaction waits in the public mempool. Anyone running a node can read it now, before it executes.
3. The proposer for this 12-second slot orders transactions into a block and every node executes them.
4. Later, once a checkpoint at or after this block has two-thirds of all stake behind it, the block is finalized.

**Gas** measures computational work. Every operation has a cost. ethereum.org says the reason: so the network "is not vulnerable to spam and cannot get stuck in infinite computational loops". The fee is the gas used times the price per gas. The price is the protocol's **base fee** plus a **priority fee** (a tip) to the validator.

The sender sets a **gas limit**. If execution runs out of gas, the network undoes all of the transaction's state changes. ethereum.org stresses that the fee "is paid regardless of whether a transaction succeeds or fails".

Costs vary hugely. A plain transfer has an intrinsic cost of 21,000 gas. Pushing a value on the stack costs 3 gas. Writing a new storage slot costs 22,100 gas.

**Animation: Gas costs from ethereum.org**
1. A simple transfer pays 21,000 gas before any code runs.
2. One fresh storage write alone costs 22,100 gas: storage is the expensive, permanent part of the state.
3. Stack work is almost free by comparison (3 gas). Loops that write storage are what get expensive.

```
GWEI = 10**9                        # 1 gwei = 10^9 wei; 1 ETH = 10^18 wei
gas_used = 21_000                   # a plain ETH transfer
base_fee, tip = 20 * GWEI, 2 * GWEI # example prices per unit of gas
fee_wei = gas_used * (base_fee + tip)
print("fee:", fee_wei, "wei =", fee_wei / 10**18, "ETH")

# A storage write to a fresh slot costs 22,100 gas on its own
print("one new storage slot:", 22_100 * (base_fee + tip) / 10**18, "ETH")
```
*Fee arithmetic with example prices (real prices change every block).*

```
fee: 462000000000000 wei = 0.000462 ETH
one new storage slot: 0.0004862 ETH
```
*Real output of the script above.*

> **warn:** Gas is also a security limit. Each block has a gas cap. So a function whose work grows with user-controlled data can become impossible to call. A loop over every depositor is one example. The Solidity docs warn that this pattern "can cause the complete contract to be stalled". Lesson 9 shows the fix.

**Quiz:** A transaction runs out of gas halfway through a function. The function had already written two storage slots. What is the final state?
A. Both writes stay; only the rest of the function does not run
B. Both writes are undone, and the sender still pays for the gas used
C. Both writes are undone, and the sender gets the fee back
D. The network rejects the block

*Answer:* B. Both writes are undone, and the sender still pays for the gas used. When a transaction runs out of gas, its state changes revert. But the nodes still did real work with that gas, so the sender still pays the fee.

**Quiz:** What does the nonce of an EOA protect against?
A. Someone who rebroadcasts the same signed transaction to run it twice
B. Reentrancy into a contract
C. Running out of gas
D. Front-running in the mempool

*Answer:* A. Someone who rebroadcasts the same signed transaction to run it twice. An account can use each nonce only once. So a copy of a signed transaction that already ran is invalid. Contracts that accept signed messages need their own nonces for the same reason (lesson 12).

## Lesson 4: Inside the EVM: storage, calls, msg.sender and delegatecall

The **EVM** (Ethereum Virtual Machine) runs contract **bytecode**: compiled low-level instructions called **opcodes**. According to ethereum.org, the EVM is a stack machine with a depth of 1,024 items. Each item is a 256-bit word. The designers chose this word size to suit 256-bit cryptography such as Keccak-256 hashes. (Keccak-256 is the hash function that Ethereum uses throughout.) The EVM has three places to keep data:

- **Stack and memory**: scratch space that the EVM clears when the call ends.
- **Storage**: the permanent key-value store of the contract, made of 256-bit **slots**. Writes survive the call unless the call reverts.
- **Transient storage** (opcodes TSTORE and TLOAD): per-contract slots. They keep their values across every call in one transaction, external calls included. The EVM clears them when the transaction ends.

**Solidity**, the main contract language, compiles to this bytecode. The Solidity docs say that state variables are stored "item after item starting with the first state variable, which is stored in slot 0". Solidity may pack small variables together into one slot. Keep "slot 0" in mind: slot 0 decides the Bybit case in lesson 15.

A contract talks to another contract with a **message call**. Inside the callee (the contract that receives the call):

- `msg.sender` is the **immediate** caller (an EOA or a contract).
- `msg.value` is the ETH sent along with the call.
- `tx.origin` is the EOA that started the whole transaction.

A call hands over control. The callee runs whatever code it has, and that code may call back into the caller. The Solidity docs say so directly: "Any interaction from a contract (A) with another contract (B) and any transfer of Ether hands over control to that contract (B)." The low-level functions `.call()`, `.delegatecall()` and `.staticcall()` return `false` on failure instead of throwing an error. So your code must check their result. **STATICCALL** forbids state changes.

**DELEGATECALL** runs the callee's **code** inside the caller's **context**. The context is the caller's storage, the caller's ETH balance, and the caller's `msg.sender`. DELEGATECALL exists for two reasons:

- Many contracts can share one copy of code (a **library**).
- A **proxy** can forward calls to replaceable logic.

DELEGATECALL also lets the called code overwrite any storage slot of the caller. For that reason, the SWC registry (Smart Contract Weakness Classification) lists SWC-112, "Delegatecall to Untrusted Callee".

**Animation: CALL versus DELEGATECALL**
1. Ana sends a transaction to Ana's wallet contract. Each contract has its own code and its own storage.
2. With CALL, Lib's code runs against Lib's own storage, and inside Lib msg.sender is the wallet.
3. With DELEGATECALL, the same Lib code runs against the WALLET's storage, and msg.sender stays Ana.
4. The wallet's slot 0 held its logic address. Whoever controls the delegated code controls every slot of the wallet.

```
# Storage is numbered slots. Code is separate from the storage it acts on.
wallet_storage = {0: "logic=Lib", 1: "owner=ana"}   # the caller
lib_storage    = {0: "",          1: ""}            # the library's own slots

def set_slot_0(storage, msg_sender, value):         # the library's code
    storage[0] = value
    return f"msg.sender seen by code: {msg_sender}"

# CALL: Lib's code runs against Lib's storage; msg.sender becomes the wallet
print("CALL        ", set_slot_0(lib_storage, "wallet", "X"))
# DELEGATECALL: Lib's code runs against the WALLET's storage, and
# msg.sender stays whoever called the wallet
print("DELEGATECALL", set_slot_0(wallet_storage, "ana", "X"))
print("wallet:", wallet_storage, "| lib:", lib_storage)
```
*A plain Python model: the function is the 'code', and the dict it receives is the 'storage'.*

```
CALL         msg.sender seen by code: wallet
DELEGATECALL msg.sender seen by code: ana
wallet: {0: 'X', 1: 'owner=ana'} | lib: {0: 'X', 1: ''}
```
*Real output of the script above.*

> **warn:** Never use `tx.origin` for authorisation. The Solidity docs show why. Suppose someone tricks the owner into calling a malicious contract. That contract can then call the owner's wallet, and `tx.origin` is still the owner. Check `msg.sender` instead (SWC-115).

> **key:** CALL: their code, their storage. DELEGATECALL: their code, **your** storage and your money. Treat every delegatecall target as if it were your own code, because in effect it is.

**Quiz:** Contract P delegatecalls contract L. L's code sets slot 0 to 42. Which storage changes?
A. L's slot 0
B. Both P's and L's slot 0
C. P's slot 0
D. Neither, because delegatecall is read-only

*Answer:* C. P's slot 0. Delegatecall runs L's code in P's context, so the writes land in P's storage. STATICCALL is the read-only variant, not DELEGATECALL.

**Quiz:** Ana calls contract A, which calls contract B. Inside B, what are msg.sender and tx.origin?
A. msg.sender = Ana, tx.origin = A
B. Both are Ana
C. Both are A
D. msg.sender = A, tx.origin = Ana

*Answer:* D. msg.sender = A, tx.origin = Ana. msg.sender is the immediate caller (A). tx.origin is the EOA that signed the transaction (Ana). If a contract authorises on tx.origin, any contract that Ana calls can act as Ana.

## Lesson 5: A toy chain in Python, and thinking in invariants

We will test every bug in this course on a **toy chain**. The toy chain is a small Python model that keeps only what matters for these bugs. It never touches a real network, wallet or key. The toy chain models:

- ETH balances per address, and the storage of each contract as a dict;
- calls that move value and then run the callee's function, which may call other functions;
- **atomicity**: if anything raises `Revert`, the toy chain undoes every change made since the call began. A reverted EVM call undoes its state changes in the same way.

The model has no gas, bytecode or blocks. All amounts are whole numbers. So treat the toy chain as a model of the logic, not of the EVM. Save it as `toychain.py`. Later lessons import it.

You need a few Python features beyond the prerequisite course:

- `class Bank(Contract)` makes Bank a kind of Contract. Bank inherits the methods of Contract and may override them.
- `getattr(obj, name)` fetches a method by its name string.
- `copy.deepcopy` copies nested dicts, so later writes cannot change the snapshot.
- `chain.call(sender, to, fn, value, *extra)` passes any extra arguments on to the called function.

```
# toychain.py: toy ledger with calls and reverts (no gas, no EVM)
import copy
from collections import namedtuple
Msg = namedtuple("Msg", "sender value")

class Revert(Exception):
    pass

class Contract:
    def __init__(self):
        self.s = {}  # storage
    def receive(self, msg):          # plain ETH arrives: accept
        pass

class Chain:
    def __init__(self):
        self.eth, self.contracts = {}, {}

    def deploy(self, addr, contract, eth=0):
        contract.addr, contract.chain = addr, self
        self.contracts[addr], self.eth[addr] = contract, eth
        return contract

    def call(self, sender, to, fn="receive", value=0, *args):
        # move value, run to.fn(msg, *args); Revert undoes all
        saved = copy.deepcopy(
            (self.eth, {a: c.s for a, c in self.contracts.items()}))
        try:
            if self.eth.get(sender, 0) < value:
                raise Revert("insufficient balance")
            self.eth[sender] = self.eth.get(sender, 0) - value
            self.eth[to] = self.eth.get(to, 0) + value
            target = self.contracts.get(to)
            if target is None:       # plain account: no code runs
                return True
            return getattr(target, fn)(Msg(sender, value), *args)
        except Revert:
            self.eth = saved[0]
            for a, storage in saved[1].items():
                self.contracts[a].s = storage
            raise

    def try_call(self, *a):          # low-level call style
        try:
            self.call(*a); return True
        except Revert:
            return False
```
*toychain.py: the simulator that the rest of the course uses (Python 3, standard library).*

An **invariant** is a property that must be true after every transaction, whatever anyone does. Invariants are the most useful idea in contract security. They turn "is this code safe?" into a question that you can check. The Solidity docs suggest self-checks like "Is the sum of the tokens equal to the balance of the contract?". Foundry is an Ethereum framework for development and testing. Its example invariant is the **solvency** of a vault: the ETH the contract holds must be at least the total it owes depositors.

Here is a correct bank with that invariant. Note the order inside `withdraw`: check, then update the recorded balances, then pay. Lesson 6 explains why that order matters.

```
from toychain import Chain, Contract, Revert

class Bank(Contract):
    def __init__(self):
        self.s = {"bal": {}}
    def deposit(self, msg):
        b = self.s["bal"]
        b[msg.sender] = b.get(msg.sender, 0) + msg.value
    def withdraw(self, msg, amount):
        if self.s["bal"].get(msg.sender, 0) < amount:   # check
            raise Revert("not enough deposited")
        self.s["bal"][msg.sender] -= amount               # effect
        self.chain.call(self.addr, msg.sender, "receive", amount)  # interaction

def solvent(chain, bank):        # the invariant: ETH held >= ETH owed
    return chain.eth[bank.addr] >= sum(bank.s["bal"].values())

chain = Chain()
chain.eth.update({"ana": 10, "bo": 10})
bank = chain.deploy("bank", Bank())
chain.call("ana", "bank", "deposit", 6)
chain.call("bo", "bank", "deposit", 3)
chain.call("ana", "bank", "withdraw", 0, 2)
print("eth:", chain.eth, "owed:", bank.s["bal"], "solvent:", solvent(chain, bank))
try:
    chain.call("bo", "bank", "withdraw", 0, 5)    # more than Bo deposited
except Revert as e:
    print("reverted:", e, "| eth unchanged:", chain.eth)
```
*A correct toy bank and its solvency invariant. Run the code next to toychain.py.*

```
eth: {'ana': 6, 'bo': 7, 'bank': 7} owed: {'ana': 4, 'bo': 3} solvent: True
reverted: not enough deposited | eth unchanged: {'ana': 6, 'bo': 7, 'bank': 7}
```
*Real output: the invariant holds. An invalid withdrawal reverts, and no balance changes.*

**Animation: Stepping through withdraw()**
1. Before: Ana deposited 6 and Bo 3, so the bank holds 9 and owes 9. Ana asks for 2.
2. Check: Ana's recorded balance 6 is enough, so execution continues.
3. Effect: the books are updated first. The bank now owes 7 while still holding 9.
4. Interaction: 2 ETH is paid out last. Holds 7, owes 7: the invariant holds.
5. Bo asks for 5 but deposited 3. The check raises Revert and the toy chain restores the saved state.

> **key:** Before you read any contract, write down its invariants. Examples: "holds at least what it owes", "total shares match total assets", "only the owner can change the owner". Every bug class that follows is a way to break one of these invariants.

**Quiz:** In the toy chain, a function moves 3 ETH to Bo and then raises Revert. How much ETH does Bo have at the end?
A. The 3 ETH, because the transfer completed before the error
B. Half, as a partial refund
C. The answer depends on whether Bo is a contract
D. Nothing extra, because the revert restores the balances saved when the call began

*Answer:* D. Nothing extra, because the revert restores the balances saved when the call began. Calls are atomic: the toy chain restores the snapshot taken at the start of the call. The EVM behaves the same way. That behaviour is also what makes flash loans possible (lesson 10).

**Quiz:** Which is a useful invariant for a token contract?
A. The contract has been audited
B. The sum of all balances equals totalSupply
C. Gas used per transfer is under 50,000
D. The owner is an EOA

*Answer:* B. The sum of all balances equals totalSupply. An invariant is a property of the state that every transaction must preserve. Gas use and audits are not properties of the state. The account type of the owner says nothing about correctness.

## Lesson 6: Reentrancy: The DAO and checks-effects-interactions

Here is the plain idea. When your contract pays someone, it hands them control. If your books are not up to date yet, they can call you again. Your contract then acts on out-of-date numbers. That is **reentrancy** (re-entering a function before its first run has finished).

Reentrancy is SWC-107 in the SWC Registry (Smart Contract Weakness Classification, a numbered list of known bugs). It is also SC05 in the OWASP (Open Worldwide Application Security Project) Smart Contract Top 10 for 2025.

The Solidity docs use this exact example. Read the vulnerable version first. It pays, and only after the payment does it set the share to zero.

How to read the Solidity here:

- A `contract` is like a class whose state variables live in storage.
- `mapping(address => uint256)` is a dict where every key starts at 0.
- Code outside the contract calls `external` functions. A `payable` function accepts ETH.
- `require(cond, "msg")` reverts the whole call when cond is false.
- A `modifier` wraps a function. The `_` marks where the function body runs.
- `addr.call{value: x}("")` sends ETH and returns `(bool ok, bytes data)`.

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

// VULNERABLE: pays first, updates the balance after (from the Solidity docs)
contract FundVulnerable {
    mapping(address => uint256) public shares;
    function deposit() external payable { shares[msg.sender] += msg.value; }
    function withdraw() external {
        (bool ok, ) = msg.sender.call{value: shares[msg.sender]}("");
        if (ok) shares[msg.sender] = 0;            // too late: caller already re-entered
    }
}

// FIXED: checks, effects, interactions, plus a lock for defence in depth
contract FundFixed {
    mapping(address => uint256) public shares;
    bool private locked;
    modifier nonReentrant() {
        require(!locked, "reentrant call");
        locked = true;
        _;
        locked = false;
    }
    function deposit() external payable { shares[msg.sender] += msg.value; }
    function withdraw() external nonReentrant {
        uint256 share = shares[msg.sender];         // checks
        require(share > 0, "nothing to withdraw");
        shares[msg.sender] = 0;                     // effects
        (bool ok, ) = payable(msg.sender).call{value: share}("");  // interactions
        require(ok, "transfer failed");
    }
}
```
*Solidity 0.8, compiled cleanly with solc 0.8.28. The vulnerable version follows the example in the docs. The fixed version applies checks-effects-interactions and adds a lock.*

**Animation: How the vulnerable withdraw is drained**
1. Ana has 5 in the bank and r has 1, so the bank holds 6. r calls withdraw().
2. The bank sends 1 ETH. Sending ETH runs r's receive function, while bal[r] is still 1.
3. r's receive calls withdraw() again. The check reads bal[r] = 1 and passes a second time.
4. The loop repeats until the bank cannot pay. The innermost call fails and r simply stops re-entering.
5. Each nested call now finishes and sets bal[r] = 0, six times over. The bank holds 0 but still owes Ana 5: insolvent.

```
# banks.py
from toychain import Contract, Revert

class VulnerableBank(Contract):
    def __init__(self):
        self.s = {"bal": {}}
    def deposit(self, msg):
        self.s["bal"][msg.sender] = self.s["bal"].get(msg.sender, 0) + msg.value
    def withdraw(self, msg):
        amount = self.s["bal"].get(msg.sender, 0)
        if amount == 0:
            raise Revert("nothing to withdraw")
        self.chain.call(self.addr, msg.sender, "receive", amount)  # interaction
        self.s["bal"][msg.sender] = 0                              # effect: too late

class SafeBank(VulnerableBank):
    def withdraw(self, msg):
        amount = self.s["bal"].get(msg.sender, 0)
        if amount == 0:                                            # checks
            raise Revert("nothing to withdraw")
        self.s["bal"][msg.sender] = 0                              # effects
        self.chain.call(self.addr, msg.sender, "receive", amount)  # interactions

class Reenterer(Contract):   # toy receiver: calls back while being paid
    def receive(self, msg):
        self.chain.try_call(self.addr, msg.sender, "withdraw")
```
*banks.py: the same two contracts in the toy chain. It also has a toy receiver that calls back into the bank while the bank pays it.*

```
from toychain import Chain
from banks import VulnerableBank, SafeBank, Reenterer

for Bank in (VulnerableBank, SafeBank):
    chain = Chain()
    chain.eth["ana"] = 5
    bank = chain.deploy("bank", Bank())
    chain.deploy("r", Reenterer(), eth=1)
    chain.call("ana", "bank", "deposit", 5)
    chain.call("r", "bank", "deposit", 1)
    chain.call("r", "bank", "withdraw")
    owed = sum(bank.s["bal"].values())
    print(f"{Bank.__name__:14} holds {chain.eth['bank']}, owes {owed},",
          f"r has {chain.eth['r']}, solvent: {chain.eth['bank'] >= owed}")
```
*This script runs both banks through the same scenario.*

```
VulnerableBank holds 0, owes 5, r has 6, solvent: False
SafeBank       holds 5, owes 5, r has 1, solvent: True
```
*Real output. The vulnerable bank pays 6 and is no longer solvent. The fixed bank pays 1 and stays solvent.*

**Why the fix works.** The Solidity docs define **checks-effects-interactions** (CEI), a rule in three steps:

1. Do all checks.
2. Write all state changes.
3. Make external calls last.

In `SafeBank`, the bank sets the share to zero before the payment. So the re-entrant call reads 0 and reverts, and the receiver gets only what the bank owed it.

A **reentrancy guard** adds a second layer. The guard is a flag that the function sets on entry and clears on exit. So a nested call to any guarded function fails. OpenZeppelin is a company that publishes widely used, audited Solidity contract libraries. It provides `ReentrancyGuard`, with one `nonReentrant` modifier, for this job.

Reentrancy is not only about ETH. The docs warn that it follows "any function call on another contract". It can work across functions: the attacker re-enters a *different* function that reads the same state. It can also work across contracts: a called contract changes another contract that you depend on. The Vyper team's 2023 post-mortem (lesson 16) also names view-only and cross-contract reentrancy as more complex forms.

**Real case: The DAO, June 2016.** The DAO was a decentralized autonomous organization (a member-run group whose rules are contract code). An attacker drained it. Ethereum co-founder Vitalik Buterin's Ethereum Foundation post of 17 June 2016 called it "a recursive calling vulnerability". In the post's words, the attacker called the `split` function "and then calls the split function recursively inside of the split, thereby collecting ether many times over in a single transaction".

The ether went into a child DAO, and nobody could withdraw it for about 27 days. That delay bought time. The paper on Oyente, a bug-finding tool, by Loi Luu and others puts the loss at USD 60 million.

The response was a **hard fork** (a rule change that old nodes reject). The Foundation's [post of 20 July 2016](https://blog.ethereum.org/2016/07/20/hard-fork-completed) reports what block 1,920,000 did. It executed "an irregular state change which transferred ~12 million ETH" into a recovery contract. Roughly 85% of miners were on the fork. Users of the non-fork chain got warnings about transaction replay between the chains. EIP-155 later fixed replay (lesson 12).

> **warn:** `transfer()` and `send()` forward only a 2,300 gas stipend (a small, fixed gas allowance). That stipend once blocked most re-entry. Do not treat the stipend as the fix. The Solidity docs say the stipend "might change with future hard forks". Also, a recipient that needs more gas than the stipend breaks. Use CEI, a guard, or both.

**Defender view.**

- Prevent: use CEI everywhere. Put `nonReentrant` on functions that make external calls. Use pull payments (lesson 9).
- Detect before deployment: static analysers such as Slither flag state that the code writes after an external call. Static analysers are tools that read code without running it (lesson 17). An invariant test like the one in lesson 17 finds the drain automatically.
- Detect in production: alert when a contract's balance falls below what it owes. Also alert when one transaction contains many nested calls into the same function.
- Respond: pause the contract if it has a pause switch (lesson 18). The DAO had no such switch, so the fix needed a fork.

**Quiz:** A team says: 'Our withdraw uses a reentrancy guard, so we can update balances after the external call.' What is still at risk?
A. A different, unguarded function that reads the stale balance during the external call
B. Nothing: the guard blocks every reentry
C. Only gas costs
D. Signature replay

*Answer:* A. A different, unguarded function that reads the stale balance during the external call. A guard protects only the functions that carry it. Cross-function reentrancy re-enters an unguarded function that trusts state that nobody has updated yet. CEI removes the out-of-date state itself.

**Quiz:** In the vulnerable bank above, which single change makes the re-entrant withdraw read zero?
A. Send with call instead of transfer
B. Check the call's return value
C. Move the line that zeroes the balance above the external call
D. Make the bank's balance mapping private

*Answer:* C. Move the line that zeroes the balance above the external call. Moving the line is checks-effects-interactions. Checking the return value is good practice, but it does not stop re-entry. Making the mapping private does not change who can call the bank.

**Predict:** A hard fork 'fixed' The DAO's loss. Why can a modern protocol not plan on that defence?

*Answer:* A hard fork needs the whole community and its node operators to agree. They must change the chain's history or rules for one application. That happened once, to move about 12 million ETH. The minority who disagreed kept running the old chain. Protocols today must assume that nobody will rewrite the chain for them. So the contracts themselves must contain prevention, limits, pausing and monitoring.

## Lesson 7: Access control and unprotected initializers: Parity 2017

**Access control** answers one question for every function that changes state: *who may call this function?* Wrong access control is SC01, the top entry in the OWASP Smart Contract Top 10 for 2025. The SWC registry lists its forms:

- functions that anyone can call (SWC-100, default visibility)
- unprotected withdrawals (SWC-105)
- unprotected `selfdestruct` (SWC-106)
- `tx.origin` checks (SWC-115)

An **initializer** is a special risk. A constructor runs once, at deployment. Some code runs through delegatecall (libraries, proxies). That code cannot use its constructor to set the caller's state. So it uses an ordinary function, often `init` or `initialize`, that sets the owner. If that function can run twice, anyone can make themselves the owner.

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract WalletVulnerable {
    address public owner;
    function initWallet(address _owner) external { owner = _owner; }  // anyone, any time
    function sweep(address payable to) external {
        require(tx.origin == owner, "not owner");   // tx.origin: wrong identity check
        to.transfer(address(this).balance);
    }
}

contract WalletFixed {
    address public owner;
    bool private initialized;
    function initWallet(address _owner) external {
        require(!initialized, "already initialized");
        initialized = true;
        owner = _owner;
    }
    modifier onlyOwner() { require(msg.sender == owner, "not owner"); _; }
    function sweep(address payable to) external onlyOwner {
        to.transfer(address(this).balance);
    }
}
```
*Vulnerable and fixed wallets (Solidity 0.8, compiles cleanly). The fix runs the initializer once and checks msg.sender, not tx.origin. Initialize in the deploying transaction (or use a constructor in a plain contract). Otherwise someone can call it first.*

**Real case: Parity multisig, 19 July 2017.** Parity Technologies made a popular Ethereum client. It also shipped multi-signature wallets (contracts that need several owners to approve a payment). Each wallet was a thin contract. It forwarded every unknown call to a shared `WalletLibrary` by delegatecall.

[OpenZeppelin's analysis](https://www.openzeppelin.com/news/on-the-parity-wallet-multisig-hack-405a8c12e8f7) that day explains the result. The design made "all public functions from the library to be callable by anyone, including `initWallet`, which can change the contract's owners". Also, `initWallet` had "no checks to prevent an attacker from calling it after the contract was initialized".

The attacker made themself sole owner, with one required confirmation. Then they moved the funds: 153,037 ETH from three multisigs. The fix was a modifier that refused to run once owners existed.

**Animation: Thin wallets, one shared library**
1. Each wallet holds its own owners and ETH but no logic; every call is forwarded to the one library by delegatecall.
2. July 2017: a caller sends initWallet to wallet A. It is forwarded, runs in A's storage, and replaces A's owners.
3. Patched: initWallet now refuses to run when owners already exist. But the library itself never had owners.
4. November 2017: initWallet is called on the library directly, making the caller its owner, followed by its kill function.
5. The library self-destructs. Every wallet now delegates to an address with no code: they can no longer move any funds.

**The sequel, 6 November 2017.** OpenZeppelin's "Parity Wallet Hack Reloaded" explains that the library "was never initialized". So its owner count was zero. The July check passed when someone called `initWallet` on the library itself. The caller became the owner and called `kill`, a `selfdestruct`. All wallets that delegated to the library were "instantly frozen".

A user opened a [GitHub issue](https://github.com/openethereum/parity-ethereum/issues/6995) titled "anyone can kill your contract" that same day. They wrote "I accidentally killed it." [The Register](https://www.theregister.com/2017/11/16/parity_flaw_not_fixed) reported 513,774.16 ETH stuck in wallets created after 20 July. It also reported that Parity said it had received a warning about the flaw in August.

OpenZeppelin drew this lesson: library contracts "are still full-fledged contracts with data stores of their own". They are as open to attack as any other contract.

```
from toychain import Chain, Contract, Revert

class Wallet(Contract):
    def __init__(self):
        self.s = {"owner": None}
    def init_wallet(self, msg, owner):        # BUG: callable by anyone, any time
        self.s["owner"] = owner
    def withdraw_all(self, msg, to):
        if msg.sender != self.s["owner"]:
            raise Revert("not owner")
        self.chain.call(self.addr, to, "receive", self.chain.eth[self.addr])

class GuardedWallet(Wallet):
    def init_wallet(self, msg, owner):        # FIX: runs once, then never again
        if self.s["owner"] is not None:
            raise Revert("already initialized")
        self.s["owner"] = owner

for W in (Wallet, GuardedWallet):
    chain = Chain()
    w = chain.deploy("w", W(), eth=100)
    chain.call("ana", "w", "init_wallet", 0, "ana")        # legitimate setup
    try:
        chain.call("mallory", "w", "init_wallet", 0, "mallory")
        chain.call("mallory", "w", "withdraw_all", 0, "mallory")
    except Revert as e:
        print(W.__name__, "blocked:", e)
    print(W.__name__, "owner:", w.s["owner"], "| wallet ETH:", chain.eth["w"])
```
*The same two mistakes in the toy chain: an initializer that can run again, and the run-once fix.*

```
Wallet owner: mallory | wallet ETH: 0
GuardedWallet blocked: already initialized
GuardedWallet owner: ana | wallet ETH: 100
```
*Real output of the script above.*

**Fixes and defender view.**

- Run initializers exactly once (OpenZeppelin's `Initializable` and its `initializer` modifier). Call them in the same transaction as deployment.
- Lock the shared code itself. OpenZeppelin's upgrade docs warn that "an uninitialized implementation contract can be taken over by an attacker". The docs recommend a call to `_disableInitializers()` in its constructor.
- Keep libraries stateless and without `selfdestruct`. EIP-6780 changed `SELFDESTRUCT` (EIPs are Ethereum Improvement Proposals). Now it only deletes an account when it runs in the same transaction that created the account. That change narrows this bug class but does not remove it.
- Detect: alert on any event that changes ownership or roles. Review role assignments before each upgrade.
- Respond: put privileged roles behind a multisig and a timelock (a built-in delay before a change takes effect). That setup gives you time to react.

**Quiz:** The patched Parity check was `if (m_numOwners > 0) throw;`. Why did it not protect the library contract itself?
A. The modifier was missing from the library's code
B. The check read the library's own storage, where nobody had ever set owners
C. Libraries cannot hold storage
D. selfdestruct bypasses all modifiers

*Answer:* B. The check read the library's own storage, where nobody had ever set owners. Through a wallet, the check reads the wallet's storage, where the wallet's owners exist. Called directly, the check reads the library's own storage. Nobody ever initialized that storage, so the check passed.

**Quiz:** Which is the right authorisation check for an owner-only function?
A. require(tx.origin == owner)
B. require(block.coinbase == owner)
C. require(gasleft() > 0)
D. require(msg.sender == owner)

*Answer:* D. require(msg.sender == owner). msg.sender is the direct caller. tx.origin is the account that signed the transaction. A malicious contract that the owner interacts with can exploit a tx.origin check.

## Lesson 8: Integer overflow, rounding and precision

Solidity integers have a fixed size. A `uint256` holds 0 to $2^{256}-1$. A `uint8` holds 0 to 255. The docs say: "Solidity's integer types are not actually integers. They resemble integers when the values are small".

Before version 0.8.0, arithmetic **wrapped** silently. For example, 255 + 1 in a `uint8` gave 0. Also, 3 - 5 in a `uint256` gave a huge number (SWC-101, OWASP SC08). So a balance check written as `balance - amount >= 0` was always true.

Since 0.8.0, the compiler adds **checks** to arithmetic by default: an overflow or underflow reverts with Panic code 0x11. Code inside `unchecked { ... }` wraps again. So look carefully at every `unchecked` block in review.

```
// VULNERABLE
unchecked { bal[msg.sender] -= amount; } // wraps below 0
fee = amount / 10_000 * 30;              // small amounts pay 0
// FIXED
bal[msg.sender] -= amount;               // checked: Panic 0x11
fee = amount * 30 / 10_000;              // multiply first
```

**Animation: A uint8 counter crossing 255**
1. A uint8 counter climbs toward its maximum, 255.
2. At 255 there is no larger uint8. What does +1 do?
3. Wrapping mode (before 0.8, or inside unchecked): the value silently becomes 0. A limit or balance check may now pass.
4. Checked mode (0.8 default): the addition reverts with Panic 0x11 instead, and the state is unchanged.

```
MOD = 2**256                          # uint256 holds 0 .. 2^256 - 1

def sub_wrapping(a, b):               # Solidity < 0.8, or inside unchecked { }
    return (a - b) % MOD
def sub_checked(a, b):                # Solidity >= 0.8 default
    if b > a:
        raise ArithmeticError("underflow: revert (Panic 0x11)")
    return a - b

balance = 3
print("wrapping 3 - 5 =", sub_wrapping(balance, 5))
try:
    sub_checked(balance, 5)
except ArithmeticError as e:
    print("checked  3 - 5 ->", e)

# Integer division truncates. Order matters:
amount, fee_bps = 1_999, 30           # 0.30% fee in basis points
print("divide first:  ", amount // 10_000 * fee_bps)
print("multiply first:", amount * fee_bps // 10_000)

# Shares in a vault: shares = assets * total_shares // total_assets
def shares_for(assets, total_shares, total_assets):
    return assets * total_shares // total_assets
print("normal vault:  ", shares_for(500, 1_000, 1_000))
print("skewed vault:  ", shares_for(500, 1, 1_001))   # 1 share worth 1,001 assets
```
*Python models wrapping and checked arithmetic, division order and the rounding of vault shares.*

```
wrapping 3 - 5 = 115792089237316195423570985008687907853269984665640564039457584007913129639934
checked  3 - 5 -> underflow: revert (Panic 0x11)
divide first:   0
multiply first: 5
normal vault:   500
skewed vault:   0
```
*Real output of the script above.*

**Rounding is the bug class that survived 0.8.** Integer division truncates. So `amount / 10000 * fee` loses everything below 10,000 and charges a fee of 0. In contrast, `amount * fee / 10000` gives 5. The rule: multiply before you divide, and check that intermediate products cannot overflow.

**Vault shares.** A vault gives depositors shares: `shares = assets * totalShares / totalAssets`. One example is an ERC-4626 tokenized vault (ERC means Ethereum Request for Comments, the token standards series). OpenZeppelin's ERC-4626 guide notes that the number of shares "is rounded towards zero", which favours the vault.

An attacker can make one share worth a lot. They deposit 1 unit into an empty vault, then send assets straight to the vault. The next depositor's shares then round down to zero. This is the **inflation attack**.

OpenZeppelin's defence is a **virtual offset**: the vault counts extra decimal places of shares. Then a donation cannot make the rounding loss meaningful. Euler Finance's first-depositor bug, reported through its bug bounty in 2022, was in this family (lesson 16).

**Animation: Shares received for depositing 500**
1. Normal vault (1,000 shares backed by 1,000 assets): 500 x 1,000 / 1,000 = 500 shares. Fair.
2. Skewed vault (1 share backed by 1,001 assets): 500 x 1 / 1,001 = 0.4995, truncated to 0. The deposit is absorbed and the depositor owns nothing.

> **key:** Round in the protocol's favour on every path: shares down on deposit, and assets owed up on withdrawal. Multiply before you divide. Treat `unchecked` blocks and empty-pool states as high-risk review targets.
> 
> - Detect: use Slither's divide-before-multiply detector. Run fuzz tests (tests that feed many generated inputs) with tiny, huge and first deposits.
> - Respond: pause the affected function, and fix the rounding in an upgrade. Reconcile share balances before you reopen the function.

**Quiz:** In Solidity 0.8, `uint256 x = 3; x -= 5;` runs outside any unchecked block. What happens?
A. The transaction reverts with Panic 0x11
B. x becomes 2^256 - 2
C. x becomes 0
D. The compiler rejects the code

*Answer:* A. The transaction reverts with Panic 0x11. Checked arithmetic is the default since 0.8.0. Wrapping (2^256 - 2) is what happens inside unchecked or before 0.8. The compiler cannot know runtime values, so it compiles the code.

**Quiz:** A contract computes a fee as `amount / 10000 * 30`. Which input shows the bug?
A. amount = 20,000: fee 60
B. amount = 0: fee 0
C. amount = 1,999: fee 0 instead of 5
D. amount = 2^255: overflow

*Answer:* C. amount = 1,999: fee 0 instead of 5. Division first truncates anything below 10,000 to zero, so small amounts pay no fee. Multiplication first gives 1,999 x 30 / 10,000 = 5.

## Lesson 9: Unchecked external calls and denial of service

Two failure modes come from one fact: an external call can fail, and the caller decides what happens next.

**Unchecked calls** (SWC-104, OWASP SC06). The Solidity docs say that `.send()` does not throw on failure "but rather returns false". They add that `.call()`, `.delegatecall()` and `.staticcall()` "behave in the same way". Some code ignores the returned boolean. That code records a payment that never happened, and the books stop matching reality.

**Denial of service (DoS)** (OWASP SC10). Sometimes one recipient's failure makes the whole function revert. Then that recipient can block everyone (SWC-113, DoS with failed call). Sometimes a function loops over a list that anyone can grow. Then the loop eventually needs more gas than a block allows, and the function can never run again (SWC-128, DoS with block gas limit).

**Animation: One refusing bidder freezes a push-refund auction**
1. A contract whose receive function always reverts bids 10 and becomes the leader.
2. Bo bids 20. Before recording it, the auction tries to refund the old leader inside bid().
3. The refund reverts, so Bo's whole bid reverts. Every future higher bid fails the same way: the refuser wins by default.
4. Pull pattern: bid() only records that 10 is owed. Bo's bid succeeds; the refuser can withdraw its 10 whenever it wants.

```
from toychain import Chain, Contract, Revert

class PushAuction(Contract):      # refunds old leader inside bid()
    def __init__(self):
        self.s = {"leader": None, "top": 0, "owed": {}}
    def bid(self, msg):
        if msg.value <= self.s["top"]:
            raise Revert("bid too low")
        if self.s["leader"]:          # if this refund fails, bid() fails
            self.chain.call(self.addr, self.s["leader"], "receive", self.s["top"])
        self.s["leader"], self.s["top"] = msg.sender, msg.value

class PullAuction(PushAuction):   # records refund; leader pulls it
    def bid(self, msg):
        if msg.value <= self.s["top"]:
            raise Revert("bid too low")
        if self.s["leader"]:
            owed = self.s["owed"]
            owed[self.s["leader"]] = owed.get(self.s["leader"], 0) + self.s["top"]
        self.s["leader"], self.s["top"] = msg.sender, msg.value
    def withdraw(self, msg):
        amount = self.s["owed"].pop(msg.sender, 0)
        self.chain.call(self.addr, msg.sender, "receive", amount)

class Refuser(Contract):          # receive always reverts
    def receive(self, msg):
        raise Revert("I refuse ETH")

for A in (PushAuction, PullAuction):
    chain = Chain()
    chain.eth.update({"bo": 50})
    a = chain.deploy("auction", A())
    chain.deploy("refuser", Refuser(), eth=50)
    chain.call("refuser", "auction", "bid", 10)
    try:
        chain.call("bo", "auction", "bid", 20)
    except Revert as e:
        print(A.__name__, "Bo's higher bid reverted:", e)
    print(A.__name__, "leader:", a.s["leader"], "top:", a.s["top"])
```
*Push refunds versus pull refunds in the toy chain.*

```
PushAuction Bo's higher bid reverted: I refuse ETH
PushAuction leader: refuser top: 10
PullAuction leader: bo top: 20
```
*Real output of the script above.*

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract AuctionPull {
    address public leader;
    uint256 public top;
    mapping(address => uint256) public owed;

    function bid() external payable {
        require(msg.value > top, "bid too low");
        if (leader != address(0)) owed[leader] += top;  // record, do not send
        leader = msg.sender;
        top = msg.value;
    }

    function withdraw() external {
        uint256 amount = owed[msg.sender];
        owed[msg.sender] = 0;
        (bool ok, ) = payable(msg.sender).call{value: amount}("");
        require(ok, "transfer failed");                 // never ignore the result
    }
}
```
*The pull-payment auction in Solidity (compiles cleanly). The auction records refunds, and each bidder withdraws their own. The code checks the result of the call.*

**Why the fix works.** The docs recommend a "withdraw" pattern instead of a "send" pattern. Each person's payout happens in their own transaction. A recipient that reverts only hurts itself. No function does unbounded work for many users at once.

If you cannot avoid a loop, cap its length or process it in pages. Never let strangers grow an array that a critical function iterates over.

**Defender view.**

- Prevent: use pull payments and bounded loops. Check return values (`require(ok)`, or a library that reverts on failure).
- Detect: Slither has detectors for unchecked low-level calls and for calls inside loops. Test with a recipient that always reverts.
- In review, look for two vulnerable shapes. The first is a refund or payout `call` or `transfer` inside the same function that records the new state. The second is a bare `addr.call{value: x}("");` that drops its result.
- Respond: a function that has become uncallable usually needs an upgrade or a migration. So find this bug in review.

> **warn:** Do not "fix" the push auction by ignoring the refund's result. If you do, the auction silently keeps the refusing bidder's 10 ETH. Meanwhile, the books say that the auction refunded it. You have traded a DoS for an accounting bug.

**Quiz:** A payroll function loops over every employee in a storage array and pays each with transfer(). Anyone can add themselves to the array. What are the two DoS risks?
A. Integer overflow and signature replay
B. Reentrancy and front-running
C. One employee whose receive reverts blocks everyone, and a long array exceeds the block gas limit
D. There is no risk because transfer() limits gas

*Answer:* C. One employee whose receive reverts blocks everyone, and a long array exceeds the block gas limit. transfer() reverts the whole function if any recipient fails (SWC-113). A loop over an array that an attacker grows runs out of gas (SWC-128). Pull payments fix both risks.

**Quiz:** Which line has an unchecked external call?
A. to.call{value: amt}("");
B. require(token.transfer(to, amt));
C. (bool ok, ) = to.call{value: amt}(""); require(ok);
D. payable(to).transfer(amt);

*Answer:* A. to.call{value: amt}("");. A bare low-level call returns false on failure, and execution continues. The other lines either check the result or revert automatically (transfer).

## Lesson 10: Price oracles, spot prices and flash loans

A contract cannot fetch a web page: it only sees chain state. An **oracle** is any service that brings outside facts on chain, such as the ETH price. The site ethereum.org calls the risk of wrong or late data "the oracle problem". Lending protocols need prices to decide how much a deposit (**collateral**) lets someone borrow. So a manipulated price means loans that nobody ever repays. **Price oracle manipulation** is SC02 in the OWASP 2025 list, and **flash loan attacks** are SC07.

Many tokens trade on an **automated market maker** (AMM): a contract that holds two token reserves, which anyone can trade against. [Uniswap's docs](https://docs.uniswap.org/contracts/v2/concepts/protocol-overview/how-uniswap-works) give the pricing rule as the **constant product formula** (Uniswap v2). Later versions concentrate liquidity in price ranges. But a trader can still push a single pool's spot price within one transaction:

$$
x \cdot y = k \qquad \text{spot price of X} = \frac{y}{x}
$$
*x and y are the pool's reserves of the two tokens. k must stay constant after every trade, or grow from fees.*

Worked example: a pool holds 1,000 ETH and 2,000,000 USDC (a dollar-pegged token). So $k = 2 \times 10^9$, and the **spot price** is 2,000 USDC per ETH. Now sell 1,000,000 USDC into the pool. $y$ becomes 3,000,000, so $x = k / y \approx 666.67$ ETH, and the pool pays out about 333.33 ETH. The spot price is now $3{,}000{,}000 / 666.67 = 4{,}500$. One large trade moved the "price" by 2.25x.

Drag the slider to see how pool depth changes this result.

**Animation: Spot price after selling USDC into the pool**
1. Pool of 1,000 ETH and 2M USDC: selling 1M USDC lifts the spot price from 2,000 to 4,500.
2. A pool 5 times deeper: the same 1M trade only moves the price to 2,420. Depth raises the cost, but does not remove the risk.
3. Ten times deeper: about 2,205. With borrowed money, even deep pools can be pushed far enough to matter.

```
# Constant-product pool (fees ignored): eth * usdc = k
eth, usdc = 1_000.0, 2_000_000.0
k = eth * usdc
spot = lambda: usdc / eth                 # price of 1 ETH in USDC
print(f"before:      spot = {spot():,.0f} USDC per ETH")

usdc += 1_000_000                         # someone sells 1M USDC into the pool
eth_out = eth - k / usdc
eth = k / usdc
print(f"after swap:  spot = {spot():,.0f}  (pool paid out {eth_out:.2f} ETH)")

# A lending contract reading this spot price values 10 ETH collateral at:
print(f"10 ETH collateral 'worth' {10 * spot():,.0f} USDC instead of 20,000")

# The swap is reversed in the same transaction, before the block ends.
usdc, eth = 2_000_000.0, 1_000.0
# A time-weighted average of start-of-block prices over 10 blocks never saw it:
start_of_block_prices = [2_000.0] * 10
print("TWAP over 10 blocks:", sum(start_of_block_prices) / 10)
```
*Constant-product arithmetic with the numbers from the example (fees ignored).*

```
before:      spot = 2,000 USDC per ETH
after swap:  spot = 4,500  (pool paid out 333.33 ETH)
10 ETH collateral 'worth' 45,000 USDC instead of 20,000
TWAP over 10 blocks: 2000.0
```
*Real output, simplified. To reverse a real swap costs fees and slippage (the worse average price a large trade gets, because it moves the pool as it fills). The point: the start-of-block average never saw the price.*

Where does an attacker get 1M USDC? From a **flash loan**. Kaihua Qin, Liyi Zhou, Benjamin Livshits and Arthur Gervais describe flash loans as "loans that are only valid within one transaction and must be repaid by the end of that transaction". A transaction is atomic, so the lender takes no credit risk. If the money is not back by the end, the whole transaction reverts as if it never happened. The paper analyses two such attacks from February 2020 with returns "beyond 500k%".

Our toy chain already has the atomicity that a flash loan needs:

```
from toychain import Chain, Contract, Revert

class FlashLender(Contract):
    def flash_loan(self, msg, amount, fee):
        before = self.chain.eth[self.addr]
        self.chain.call(self.addr, msg.sender, "on_loan", amount)  # lend
        if self.chain.eth[self.addr] < before + fee:               # repaid?
            raise Revert("loan not repaid: whole transaction undone")

class Borrower(Contract):
    def __init__(self, repay):
        self.s = {"repay": repay}
    def on_loan(self, msg):
        # ... the borrowed ETH could be used here for anything ...
        if self.s["repay"]:
            self.chain.call(self.addr, msg.sender, "receive", msg.value + 1)

for repay in (True, False):
    chain = Chain()
    chain.deploy("lender", FlashLender(), eth=1_000)
    chain.deploy("b", Borrower(repay), eth=5)
    try:
        chain.call("b", "lender", "flash_loan", 0, 1_000, 1)
        print("repaid:  ", chain.eth)
    except Revert as e:
        print("reverted:", e, chain.eth)
```
*A flash loan in the toy chain: the borrower repays with a fee, or everything reverts.*

```
repaid:   {'lender': 1001, 'b': 4}
reverted: loan not repaid: whole transaction undone {'lender': 1000, 'b': 5}
```
*Real output of the script above.*

So a spot price from one pool is unsafe when the contract reads it inside the same transaction as the trade that moved it. The pool's size does not matter, because capital costs nothing for one transaction. The site ethereum.org gives an example: an attacker "could artificially pump the spot price of an asset by taking out a flash loan right before interacting with your lending contract".

**Fixes.**

- **Time-weighted average price (TWAP).** Uniswap v2 measures each pair's price "at the beginning of each block, before any trades take place". To move that price, an attacker must make "a bad trade at the end of a previous block". They have no guarantee that they can trade back first. An average over more blocks raises the cost.
- **Aggregated feeds**, such as the Data Feeds of Chainlink (an oracle network). These feeds are "aggregated from many data sources by a decentralized set of independent node operators". Read them with sanity checks: a positive price, and an `updatedAt` time recent enough for that feed's update rules.
- Cross-check sources. Cap how far a price may move per block. Never value assets by a contract's own token balance, because anyone can change that balance by sending tokens.

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

interface IPair { function getReserves() external view returns (uint112, uint112, uint32); }
interface AggregatorV3Interface {
    function latestRoundData() external view returns (
        uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
}

contract PriceReader {
    IPair public pair;
    AggregatorV3Interface public feed;
    uint256 public constant MAX_AGE = 1 hours;

    // UNSAFE: spot price from one pool, movable inside a single transaction
    function spotPrice() public view returns (uint256) {
        (uint112 ethReserve, uint112 usdReserve, ) = pair.getReserves();
        return uint256(usdReserve) * 1e18 / ethReserve;
    }

    // SAFER: aggregated off-chain feed, with sanity and staleness checks
    function feedPrice() public view returns (uint256) {
        (, int256 answer, , uint256 updatedAt, ) = feed.latestRoundData();
        require(answer > 0, "bad price");
        require(block.timestamp - updatedAt <= MAX_AGE, "stale price");
        return uint256(answer);
    }
}
```
*Unsafe spot read versus a feed read with sanity and staleness checks (Solidity 0.8, compiles cleanly). The interfaces are minimal stand-ins.*

> **key:** Ask this about every price a contract uses: can someone move the price within one transaction? If yes, assume a flash loan will move it as far as is profitable.
> 
> - Detect: alert when the price a contract reads departs sharply from an independent feed.
> - Respond: pause price-dependent functions until you fix the source.

**Quiz:** A lending protocol values collateral with the spot price of a deep AMM pool. A reviewer says the pool is too deep to manipulate. What is wrong with that argument?
A. Nothing, because nobody can manipulate deep pools at all
B. AMMs have no spot price
C. Only TWAP oracles can be flash-loaned
D. Flash loans supply enormous capital for one transaction, so depth raises the cost but does not remove the attack

*Answer:* D. Flash loans supply enormous capital for one transaction, so depth raises the cost but does not remove the attack. Depth sets how much capital a price move needs. Flash loans make that capital free for one transaction. So the attack works whenever the profit exceeds fees and slippage.

**Quiz:** Why is a TWAP built from start-of-block prices harder to manipulate with a flash loan?
A. Protocols ban flash loans during TWAP windows
B. The loan must come back within one transaction, but the TWAP only samples the price before any trades in a block
C. TWAPs use Chainlink internally
D. TWAPs ignore large trades

*Answer:* B. The loan must come back within one transaction, but the TWAP only samples the price before any trades in a block. The attacker reverses a flash-loan trade inside one transaction, so the trade never sits at the start of a block. To move a TWAP, the attacker must hold a bad price across blocks, at real cost and risk.

## Lesson 11: Front-running, MEV and commit-reveal

Lesson 3 showed that pending transactions sit in a public mempool. The block producer chooses their order. **Front-running** means that someone sees a pending transaction and gets their own transaction executed first. The SWC registry calls this weakness **transaction order dependence** (SWC-114).

The profit from ordering also has a name: **MEV**, maximal extractable value. ethereum.org defines MEV as "the maximum value that can be extracted from block production in excess of the standard block reward and gas fees by including, excluding, and changing the order of transactions in a block". The first name was *miner* extractable value, under proof of work.

Philip Daian and colleagues wrote the paper *Flash Boys 2.0*. The paper documented arbitrage bots that act like Wall Street high-frequency traders. The bots "frontrun, i.e., anticipate and exploit, ordinary users' DEX trades". A DEX is a decentralized exchange. The bots bid fees against each other in **priority gas auctions**.

The paper also argues that MEV poses "concrete, measurable, consensus-layer security risks". Value from reordering can reward block producers for disrupting consensus.

Today independent **searchers** run bots. The bots find opportunities and pay validators high fees for placement. ethereum.org gives **sandwich trading** as an example:

1. A searcher watches the mempool for a large swap.
2. The searcher buys directly before the swap, which pushes the price up.
3. The victim buys at the worse price.
4. The searcher sells directly after the swap.

**Animation: Ordering is the attack: a sandwich**
1. Ana broadcasts a large buy with a loose price limit. It sits publicly in the mempool.
2. A searcher's bot sees it and prepares two transactions: a buy (front) and a sell (back).
3. Paid to order them, the block places the bot's buy first, Ana second, the bot's sell third.
4. With a tight minimum-output limit, Ana's swap would revert instead of filling at the manipulated price, so the sandwich stops paying.

**Defences.**

- **Slippage limits and deadlines** on trades. Set a minimum output amount and an expiry. Then a moved price makes the trade revert, and the trade does not fill badly.
- **Commit-reveal** for anything where an early view of other choices is an advantage (auctions, votes, games). In phase 1, each participant submits only a hash of (answer, random salt, own address). In phase 2, after the commit deadline, they reveal the answer and salt. The contract recomputes the hash. The sender's address in the hash stops others from copying a commitment.

- **Randomness** from chain data is not secret. The Solidity docs warn that random numbers are "quite tricky if you do not want block builders to be able to cheat" (SWC-120, OWASP SC09). Block builders assemble the transactions of a block for the proposer. Use commit-reveal schemes or verifiable randomness services.
- **Detect and respond.** Watch for swaps by your users that fill at their minimum output. Also watch for the same account trading directly before and after those swaps. When you see either sign, tighten the default slippage limits.

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

// VULNERABLE: the answer sits in the public mempool before it runs
contract GuessPlain {
    mapping(address => uint256) public answerOf;
    function submit(uint256 answer) external { answerOf[msg.sender] = answer; }
}

// FIXED: commit a hash first, reveal after the deadline
contract CommitReveal {
    mapping(address => bytes32) public commitOf;
    mapping(address => uint256) public answerOf;
    uint256 public immutable commitDeadline;
    uint256 public immutable revealDeadline;

    constructor(uint256 commitSecs, uint256 revealSecs) {
        commitDeadline = block.timestamp + commitSecs;
        revealDeadline = commitDeadline + revealSecs;
    }
    function commit(bytes32 c) external {
        require(block.timestamp < commitDeadline, "commit phase over");
        commitOf[msg.sender] = c;
    }
    function reveal(uint256 answer, bytes32 salt) external {
        require(block.timestamp >= commitDeadline && block.timestamp < revealDeadline, "not reveal phase");
        require(keccak256(abi.encode(answer, salt, msg.sender)) == commitOf[msg.sender], "mismatch");
        answerOf[msg.sender] = answer;
    }
}

```
*Vulnerable plain submission versus commit-reveal (Solidity 0.8, both compile cleanly). Anyone can read the plain answer in the mempool and copy it. The commitment binds the answer, the salt and the sender.*

```
import hashlib, secrets

def commitment(answer, salt, sender):     # Solidity would use keccak256(abi.encode(...))
    return hashlib.sha256(f"{answer}|{salt}|{sender}".encode()).hexdigest()

commits = {}                              # phase 1: only hashes go on chain
salt = secrets.token_hex(16)              # 128 random bits, kept secret until reveal
commits["ana"] = commitment("blue", salt, "ana")
print("on chain during commit phase:", len(commits["ana"]), "hex chars, no answer")

# A copier sees Ana's commitment but cannot reuse it: the sender is inside the hash
commits["eve"] = commits["ana"]

def reveal(sender, answer, salt):         # phase 2, after the commit deadline
    return commits.get(sender) == commitment(answer, salt, sender)

print("ana reveals:", reveal("ana", "blue", salt))
print("eve replays Ana's reveal:", reveal("eve", "blue", salt))
print("ana switches to another answer:", reveal("ana", "red", salt))
```
*The same scheme in Python. SHA-256 stands in for keccak256.*

```
on chain during commit phase: 64 hex chars, no answer
ana reveals: True
eve replays Ana's reveal: False
ana switches to another answer: False
```
*Real output of the script above.*

> **warn:** Commit-reveal hides choices, not existence. Observers still see that you committed and when. A scheme also needs a reveal deadline and a rule for participants who do not reveal (for example, they forfeit a deposit). Without these, a participant who dislikes the outcome can simply choose not to reveal.

**Quiz:** Why does the commitment include msg.sender, and not only hash(answer, salt)?
A. So another account cannot copy the commitment and later replay the same reveal as its own
B. To make the hash longer
C. Because keccak256 needs three inputs
D. To save gas

*Answer:* A. So another account cannot copy the commitment and later replay the same reveal as its own. Without the sender, Eve can submit Ana's commitment. Once Ana reveals, Eve can reveal the same answer and salt. The address in the hash makes the commitment valid only for its author.

**Quiz:** A swap is submitted with minimum output 0 and no deadline. What does that enable?
A. Nothing, minimum output 0 is the safest setting
B. A sandwich can fill it at any price, however bad
C. Reentrancy
D. Signature replay

*Answer:* B. A sandwich can fill it at any price, however bad. With no minimum, the trade accepts any price that the front-running transaction creates. A realistic minimum output makes manipulated execution revert.

## Lesson 12: Signatures on chain: replay, nonces and EIP-712 domains

Many protocols let a user sign a message off chain and let someone else submit it. Examples are a gasless approval, a voucher and an order. Ethereum signatures use ECDSA (recall *Cryptography for engineers*) on the secp256k1 curve. The curve name comes from the SEC 2 standard: sec for Standards for Efficient Cryptography, p for a prime field, 256 bits, k for a Koblitz curve, 1 a sequence number. In Solidity, `ecrecover(hash, v, r, s)` recovers the signing address "or return[s] zero on error". So code must also reject address zero.

A valid signature proves that *someone approved this message*. It does not prove *this is the first time*, *on this chain* or *for this contract*. That gap allows **replay**: someone submits the same signed message again. The SWC registry lists replay as SWC-121, "Missing Protection against Signature Replay Attacks".

**Animation: One signature, three payouts**
1. Ana signs a voucher 'pay Bo 10' off chain and hands it out. It contains no nonce and no domain.
2. Anyone submits it. The vault checks Ana's signature and pays 10.
3. The same bytes are submitted again. The signature is still valid, so it pays again.
4. The same code is deployed on another chain. Nothing in the signed bytes says which chain, so it pays there too.

**The fixes. Each fix closes one replay path:**

- **Nonce** per signer: a counter value that may be used only once. The contract marks the nonce as used before it pays, so a second use fails. OpenZeppelin's ECDSA docs say that developers "SHOULD NOT use signatures as unique identifiers; use hash invalidation or nonces for replay protection".
- **Chain id**: EIP-155 (by Vitalik Buterin, 2016) added the chain id to the data that a transaction signs. So a mainnet transaction (chain id 1) is invalid on other chains. Apply the same idea to your own messages.

- **Domain separator** from **EIP-712**, the standard for signing typed structured data. Its domain fields are `name`, `version`, `chainId`, `verifyingContract` and `salt`. The wallet can show these fields. The domain binds the signature to one app, version, chain and contract. EIP-712 itself warns that it "does not include replay protection", so you still need the nonce.
- **Deadline**: an expiry, so old approvals stop working. EIP-2612 `permit` is a token-spending approval given by signature. `permit` combines all of these fixes with a `nonces(owner)` counter, and each permit increments that counter.

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract VoucherVault {
    address public immutable signer;
    mapping(uint256 => bool) public used;
    bytes32 private constant VOUCHER_TYPEHASH =
        keccak256("Voucher(address to,uint256 amount,uint256 nonce,uint256 deadline)");
    bytes32 public immutable DOMAIN_SEPARATOR;

    constructor(address _signer) payable {
        signer = _signer;
        DOMAIN_SEPARATOR = keccak256(abi.encode(
            keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
            keccak256("VoucherVault"), keccak256("1"), block.chainid, address(this)));
    }

    function redeem(address to, uint256 amount, uint256 nonce, uint256 deadline,
                    uint8 v, bytes32 r, bytes32 s) external {
        require(block.timestamp <= deadline, "expired");
        require(!used[nonce], "nonce used");
        bytes32 structHash = keccak256(abi.encode(VOUCHER_TYPEHASH, to, amount, nonce, deadline));
        bytes32 digest = keccak256(abi.encodePacked("\x19\x01", DOMAIN_SEPARATOR, structHash));
        address who = ecrecover(digest, v, r, s);
        require(who != address(0) && who == signer, "bad signature");
        used[nonce] = true;                          // effect before interaction
        (bool ok, ) = payable(to).call{value: amount}("");
        require(ok, "transfer failed");
    }
}
```
*An EIP-712 voucher with a domain, a nonce and a deadline (Solidity 0.8, compiles cleanly). Production code should use a vetted library such as OpenZeppelin's ECDSA and EIP712.*

```
import hashlib, json
from ecdsa import SigningKey, SECP256k1, BadSignatureError

key = SigningKey.generate(curve=SECP256k1)  # Ana's key
ANA = key.get_verifying_key()
def digest(obj):                    # toy stand-in for EIP-712 hashing
    return hashlib.sha256(json.dumps(obj, sort_keys=True).encode()).digest()
def sign(obj):
    return key.sign_digest_deterministic(digest(obj), hashfunc=hashlib.sha256)

class NaiveVault:          # pays any voucher Ana signed
    def __init__(self, chain_id):
        self.domain = {"chainId": chain_id, "contract": "vault"}
        self.paid, self.used = 0, set()
    def redeem(self, v, sig):
        ANA.verify_digest(sig, digest(v))
        self.paid += v["amount"]

class SafeVault(NaiveVault):  # domain, nonce, deadline
    def redeem(self, v, sig, now=100):
        ANA.verify_digest(sig, digest({"domain": self.domain, **v}))
        if v["nonce"] in self.used: raise ValueError("nonce used")
        if now > v["deadline"]: raise ValueError("expired")
        self.used.add(v["nonce"])
        self.paid += v["amount"]

v = {"to": "bo", "amount": 10, "nonce": 1, "deadline": 200}
dom = {"chainId": 1, "contract": "vault"}
for V, sig in ((NaiveVault, sign(v)), (SafeVault, sign({"domain": dom, **v}))):
    home, other = V(1), V(10)       # same code on a 2nd chain
    for target in (home, home, other):
        try:
            target.redeem(v, sig)
        except (BadSignatureError, ValueError) as e:
            print(f"{V.__name__}: rejected, {type(e).__name__}: {e}")
    print(f"{V.__name__}: paid home={home.paid} other={other.paid}")
```
*Real secp256k1 signatures in a scratch venv (pip install ecdsa). JSON plus SHA-256 is a toy stand-in for EIP-712 hashing. The script generates fresh keys and never uses them anywhere else.*

```
NaiveVault: paid home=20 other=10
SafeVault: rejected, ValueError: nonce used
SafeVault: rejected, BadSignatureError: Signature verification failed
SafeVault: paid home=10 other=0
```
*Real output. The naive vault pays three times from one signature. The safe vault pays once.*

**Malleability.** Every valid ECDSA signature $(r, s)$ has a second valid twin, with $s$ replaced by $n - s$ ($n$ is the curve order). Suppose a contract stores "signatures already used". Then an attacker submits the twin (SWC-117). OpenZeppelin's ECDSA library rejects the twin because it requires $s$ in the lower half of the range. But the robust fix is the same as above: track nonces, not signatures.

**Defender view.** Review every signed message for these items: nonce, chain id, verifying contract, deadline, zero-address check, and the exact fields signed. An attacker chooses any field that is not signed.

Detect: alert when the same signer's message is used twice or on another chain. Respond: give signers a way to cancel a message by increasing their nonce.

Longer term, ECDSA is not post-quantum. NIST IR 8547 deprecates ECC after 2030 and disallows it after 2035. So plan for key migration in anything meant to last.

**Quiz:** A contract stores `usedSignatures[sig] = true` to stop replay. What is the weakness?
A. None, storing signatures is the standard method
B. Signatures cannot be stored in a mapping
C. It only fails on chains other than mainnet
D. The malleable twin signature (r, n - s) is a different byte string that also verifies

*Answer:* D. The malleable twin signature (r, n - s) is a different byte string that also verifies. The twin is valid for the same message, but the twin is not in the mapping. Track a per-signer nonce (or the message hash) instead of the signature bytes.

**Quiz:** Which EIP-712 domain field stops vault B from accepting a signature for vault A on the same chain?
A. chainId
B. version
C. verifyingContract
D. name

*Answer:* C. verifyingContract. verifyingContract binds the signature to one contract address. chainId separates chains. name and version separate apps and releases, but two deployments of the same code share them.

## Lesson 13: Upgradeable proxies and storage collisions

Deployed code cannot change, but teams want to fix bugs. The common answer is a **proxy**: a small contract that users talk to. The proxy holds all the state. It forwards every call by delegatecall to a separate **implementation** (logic) contract. OpenZeppelin's docs say that "the state is in the proxy and the logic is in the particular implementation that the proxy points to". An **upgrade** only changes the stored implementation address.

The danger is that the proxy and the implementation share one storage space. Suppose the proxy keeps the implementation address in slot 0, and the first variable of the implementation is `owner`. Then a write to `owner` overwrites the implementation address. OpenZeppelin calls this problem a **storage collision**.

**Animation: Proxy storage during a delegatecall**
1. The proxy stores its implementation address in slot 0. The logic contract was compiled with `owner` as its first variable, also slot 0.
2. A user calls setOwner(ana) through the proxy. The logic code writes 'owner', meaning slot 0, but in the proxy's storage.
3. Slot 0 now holds Ana's address. The proxy's next delegatecall jumps to 'ana', which is not the logic contract.
4. Fix: keep the implementation at a fixed pseudo-random slot (EIP-1967). Slot 0 belongs to the logic's `owner` alone. Simplified: the real slot number is huge; the third cell stands in for it.

```
EIP1967_SLOT = "0x3608...2bbc"   # keccak256("eip1967.proxy.implementation") - 1

class Proxy:
    def __init__(self, impl_slot, impl):
        self.storage = {impl_slot: impl}
        self.impl_slot = impl_slot
    def fallback(self, fn, *args):      # delegatecall: impl code, proxy storage
        code = self.storage[self.impl_slot]
        return code[fn](self.storage, *args)

# Logic contract compiled with its first variable `owner` at slot 0
TokenV1 = {"set_owner": lambda st, who: st.__setitem__(0, who),
           "owner":     lambda st: st.get(0)}

for slot in (0, EIP1967_SLOT):
    p = Proxy(slot, TokenV1)
    p.fallback("set_owner", "ana")
    impl = p.storage[p.impl_slot]
    print(f"impl slot {slot!s:14} -> implementation now:",
          "TokenV1" if impl is TokenV1 else repr(impl))
```
*The collision in plain Python. The code abbreviates the EIP-1967 slot value.*

```
impl slot 0              -> implementation now: 'ana'
impl slot 0x3608...2bbc  -> implementation now: TokenV1
```
*Real output of the script above.*

**EIP-1967** standardises where proxies keep their own data, so compilers never allocate variables there. The implementation address lives at the slot `keccak256("eip1967.proxy.implementation") - 1`. That slot is `0x3608...2bbc` (the EIP gives the full value). OpenZeppelin calls this method "unstructured storage": neither contract needs to know the layout of the other.

Collisions can also happen **between versions** of the implementation. Version 2 must keep every existing variable in the same slot with the same type. Version 2 may add new variables only at the end. If you reorder or delete a variable, old data appears under new names. OpenZeppelin's docs warn that a break of these rules leaves the upgraded contract with "its storage values mixed up". Its upgrade plugins report layout errors.

**The other upgrade risks:**

- **Initializers** instead of constructors (lesson 7). Make each initializer run only once. Disable initializers on the implementation with `_disableInitializers()`.
- **The upgrade key is the master key.** Whoever can change the implementation can replace all the logic. Put the upgrade key behind a multisig and a **timelock**. A timelock is a delay before an upgrade takes effect, so users and monitors can react.
- **Unreviewed delegatecall paths.** Suppose a path lets the proxy delegatecall an arbitrary target. Then that target can write any slot, including the implementation slot.

Bybit lost about 1.5 billion US dollars in 2025 in exactly this last way. The wallet proxy kept its implementation address (`masterCopy`) in slot 0. One approved delegatecall overwrote that slot (lesson 15).

> **key:** In a proxy system, storage layout is part of the interface. Any write to the slot that holds the implementation address is an upgrade, whoever makes the write. Detect: watch the value of that slot every block, and do not rely only on `Upgraded` events. Bybit's slot-0 overwrite emitted no such event. Also run OpenZeppelin's upgrade-safety checks before each upgrade. Respond: a timelock leaves time to cancel a bad upgrade or to let users exit.

**Quiz:** Version 2 of an upgradeable token inserts a new variable `paused` above `balances` in the source. What happens after the upgrade?
A. Every later variable shifts one slot, so the contract reads balances and other data from the wrong slots
B. Nothing, the compiler maps names, not slots
C. The upgrade reverts automatically
D. Only the new variable is uninitialised

*Answer:* A. Every later variable shifts one slot, so the contract reads balances and other data from the wrong slots. Storage uses slot numbers, and the compiler assigns them in declaration order. A new variable in the middle shifts everything after it, so the contract misreads existing data. Append new variables at the end.

**Quiz:** Why does EIP-1967 subtract 1 from the hash when it chooses the implementation slot?
A. To make the slot number odd
B. Because slot numbers start at 1
C. To fit the value in 255 bits
D. So nobody knows a preimage of the slot, and a mapping write with a crafted key cannot land on it

*Answer:* D. So nobody knows a preimage of the slot, and a mapping write with a crafted key cannot land on it. Mapping entries live at slots derived from keccak256. EIP-1967 adds the -1 offset so that nobody can know the preimage of the slot. The offset ensures that a write to a mapping with a maliciously crafted key could not overwrite the slot.

## Lesson 14: Bridges: where many of the largest DeFi thefts happened

Blockchains cannot read each other's state. A **bridge** moves value between them. ethereum.org lists three designs:

- **lock and mint**: lock tokens on chain A, and mint a wrapped copy on chain B
- **burn and mint**
- atomic swaps

Something must tell chain B that the lock on chain A really happened. **Trusted** bridges use an external set of verifiers: a multisig federation, multi-party computation or an oracle network. **Trustless** bridges verify the consensus of the other chain directly.

In trusted and trustless bridges alike, the bridge's vault holds everything that is currently bridged across. One bug in the release logic, or one key set, can release all of it. ethereum.org notes that bridges account for the top three biggest hacks in DeFi (decentralized finance). Sung-Shine Lee and colleagues wrote a survey of bridge hacks. The survey breaks bridges into the components below.

**Animation: A lock-and-mint bridge and where each case broke**
1. Normal flow: tokens are locked, verifiers attest to the event, the destination checks the attestation and mints.
2. Poly Network 2021: a cross-chain message was allowed to call the function that sets the keepers (the verifier keys).
3. Wormhole 2022: the signature check was bypassed, so a message no guardian signed was treated as verified.
4. Ronin 2022: five of nine validator keys were in one attacker's hands, so forged withdrawals had valid signatures.
5. Nomad 2022: an upgrade made the empty root count as trusted, so unproven messages passed the check.

**Poly Network, 10 August 2021.** The attacker took about USD 600 million. [Halborn](https://www.halborn.com/blog/post/explained-the-poly-network-hack-august-2021) is a blockchain security firm. Halborn explains the flaw. The **keeper** role holds the keys that sign cross-chain messages. The function that updates this role in the `EthCrossChainData` contract "can be executed with a call to verifyHeaderAndExecuteTx in the EthCrossChainManager contract". verifyHeaderAndExecuteTx is the entry point that executes incoming cross-chain messages.

A specially formatted message made that call and set the keeper to the attacker's key. Poly Network publicly appealed to the attacker. By 13 August, [BankInfoSecurity](https://www.bankinfosecurity.com/poly-network-hacker-reportedly-returns-most-stolen-funds-a-17290) reported that all assets were returned. USD 238 million was still in a multisig that awaited the attacker's final key. Lesson: a generic "execute this message" path must never reach privileged functions.

**Wormhole, 2 February 2022.** The bridge's Solana side delegated signature verification through several steps. Solana is a separate, non-EVM blockchain. [Halborn explains](https://www.halborn.com/blog/post/explained-the-wormhole-hack-february-2022) the flaw. A deprecated function, `load_instruction_at`, did not check that the account passed in was the real system "Instructions" account. So the attacker passed a fake account, and the bridge accepted a forged message.

The forged message was a VAA (Verified Action Approval). A VAA is Wormhole's cross-chain message, valid once a two-thirds supermajority of its guardian nodes has signed it. The attacker minted about 120,000 wrapped ETH, over USD 320 million. CertiK, another blockchain security firm, [reports](https://www.certik.com/resources/blog/wormhole-bridge-exploit-incident-analysis) that Jump Trading, the parent company, replaced the ETH the next day.

**Ronin, 23 March 2022.** Ronin is the chain behind the game Axie Infinity. Ronin used nine validators, and a move of bridge funds needed five signatures. Halborn explains how the attacker reached five.

The attacker controlled the four validators that Sky Mavis (Ronin's developer) ran. In November 2021, the Axie DAO had allowed Sky Mavis to sign on its behalf. That permission ended in December, but "the allowlist was never revoked". So the attacker got a fifth signature.

173,600 ETH and 25.5 million USDC left the bridge. Nobody noticed the theft for six days, until a user could not withdraw. The [US Treasury](https://home.treasury.gov/news/press-releases/jy0768) attributed the theft to North Korea's Lazarus Group.

```
validators = [f"skymavis{i}" for i in range(1, 5)] + ["axiedao"] + \
             [f"other{i}" for i in range(1, 5)]
THRESHOLD = 5                                   # 5 of 9 signatures release funds
stolen = {"skymavis1", "skymavis2", "skymavis3", "skymavis4"}
allowlist = {"axiedao": "skymavis"}             # temporary, never revoked
reachable = stolen | {v for v, delegate in allowlist.items()
                      if delegate == "skymavis"}
print(len(reachable), "of", len(validators), "signatures reachable:",
      "withdrawal ALLOWED" if len(reachable) >= THRESHOLD else "blocked")
allowlist.clear()                               # revoke the stale delegation
reachable = stolen | {v for v, d in allowlist.items() if d == "skymavis"}
print(len(reachable), "of", len(validators), "after revoking:",
      "withdrawal ALLOWED" if len(reachable) >= THRESHOLD else "blocked")
```
*Threshold arithmetic: a stale delegation turns 4 stolen keys into 5 signatures.*

```
5 of 9 signatures reachable: withdrawal ALLOWED
4 of 9 after revoking: blocked
```
*Real output of the script above.*

**Nomad, August 2022.** [Halborn](https://www.halborn.com/blog/post/explained-the-nomad-hack-august-2022) explains the bug. Nomad's `process()` required each message to belong to a trusted root (a Merkle root: one hash that commits to a batch of messages). The root of an unproven message defaults to `0x00`. An upgrade initialised the trusted roots with `0x00`, "so all messages are automatically viewed as proven".

After one withdrawal worked, others copied the transaction and only replaced the address with their own. A crowd drained about USD 190 million. Halborn notes that the check "could have been detected via fuzzing".

```
import hashlib
ZERO = "0" * 64
h = lambda m: hashlib.sha256(m.encode()).hexdigest()

class Replica:                          # receives messages from another chain
    def __init__(self, trust_zero):
        self.confirm_at = {}            # root -> time it became trusted
        if trust_zero:                  # BUG shipped in an upgrade's setup
            self.confirm_at[ZERO] = 1
        self.proven = {}                # message hash -> root it was proven in
    def prove(self, msg, root):         # real version checks a Merkle proof
        self.proven[h(msg)] = root
    def acceptable(self, root):
        return root != ZERO and self.confirm_at.get(root, 0) != 0  # fixed rule
    def process(self, msg, strict):
        root = self.proven.get(h(msg), ZERO)   # unproven -> default ZERO
        ok = self.acceptable(root) if strict else self.confirm_at.get(root, 0) != 0
        return "RELEASED" if ok else "rejected"

for trust_zero, strict in ((True, False), (True, True)):
    r = Replica(trust_zero)
    print(f"zero root trusted={trust_zero}, explicit zero check={strict}:",
          r.process("release 100 to anyone", strict))
```
*Nomad's bug class in miniature: a default value equals a trusted value. This model is simplified: the real contract checked Merkle proofs.*

```
zero root trusted=True, explicit zero check=False: RELEASED
zero root trusted=True, explicit zero check=True: rejected
```
*Real output of the script above.*

**Defender view for bridges.**

- Prevent: use independent verifiers with separate infrastructure and keys. Revoke temporary delegations. Add explicit checks that no default value (zero root, zero address) is ever trusted. Keep message execution strictly separate from admin functions. Run invariant and fuzz tests on every upgrade.
- Limit: set per-period withdrawal caps and delays for large releases.
- Detect: continuously compare what the vault holds with what was minted on the other side. Alert on any validator or keeper change.
- Respond: pause the bridge. In Nomad's case, a pause would have stopped the copycats.

**Quiz:** A bridge needs 5 of 9 validator signatures. The company runs 4 validators on shared infrastructure. One partner validator has delegated signing to the company. What is the true number of compromises needed to forge a withdrawal?
A. 5 separate compromises
B. 1: one breach of the company's infrastructure reaches all 5 signatures
C. 9
D. 0, signatures cannot be forged

*Answer:* B. 1: one breach of the company's infrastructure reaches all 5 signatures. This was Ronin's situation. One breach of Sky Mavis reached its four validators. Through the stale allowlist, the same breach reached the Axie DAO validator. Threshold security counts independent parties, not keys.

**Quiz:** Which change most directly prevents the Nomad failure?
A. Raising gas limits
B. Adding more validators
C. Rejecting the zero root explicitly, so a default value can never be a trusted one
D. Moving to proof of stake

*Answer:* C. Rejecting the zero root explicitly, so a default value can never be a trusted one. The bug was that an unset value equalled a trusted value. An explicit refusal of the zero root closes the bug, whatever the validator setup. Also test upgrades against 'unproven message' cases.

## Lesson 15: Keys, multisigs and blind signing: Bybit 2025

On a blockchain, whoever can sign controls the funds. There is no password reset. Bybit moved funds from a **cold wallet** (keys kept offline or in hardware, used rarely) to a **warm wallet** (an online wallet that feeds day-to-day withdrawals).

A **multisig** wallet is a contract that executes a transaction only when M of N owners have signed it. So one stolen key is not enough. Safe{Wallet} is one example. NCC Group, a cybersecurity consultancy, calls its contract code Gnosis Safe. NCC Group's analysis notes that Safe wallets are proxies. They delegate to a shared implementation, the `masterCopy`, stored in slot 0.

Multisig moves the weak point to the **signing process**: what the signers see, and whether it matches what they sign. **Blind signing** means that you sign bytes that you cannot read.

**Real case: Bybit, 21 February 2025.** [Sygnia's investigation](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/) reports this chain of events. Sygnia is an incident response firm.

1. On 4 February, the attacker compromised the macOS workstation of a Safe{Wallet} developer, "likely through social engineering". From 5 to 17 February, the attacker used that developer's AWS (Amazon Web Services) access token inside Safe's AWS environment.
2. On 19 February, the attacker modified JavaScript files in the AWS S3 (Simple Storage Service) bucket that served the Safe{Wallet} web app. The code activated only for Bybit's cold wallet.
3. On 21 February, Bybit's signers started a routine transfer. The page showed the normal transaction. But the code swapped the data that went to their wallets for signing.
4. Two minutes after the theft, the attacker removed the malicious code.

An attack on the page, not on the keys, is not new. In 2018, a BGP (Border Gateway Protocol, internet routing) hijack of Amazon's Route 53 DNS servers sent myetherwallet.com users to a fake copy ([Cloudflare](https://blog.cloudflare.com/bgp-leaks-and-crypto-currencies/)).

**Animation: What the signers saw versus what they signed**
1. A signer opens the Safe web app to approve a routine transfer from the cold wallet to the warm wallet.
2. Tampered script: for Bybit's wallet only, it swaps the target, sets operation to delegatecall and fakes transfer-like data.
3. The data is not human-readable, so the signer approves. The script restores the original details for display to the next signer.
4. With enough signatures, the transaction runs: the proxy delegatecalls attacker code whose 'transfer' writes slot 0.
5. The proxy's masterCopy now points to attacker code, which moves out the funds.

NCC Group's technical analysis decodes the on-chain step. The signed Safe transaction had `operation: 1` (delegatecall) to an attacker contract. A function selector is the first four bytes of the call data, which name the function to run. The selector in the data matched the ERC-20 `transfer(address,uint256)`. ERC-20 is the standard token interface. But the attacker contract's `transfer` only set storage slot 0 to an address that it chose.

The code ran in the proxy's context, so the write replaced `masterCopy`. That replacement gave the attacker's code full control. More than 1.4 billion US dollars of assets, including 401,347 ETH, left the wallet.

On 26 February 2025, the US Federal Bureau of Investigation ([FBI](https://www.ic3.gov/PSA/2025/PSA250226)) attributed the theft to North Korea and to the activity that the FBI calls "TraderTraitor". The FBI put the theft at about 1.5 billion US dollars.

No smart contract bug was needed. A web supply-chain compromise plus blind signing turned a sound multisig into a single point of failure.

```
# Independent check a signer runs BEFORE approving a multisig transaction.
# It decodes the raw fields itself instead of trusting what a web page shows.
KNOWN_TARGETS = {"hot_wallet", "usdc_token"}       # our own allowlist
SELECTORS = {"a9059cbb": "transfer(address,uint256)"}

def review(tx):
    problems = []
    if tx["operation"] != 0:                       # 0 = CALL, 1 = DELEGATECALL
        problems.append("DELEGATECALL: target code will run AS the wallet")
    if tx["to"] not in KNOWN_TARGETS:
        problems.append(f"unknown target {tx['to']}")
    selector = tx["data"][:8]
    if tx["data"] and selector not in SELECTORS:
        problems.append(f"unknown function selector {selector}")
    return problems or ["looks like a routine transfer"]

routine = {"to": "hot_wallet", "operation": 0, "value": 500, "data": ""}
tampered = {"to": "unverified_contract", "operation": 1, "value": 0,
            "data": "a9059cbb" + "00" * 64}      # LOOKS like transfer(...)
for name, tx in (("routine", routine), ("tampered", tampered)):
    print(name + ":", review(tx))
```
*An independent pre-signing check. Decode the raw fields yourself, and do not trust the page that proposes them.*

```
routine: ['looks like a routine transfer']
tampered: ['DELEGATECALL: target code will run AS the wallet', 'unknown target unverified_contract']
```
*Real output of the script above.*

**Fixes and defender view.**

- **Clear signing**: hardware wallets that render EIP-712 messages show the fields on the device's own screen. NCC notes that this "can mitigate scenarios with a full compromise of the signer's device". Check `operation`, `to` and `data`, not only the amount.
- **Independent verification**: recompute the transaction hash on a separate machine with a separate tool. Compare the hash across signers.
- **Policy**: cold wallets should forbid delegatecall except to a short allowlist. Where possible, enforce that rule on chain with a guard contract.

- **Front-end integrity**: the web app is part of the wallet's trust base. Protect its build and hosting like signing infrastructure. After the attack, NCC found that Safe's backend now checks that the hash and signature of a proposal match.
- **Detect and respond**: alert on any change to an implementation slot and on large outflows. The FBI asked exchanges and services to block the attacker's addresses. That block only works if someone spots the theft quickly.

> **key:** A multisig is only as strong as the independence of its signers' view of the transaction. If every signer reads the transaction from the same web page, that page is the real key.

**Quiz:** Three Bybit signers each used their own device and key. Why did a three-signature requirement not stop the theft?
A. The attacker had stolen all three private keys
B. Safe ignores the signature threshold for delegatecall
C. All three relied on the same compromised web app to show and prepare the transaction, and signed data they could not read
D. The cold wallet only needed one signature

*Answer:* C. All three relied on the same compromised web app to show and prepare the transaction, and signed data they could not read. The keys were never stolen. The shared front end was compromised. Because of blind signing, no signer could see that the transaction was a delegatecall to an unknown contract.

**Quiz:** A Safe transaction to an unknown contract has operation = 1 and data that decodes as transfer(address,uint256). Why is that a warning sign, even though it 'looks like a transfer'?
A. With delegatecall, the target's code runs as the wallet and can write any storage slot, whatever the function is named
B. transfer is never allowed from a multisig
C. operation = 1 means the transaction is free
D. Function selectors are unique, so it must be a real token transfer

*Answer:* A. With delegatecall, the target's code runs as the wallet and can write any storage slot, whatever the function is named. A selector names a function, but it does not say what the function does. Under delegatecall, the 'transfer' of the unknown contract can overwrite the implementation slot of the proxy. That is exactly what happened.

## Lesson 16: When the fix or the compiler is the bug: Euler and Curve, 2023

Two incidents from 2023 show that audited code still fails. In the first, a careful fix added a new path. In the second, the compiler itself produced wrong code.

**Euler Finance, 13 March 2023.** An attacker exploited Euler, a lending protocol, for about USD 197 million. Euler Labs' own account explains the cause.

In July 2022, Euler added a function called `donateToReserves`. The function fixed a smaller **first-depositor bug** (the empty-pool rounding issue of lesson 8). Someone had reported that bug through Euler's bug bounty. Auditors checked the patch. But "the function lacked a health check".

So a user could donate collateral until their own account became unhealthy. The collateral of an unhealthy account no longer covers its debt. Other users can then **liquidate** the account: they repay its debt and take its collateral at a discount, called the liquidation bonus.

The attacker donated and became eligible for liquidation. Then they liquidated themself "to claim a liquidation bonus that was greater than the losses caused by the donation".

```
# Toy lending account: collateral and debt in USD. Liquidation allowed when
# health = collateral * 0.9 / debt < 1. (Simplified: Euler V1 was far richer.)
def health(acct):
    return acct["collateral"] * 0.9 / acct["debt"]

def donate(acct, amount, check_health):
    acct["collateral"] -= amount                 # gift to the protocol's reserves
    if check_health and health(acct) < 1:        # the line the fix adds
        raise ValueError(f"donation would make health {health(acct):.2f} < 1: revert")

for check in (False, True):
    acct = {"collateral": 1_200, "debt": 1_000}
    try:
        donate(acct, 300, check)
        print(f"check={check}: health now {health(acct):.2f}, liquidatable: {health(acct) < 1}")
    except ValueError as e:
        print(f"check={check}:", e)
```
*A toy account shows why every path that lowers collateral needs the health check. We simplified the model: Euler's real accounting was far richer.*

```
check=False: health now 0.81, liquidatable: True
check=True: donation would make health 0.81 < 1: revert
```
*Real output of the script above.*

**The recovery.** Euler kept a communication blackout and negotiated through on-chain messages. On 14 March, Euler gave a warning. Unless 90% of funds came back within 24 hours, a USD 1 million reward for information leading to an arrest would launch. The reward did launch.

On 25 March the attacker returned 51,000 ETH (about USD 90 million). The rest followed by early April. In total, about USD 240 million in assets came back, which Euler describes as 100% of the stolen funds. Euler later rebuilt the protocol as V2.

**Lesson.** A patch is new code with new paths. Re-run invariant tests on every change, not only on the original audit scope. An example invariant: "no action a user takes can make their own position liquidatable for profit".

**Curve and the Vyper compiler, 30 July 2023.** Attackers drained several Curve Finance liquidity pools through a latent bug in the **Vyper** compiler. Vyper is a contract-oriented, Python-like language for the EVM.

The Vyper team's post-mortem explains the bug. It affected the `@nonreentrant` decorator in versions 0.2.15, 0.2.16 and 0.3.0. The decorator takes a key, so several functions can share one lock. But the compiler gave each function "a unique storage offset regardless of their key". So functions meant to share a lock each had their own lock, and **cross-function reentrancy** was possible. The affected pools sent ETH with a call before they updated state, inside functions that relied on the shared lock.

Version 0.3.1 had already fixed the bug. But "the impact to protocols using the vulnerable compilers was not realized at the time and they were not explicitly notified". [Halborn](https://www.halborn.com/blog/post/explained-the-vyper-bug-hack-july-2023) estimates that attackers took about USD 70 million. White-hat recoveries reduced the loss to about USD 52 million. White hats are ethical hackers who move at-risk funds to safety and return them.

**Animation: Shared-key lock: what the code meant and what the compiler built**
1. The source says both functions share key 'lock', so they should use one flag: while one runs, the other is blocked.
2. remove_liquidity sets the flag and pays ETH before updating state. The receiver calls add_liquidity: the shared flag blocks it.
3. Vulnerable compiler versions gave each function its own slot, despite the shared key.
4. Now add_liquidity checks slot B, finds it clear, and runs while remove_liquidity is half done: cross-function reentrancy.

```
# Two functions share the reentrancy key "lock". The compiler decides
# which storage slot holds the flag for each function.
def make_pool(slot_for):
    flags, log = {}, []
    def guarded(name, body):
        def run():
            slot = slot_for(name)
            if flags.get(slot):
                log.append(f"{name}: blocked (lock held)")
                return
            flags[slot] = True
            body()
            flags[slot] = False
        return run
    # remove_liquidity pays ETH out (an external call) BEFORE updating state;
    # the receiver calls add_liquidity in the middle of it.
    add = guarded("add_liquidity", lambda: log.append("add_liquidity: ran with stale state"))
    remove = guarded("remove_liquidity", lambda: add())
    remove()
    return log

correct = lambda fn: "slot_for_key_lock"        # same key -> same slot
buggy = lambda fn: f"slot_{fn}"                 # bug: one slot per function
print("correct compiler:", make_pool(correct))
print("buggy compiler:  ", make_pool(buggy))
```
*The lock bug in plain Python: the same source, two slot-allocation rules.*

```
correct compiler: ['add_liquidity: blocked (lock held)']
buggy compiler:   ['add_liquidity: ran with stale state']
```
*Real output of the script above.*

**Defender view.** Treat the compiler as a dependency. Record the exact compiler version of every deployed contract. Watch the language's advisories: Solidity publishes a machine-readable list of known compiler bugs, and Vyper uses GitHub security advisories. When someone announces a compiler bug, check which compiler versions built your deployed bytecode, not only your current source.

Defence in depth helps. The affected pools would have been safe if they had also followed checks-effects-interactions. Vyper's response included a competitive audit, bug bounties that cover all compiler versions, and work toward formal verification of the compiler.

**Quiz:** Euler's donateToReserves passed an audit and fixed a real bug. What kind of test would most likely have caught the new flaw?
A. A gas benchmark
B. An invariant test that no sequence of a user's own actions makes their position profitably liquidatable
C. A test that the function emits an event
D. A front-end test

*Answer:* B. An invariant test that no sequence of a user's own actions makes their position profitably liquidatable. The bug was a missing health check on one path. A fuzzer that checks an invariant over all actions explores paths that a reviewer of the diff did not consider.

**Quiz:** The Curve pool source code used a reentrancy lock correctly. Why were the pools still vulnerable?
A. The developers removed the lock before deployment
B. Vyper has no reentrancy protection
C. ETH transfers cannot trigger reentrancy
D. The compiler version used generated separate lock slots for functions sharing a key

*Answer:* D. The compiler version used generated separate lock slots for functions sharing a key. Vyper 0.2.15, 0.2.16 and 0.3.0 compiled the shared-key guard incorrectly. A review of the source alone could not show the bug. Knowledge of which compiler built which contract could show it.

## Lesson 17: Finding bugs early: review, static analysis, fuzzing, formal methods

Deployed code is hard to change, and attacks are public and instant. So contract teams invest heavily before launch. A typical **audit** (an independent security review) runs these steps:

1. **Scope and threat model**: which contracts, which version, who holds which roles, and what must never happen (the invariants).
2. **Manual review**, line by line, against checklists such as the SWC registry and the OWASP Smart Contract Top 10. The SWC registry itself now notes it "has not been thoroughly updated since 2020". For maintained guidance, it points to the EEA (Enterprise Ethereum Alliance) EthTrust Security Levels specification and the SCSVS (Smart Contract Security Verification Standard).
3. **Tools**: static analysis, fuzzing, sometimes formal verification.
4. **Report** with severities, then a **fix review** of the changes.

An audit is a point-in-time opinion on a fixed version. Auditors reviewed Euler many times. Later changes introduced the failures at Nomad and Euler.

**Animation: Layers that catch bugs before and after launch**
1. Static analysis reads code without running it and flags known patterns: state written after an external call, unchecked calls, tx.origin.
2. Unit tests check the cases you thought of. Invariant fuzzing generates the sequences you did not.
3. Formal verification proves a property for all inputs, against a written specification.
4. Humans review design and economics that tools cannot judge; monitoring watches the same invariants in production.

**Tools, and what their output means.**

- [Slither](https://github.com/crytic/slither) (from the Crytic project): "a Solidity & Vyper static analysis framework written in Python3" that "runs a suite of vulnerability detectors". Its output is a list of findings, each with a detector name, severity and code location. Expect false positives, and triage each finding.
- [Echidna](https://github.com/crytic/echidna): "a Haskell program designed for fuzzing/property-based testing of Ethereum smart contracts" (its README calls the echidna "a weird creature that eats bugs"). You write properties. Echidna searches for a call sequence that falsifies one, and reports that sequence.
- **Foundry invariant tests**: "Forge runs random sequences of function calls and checks invariants after each call". The first example in its docs is the solvency check from lesson 5.

The code below shows the same idea as a 30-line Python fuzzer over the banks from lesson 6:

```
import random
from toychain import Chain, Revert
from banks import VulnerableBank, SafeBank, Reenterer

def solvent(chain, bank):
    return chain.eth["bank"] >= sum(bank.s["bal"].values())

def fuzz(Bank, runs=200, steps=8, seed=1):
    rng = random.Random(seed)                  # fixed seed: reproducible
    for run in range(runs):
        chain = Chain()
        chain.eth.update({"ana": 20, "bo": 20})
        bank = chain.deploy("bank", Bank())
        chain.deploy("r", Reenterer(), eth=20)
        history = []
        for _ in range(steps):
            who = rng.choice(["ana", "bo", "r"])
            if rng.random() < 0.5:
                action = (who, "deposit", rng.randint(1, 5))
            else:
                action = (who, "withdraw", 0)
            history.append(action)
            try:
                chain.call(action[0], "bank", action[1], action[2])
            except Revert:
                pass                           # a revert is allowed
            if not solvent(chain, bank):       # the invariant must always hold
                return f"run {run}: BROKEN after {history}"
    return f"{runs} runs x {steps} steps: invariant held"

print("VulnerableBank:", fuzz(VulnerableBank))
print("SafeBank:      ", fuzz(SafeBank))
```
*A seeded invariant fuzzer over the toy chain. It picks random actors, random deposits and withdrawals, and checks solvency after every step.*

```
VulnerableBank: run 0: BROKEN after [('ana', 'withdraw', 0), ('ana', 'deposit', 4), ('bo', 'deposit', 4), ('ana', 'deposit', 1), ('bo', 'deposit', 1), ('r', 'deposit', 2), ('r', 'withdraw', 0)]
SafeBank:       200 runs x 8 steps: invariant held
```
*Real output: the fuzzer finds the reentrancy drain in the first run, with the exact call sequence. The fixed bank survives 1,600 random steps.*

Read the failing sequence as a bug report. Ana and Bo make deposits. Then the receiver deposits and withdraws, and solvency breaks. Real fuzzers also **shrink** a failing sequence to the shortest one that still fails. A pass is evidence, not proof: 200 runs only cover what the random generator happened to try.

**Formal verification**, per ethereum.org, is "evaluating the correctness of a system with respect to a formal specification". A prover or model checker reasons about all inputs. So it can show that "balance is never below total owed" holds for every possible call, not only for the calls tried.

Solidity ships one such tool, the **SMTChecker**. SMT means satisfiability modulo theories, the solver family that the tool uses. The SMTChecker can prove assertions or produce a counterexample. It has limits. The guarantee is only as good as the specification. Also, properties about economics (what a price oracle reports) are hard to state.

> **tip:** Write invariants first, as plain sentences, before you choose a tool. The same list feeds the fuzzer, the formal spec, the auditor's checklist and the production monitor.

**Quiz:** The fuzzer reports '200 runs x 8 steps: invariant held' for a new contract. What can you conclude?
A. No sequence the fuzzer tried broke the invariant; untested sequences and properties remain open
B. The contract is proven safe
C. The contract needs no audit
D. The invariant must be wrong

*Answer:* A. No sequence the fuzzer tried broke the invariant; untested sequences and properties remain open. Fuzzing samples the input space. It raises confidence and finds bugs fast. But only formal verification against a correct specification covers all inputs. Neither method checks properties that nobody wrote.

**Quiz:** Which question is a static analyser like Slither best suited to answer?
A. Is this oracle's price economically manipulable?
B. Are the signers' laptops compromised?
C. Does any function write state after an external call?
D. Will users like the protocol?

*Answer:* C. Does any function write state after an external call?. Static analysis matches code patterns, such as state written after a call. Economic manipulability and operational security need human review and threat modelling.

## Lesson 18: Incident response on chain, and where to practise

Ordinary incident response patches the server. On chain you usually cannot do that. The code is immutable, and the attacker's transactions settle in seconds. So teams mostly **prepare the response in advance**, inside the contracts themselves:

- **Pause switch**: OpenZeppelin's `Pausable` is "a common emergency response mechanism that can pause functionality while a remediation is pending". The Solidity docs suggest a fail-safe mode that triggers when self-checks fail.
- **Limits**: the docs advise you to "restrict the amount of Ether" a contract holds. Another limit is a cap on withdrawals per period.
- **Upgrade path** behind a multisig and timelock, plus a faster emergency role that can only pause, never move funds.
- **Monitoring** of the invariants from lesson 17 on every block, with alerts that reach a person. Ronin's theft went unseen for six days.

```
from toychain import Chain, Contract, Revert

class Bridge(Contract):             # buggy: releases 10 for ANY message
    def __init__(self):
        self.s = {"paused": False, "locked": 100}   # 'locked' = deposits backing it
    def release(self, msg):
        if self.s["paused"]:
            raise Revert("paused")
        self.chain.call(self.addr, msg.sender, "receive", 10)   # no proof checked
    def pause(self, msg):
        if msg.sender != "guardian":                 # small, separate role
            raise Revert("not guardian")
        self.s["paused"] = True

def run(monitoring):
    chain = Chain()
    bridge = chain.deploy("bridge", Bridge(), eth=100)
    for caller in ["x1", "x2", "x3", "x4", "x5", "x6"]:
        chain.try_call(caller, "bridge", "release")  # copycats, one per block
        if monitoring and chain.eth["bridge"] < bridge.s["locked"]:
            chain.try_call("guardian", "bridge", "pause")   # alert, then pause
    return 100 - chain.eth["bridge"]

print("lost without monitoring:", run(False))
print("lost with invariant monitor + pause:", run(True))
```
*Monitoring plus a pause in the toy chain. The bug is Nomad-style, and copycats repeat it once per block.*

```
lost without monitoring: 60
lost with invariant monitor + pause: 10
```
*Real output: without monitoring, the copycats drain 60. With an invariant alert and a guardian pause, the loss stops at the first 10.*

**When an attack happens anyway**, post-mortems suggest this playbook:

1. **Confirm and contain**: pause, revoke compromised roles and token approvals, and stop dependent integrations.
2. **Get help**: SEAL 911, run by [the Security Alliance](https://securityalliance.org/) (SEAL), offers "24/7 cryptocurrency incident response for the crypto ecosystem". Independent researchers often join a "war room", as for Euler.
3. **Freeze where possible**: ask exchanges and token issuers to freeze stolen funds. During Poly Network, Tether (issuer of a dollar-pegged token) froze the attacker's tokens with a built-in freeze function. Report to law enforcement. The FBI's Bybit notice asked services to block attacker addresses.
4. **Negotiate**: send on-chain messages and a bounty offer. Poly Network offered USD 500,000. Euler combined messages with a reward for information.
5. **Rescue**: white hats sometimes move vulnerable funds to safety first, as in the Curve incident, but only in coordination with the project.
6. **Communicate and publish a post-mortem**. This course uses such reports as its sources.

**Animation: Euler Finance, March to April 2023**
1. 13 March: the exploit drains about USD 197 million. Researchers quickly trace it to the missing health check.
2. 14 March: an on-chain message sets a 24-hour deadline, then a USD 1 million reward for information launches.
3. 18 March: a small part comes back. The team keeps investigating and messaging the attacker.
4. 25 March: 51,000 ETH (about USD 90 million) is returned. By early April the rest follows: about USD 240 million in all.

> **warn:** The legal line. Testing, "rescuing" or front-running a live contract you do not own still means access to someone else's system. Moving other people's funds can be theft, even with good intent. Report through the project's bug bounty or security contact (Euler and Vyper both used the Immunefi bounty platform). During an active incident, contact SEAL 911. Practise only on your own local chains and the platforms below.

**Practise legally.** All of these run against contracts made to be broken, on test networks or on your own machine:

- [Ethernaut](https://ethernaut.openzeppelin.com/) by OpenZeppelin: "a Web3/Solidity based wargame inspired by overthewire", where "each level is a smart contract that needs to be 'hacked'". It can also run on a local test network.
- [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/): challenges built around flash loans, oracles and DeFi logic.
- [CyLab Security Academy](https://cylabacademy.org/): Carnegie Mellon's free capture-the-flag practice, for the general security skills this track builds.

For everything else in this course, the toy chain is enough. Write the invariant, break it in a toy, fix it, and let a fuzzer challenge your fix.

**Quiz:** A team's lending contract has no pause function and no upgrade path. Someone finds a bug that lets anyone drain 1% of funds per transaction. What can the team still do quickly?
A. Patch the contract in place
B. Little on chain: warn users to withdraw, ask exchanges and issuers to freeze, and coordinate with researchers; the missing pause is the real failure
C. Roll back the chain
D. Nothing at all is possible

*Answer:* B. Little on chain: warn users to withdraw, ask exchanges and issuers to freeze, and coordinate with researchers; the missing pause is the real failure. Without a pause or upgrade path, the code keeps running. The response falls back to off-chain actions. That is why pause roles, caps and monitoring belong in the design.

**Quiz:** Why does monitoring the bridge's invariant matter even after the bug is already being exploited?
A. It reverses the stolen transactions
B. It identifies the attacker's real name
C. It is required for an audit
D. Many exploits repeat over many transactions or blocks (Nomad's copycats); detecting the first one and pausing stops the rest

*Answer:* D. Many exploits repeat over many transactions or blocks (Nomad's copycats); detecting the first one and pausing stops the rest. Attackers often spread on-chain theft over many transactions. Fast detection plus a pause turns a total loss into a partial one, as the toy run shows (60 versus 10).

## Sources

- [Solidity docs: Security Considerations](https://docs.soliditylang.org/en/latest/security-considerations.html)
- [ethereum.org: Ethereum Virtual Machine (EVM)](https://ethereum.org/en/developers/docs/evm/)
- [ethereum.org: Gas and fees](https://ethereum.org/en/developers/docs/gas/)
- [ethereum.org: Proof-of-stake attack and defense](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/attack-and-defense/)
- [ethereum.org: Maximal extractable value (MEV)](https://ethereum.org/en/developers/docs/mev/)
- [ethereum.org: Oracles](https://ethereum.org/en/developers/docs/oracles/)
- [Nakamoto: Bitcoin, A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf)
- [Uniswap v2 docs: Oracles](https://docs.uniswap.org/contracts/v2/concepts/core-concepts/oracles)
- [Heilman et al.: Eclipse Attacks on Bitcoin's Peer-to-Peer Network (USENIX Security 2015)](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/heilman)
- [Marcus, Heilman, Goldberg: Low-Resource Eclipse Attacks on Ethereum's Peer-to-Peer Network](https://eprint.iacr.org/2018/236)
- [Qin et al.: Attacking the DeFi Ecosystem with Flash Loans for Fun and Profit (arXiv 2003.03810)](https://arxiv.org/abs/2003.03810)
- [Daian et al.: Flash Boys 2.0 (arXiv 1904.05234)](https://arxiv.org/abs/1904.05234)
- [EIP-712: Typed structured data hashing and signing](https://eips.ethereum.org/EIPS/eip-712)
- [EIP-1967: Proxy storage slots](https://eips.ethereum.org/EIPS/eip-1967)
- [OWASP Smart Contract Top 10](https://owasp.org/www-project-smart-contract-top-10/)
- [SWC Registry: Smart Contract Weakness Classification](https://swcregistry.io/)
- [Ethereum Foundation: CRITICAL UPDATE Re: DAO Vulnerability (2016)](https://blog.ethereum.org/2016/06/17/critical-update-re-dao-vulnerability)
- [OpenZeppelin: Parity Wallet Hack Reloaded (2017)](https://www.openzeppelin.com/news/parity-wallet-hack-reloaded)
- [Lee et al.: SoK, Review of Cross-Chain Bridge Hacks (arXiv 2210.16209)](https://arxiv.org/abs/2210.16209)
- [Halborn: Explained, The Ronin Hack (March 2022)](https://www.halborn.com/blog/post/explained-the-ronin-hack-march-2022)
- [Euler Labs: Behind the Scenes of Euler's 240M Exploit Recovery](https://www.euler.finance/blog/war-peace-behind-the-scenes-of-eulers-240m-exploit-recovery)
- [Vyper team: Nonreentrancy Lock Vulnerability Technical Post-Mortem](https://hackmd.io/@vyperlang/HJUgNMhs2)
- [NCC Group: In-Depth Technical Analysis of the Bybit Hack](https://www.nccgroup.com/research-blog/in-depth-technical-analysis-of-the-bybit-hack/)
- [Foundry: Invariant testing](https://getfoundry.sh/forge/invariant-testing)
