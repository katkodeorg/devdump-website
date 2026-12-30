# Failure detection, membership and gossip (SWIM)

How clusters decide who is alive without a coordinator: timeouts and their limits, gossip and epidemic math, SWIM probing, suspicion and incarnations, Lifeguard, phi accrual and agreed views.

Storage, I/O and distributed · Advanced · 15 lessons · about 165 minutes · https://devdump.katkode.com/courses/failure-detection-gossip

Why it matters: Clusters must decide who is alive without a single coordinator; gossip protocols do it at scale.

Prerequisites: [Replication and quorums: N, R, W and what they really buy you](https://devdump.katkode.com/courses/replication-quorums.md)

## What you will learn

- Explain why no detector in an asynchronous network is both complete and accurate, and what practical detectors trade instead.
- Compute false-alarm rates and message loads for fixed-timeout, all-to-all, gossip-heartbeat and SWIM detectors.
- Estimate gossip rounds and rumor-mongering residue for push, pull and push-pull, and size retransmit limits from them.
- Trace gossip heartbeats, Scuttlebutt digests and Cassandra's three-message exchange, and explain why tombstones must linger.
- Walk through SWIM's ping, ping-req, piggybacking, suspicion and incarnation rules, and compute its expected detection time.
- Compute Lifeguard and phi accrual timeouts from memberlist, Akka and Cassandra defaults, and explain how they adapt.
- Choose between weakly consistent gossip membership and agreed views (Rapid, Raft, Kubernetes Leases) for a system.

## Lesson 1: Who is alive? Membership and the limits of failure detection

Five servers, A to E, run a cache cluster. Each keeps a **membership list**: the set of servers it believes are up, which it uses to route keys and pick replicas. Server C loses power. How long until A, B, D and E stop sending it requests, and how do they all learn the same thing without a coordinator that could itself fail?

The previous course's lesson "Failover: detecting a dead leader, split brain, epochs and fencing" showed the core difficulty with one leader and a heartbeat: a timeout cannot tell a dead node from a slow one. This course scales that question to clusters of hundreds or thousands of peers, where every node watches others and the answer has to reach everyone.

Terms used throughout:

- **Crash failure** (crash-stop): a process stops and sends nothing more. Lying (Byzantine) processes are out of scope.
- **Failure detector**: a local module that outputs the set of processes it currently *suspects* have crashed.
- **False positive**: suspecting a process that is actually up.
- **Detection time**: from a crash until some (or every) healthy process suspects it.
- **Membership protocol**: failure detection plus spreading joins, leaves and failures so that every member's list converges. SWIM, the protocol at the center of this course, calls such lists *weakly consistent*: members may briefly disagree.

**Animation: From A's side, a crash, a pause and a lost packet look the same**
1. Normal case: A sends a ping and C answers with an ack before A's timeout. A keeps C on its list.
2. Case 1, crash: C has lost power. The ping reaches nothing, and A hears silence until its timeout fires.
3. Case 2, pause: C is alive but frozen in a long garbage-collection pause. Its ack leaves after A's timeout, so A again sees only silence.
4. Case 3, loss: a congested link drops the ping. C is healthy and never knew it was asked. A sees the same silence a third time.

Chandra and Toueg (1996) gave the vocabulary for what a detector can promise. **Completeness** is about catching crashed processes: *strong completeness* means every crashed process is eventually suspected, permanently, by every correct process. **Accuracy** is about not accusing healthy ones: *strong accuracy* means no process is suspected before it crashes. Because that is so hard, they also define *eventual* accuracy: there is a time after which the accuracy property holds.

In an asynchronous network, where a message can be delayed without bound, no algorithm can build a detector that is both strongly complete and strongly accurate. It would solve consensus, which Fischer, Lynch and Paterson proved impossible there with even one crash. They also showed that far less is enough for consensus when a majority of processes is correct: strong completeness plus *eventual weak accuracy*, meaning some correct process is eventually never suspected. Even that is impossible in a purely asynchronous network: real detectors assume delays are eventually bounded, and timeouts are the bet.

> **key:** Practical detectors guarantee completeness, because a crashed node always stops answering, and then trade **accuracy** (few false positives) against **speed** (short detection time). Completeness alone is worthless: a detector that suspects everyone all the time is strongly complete.

The SWIM paper (Das, Gupta and Motivala, 2002) judges a membership protocol on four properties, and so will this course:

1. **Strong completeness**: every crash is eventually detected by all healthy members.
2. **Speed**: time from a crash to its first detection by some healthy member.
3. **Accuracy**: the rate of false positives.
4. **Message load**: bytes per second the protocol puts on the network.

The naive designs in the next lessons fail on load or accuracy as groups grow. The rest of the course is about getting all four at once.

**Animation: A membership service: detect, spread, then let the application act**
1. The failure detector exchanges pings and acks with a few peers and decides, locally, that C looks dead.
2. It hands that conclusion to the dissemination part, which spreads it to other members. Keeping these two jobs separate is SWIM's key design choice.
3. Each member applies the update to its own membership list. Lists can disagree for a moment while the news spreads.
4. The application reads the list to route requests and choose replicas. Acting on a false positive (moving data, failing over) is what makes mistakes expensive.

**Quiz:** A detector reports every other process as suspected, forever. Which property does it satisfy?
A. Strong completeness, but no useful accuracy
B. Strong accuracy, but not completeness
C. Both, so it is a perfect detector
D. Neither, because its output never changes

*Answer:* A. Strong completeness, but no useful accuracy. Every crashed process is suspected by every correct process, permanently, so strong completeness holds trivially. Healthy processes are suspected too, so no accuracy property holds. That is why completeness is always paired with an accuracy property: on its own it carries no information.

**Quiz:** Server A's ping to C times out. Which conclusion is justified?
A. C has crashed
B. C crashed, is slow or paused, or a message between A and C was lost
C. The network is partitioned
D. A should remove C and tell everyone at once

*Answer:* B. C crashed, is slow or paused, or a message between A and C was lost. A timeout only says no answer arrived in time. The three cases in the animation are indistinguishable from A's side. Every design in this course is a way of gathering more evidence, or waiting longer, before acting on that ambiguity.

## Lesson 2: Heartbeats and fixed timeouts: speed versus false alarms

Start with the simplest detector. B sends A a **heartbeat**, a small "I am alive" message, every second. A declares B dead after $m$ consecutive intervals with no heartbeat. If B crashes, A notices about $m$ seconds later, so detection time grows linearly with $m$.

What does a small $m$ cost? Assume each heartbeat is lost independently with probability $p = 0.01$. A false alarm needs $m$ heartbeats in a row to vanish.

$$
P(\text{false alarm per check}) \approx p^{m}, \qquad \text{alarms per day} \approx 86400 \times \text{pairs} \times p^{m}
$$
*One check per second gives 86,400 checks per monitored pair per day. Simplified: it ignores that consecutive windows overlap, which changes the result only slightly.*

```
loss = 0.01                 # each heartbeat lost independently
checks_per_day = 86_400     # one heartbeat (and one check) per second
pairs = 100 * 99            # 100 nodes, everyone watches everyone

for m in range(1, 7):       # declare dead after m silent intervals
    per_check = loss ** m
    per_pair = per_check * checks_per_day
    print(f"m={m}  detect in ~{m} s  false alarms/day: "
          f"one pair {per_pair:.2g}, cluster {per_pair * pairs:.3g}")

# Output:
# m=1  detect in ~1 s  false alarms/day: one pair 8.6e+02, cluster 8.55e+06
# m=2  detect in ~2 s  false alarms/day: one pair 8.6, cluster 8.55e+04
# m=3  detect in ~3 s  false alarms/day: one pair 0.086, cluster 855
# m=4  detect in ~4 s  false alarms/day: one pair 0.00086, cluster 8.55
# m=5  detect in ~5 s  false alarms/day: one pair 8.6e-06, cluster 0.0855
# m=6  detect in ~6 s  false alarms/day: one pair 8.6e-08, cluster 0.000855
```
*Every extra interval of patience divides false alarms by 1/p = 100 and adds one second of detection time.*

**Predict:** A 100-node cluster runs all-to-all heartbeats once per second with 1 percent independent loss, and declares a node dead after 3 silent intervals. About how many false alarms per day?

*Answer:* About **855**: $86400 \times 9900 \times 0.01^3$. One pair alone would see a false alarm only every 12 days or so, but 9,900 monitored pairs share the same luck. Going to $m = 5$ brings the cluster to about 0.09 per day, at the price of detection that takes 5 seconds instead of 3.

**Animation: False alarms per day versus timeout length**
1. One pair with 1 percent loss: m = 3 gives about 0.09 false alarms per day. The whole 100-node cluster (9,900 pairs) gets about 855 at the same setting.
2. At 5 percent loss the cluster sees about 5,300 false alarms a day even at m = 4. Raising loss moves both lines up and flattens them, so each extra interval buys less.
3. Back at 1 percent loss with a 4-node cluster (12 pairs): m = 3 gives about one false alarm a day, against 855 for 100 nodes. Settings tried on a small test cluster mislead at scale.

The independent-loss model is optimistic in one important way. Real misses come in bursts: a stop-the-world garbage-collection pause, a CPU-starved virtual machine or a saturated link silences *every* heartbeat for seconds at once. If B pauses for 4 seconds, any $m$ below 4 produces a false alarm with certainty, whatever $p$ is. Akka's documentation points to long garbage-collection pauses, overload and tight CPU quotas when false failure detections appear, and HashiCorp's Lifeguard paper traces Consul's false positives to CPU-starved members that process messages slowly.

**Animation: A 4-second pause defeats a 3-interval timeout**
1. B heartbeats every second and A receives each one a moment later. A's verdict stays alive; its 3-second timer restarts on every arrival.
2. B freezes in a 4-second garbage-collection pause. A's last heartbeat arrived at 2.1 s, so its timer fires at 5.1 s and B is declared dead while still running.
3. B wakes at 6.3 s and heartbeats again, so A flips it back to alive. Anything A did in between, such as moving B's data, was wasted work: this back-and-forth is called flapping.

> **warn:** Tuning one pair is not enough. With all-to-all monitoring the number of watched pairs grows like $n^2$, so false alarms grow with cluster size even when every pair's settings stay the same.

**Quiz:** With 1 percent independent loss, you raise the timeout from m = 2 to m = 4 heartbeat intervals. What happens?
A. False alarms halve and detection time is unchanged
B. False alarms drop 100-fold and detection takes 4 times as long
C. False alarms drop about 10,000-fold and detection takes about twice as long
D. Nothing, because only the loss rate matters

*Answer:* C. False alarms drop about 10,000-fold and detection takes about twice as long. False alarms scale as $p^m$: going from $0.01^2$ to $0.01^4$ divides them by $10^4$. Detection time is roughly $m$ intervals, so it doubles from about 2 to about 4 seconds. Under correlated failures such as a 5-second pause, though, both settings would still raise a false alarm.

## Lesson 3: Why naive heartbeating does not scale

Who should send heartbeats to whom? The SWIM paper lists the classic answers and what goes wrong with each:

- **Central server**: everyone heartbeats one monitor. Simple, but the monitor is a hot spot and a single point of failure.
- **All-to-all**: everyone heartbeats everyone. Each member sees every crash directly, but network load grows with $n^2$.
- **Logical ring**: each member heartbeats its neighbor. Load is tiny, but when several members fail at once, detection time becomes unpredictable, and simultaneous failures get more likely as groups grow.

**Animation: Three heartbeat layouts for six members**
1. Central server: 6 heartbeats per period, all landing on one machine. If the monitor fails or is cut off, nobody detects anything.
2. All-to-all: each member sends to the 5 others, 30 heartbeats per period. The outer ring plus the chords make 15 lines, each carrying one heartbeat each way.
3. Ring: each member heartbeats its clockwise neighbor, 6 messages per period. If B and C fail together, B's only watcher is C, which is dead too, so B's failure waits for the ring to be repaired.

```
for n in (10, 100, 1_000, 10_000):
    all_to_all = n * (n - 1)       # every member to every other, each second
    gossip_bytes = n * 5           # one gossip list: 5 bytes per member
    print(f"n={n:6}  all-to-all {all_to_all:>11,} msgs/s   "
          f"gossip list {gossip_bytes:>6,} B per message   "
          f"SWIM ~{2 * n:,} msgs/s")

# Output:
# n=    10  all-to-all          90 msgs/s   gossip list     50 B per message   SWIM ~20 msgs/s
# n=   100  all-to-all       9,900 msgs/s   gossip list    500 B per message   SWIM ~200 msgs/s
# n=  1000  all-to-all     999,000 msgs/s   gossip list  5,000 B per message   SWIM ~2,000 msgs/s
# n= 10000  all-to-all  99,990,000 msgs/s   gossip list 50,000 B per message   SWIM ~20,000 msgs/s
```
*Cluster-wide load, one round per second. The 5-byte entry (address plus counter) follows the SWIM paper's example. SWIM's count is the paper's measured average of about 2 messages sent per member per period.*

**Animation: Messages each member sends per second**
1. 10 members: all-to-all costs 9 messages per member per second, hardly noticeable.
2. 100 members: 99 per member. Gossip still sends 1 message, but it now carries 100 entries (500 bytes).
3. 1,000 members: 999 per member, almost a million per second cluster-wide. A 5,000-byte gossip list no longer fits in a 1,400-byte UDP packet like memberlist's. SWIM stays at about 2.

Two ideas fix this, and the rest of the course develops both. First, van Renesse, Minsky and Hayden (1998) replaced direct heartbeats with **gossip**: each member periodically sends its whole table of heartbeat counters to one random member, so it sends one message per period, though that message grows with $n$ (next lesson). Second, SWIM observed that all-to-all heartbeating fuses two jobs, *detecting* failures and *spreading* the news, and that separating them lets each cost a constant amount per member.

> **tip:** Gossip saves fewer bytes than it seems: $n$ lists of $n$ entries per period is still about $5n^2$ bytes cluster-wide, the same order as all-to-all. What it saves is packets, and it makes detection robust to individual lost messages. The SWIM paper notes that 50 members' 5-byte entries already fill 250 bytes.

**Quiz:** A 1,000-member cluster uses all-to-all heartbeats once per second. How many heartbeat messages cross the network each second?
A. 1,000
B. About 2,000
C. 999,000
D. About 10,000

*Answer:* C. 999,000. Each of 1,000 members sends to 999 others: $1000 \times 999 = 999{,}000$ per second. Doubling the cluster to 2,000 members roughly quadruples it, which is the quadratic growth SWIM was designed to avoid.

**Quiz:** In a heartbeat ring, why does detection time become unpredictable as the group grows?
A. Ring messages are larger than all-to-all messages
B. Heartbeats travel all the way around the ring
C. The ring needs synchronized clocks
D. Neighbors fail together more often in large groups, and a dead watcher cannot report its dead neighbor until the ring is repaired

*Answer:* D. Neighbors fail together more often in large groups, and a dead watcher cannot report its dead neighbor until the ring is repaired. Each member is watched by one neighbor. If the watcher fails at the same time, nobody notices the second failure until the ring is rebuilt around the first. The SWIM paper points out that multiple simultaneous failures become more likely as groups grow.

## Lesson 4: Gossip-style heartbeats: merge by maximum, fail by staleness

Van Renesse, Minsky and Hayden's protocol keeps, at every member, a table with one **heartbeat counter** per known member. Every $T_{gossip}$ seconds a member increments its *own* counter and sends its whole table to one member chosen at random. The receiver merges: for each member it keeps the **maximum** counter seen, and records the local time at which each counter last increased.

If a member's counter has not increased for $T_{fail}$ seconds, that member is considered failed. No clocks need to be synchronized, because each member only compares timestamps from its own clock; each clock only has to be monotonic and run at roughly the right rate.

**Animation: Three members' heartbeat tables; D stops counting**
1. Each row is one member's view of everyone's counter. A member's own entry is its freshest, because it increments it every period. All three last heard 7 from D.
2. A increments its counter to 13 and gossips its table to B. B keeps the maximum of each entry: A becomes 13, and entries where B was already ahead are kept.
3. Several periods later, A's, B's and C's counters keep rising and spreading by gossip. D's entry is stuck at 7 everywhere: D crashed and nobody receives anything newer.
4. Once D's counter has not increased for the fail timeout by a member's own clock, that member marks D failed. Members get there at slightly different times because each last saw a change at a different time.

**Animation: Merging a gossip message and checking for staleness**
1. B's table has A at 12 and D at 7, last changed at local times 100 and 95. Gossip arrives at time 101 carrying A=13 and D=7.
2. A's incoming counter 13 is higher than 12, so B adopts it and stamps A's last-change time with its own clock: 101.
3. D's incoming counter is still 7, not higher, so nothing changes. Hearing about D is not the same as hearing from D: only a higher counter resets the timer.
4. With a fail timeout of 5, D has been unchanged for 101 - 95 = 6 time units, so the staleness check reports it.

A failed member cannot be forgotten right away. Members detect the failure at different times, so A might delete D while B still holds D's last counter. When B gossips that entry to A, A sees counter 7 for a member it has no record of, treats it as fresh, and reinstalls D: the dead member keeps circulating.

The protocol therefore keeps failed entries for $T_{cleanup} \ge T_{fail}$ before deleting them. The paper argues that $T_{cleanup} = 2\,T_{fail}$ is enough: everyone has heard D's last heartbeat within $T_{fail}$ of anyone else, so everyone has failed D within $2\,T_{fail}$.

**Predict:** A sets the cleanup time equal to the fail time and deletes D the moment it times out. B heard D's last heartbeat a little later than A did, and gossips its table to A a moment afterwards. What does A do with B's entry for D?

*Answer:* A has no record of D, so it adopts counter 7 as new information and starts a fresh timer: D is back on A's list, and A gossips it onward. The dead member keeps reappearing. Keeping the failed entry (a **tombstone**) for twice the fail timeout means a stale counter meets a record that says it is old. The same idea, called death certificates, comes back in lesson 6.

Two limits matter. The protocol only detects members that become unreachable from everyone: if A and B cannot talk but both talk to C, gossip through C keeps both alive in each other's tables, and the paper warns that frequent partial connectivity can make the protocol cycle through adding and removing hosts. And every message carries the whole table, so message size grows with $n$; for a fixed bandwidth the paper reports detection time growing as $O(n \log n)$. SWIM's answer is to stop sending heartbeats at all.

**Quiz:** B's table holds D = 7, last changed at B's local time 95. At time 101 B receives gossip that also says D = 7. What happens to D's entry?
A. Its last-change time resets to 101, because B heard about D
B. Nothing: the counter did not increase, so the last-change time stays 95
C. D is marked failed immediately
D. B pings D directly to check

*Answer:* B. Nothing: the counter did not increase, so the last-change time stays 95. Only a higher counter is evidence that D itself did something recently. An unchanged counter relayed by a third party says nothing new about D, which is exactly why a crashed member's counter freezes and its entry goes stale.

## Lesson 5: How fast gossip spreads: push, pull and the logistic curve

The math of gossip comes from epidemiology, by way of Demers and colleagues at Xerox PARC (1987), who used it to keep replicas of the Clearinghouse name service consistent. They compared three ways to spread an update: **direct mail** (the updating site mails it to every other site, fast but unreliable), **anti-entropy** (every site regularly reconciles its whole database with a random site) and **rumor mongering** (lesson 6). A site that holds an update and spreads it is **infective**; one that has not received it is **susceptible**; one that has it but stopped spreading is **removed**.

In each **cycle** (round) every site contacts one other site chosen at random. Three styles of exchange:

- **Push**: the caller sends what it has.
- **Pull**: the caller asks for what the callee has.
- **Push-pull**: both directions in one exchange.

**Animation: Push gossip in 1,000 members: informed count by round (one run)**
1. Early on almost every push reaches someone new, so the informed count roughly doubles each round: 1, 2, 4, 8, 16, 31, 60.
2. Midway the curve bends: 212 informed after round 8, 574 after round 10. More and more pushes land on members who already know.
3. The last few take several rounds: 982 after round 14, 998 after 16, and the final member at round 17. This slow tail is where push is weak.

This S-shaped (logistic) curve has two phases. While few know, the count multiplies each round, so reaching most members takes about $\log_2 n$ rounds. When few remain, what matters is how fast the last susceptibles get found. For push, Demers et al. quote Pittel's result that everyone is reached in $\log_2 n + \ln n + O(1)$ rounds; for $n = 1{,}000$ that is about 16.9 plus a constant, close to the 17 rounds above.

$$
\text{pull: } p_{i+1} = p_i^{2} \qquad \text{push: } p_{i+1} = p_i\left(1 - \tfrac{1}{n}\right)^{n(1-p_i)} \approx p_i\, e^{-1}
$$
*$p_i$ is the chance a site is still susceptible after cycle $i$. Under pull it stays susceptible only if it called another susceptible site. Under push it must be missed by every caller.*

Starting from 10 percent susceptible, pull leaves 1 percent after one cycle, 0.01 percent after two and $10^{-8}$ after three. Push shrinks the same 10 percent by only about a factor of $e$ per cycle: the formula above gives 4.1, then 1.6, then 0.6 percent. That is why Demers et al. recommend pull or push-pull when gossip is the backup that catches the last few sites.

```
import random, math

def rounds_to_all(n, mode, rng):
    informed = [False] * n
    informed[0] = True
    count, r = 1, 0
    while count < n:
        r += 1
        new = informed[:]               # synchronous rounds
        for i in range(n):
            j = rng.randrange(n - 1)
            j += j >= i                 # random peer other than i
            if mode in ("push", "push-pull") and informed[i]:
                new[j] = True
            if mode in ("pull", "push-pull") and informed[j]:
                new[i] = True
        informed = new
        count = sum(informed)
    return r

rng = random.Random(1)
for n in (100, 1000, 10000):
    row = []
    for mode in ("push", "pull", "push-pull"):
        runs = [rounds_to_all(n, mode, rng) for _ in range(50)]
        row.append(f"{mode} {sum(runs)/len(runs):.1f}")
    print(n, " | ".join(row), f"| log2+ln {math.log2(n)+math.log(n):.1f}")

# Output:
# 100 push 12.1 | pull 9.7 | push-pull 6.5 | log2+ln 11.2
# 1000 push 18.0 | pull 13.6 | push-pull 9.2 | log2+ln 16.9
# 10000 push 23.9 | pull 17.4 | push-pull 11.5 | log2+ln 22.5
```
*Average rounds until everyone knows, 50 runs per cell. Each tenfold growth in n adds a roughly constant number of rounds: logarithmic growth.*

**Predict:** In the simulation, push-pull reaches all 1,000 members in about 9 rounds while push needs about 18. Why roughly half?

*Answer:* Push-pull gets both mechanisms in every exchange. Early on, informed members' pushes and the pulls of members who happen to call them both add new members, so the count grows faster than doubling. In the tail, pull's squaring finishes the last few in a couple of rounds instead of push's slow factor-of-$e$ decay. The constant changes; the logarithmic shape does not.

> **key:** Gossip reaches everyone in $O(\log n)$ rounds while each member sends one message per round, and no member is special. Lost messages and crashed members only slow it a little, because every member gets many independent chances to hear the news.

**Quiz:** Most replicas already received an update by direct mail; anti-entropy runs to catch the few that missed it. Which style finishes the stragglers fastest?
A. Push
B. All three are the same in the tail
C. None: anti-entropy cannot catch stragglers
D. Pull or push-pull

*Answer:* D. Pull or push-pull. In the tail, a susceptible site under pull stays susceptible with probability $p_i$ each cycle, so the fraction squares and vanishes in a few cycles. Under push it shrinks only by a factor of about $e$ per cycle because infective sites rarely happen to pick the few susceptible ones.

## Lesson 6: Rumor mongering: when to stop telling, and what gets missed

Anti-entropy compares entire databases on every exchange, which is expensive. **Rumor mongering** spreads only recent updates: a new update is a *hot rumor*, and a site holding a hot rumor keeps pushing it to random sites. The design question is when to stop. Demers et al. studied several rules:

- **Feedback with coin**: after each contact with a site that already knew, stop with probability $1/k$.
- **Feedback with counter**: stop after $k$ contacts with sites that already knew.
- **Blind**: stop after $k$ pushes (or with probability $1/k$ per push) regardless of the answer.

Stopping early saves traffic but leaves a **residue**: the fraction of sites that never hear the rumor.

$$
s = e^{-(k+1)(1-s)}
$$
*Residue s of the feedback-with-coin rule in the deterministic model of Demers et al. The equation is implicit in s; its dominant term shows s shrinking exponentially as k grows.*

**Animation: Residue on 1,000 sites: the model versus simulation**
1. Solving the equation numerically: about 20 percent miss the rumor at k = 1 and 6 percent at k = 2, matching the figures Demers et al. give for this model.
2. Their simulations with a counter and feedback on 1,000 sites do better: 3.7 percent at k = 2 and 0.12 percent at k = 5, while each site sends only 3.3 and 6.7 updates on average.

A striking result ties the push variants together: if each site sends $m$ updates on average, then $s \approx e^{-m}$. There are $nm$ pushes to random sites, and a given site misses all of them with probability $(1 - 1/n)^{nm} \approx e^{-m}$. Traffic buys residue at a fixed exchange rate; the variants differ mainly in delay, and the simulations favor counters and feedback.

Residue never reaches exactly zero, so systems run rumor mongering for speed and anti-entropy behind it for completeness. memberlist, lesson 9, has exactly that split.

**Predict:** Each member pushes a membership update to 4 random members and then stops (blind). In a 1,000-member cluster, how many members are expected never to hear it?

*Answer:* About **18**: $1000 \times e^{-4} \approx 18.3$. Pushing 8 times each brings that to about 0.3 members, 12 times to about 0.006. To keep the expected number of misses $n e^{-m}$ small as $n$ grows, $m$ must grow like $\ln n$, which is why SWIM-family protocols retransmit each update a number of times proportional to $\log n$.

Deletion is harder than insertion. If a site simply removes an item, the next anti-entropy exchange with a site that still holds it brings it back. Demers et al. replace deleted items with **death certificates**: timestamped records that spread like data and cancel old copies they meet. Certificates must expire too. The paper's simple strategy holds them for a fixed time, such as 30 days, and *dormant* certificates are kept at only a few sites to cancel very late copies.

The gossip-heartbeat protocol's cleanup time from lesson 4 is the same idea in membership form, and memberlist keeps the state of failed members for a while so that full state syncs carry the news of their failure.

> **warn:** Never let stale gossip resurrect a removed fact. Whatever removes state (a failed member, a deleted key) needs a tombstone that outlives the slowest copy of the old state.

**Quiz:** Which statement about rumor mongering's residue is correct?
A. It falls roughly exponentially with the traffic each site sends, so it is never exactly zero; anti-entropy cleans up the rest
B. It can be made zero by choosing k = 1 with feedback
C. It grows with the number of sites even at fixed traffic per site
D. It depends only on whether you use push or pull

*Answer:* A. It falls roughly exponentially with the traffic each site sends, so it is never exactly zero; anti-entropy cleans up the rest. With $m$ updates sent per site, $s \approx e^{-m}$ for the push variants, independent of $n$ as a fraction. The number of sites missed, $ns$, does grow with $n$, which is why the send count is scaled with $\log n$ and why a slower anti-entropy pass backs it up.

**Quiz:** Why do epidemic databases replace a deleted item with a death certificate instead of simply removing it?
A. To save disk space
B. Because deletes must be replicated synchronously
C. Without it, anti-entropy with a site that still has the item would restore the item
D. To let clients undo deletes

*Answer:* C. Without it, anti-entropy with a site that still has the item would restore the item. Anti-entropy cannot tell an item that was deleted from one that was never received. The certificate is positive evidence of the delete, newer than the old item, so merging keeps the delete instead of the stale copy.

## Lesson 7: Anti-entropy with digests: Scuttlebutt and Cassandra's gossip

Push-pull anti-entropy is cheapest when peers first trade a **digest**: a summary of what each holds, so only the differences cross the wire. Van Renesse, Dumitriu, Gough and Thomas (2008) designed **Scuttlebutt** for gossiping per-member state such as load or membership.

Each participant owns its own key-value state and is the only one that updates it. Every update gets a version number higher than any it has used before. A digest lists, for each participant, the highest version you hold of that participant's state. In an exchange, each side sends exactly the entries newer than what the other's digest says it has.

**Animation: Scuttlebutt: trade digests, then send only newer entries**
1. p and q hold copies of three participants' state; each cell is the highest version held. They swap digests: p sends (r1, 5), (r2, 9), (r3, 2) and q sends (r1, 7), (r2, 9), (r3, 1).
2. Comparing digests: q is ahead on r1 (7 against 5), p is ahead on r3 (2 against 1), and both hold version 9 of r2, so r2 is skipped entirely.
3. q sends p its r1 entries with versions above 5, and p sends q its r3 entries above 1. Both copies now match, and nothing either side already had was sent.

Messages have a size limit (an MTU, maximum transmission unit, counted in entries in the paper). When the differences do not fit, Scuttlebutt sends a participant's deltas in increasing version order and stops at the limit, so the receiver always holds a prefix of each participant's updates and its digest stays an honest summary. The paper also shows that anti-entropy can only absorb a limited rate of updates, and adds flow control that adjusts how fast each participant may update.

Cassandra's gossip works this way. Cassandra gossips versioned state. Each node's state carries a (generation, version) pair: the **generation** is a timestamp set when the node starts, so a restarted node always wins, and the **version** is a logical counter that rises at least once a second, with every heartbeat and every other state change. Every second each node bumps its own heartbeat version, gossips with one random live node, sometimes tries an unreachable node to see if it is back, and gossips with a seed node if it did not just do so.

**Animation: Cassandra's three-message gossip exchange**
1. A sends GossipDigestSyn: for each endpoint it knows, the generation and the highest version it holds. No state values yet.
2. B compares each digest entry with its own state and replies with GossipDigestAck: the state where B is newer, plus a list of endpoints where A is newer and B wants A's data.
3. A applies B's newer state and answers with GossipDigestAck2, carrying the state B asked for. Three messages, and each side received only what it lacked.

Two Cassandra choices are worth noting. UP and DOWN are local decisions by each node's failure detector (lesson 13) and are not gossiped; only heartbeat state is, and a node is not considered UP until it can actually exchange messages with the other. And Cassandra never removes a node from gossip state without an explicit operator action such as a decommission, so a node that is down for an hour does not trigger needless data movement.

> **tip:** Seeds help new nodes join, and gossiping with a seed each round keeps separate gossip groups from forming. Nodes do not even have to agree on which nodes are seeds. The Cassandra docs note that seeds become gossip hot spots and that clusters commonly run several, often one per rack or datacenter.

**Quiz:** A's digest for endpoint C says (generation 6, version 3). B holds C at (generation 5, version 40). What should B do?
A. Send A its copy of C's state, since version 40 beats 3
B. Ignore the entry, because the digests conflict
C. Ask A for all of C's state: generation 6 means C restarted after B's information
D. Average the two versions

*Answer:* C. Ask A for all of C's state: generation 6 means C restarted after B's information. Generations are compared first and versions only within a generation. A higher generation means C restarted, so everything B holds about C is older, however large its version. Cassandra's examineGossiper requests all of an endpoint's state when the remote generation is higher.

## Lesson 8: SWIM's detector: ping, ping-req and indirect probes

SWIM stops heartbeating. Instead, in each **protocol period** of length $T'$ (by each member's own clock; no synchronization needed), every member $M_i$ picks one random member $M_j$ and probes it:

1. $M_i$ sends `ping` to $M_j$ and waits for an `ack`, with a timeout shorter than the period, based on measured round-trip times.
2. If no ack arrives, $M_i$ picks $k$ other members at random and sends each a `ping-req` for $M_j$. Each one pings $M_j$ and forwards any ack back to $M_i$.
3. If no ack has arrived, directly or indirectly, by the end of the period, $M_i$ declares $M_j$ failed (or, in the full protocol, suspects it: lesson 10).

The paper requires the period to be at least three times the round-trip estimate; its experiments used 2 seconds.

**Animation: One protocol period with an indirect probe**
1. M_i pings its random target M_j. The ping is lost on the direct path, perhaps because the link between these two machines is congested.
2. No ack before the timeout. M_i asks k = 2 random helpers to probe M_j on its behalf.
3. Each helper pings M_j over a different network path. Helper 2's ping is dropped; Helper 1's gets through.
4. M_j acks Helper 1, which forwards the ack to M_i. One answer on any path is enough: M_j stays alive on M_i's list.

Why go through other members rather than retry? The SWIM authors' reason is that the path between $M_i$ and $M_j$ may itself be congested, so a retry on the same path is likely to fail the same way. $k$ helpers turn one unlucky link into $k + 1$ chances. Ping, ping-req and ack messages have a fixed, small size, so the load per member does not depend on the group size.

$$
P(\text{probed in a period}) = 1-\left(1-\tfrac{1}{N-1}\right)^{N-1} \to 1-e^{-1} \approx 0.632, \qquad E[\text{periods}] \to \frac{e}{e-1} \approx 1.58
$$
*With N members, each probing one random other member per period. After a crash, the expected wait until someone probes the dead member, and so first detects it, is about 1.58 periods whatever N is.*

```
import math

for n in (5, 10, 100, 1000):
    p = 1 - (1 - 1 / (n - 1)) ** (n - 1)   # someone probes a given member
    print(f"N={n:5}  P(probed in a period)={p:.3f}  "
          f"expected periods to first probe={1 / p:.3f}")
print(f"limit: {1 - 1 / math.e:.3f} and {math.e / (math.e - 1):.3f}")

def probe_fails(loss, k):
    direct = 1 - (1 - loss) ** 2           # ping or ack lost
    indirect = 1 - (1 - loss) ** 4         # one relay path broken
    return direct * indirect ** k

for loss in (0.01, 0.05, 0.10):
    print(f"loss {loss:.2f}: k=0 {probe_fails(loss, 0):.4f}  "
          f"k=1 {probe_fails(loss, 1):.2e}  k=3 {probe_fails(loss, 3):.2e}")

# Output:
# N=    5  P(probed in a period)=0.684  expected periods to first probe=1.463
# N=   10  P(probed in a period)=0.654  expected periods to first probe=1.530
# N=  100  P(probed in a period)=0.634  expected periods to first probe=1.577
# N= 1000  P(probed in a period)=0.632  expected periods to first probe=1.582
# limit: 0.632 and 1.582
# loss 0.01: k=0 0.0199  k=1 7.84e-04  k=3 1.22e-06
# loss 0.05: k=0 0.0975  k=1 1.81e-02  k=3 6.22e-04
# loss 0.10: k=0 0.1900  k=1 6.53e-02  k=3 7.73e-03
```
*Simplified model: independent loss per message, helpers always up, no TCP fallback. The SWIM paper's own experiments matched the e/(e-1) estimate for first-detection time.*

**Predict:** Packet loss is 5 percent, independent per message. What fraction of probes of a healthy member fail with no indirect probes (k = 0), and with k = 3?

*Answer:* With k = 0, about **9.75 percent**: either the ping or the ack is lost, $1 - 0.95^2$. With k = 3, about **0.062 percent**: the direct exchange must fail and all three four-message relay paths must fail too. Indirect probes cut false probe failures about 150-fold here. Correlated trouble at the target, such as CPU starvation, breaks every path at once, so the real-world gain is smaller.

Random targets give a good average but no worst-case bound: a crashed member could, with small probability, go unprobed for a long time. SWIM's fix is **round-robin** selection: each member walks its membership list in order, reshuffles it after each full pass, and inserts new members at random positions. A member is then probed by any given other member at least once every $2N - 1$ periods, the paper's bound, and because each list is in random order, the average detection time stays the same.

HashiCorp's **memberlist** library, the SWIM implementation behind Consul, Nomad and Serf, uses these LAN defaults: probe every 1 second, a 500 ms probe timeout, and 3 members for indirect probes. In parallel with the indirect probes it also tries a direct ping over TCP, which catches networks that route TCP but drop UDP. The WAN defaults stretch the probe interval to 5 seconds and the timeout to 3.

**Quiz:** Why is SWIM's message load per member constant as the group grows?
A. Members probe only their ring neighbors
B. Each member probes one target per period and is itself probed about once per period on average, with fixed-size messages
C. Probes are sent by IP multicast
D. Larger groups use a longer protocol period

*Answer:* B. Each member probes one target per period and is itself probed about once per period on average, with fixed-size messages. Every member sends one ping per period and, on average, receives about one ping and returns one ack (the number received varies from period to period, but its average does not); the SWIM paper measured about 2 messages sent per member per period up to 55 members. Indirect probes add a few more only when a probe fails. Nothing in that depends on N.

**Quiz:** M_i's direct ping to M_j gets no ack, but one of its k helpers relays an ack back. What does M_i conclude for this period?
A. M_j is suspected
B. M_j has failed
C. The helper has failed
D. M_j is alive: an ack from any path counts

*Answer:* D. M_j is alive: an ack from any path counts. The probe succeeds if any ack arrives, directly or relayed, before the period ends. The failed direct exchange is treated as a problem with that path, which is the whole point of indirect probing.

## Lesson 9: Spreading the news for free: piggybacked dissemination

Detection is only half the job: once $M_i$ concludes something about $M_j$, every member must learn it. Basic SWIM used multicast, but IP multicast is rarely enabled and is unreliable anyway. The full protocol instead **piggybacks** membership updates (joins, leaves, suspicions, failures) on the pings, ping-reqs and acks it already sends. No extra packets are needed, and updates spread like an epidemic: the SWIM paper calls this *infection-style* dissemination.

Each member keeps a buffer of recent updates with a count of how many times it has piggybacked each one. An update is piggybacked at most $\lambda \log n$ times, for a tunable multiplier $\lambda$. When more updates are pending than fit in a message, those sent fewer times go first, so a burst of changes still reaches at least a few members each and finishes spreading once things calm down. The paper's prototype capped payloads at 135 bytes, at most 6 updates per message, whatever the group size.

**Animation: A piggyback buffer: least-sent updates ride first**
1. Four pending updates and their send counts. The limit here is 12 sends (memberlist's rule for 100 members, shown below). Each outgoing ping has room for two updates.
2. The ping carries the two least-sent updates, C's suspicion and D's join. Their counts rise to 1 and 4.
3. F's join has reached the limit and leaves the buffer; E's death notice has one send left. An update told enough times stops costing bandwidth.

```
import math, random

def spread(n, mult, rng):
    limit = mult * math.ceil(math.log10(n + 1))   # memberlist retransmitLimit
    sent = {0: 0}                  # member -> times it has passed the update on
    periods = last = 0
    while any(c < limit for c in sent.values()):
        periods += 1
        for a in list(sent):
            if sent[a] < limit:    # piggyback on this period's ping
                b = rng.randrange(n - 1)
                b += b >= a
                sent[a] += 1
                if b not in sent:
                    sent[b], last = 0, periods
    return len(sent), last

rng = random.Random(3)
n = 1000
for mult in (1, 2, 3, 4):
    runs = [spread(n, mult, rng) for _ in range(200)]
    missed = sum(n - got for got, _ in runs) / len(runs)
    full = sum(got == n for got, _ in runs)
    print(f"mult {mult}: limit {mult*math.ceil(math.log10(n+1)):2}  "
          f"avg members missed {missed:6.2f}  runs reaching all {full}/200  "
          f"last new member at period {sum(p for _, p in runs)/len(runs):.1f}")

# Output:
# mult 1: limit  4  avg members missed  20.17  runs reaching all 0/200  last new member at period 19.4
# mult 2: limit  8  avg members missed   0.33  runs reaching all 146/200  last new member at period 18.3
# mult 3: limit 12  avg members missed   0.01  runs reaching all 199/200  last new member at period 18.1
# mult 4: limit 16  avg members missed   0.00  runs reaching all 200/200  last new member at period 18.0
```
*Simplified: one update, one piggyback slot per ping, one ping per member per period, no loss. The limit formula is memberlist's retransmitLimit.*

The output matches lesson 6's residue law. With a limit of 4 sends per member, $1000 \times e^{-4} \approx 18$ members are expected to miss the update, and the simulation averages 20. Eight sends leave about 0.3 missed, and memberlist's default of 16 sends at this size leaves essentially none. The *time* to reach the last member barely moves, about 18 periods: extra sends buy completeness, not speed.

**Animation: memberlist's retransmit limit: 4 x ceil(log10(n + 1))**
1. The limit grows by 4 sends per tenfold growth in members, so the expected number of members missed stays tiny as clusters grow.

memberlist goes beyond the paper in three more ways, described in section III of the Lifeguard paper. It also sends gossip on its own schedule, by default every 200 ms to 3 random members, so dissemination speed can be tuned separately from probing. It periodically runs a full **push-pull** state sync with one random member over TCP, every 30 seconds by default (stretched logarithmically above 32 members, to 3 minutes at 1,000), an anti-entropy backstop that speeds recovery after partitions. And it keeps state about failed members for a while so those syncs carry it. Gossip messages are packed into UDP packets of up to 1,400 bytes.

> **key:** SWIM-family protocols split the work the way Demers et al. suggested: fast, cheap rumor mongering (piggybacked or scheduled gossip with a send limit) for speed, and slower full-state anti-entropy for the residue.

**Quiz:** Why does memberlist retransmit each update 4 x ceil(log10(n + 1)) times rather than a fixed number of times?
A. Larger groups have more packet loss
B. To keep message size constant
C. Each member misses an update with probability about e to the minus sends, so sends must grow with log n to keep n times that small
D. Because log10 is cheap to compute

*Answer:* C. Each member misses an update with probability about e to the minus sends, so sends must grow with log n to keep n times that small. The expected number of members missed is about $n e^{-m}$ for $m$ sends per member. A fixed $m$ would let that grow linearly with $n$; adding a constant number of sends per tenfold growth keeps it roughly flat.

## Lesson 10: Suspicion and incarnation numbers: letting the accused answer

In basic SWIM, one failed probe expels a member. A healthy member that was briefly overloaded, or whose packets were dropped, pays a heavy price: it is removed and must rejoin. SWIM's **suspicion** subprotocol adds a step in between:

1. A member that fails a probe is marked **suspect**, and a `Suspect` message is disseminated. Suspects are still probed and still count as members.
2. Anyone who successfully pings a suspect spreads `Alive`; the suspect itself, on hearing it is suspected, spreads `Alive` to **refute** the accusation.
3. If no refutation arrives before a **suspicion timeout**, the suspector declares the member failed and spreads `Confirm`, which memberlist calls `dead`.

**Animation: A member's life: alive, suspected, refuted or confirmed dead**
1. M_j, alive at incarnation 3, fails a probe. The prober marks it suspect at incarnation 3 and gossips Suspect for M_j at 3.
2. M_j hears that it is suspected. Only M_j may raise its own incarnation number, so it gossips Alive at incarnation 4, which overrides the suspicion everywhere it arrives.
3. If M_j really crashed, no refutation comes. When the suspicion timeout expires, the suspector gossips Confirm (dead), which overrides any Alive or Suspect for that member.

Members can be suspected and cleared many times, so messages need an order. SWIM attaches an **incarnation number** to each member: 0 when it joins, incremented *only by that member*, when it learns it is suspected in its current incarnation. The precedence rules:

- `Alive` at incarnation $i$ overrides `Suspect` or `Alive` at any lower incarnation.
- `Suspect` at $i$ overrides `Suspect` at a lower incarnation, and `Alive` at the same or a lower one.
- `Confirm` overrides both, at any incarnation (in the SWIM paper).

**Animation: Applying membership messages in precedence order**
1. Our view of M_j starts as alive at incarnation 3. A Suspect at 3 arrives: same incarnation, and suspect beats alive there, so the view becomes suspect.
2. An Alive at the same incarnation 3 does not clear it. Only a higher incarnation can, and only M_j can produce one.
3. M_j's refutation, Alive at 4, wins. A delayed copy of the old Suspect at 3 then arrives and is ignored as stale.
4. A fresh suspicion at incarnation 4 takes effect, and when its timeout expires, Dead at 4 overrides everything. In the SWIM paper Dead is final; memberlist lets a live member refute it with a higher incarnation, and a dead member can rejoin.

How much does this help? In the SWIM paper's stress test, 17 processes joined a group one after another while 10 percent of packets were dropped. With suspicion the group settled at 12 members. Without it, basic SWIM settled at 2 members and SWIM with infection-style dissemination at 4, because healthy members kept being expelled.

The suspicion timeout must be long enough for a refutation to reach everyone who suspects, and that takes longer in bigger groups. memberlist computes its base timeout as $\text{SuspicionMult} \times \max(1, \log_{10} n) \times \text{ProbeInterval}$, with SuspicionMult 4 and a 1-second interval by default: 4 seconds at 10 members, 8 at 100, 12 at 1,000. When memberlist refutes, it picks an incarnation higher than the one in the accusation. Lesson 12 shows how Lifeguard builds a longer, adaptive window on this base.

**Predict:** Suppose any member could raise *another* member's incarnation number when it suspects it. What could go wrong?

*Answer:* Suspicions could outrank the member's own refutations: after M_j refutes with Alive at 4, a suspector could issue Suspect at 5, and M_j would always be one step behind. Because only M_j raises its own number, the newest statement about M_j's liveness always comes from M_j itself, and a stale suspicion can never beat a newer refutation.

**Quiz:** M_j is alive at incarnation 4. A delayed Suspect for M_j at incarnation 3 arrives. What does the receiving member do?
A. Marks M_j suspect
B. Ignores it, because incarnation 3 is older than the current 4
C. Marks M_j dead
D. Raises M_j's incarnation to 5 itself

*Answer:* B. Ignores it, because incarnation 3 is older than the current 4. Suspect only overrides Alive at the same or a lower incarnation. Incarnation 3 is older than the refutation at 4, so the message is stale. Raising someone else's incarnation is never allowed.

## Lesson 11: Lab: false alarms with and without indirect probes and suspicion

Time to measure the two defenses together. The simulation below runs 50 members for 1,000 protocol periods. Every member probes one random member per period, and each message is lost independently with probability `loss`. A probe succeeds if the direct ping and ack both arrive, or if any of `k` four-message relay paths does.

Three configurations: no indirect probes and no suspicion; 3 indirect probes; 3 indirect probes plus a suspicion window of 3 periods. Every member is healthy, so every declared failure is a false alarm.

The model is simplified on purpose. A suspicion is cleared when any later probe of that member succeeds within the window. In memberlist, a ping to a suspect carries the suspicion so the target can refute right away, and Lifeguard's Buddy System (next lesson) makes that a rule, so this is a fair stand-in. Refutation by gossip, dissemination delay and timeouts that scale with $n$ are left out.

```
import random

def probe_ok(rng, loss, k):
    ok = lambda hops: all(rng.random() > loss for _ in range(hops))
    if ok(2):                       # direct ping + ack
        return True
    return any(ok(4) for _ in range(k))  # ping-req, ping, ack, ack

def false_alarms(n, loss, k, s, periods, seed=1):
    rng = random.Random(seed)
    suspect = {}                    # member -> periods left to refute
    alarms = 0
    for _ in range(periods):
        for m in list(suspect):     # suspicion timers tick
            suspect[m] -= 1
            if suspect[m] < 0:
                alarms += 1         # declared dead, but it was healthy
                del suspect[m]
        for prober in range(n):
            t = rng.randrange(n - 1)
            t += t >= prober
            if probe_ok(rng, loss, k):
                suspect.pop(t, None)  # a good probe clears suspicion
            elif s == 0:
                alarms += 1         # basic SWIM: dead on first miss
            else:
                suspect.setdefault(t, s)
    return alarms

for loss in (0.01, 0.05, 0.10):
    row = [false_alarms(50, loss, k, s, 1000)
           for k, s in ((0, 0), (3, 0), (3, 3))]
    print(f"loss {loss:.2f}  no-indirect {row[0]:5}  "
          f"k=3 {row[1]:4}  k=3+suspicion {row[2]}")

# Output:
# loss 0.01  no-indirect  1012  k=3    0  k=3+suspicion 0
# loss 0.05  no-indirect  4878  k=3   42  k=3+suspicion 1
# loss 0.10  no-indirect  9442  k=3  418  k=3+suspicion 15
```
*50 members x 1,000 periods = 50,000 probes per configuration, one fixed random seed.*

**Animation: False alarms in 1,000 periods, 50 healthy members**
1. 1 percent loss: about one direct probe in 50 fails, giving 1,012 false expulsions. Three helpers already bring that to zero in this run.
2. 5 percent loss: 4,878 without help, 42 with three helpers, 1 with suspicion as well.
3. 10 percent loss: 9,442, then 418, then 15. Each defense removes most of what the previous one left.

Read the 5 percent row. Without help, about one probe in ten fails, so nearly 4,900 healthy members are expelled in 1,000 periods. Three indirect probes cut that to 42, close to the 31 that lesson 8's model predicts (0.062 percent of 50,000 probes); this is one fixed random seed, so expect some variation from run to run. A 3-period suspicion window removes almost all of the rest, because a false alarm now needs the first probe and every probe of that member in the next 3 periods to fail.

**Predict:** The price of the suspicion window shows up when a member really crashes. With 1-second periods and a 3-period window, roughly how long until the crash is declared?

*Answer:* About **4.6 seconds** on average: about 1.58 periods until someone probes the dead member and suspects it, then 3 more periods of suspicion, plus the time for the Confirm to spread. Without suspicion it would be about 1.6 seconds plus dissemination. Suspicion trades detection time for accuracy, and the timeout is the knob.

> **warn:** This lab assumes independent loss. The failures that hurt real clusters are correlated: a CPU-starved member misses deadlines on every probe it sends and every ack it owes. No number of relay paths fixes a slow prober, which is the problem Lifeguard tackles next.

**Quiz:** In the lab at 10 percent loss, k = 3 still leaves 418 false alarms. Which change would remove most of them?
A. Remove indirect probes to cut traffic
B. Probe two targets per period
C. Shorten the probe timeout
D. Add a suspicion window so one failed probe cannot expel a member

*Answer:* D. Add a suspicion window so one failed probe cannot expel a member. The remaining false alarms each come from a single unlucky probe. Suspicion requires that failure to persist across several probes before acting, and the lab shows it cutting 418 to 15. Probing more often or timing out sooner would create more single failures, not fewer.

## Lesson 12: Lifeguard: when the detector itself is the slow one

HashiCorp's engineers kept seeing healthy Consul and Nomad members flap between failed and alive, even with suspicion enabled. Dadgar, Phillips and Currey traced it to **slow message processing at the prober**: a member starved of CPU sends pings, cannot process the acks in time, and accuses healthy peers. It also cannot process refutations, so its suspicions expire into false failures.

Their reproduction used 100 single-core VMs on Azure running Consul, with a CPU stress workload on some of them. With plain SWIM even one stressed member produced false positives, and 4 stressed members (4 percent of the cluster) produced hundreds of false positives *at healthy members*.

Lifeguard's idea is **local health**: a member should treat its own missed messages as evidence that it, not its peers, may be the problem. It keeps a **Local Health Multiplier** (LHM), a counter that saturates between 0 and a maximum $S$:

- successful probe: $-1$
- failed probe: $+1$
- having to refute a suspicion about itself: $+1$
- a probe where an expected `nack` did not arrive: $+1$

A `nack` is a new message: a helper that cannot reach the target sends it back (at 80 percent of the probe timeout in the paper's design), so the prober learns its helpers are responsive even when the target is not. The probe interval and timeout are multiplied by $\text{LHM} + 1$, so an unhealthy member probes less often and waits longer before accusing anyone.

**Animation: Local Health Multiplier through a burst of CPU starvation**
1. Healthy: the probe succeeds, LHM stays at 0 and the member probes every second, memberlist's base interval.
2. CPU starvation begins. Two probes in a row get no ack in time: LHM climbs to 2, and the member now probes every 3 seconds instead of accusing peers at full speed.
3. Peers suspected this member because it answered slowly, so it must refute: +1. A helper's nack also failed to arrive: +1. LHM is 4 and the interval 5 seconds.
4. The starvation ends. Each successful probe lowers LHM by 1, so the member returns gradually to its normal rate rather than snapping back.

memberlist's code caps the score at `AwarenessMaxMultiplier - 1`, with a default maximum of 8, so the probe interval backs off to at most 8 seconds. The code scales only the interval, not the 500 ms UDP probe timeout; a comment explains that waiting longer does not get UDP through, and the longer interval instead gives the TCP fallback and the indirect probes more time. The paper describes scaling both.

$$
\text{SuspicionTimeout} = \max\left(\text{Min},\; \text{Max} - (\text{Max} - \text{Min})\,\frac{\log(C+1)}{\log(K+1)}\right)
$$
*C counts independent suspicions about the same member received since this member raised its own; K is how many are needed to reach Min. Logarithmic decay makes the first confirmation count the most.*

**Local Health Aware Suspicion** starts each suspicion timer high, at Max, and shrinks it as other members independently report the same suspect. Independent confirmations are evidence that this member is receiving messages on time; a starved member sees none and so waits longer before declaring anyone dead. memberlist sets Min to the base suspicion timeout from lesson 10 (8 seconds at 100 members) and Max to 6 times that, 48 seconds. The paper uses $K = 3$; memberlist's code uses `SuspicionMult - 2`, which is 2 by default. To make confirmations common, the first K independent suspicions are re-gossiped.

**Animation: Suspicion timeout shrinks as independent suspicions arrive**
1. 100 members with memberlist's K = 2: 48 seconds with no confirmations, 22.8 seconds after one, and the 8-second minimum after two.
2. The paper's K = 3: 48, then 28, then 16.3 seconds, reaching 8 only after the third confirmation.
3. At 1,000 members everything scales with log10 n: from 72 seconds down to 12 with K = 2.

The third piece, the **Buddy System**, changes what gets piggybacked: whenever a member pings a suspect, it always includes the suspicion, so the accused learns of it at the first contact and can refute sooner, instead of waiting for gossip to reach it by chance. memberlist does this in its probe code.

**Animation: Lifeguard's components: false positives as a percentage of plain SWIM**
1. All false positives across the paper's experiments with alpha 5 and beta 6 (128 agents). LHA-Suspicion does most of the work; all three together cut false positives to 1.53 percent of SWIM's 339,002.
2. False positives raised by healthy members about healthy members, the worst kind: 1,326 under SWIM, 25 with full Lifeguard. The Buddy System alone more than halves these.

**Quiz:** A member's LHM has climbed to 5 because it keeps missing acks. What does Lifeguard make it do?
A. Probe less often and wait longer before accusing, because it may be the slow one
B. Probe more often to find the failed peer sooner
C. Declare its current probe targets dead
D. Leave the cluster

*Answer:* A. Probe less often and wait longer before accusing, because it may be the slow one. Missing many acks at once is more likely a local problem than many peers failing together. Scaling the interval by LHM + 1 slows the member's accusations, and its long suspicion timers give refutations time to get through its backlog.

## Lesson 13: Phi accrual: a suspicion level instead of yes or no

Every detector so far outputs a verdict: alive or suspect. Hayashibara and colleagues proposed the **accrual** alternative: a detector outputs a continuous **suspicion level**, $\varphi$ (phi), and each application picks its own threshold. Akka's documentation sums up the benefit: an accrual detector decouples monitoring from interpretation.

The detector records the gaps between arriving heartbeats, fits a distribution to recent gaps, and asks: if the node were alive, how unlikely is it that the next heartbeat is this late?

$$
\varphi(t) = -\log_{10}\bigl(1 - F(t)\bigr)
$$
*t is the time since the last heartbeat and F the cumulative distribution of past gaps. phi = 1 means a 10 percent chance the heartbeat is still coming, phi = 2 means 1 percent, phi = 8 means one in 100 million.*

Akka models gaps with a normal distribution whose mean and standard deviation come from up to 1,000 recent samples. Its cluster defaults: heartbeats every second, threshold 8, a floor of 100 ms on the standard deviation, and an `acceptable-heartbeat-pause` of 3 seconds added to the mean, so a garbage-collection pause or brief network glitch is absorbed before phi starts rising. Each node is monitored by 9 others. A new connection starts from two made-up samples, 750 and 1,250 ms: a 1-second mean with a deliberately wide 250 ms spread.

**Animation: Phi versus silence**
1. Akka's defaults (1 s interval, 3 s acceptable pause) with an assumed 200 ms spread: phi stays near 0 for 4 seconds of silence, then shoots up and crosses 8 at about 5.0 seconds.
2. Jittery heartbeats (500 ms spread) flatten the curve: phi reaches 8 only after about 6.6 seconds. The detector waits longer exactly when the network is noisy.
3. No acceptable pause and tight 100 ms jitter: phi crosses 8 at about 1.5 seconds. Fast, but a single long garbage-collection pause would trip it.
4. The straight line is the exponential model Cassandra uses: phi grows in proportion to silence. It is only about 3.5 at the right edge (8 s) and would reach 8 at about 18.4 seconds for a 1-second mean gap.

**Predict:** Heartbeats arrive every second with a 200 ms standard deviation, and Akka's 3-second acceptable pause applies. A node freezes. With threshold 8, about how long until it is marked unreachable?

*Answer:* About **5.0 seconds** of silence (5,045 ms with Akka's formula). Without the pause allowance it would be about 2.0 seconds. Akka's docs suggest a threshold of 12 for some cloud environments, which pushes the moment later still.

```
import math

def akka_phi(t, mean, sd):           # Akka's logistic approximation
    y = (t - mean) / sd
    e = math.exp(-y * (1.5976 + 0.070566 * y * y))
    return -math.log10(e / (1 + e))

def crossing(mean, sd, threshold=8.0):
    lo, hi = mean, mean + 15 * sd     # binary search for phi = threshold
    for _ in range(60):
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if akka_phi(mid, mean, sd) < threshold else (lo, mid)
    return lo

interval, pause = 1000, 3000          # ms: Akka defaults
for sd in (100, 200, 500):
    t = crossing(interval + pause, sd)
    print(f"sd {sd:3} ms: phi reaches 8 after {t:.0f} ms of silence")

mean = 1000                           # Cassandra: exponential model
print(f"Cassandra-style: phi 8 after {8 * math.log(10) * mean:.0f} ms")

# Output:
# sd 100 ms: phi reaches 8 after 4523 ms of silence
# sd 200 ms: phi reaches 8 after 5045 ms of silence
# sd 500 ms: phi reaches 8 after 6613 ms of silence
# Cassandra-style: phi 8 after 18421 ms
```
*akka_phi copies the logistic approximation of the normal tail in Akka's PhiAccrualFailureDetector source; the exact normal tail gives 4.6 to 6.8 seconds for the same cases.*

Cassandra's detector is a phi accrual variant that models gaps as exponential, for which $1 - F(t) = e^{-t/\bar{x}}$ and so $\varphi = t / (\bar{x} \ln 10)$: phi grows in proportion to the silence. A node is convicted when phi exceeds `phi_convict_threshold`, default 8. If gossip brings a new heartbeat about every second on average, that is about 18.4 seconds. A comment in the source explains that the $1/\ln 10$ factor survives so that thresholds people already tuned keep their meaning. Gaps longer than a cap are left out of the history, so a long partition does not teach the detector that silence is normal.

> **warn:** Phi accrual adapts the timeout to the jitter it has seen, but it does not escape lesson 2's tradeoff: a threshold is still a timeout in disguise. Its strength is that one monitoring layer can serve several consumers, for example a low threshold to stop routing requests and a high one before moving data.

**Quiz:** Heartbeat gaps become more variable (the standard deviation doubles) while the mean stays the same. How does a normal-model phi detector react?
A. Phi rises faster, causing more false alarms
B. Nothing changes, since only the mean matters
C. Phi rises more slowly with silence, so failures are declared later and false alarms stay rare
D. The threshold is lowered automatically

*Answer:* C. Phi rises more slowly with silence, so failures are declared later and false alarms stay rare. A wider distribution makes a late heartbeat less surprising, so phi climbs more slowly: with Akka's defaults, going from 200 to 500 ms moves the crossing of 8 from about 5.0 to 6.6 seconds. The detector buys accuracy with detection time when the network gets noisy.

## Lesson 14: From weakly consistent views to agreed membership

SWIM-style membership is weakly consistent: at any moment, members may disagree about who is in the group. For many uses that is fine; for some it is not. The Rapid paper (Suresh et al., 2018) gives examples. With consistent hashing, an inconsistent view sends clients to servers that do not host their keys. And Cassandra, lacking consistent membership, has operators add nodes one at a time at least two minutes apart, which the paper says made bootstrapping a 100-node cluster take three hours and twenty minutes. Cassandra's accepted enhancement proposal 21, Transactional Cluster Metadata, moves ring membership onto an ordered, consensus-backed log; it is slated for Cassandra 6.0, after the 5.0 series.

Rapid's survey sorts membership services into three designs:

- **Logically centralized**: keep the list in a small consensus-backed store such as ZooKeeper or etcd. Simple and strongly consistent, but every member depends on reaching that store.
- **Gossip-based**: SWIM and its relatives. Resilient and scalable, but weakly consistent and prone to flapping under partial failures.
- **Group membership with agreement**: members agree on every change to the view.

Consul layers the first over the second: Raft gives a strongly consistent view of the membership that memberlist observes, while every agent still runs SWIM. Changing the members of a consensus group itself is a separate problem, covered in the "Raft and Paxos consensus" lesson "Membership changes done safely".

Rapid itself has three parts. Each process is watched by $K$ **observers**, arranged as an expander graph (a sparse graph with strong connectivity), and observers broadcast alerts about their edges to a subject. Every process tallies distinct alerts per subject against two watermarks: at least $H$ alerts is a stable report, between $L$ and $H$ is unstable, below $L$ is noise. A process proposes a **cut** (the set of processes to add or remove) only when some subject is stable and none is unstable. Proposals go to a Fast Paxos style consensus that decides in one step if three quarters of the members propose the same cut, and falls back to classical Paxos otherwise. The experiments used $K = 10$, $H = 9$, $L = 3$.

**Animation: Rapid waits until no subject is in the unstable zone**
1. P has 9 alerts, at least H = 9, so it is stable. Q has 4, between L = 3 and H: unstable. R's single alert is noise. Because Q is unstable, the process waits instead of proposing P alone.
2. More alerts arrive and Q reaches 9. Now P and Q are stable and nothing is unstable, so the process proposes the cut {P, Q}: both leave in a single view change.
3. If three quarters of the members propose the same cut, it is decided without a leader; otherwise the Paxos fallback decides. Every member then moves to the same new view.

Why go to that trouble? In the paper's test, 1 percent of the processes in a cluster dropped 80 percent of packets. Akka Cluster (run with 400 processes because it failed beyond 500) became unstable as conflicting rumors spread, even removing healthy processes. memberlist and ZooKeeper (1,000 processes each) resisted removing the faulty processes but showed instability and inconsistent views for long periods. Rapid also bootstrapped 2,000-node clusters 2 to 5.8 times faster than memberlist and ZooKeeper.

Kubernetes shows the centralized design at scale. Each node's kubelet renews a **Lease** object in the API server every 10 seconds. The node controller checks every 5 seconds and, once a node's heartbeats are older than its grace period, sets the node's Ready condition to Unknown. By default each Pod tolerates that state for 5 minutes (a per-Pod setting, `tolerationSeconds`) before it is evicted, and the controller acts on at most one node every 10 seconds.

Evictions are also judged per availability zone, because one zone may be cut off from the control plane while others are fine. If at least 55 percent of a zone's nodes look unhealthy, the eviction rate drops, or evictions stop entirely in clusters of 50 nodes or fewer. If every node in every zone looks unhealthy, the controller assumes a control-plane connectivity problem and evicts nothing.

**Animation: Kubernetes node health: one store, slow and rate-limited action**
1. Every kubelet renews its node's Lease in the API server every 10 seconds. The API server's store is the single source of truth about who is alive.
2. Kubelet 3's node stops renewing. The node controller, polling every 5 seconds, sees the stale Lease after the grace period and marks the node Unknown.
3. Only after 5 more minutes does eviction begin, rate-limited and checked against the zone's overall health. Detecting is fast; acting is deliberately slow.

**Quiz:** A sharded store needs every server to agree exactly on which servers own which shards after each failure. Which membership design fits best?
A. Plain SWIM, since it converges quickly
B. Phi accrual on each node, each deciding on its own
C. A view agreed by consensus (a coordination store or Rapid-style agreement), possibly fed by a gossip failure detector
D. Gossip heartbeats with a longer fail timeout

*Answer:* C. A view agreed by consensus (a coordination store or Rapid-style agreement), possibly fed by a gossip failure detector. Weakly consistent views let two servers briefly believe they own the same shard, or neither. Agreement on each view change gives one sequence of memberships every server applies in order. Gossip can still do the detecting, as in Consul.

**Quiz:** Why does the Kubernetes node controller slow or stop evictions when a large share of a zone's nodes look unhealthy at the same moment?
A. Evicting many Pods at once is too slow
B. A mass of simultaneous failures is often the control plane losing contact with a zone, not the nodes failing, so mass eviction could make an outage worse
C. Kubernetes cannot reschedule Pods across zones
D. Leases expire more slowly in large zones

*Answer:* B. A mass of simultaneous failures is often the control plane losing contact with a zone, not the nodes failing, so mass eviction could make an outage worse. The docs explain that one zone can be partitioned from the control plane while the others remain connected. The detector cannot tell that from real failure, so the action is throttled when the evidence looks correlated.

## Lesson 15: Failure detection in production: budgets, gray failures and tuning

Put the pieces together for memberlist's LAN defaults in a 1,000-member cluster and ask how long a real crash takes to be known everywhere:

1. **First detection**: probes every second, so about 1.6 seconds on average until someone probes the dead member and the probe fails (lesson 8).
2. **Suspicion**: the timer starts at Max, 72 seconds at this size, and falls to Min, 12 seconds, once 2 independent suspicions arrive, which normally happens as other members probe the same dead node.
3. **Dissemination**: the dead message spreads by gossip every 200 ms to 3 members; a simplified simulation puts the last member at about 1.6 seconds.

So roughly 15 seconds in the common case, and up to about 75 if nobody confirms. A WAN pool uses longer settings: 5-second probes, 3-second timeouts and a suspicion multiplier of 6.

**Animation: Crash to dead everywhere: memberlist LAN defaults, 1,000 members**
1. D crashes at time 0. On average about 1.6 seconds pass before some member's probe of D fails.
2. D is suspected. With two independent confirmations the timer settles at the 12-second minimum; without them it would run 72 seconds.
3. The dead message reaches the last member about 1.6 seconds later: about 15 seconds in all. Simplified: ignores the time for Suspect messages to spread and confirmations to arrive.

Crashes are the easy case. Many incidents involve **partial** failures: a node that answers pings but cannot serve requests, one-way packet loss, a firewall that blocks one port, a link that keeps flipping between working and failing. The gossip-heartbeat paper already noted that if A and B cannot talk but both reach C, neither suspects the other. SWIM's indirect probes deliberately route around such a broken link: that keeps members alive when only one path is bad, but it also means the detector says nothing about that path. The Rapid paper reports one-way reachability problems, firewall misconfigurations, flip-flopping reachability and heavy packet loss as common in the data centers it targets.

Detection is cheap; acting on it is expensive. Good systems separate the two:

- Cassandra stops routing reads to a convicted node at once, but never removes it from the ring without an operator, and stores writes for it as hints (recall "Failures: sloppy quorums, hinted handoff and repair" from the previous course).
- Kubernetes marks a node Unknown quickly but waits 5 minutes before evicting, and rate-limits evictions.
- Anything that hands out an exclusive role must assume the detector can be wrong. That is why the previous course's fencing tokens exist: a leader falsely declared dead may still be running.

Tuning advice drawn from these systems:

- Fix the cause before the knob. Akka's docs suggest raising `acceptable-heartbeat-pause` for unstable environments, but first checking for long garbage-collection pauses, overload and tight CPU quotas.
- Scale timeouts with group size, as memberlist does with $\log n$: refutations and confirmations need longer to travel in bigger groups.
- Watch the detector's own health signals. memberlist exports its local health score as a metric, and Akka logs a warning when heartbeat gaps exceed two thirds of the acceptable pause.
- Test with the faults detectors handle worst: partial partitions, one-way loss and process pauses, as in "Jepsen-style fault testing: nemeses, histories and checkers".

> **key:** A failure detector reports a suspicion about the past, not a fact about the present. Use it to stop sending traffic quickly, make expensive actions slow and rate-limited, and keep anything that needs exclusivity safe even when the detector is wrong.

**Quiz:** Members A and B cannot exchange packets, but both talk to C normally. A probes B with SWIM. What happens?
A. A declares B dead within one period
B. B is suspected and then confirmed dead
C. A's direct ping fails, but C relays an indirect probe, so B stays alive in A's view
D. C is declared dead

*Answer:* C. A's direct ping fails, but C relays an indirect probe, so B stays alive in A's view. The indirect probe through C succeeds, so A's probe of B counts as a success. The membership stays stable, but nothing reports that the A to B path is broken; requests A sends straight to B will still fail.

**Quiz:** A few nodes saturate their CPUs every hour and the cluster flaps. Which change addresses the cause rather than hiding it?
A. Double every timeout cluster-wide
B. Enable local health awareness (Lifeguard) and fix the CPU starvation or quotas on those nodes
C. Shorten the suspicion timeout so flaps resolve faster
D. Turn off indirect probes

*Answer:* B. Enable local health awareness (Lifeguard) and fix the CPU starvation or quotas on those nodes. Flapping under CPU starvation comes from slow members accusing others and failing to refute. Lifeguard makes those members back off and stretches their suspicion windows, and fixing the starvation removes the trigger. A blanket timeout increase slows detection of real crashes everywhere.

## Sources

- [Das, Gupta, Motivala: SWIM (DSN 2002)](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf)
- [Dadgar, Phillips, Currey: Lifeguard: Local Health Awareness for More Accurate Failure Detection](https://arxiv.org/abs/1707.00788)
- [van Renesse, Minsky, Hayden: A Gossip-Style Failure Detection Service (Middleware 1998)](https://www.cs.cornell.edu/home/rvr/papers/GossipFD.pdf)
- [van Renesse et al.: Efficient Reconciliation and Flow Control for Anti-Entropy Protocols (Scuttlebutt)](https://www.cs.cornell.edu/home/rvr/papers/flowgossip.pdf)
- [Demers et al.: Epidemic Algorithms for Replicated Database Maintenance (Xerox PARC CSL-89-1)](http://bitsavers.org/pdf/xerox/parc/techReports/CSL-89-1_Epidemic_Algorithms_for_Replicated_Database_Maintenance.pdf)
- [Chandra, Toueg: Unreliable Failure Detectors for Reliable Distributed Systems (JACM 1996)](https://www.cs.utexas.edu/~lorenzo/corsi/cs380d/papers/p225-chandra.pdf)
- [Suresh et al.: Stable and Consistent Membership at Scale with Rapid (USENIX ATC 2018)](https://www.usenix.org/conference/atc18/presentation/suresh)
- [hashicorp/memberlist: default configuration (config.go)](https://github.com/hashicorp/memberlist/blob/master/config.go)
- [hashicorp/memberlist: probing, suspicion and refutation (state.go)](https://github.com/hashicorp/memberlist/blob/master/state.go)
- [hashicorp/memberlist: Lifeguard suspicion timer (suspicion.go)](https://github.com/hashicorp/memberlist/blob/master/suspicion.go)
- [hashicorp/memberlist: local health awareness (awareness.go)](https://github.com/hashicorp/memberlist/blob/master/awareness.go)
- [Consul docs: Gossip (Serf, LAN and WAN pools, Lifeguard)](https://developer.hashicorp.com/consul/docs/architecture/gossip)
- [Akka docs: Phi Accrual Failure Detector](https://doc.akka.io/libraries/akka-core/current/typed/failure-detector.html)
- [Akka source: PhiAccrualFailureDetector.scala](https://github.com/akka/akka/blob/main/akka-remote/src/main/scala/akka/remote/PhiAccrualFailureDetector.scala)
- [Akka source: cluster reference.conf (failure detector defaults)](https://github.com/akka/akka/blob/main/akka-cluster/src/main/resources/reference.conf)
- [Apache Cassandra docs: Dynamo architecture (gossip, failure detection)](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Apache Cassandra source: FailureDetector.java](https://github.com/apache/cassandra/blob/trunk/src/java/org/apache/cassandra/gms/FailureDetector.java)
- [Apache Cassandra source: Gossiper.java](https://github.com/apache/cassandra/blob/trunk/src/java/org/apache/cassandra/gms/Gossiper.java)
- [Apache Cassandra: cassandra.yaml (phi_convict_threshold)](https://github.com/apache/cassandra/blob/trunk/conf/cassandra.yaml)
- [Kubernetes docs: Nodes (node controller, eviction rate limits)](https://kubernetes.io/docs/concepts/architecture/nodes/)
- [Kubernetes docs: Node Status (heartbeats and Leases)](https://kubernetes.io/docs/reference/node/node-status/)
- [Kubernetes docs: Leases](https://kubernetes.io/docs/concepts/architecture/leases/)
