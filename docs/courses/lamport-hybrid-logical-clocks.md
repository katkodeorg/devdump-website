# Clocks: Lamport, vector and hybrid logical clocks

Why wall clocks misorder events, how NTP and PTP measure time, how Lamport, vector and hybrid logical clocks capture causality, and how snapshots, commit wait and uncertainty restarts use them.

Storage, I/O and distributed · Core · 8 lessons · about 120 minutes · https://devdump.katkode.com/courses/lamport-hybrid-logical-clocks

Why it matters: Logical clocks order events across concurrent processes.

Prerequisites: [Processes, threads and the real cost of a context switch](https://devdump.katkode.com/courses/processes-threads-context-switches.md)

## What you will learn

- Explain why skewed wall clocks lose writes under last write wins and define happened-before precisely
- Compute NTP's offset and delay from four timestamps and explain why path asymmetry limits the error to half the round trip
- Compute Lamport and vector timestamps for a message trace and say which pairs are concurrent
- Apply the HLC send and receive rules to compute (l, c) timestamps and explain why c stays small
- Test a cut for consistency with vector clocks, trace a Chandy-Lamport snapshot, and explain HLC snapshot reads
- Derive Spanner's 2 epsilon commit wait and explain how CockroachDB's uncertainty restarts and observed timestamps bound retries

## Lesson 1: Why wall clocks cannot order events across machines

Every server has a clock, so the obvious way to order events in a distributed system is to stamp each one with the local time and sort. Databases do this to decide which of two writes to the same key is newer, and logs do it to reconstruct what happened during an outage. Keeping whichever write carries the larger timestamp and discarding the other is called **last write wins**.

The trouble is that no two clocks agree. **Clock skew** is the difference between two clocks at the same instant. Clocks also **drift**: a quartz crystal runs slightly fast or slow. Leslie Lamport's 1978 paper, *Time, Clocks, and the Ordering of Events in a Distributed System*, assumes a rate error of at most about $10^{-6}$ for crystal clocks, which on its own adds up to $86.4$ ms per day if nothing corrects it: a day has 86,400 seconds, and 86,400 times one millionth of a second is 0.0864 s.

Machines correct drift with the **Network Time Protocol (NTP)**, whose mechanics lesson 2 takes apart. The HLC paper (the 2014 paper by Kulkarni and colleagues that introduced hybrid logical clocks, the subject of lesson 5) notes NTP usually keeps clocks within tens of milliseconds over the public Internet and about one millisecond under ideal conditions on a local area network (LAN, machines in one building or data center), but asymmetric routes and congestion can cause errors of 100 ms or more.

Corrections themselves cause surprises. Kleppmann's Cambridge notes describe the defaults: an NTP client **slews** (gently speeds up or slows down) the clock for offsets under 125 ms, **steps** it (jumps it, possibly backwards) for larger offsets, and gives up entirely beyond 1000 s. Leap seconds add more jumps. A leap second is an extra second occasionally inserted into Coordinated Universal Time (UTC) so that it stays within 0.9 s of the Earth's actual rotation; many systems handle it by repeating a second, so the clock briefly reads the same time twice.

**Animation: Last write wins with a fast clock loses the newer write**
1. At true time 100 ms the client writes x=1 through node A. A's clock runs 30 ms fast, so A stamps the write 130.
2. A acknowledges. The client now knows x=1 is stored, so anything it does next is causally after this write.
3. At true time 110 ms the client overwrites x through node B, whose clock is correct. B stamps the newer write 110.
4. The replicas exchange versions and keep the larger timestamp. 130 is larger than 110, so both keep x=1: the client's later write silently disappears.

**Predict:** Before the last scene: the client wrote x=1, got an OK, then wrote x=2. The replicas resolve conflicts by keeping the write with the larger timestamp (last write wins). Which value survives?

*Answer:* **x=1 survives**, even though x=2 was written later and the client had already seen x=1 succeed. Node A stamped its write 130 because its clock was 30 ms fast, and node B stamped the newer write 110. Last write wins compares timestamps, not causality, so a skewed clock turns into lost data with no error reported. Kyle Kingsbury's post *The trouble with timestamps* analyzes how this plays out in the distributed databases Cassandra and Riak (in Riak's last-write-wins mode).

To fix this we first need a precise notion of "before" that does not mention clocks. Lamport defined the **happened-before** relation, written $a \to b$, as the smallest relation such that:

1. if $a$ and $b$ are on the same process and $a$ comes first, then $a \to b$;
2. if $a$ sends a message and $b$ receives that message, then $a \to b$;
3. if $a \to b$ and $b \to c$, then $a \to c$ (transitivity).

Two distinct events are **concurrent**, written $a \parallel b$ (two vertical bars, read "a is concurrent with b"), if neither $a \to b$ nor $b \to a$.

**Animation: Happened-before in a three-node run**
1. Each row is one node; events on a row run left to right in local order. Arrows between rows are messages m1 (A to B) and m2 (B to C). This run is used for the rest of the course.
2. a1 happened before c2: follow a1 to a2 (same node), a2 to b1 (message), b1 to b2 (same node), b2 to c2 (message). Information from a1 can reach c2.
3. a3 and b2 are concurrent: no path of arrows leads from one to the other. Neither could have influenced the other, whatever the wall clocks said.
4. c1 and a2 are also concurrent even though c1 sits further left in the picture. Position on a drawing, like a wall-clock reading, says nothing about causality.

> **key:** Happened-before means *information could have flowed* from a to b through process order and messages. It is a partial order: many pairs of events are simply concurrent, and no clock reading can change that.

> **warn:** A smaller wall-clock reading does not mean an event happened before another, and an event that did happen first can carry a larger wall-clock reading, as the last-write-wins example shows. Treat wall time as a hint, never as proof of order.

**Quiz:** In the three-node run, which pair of events is related by happened-before?
A. a3 and c2, because a3 is on A, which started the chain
B. c1 and c2, because they are on the same node and c1 comes first
C. a3 and b2, because both happen late in the run
D. c1 and a2, because c1 is drawn to the left of a2

*Answer:* B. c1 and c2, because they are on the same node and c1 comes first. c1 and c2 are on the same process with c1 first, so rule 1 gives c1 happened before c2. There is no message path from a3 to anything, so a3 is concurrent with b2 and c2. c1 and a2 are concurrent too: being drawn further left is not causality.

**Quiz:** A team proposes fixing the lost write by running NTP more often so clocks stay within 1 ms. What is the remaining problem?
A. None: with 1 ms skew last write wins is always correct
B. NTP cannot run more often than once per hour
C. Two causally ordered writes less than the skew apart can still get reversed timestamps, and NTP can still step a clock
D. Last write wins only fails when clocks run slow, never fast

*Answer:* C. Two causally ordered writes less than the skew apart can still get reversed timestamps, and NTP can still step a clock. Tighter sync shrinks the window but does not close it. Any two causally related writes closer together than the current skew can be misordered, and NTP gives no hard guarantee: the paper cites occasional errors of 100 ms or more, and stepping can move a clock backwards.

## Lesson 2: Physical clocks: reading time, NTP offset and delay, error bounds

Lesson 1 treated clock readings as numbers that disagree. This lesson looks at where those numbers come from, because the bounds later lessons lean on (HLC's $\epsilon$ in lesson 5, CockroachDB's maximum clock offset in lessons 7 and 8) are exactly the answer to "how wrong can this reading be?"

Start on one machine. A program wants to give up on a request after 1 second. It can read two different clocks, and picking the wrong one is a classic bug.

Linux exposes both through `clock_gettime`. Per its manual page:

- `CLOCK_REALTIME` is the **time-of-day clock** (wall clock): seconds since 1970-01-01 00:00:00 UTC, ignoring leap seconds. It is settable, so it is affected by discontinuous jumps (an administrator setting the time, or NTP stepping it) as well as by NTP's frequency adjustments.
- `CLOCK_MONOTONIC` counts from an unspecified point in the past (on Linux, boot). It cannot be set and is not affected by jumps, and consecutive reads never go backwards, though NTP may still adjust its rate. It does not count time while the system is suspended; `CLOCK_BOOTTIME` is the variant that does.

Kleppmann's notes give the rule: use the monotonic clock for elapsed time on one node; only time-of-day readings can be compared across machines, and only as well as the machines are synchronized. In Java the time-of-day clock is `System.currentTimeMillis()` and the monotonic one is `System.nanoTime()`.

```
class Clocks:  # simulated in integer ms: no real clock is touched
    def __init__(self):
        self.real, self.mono, self.elapsed = 1_700_000_000_000, 5_000_000, 0
    def tick(self, ms):
        self.real += ms; self.mono += ms; self.elapsed += ms
    def ntp_step(self, ms):
        self.real += ms          # only the time-of-day clock jumps

def wait_for_timeout(read, step_ms):
    c = Clocks()
    deadline = read(c) + 1000    # time out after 1 s
    while read(c) < deadline:
        c.tick(100)
        if c.elapsed == 500:
            c.ntp_step(step_ms)  # NTP steps the clock mid-wait
    return c.elapsed

for step in (-2000, +2000):
    wall = wait_for_timeout(lambda c: c.real, step)
    mono = wait_for_timeout(lambda c: c.mono, step)
    print(f"step {step:+d} ms: wall clock fired after {wall} ms, "
          f"monotonic after {mono} ms")
```
*A simulation in integer milliseconds (no real clock is changed): NTP steps the time-of-day clock 0.5 s into a 1 s wait. Real output: step -2000 ms: wall clock fired after 3000 ms, monotonic after 1000 ms. step +2000 ms: wall clock fired after 500 ms, monotonic after 1000 ms.*

> **warn:** A time-of-day reading can jump backwards or forwards at any moment, so a timeout, lease or rate limit measured with it can fire early, late or never. A monotonic reading means nothing on another machine. Use each clock only for its own job.

To keep the time-of-day clock near UTC, a machine asks time servers. RFC 5905 (NTP version 4) arranges them in a hierarchy: **primary servers**, synchronized by wire or radio to a reference clock such as GPS, are **stratum 1**, and each level below adds one to the stratum. Errors grow roughly in proportion to stratum and round-trip delay.

One client/server exchange produces four timestamps, each read from the clock of the machine where it is taken:

1. $T_1$: the client sends the request (client clock);
2. $T_2$: the server receives it (server clock);
3. $T_3$: the server sends the reply (server clock);
4. $T_4$: the client receives the reply (client clock).

The reply carries $T_1$, $T_2$ and $T_3$, so the client ends up holding all four.

**Predict:** The client's clock is 40 ms behind the server's. The request takes 10 ms to reach the server and the reply takes 30 ms to come back. NTP is not told which direction was slower. Will it compute an offset of 40 ms?

*Answer:* **No: it computes 30 ms.** NTP's formula (below) effectively assumes the two directions took equally long. Here the return path was 20 ms slower, and the estimate is off by half of that, 10 ms. The four stamps alone cannot reveal the asymmetry, which is why lesson 1 named asymmetric routes as a source of large NTP errors.

**Animation: One NTP exchange: four timestamps (client 40 ms behind)**
1. Simplified numbers, computed by script. At true time 1000 ms the client sends a request and stamps it T1 = 960 from its own clock, which runs 40 ms behind.
2. The request takes 10 ms. The server stamps its arrival T2 = 1010 on its own, exact clock.
3. 2 ms later the server replies. The reply carries T1, T2 and the server's transmit stamp T3 = 1012.
4. The reply takes 30 ms and lands at true time 1042, which the client's clock reads as T4 = 1002. The client now holds all four stamps.
5. Offset = ((1010 - 960) + (1012 - 1002)) / 2 = 30 ms; delay = (1002 - 960) - (1012 - 1010) = 40 ms. The true offset is 40: the 10 ms error is half the 20 ms asymmetry.

$$
\theta = \tfrac{1}{2}\big[(T_2 - T_1) + (T_3 - T_4)\big] \qquad \delta = (T_4 - T_1) - (T_3 - T_2)
$$
*RFC 5905's offset theta (how far the server's clock is ahead of the client's) and round-trip delay delta. Subtracting T3 minus T2 removes the server's own processing time from the delay.*

Why the error is half the asymmetry: call the true offset $\theta^*$ and the one-way delays $d_{up}$ and $d_{down}$. The server stamps the arrival on its own clock, so $T_2 - T_1 = \theta^* + d_{up}$. The reply leaves at server time $T_3$ and lands at client time $T_4$, so $T_3 - T_4 = \theta^* - d_{down}$. Averaging the two gives the first formula below, and the delay is $\delta = d_{up} + d_{down}$.

Neither one-way delay can be negative, so the error can never exceed $\delta / 2$: the true offset lies somewhere in $[\theta - \delta/2,\ \theta + \delta/2]$. In the example that interval is [10, 50] ms, and it does contain 40. (The separate *Real-time multiplayer networking* course uses the special case $T_2 = T_3$ for game clocks.)

$$
\theta = \theta^* + \frac{d_{up} - d_{down}}{2}, \qquad |\theta - \theta^*| \le \frac{\delta}{2}
$$
*Symmetric paths give the exact offset. A lopsided path biases the estimate by half the difference, and the round trip caps how large that bias can be.*

**Animation: NTP offset error versus where the delay sits**
1. With a 40 ms round trip the error runs from -20 ms (all delay on the way back) to +20 ms (all on the way out). The example's 10 ms out gives -10. Outbound delays beyond the round trip are impossible, so the line flattens there.
2. A congested 200 ms round trip allows errors up to plus or minus 100 ms. This is why NTP prefers the samples with the lowest delay.
3. A 10 ms round trip caps the error at 5 ms, whatever the asymmetry. Short, quiet paths give tight bounds.

One sample is noisy, so an NTP client runs a pipeline (RFC 5905, sections 10 and 11):

- The **clock filter** keeps the last 8 samples from each server, sorts them by delay and takes the offset of the lowest-delay one, the sample with the tightest error bound.
- Each server's offset gets a **correctness interval** of plus or minus its **root synchronization distance**, the RFC's "maximum error due all causes": half the round-trip delay to the primary server plus the dispersion (estimated error) accumulated on the way. The **selection** algorithm keeps servers whose intervals overlap and casts off **falsetickers**, servers that are demonstrably wrong.
- The **clock discipline** steers the local clock: offsets under the 125 ms step threshold are slewed, larger ones stepped, and offsets over the 1000 s panic threshold make the daemon exit, the defaults lesson 1 quoted.

Between samples NTP assumes the local clock may drift by up to 15 ppm (parts per million), so its dispersion grows by about 1.3 s per day if nothing refreshes it.

Leap seconds (lesson 1) are the other source of jumps. Since 2008 Google has **smeared** them instead of stepping: the extra second is spread over the hours around the leap. Its recommended standard is a 24-hour linear smear from noon to noon UTC, which slows clocks by about 11.6 ppm, within ordinary quartz error and well under NTP's 500 ppm maximum slew rate. Smeared time is up to just under 0.5 s away from UTC during the smear. Amazon uses the same smear in AWS's Amazon Time Sync Service, and AWS advises against mixing smeared and unsmeared sources in one client: its PTP hardware clock applies leap seconds the standard way. AWS's docs also note that leap seconds are to be abandoned by or before 2035.

Software timestamps are NTP's weak point: a packet is stamped whenever the kernel or daemon gets to it, after queues and scheduling. **PTP**, the Precision Time Protocol of IEEE 1588, is built around having the network card stamp packets in hardware (chrony, the modern NTP daemon Meta chose over the older ntpd, can use such stamps for NTP too, as the bars below show). Linux exposes each **PTP hardware clock (PHC)** as a character device whose file descriptor can be used as a clock id for `clock_gettime`, `clock_settime` and `clock_adjtime` (kernel PTP docs); AWS's instructions point chrony at `/dev/ptp_ena`, a stable link to that device.

Better hardware also needs a better network path. Meta's PTP rollout relies on **transparent clocks**: every switch adds the time a packet spent inside it to a correction field in the packet, so queueing inside switches no longer looks like path delay. With one transparent clock disabled on the path, Meta saw the offset swing from about plus or minus 100 ns to -400 microseconds.

**Animation: Measured clock accuracy by method (published numbers)**
1. Meta's 2020 lab test measured offsets against an atomic reference: ntpd ranged from -10 ms to 3 ms (bar clipped at 1000 microseconds; its worst case was 10,000), chrony stayed within 200 microseconds.
2. With hardware timestamps chrony stayed mostly within 100 microseconds. On EC2, AWS reports clock error bounds typically under 100 microseconds over NTP and under 40 microseconds through the PTP hardware clock.

Lesson 1's skew figures were rough estimates. A **clock error bound** turns it into data a program can read. AWS's open-source **ClockBound** daemon keeps the system clock synchronized from NTP sources or a PHC and returns an interval `(earliest, latest)` within which true time exists, plus a status such as synchronized or free running. For an NTP source its bound adds the local offset still to be corrected, the **root dispersion** (drift accumulated at each server on the path) and half the **root delay** (network delay summed along the path to the reference clock): NTP's root synchronization distance plus the residual offset. Meta's PTP design uses the same idea under the name window of uncertainty. Lesson 8 shows Spanner's TrueTime, the original interval clock, and what a database does with one.

$$
\text{CEB} = |\text{offset}| + \text{root dispersion} + \frac{\text{root delay}}{2}, \qquad t_{true} \in [\,t - \text{CEB},\ t + \text{CEB}\,]
$$
*ClockBound's clock error bound for an NTP source. Illustrative values: offset 20 microseconds, root dispersion 35, root delay 90 give 20 + 35 + 45 = 100 microseconds, so true time is within 0.1 ms of the reading t.*

> **key:** A clock reading is an estimate with an error bar. NTP can bound its error only by half the round trip, because path asymmetry is invisible to it. Hardware timestamps, PTP and transparent clocks shrink the bar, and clock-bound APIs hand the bar to the application.

**Quiz:** An NTP exchange gives T1 = 500, T2 = 620, T3 = 621 and T4 = 541 (all in ms). What are the offset and the round-trip delay?
A. Offset 100 ms, delay 40 ms
B. Offset 120 ms, delay 41 ms
C. Offset 80 ms, delay 40 ms
D. Offset 100 ms, delay 41 ms

*Answer:* A. Offset 100 ms, delay 40 ms. theta = ((620 - 500) + (621 - 541)) / 2 = (120 + 80) / 2 = 100 ms. delta = (541 - 500) - (621 - 620) = 41 - 1 = 40 ms. The true offset lies in [80, 120] ms; 120 or 80 would be right only if all the delay sat on one leg. Forgetting to subtract the server's 1 ms gives 41.

**Quiz:** A lease holder runs `if wall_now() - lease_start > 10: stop_writing()`, where `wall_now()` reads the time-of-day clock. NTP steps the clock back by 5 s during the lease. What happens?
A. Nothing: NTP only ever slews, never steps
B. The lease ends 5 s early
C. The process crashes on a negative difference
D. The holder keeps writing for about 15 s, 5 s past its lease, because the computed elapsed time is 5 s too small

*Answer:* D. The holder keeps writing for about 15 s, 5 s past its lease, because the computed elapsed time is 5 s too small. Stepping back makes now minus start 5 s smaller than the real elapsed time, so the check fires 5 s late, while another node may already hold the lease. NTP steps any offset above its 125 ms threshold. Durations belong on the monotonic clock.

**Quiz:** A client syncs over an 80 ms round trip and sees offsets wander by tens of ms. Which change best tightens the worst-case error of its offset estimate?
A. Poll the same server more often over the same path
B. Average all 8 samples in the clock filter instead of taking the lowest-delay one
C. Sync to a server on the same LAN with a 1 ms round trip
D. Lower the step threshold so the clock is stepped more often

*Answer:* C. Sync to a server on the same LAN with a 1 ms round trip. The error is bounded by half the round trip, so a 1 ms path caps it at 0.5 ms whatever the asymmetry. More polls over the same path keep the same 40 ms bound; averaging lets high-delay samples pull the estimate away, which is why the filter picks the lowest-delay sample; stepping more often only adds jumps.

## Lesson 3: Lamport clocks: a counter that respects happened-before

Lamport's idea is to stop measuring time and count instead. Each process $P_i$ keeps an integer register $C_i$, and every event gets the value of that register as its timestamp. The goal is the **Clock Condition**: if $a \to b$ then $C(a) < C(b)$.

$$
a \to b \;\Rightarrow\; C(a) < C(b)
$$
*The Clock Condition. Lamport notes the converse cannot be required: it would force every pair of concurrent events to share a timestamp.*

Two implementation rules (IR) from the paper guarantee it:

- **IR1.** Each process increments $C_i$ between any two successive events.
- **IR2.** A message $m$ sent at event $a$ carries timestamp $T_m = C_i(a)$. On receipt, the process sets $C_j$ greater than or equal to its present value and greater than $T_m$.

The common way to write IR2 in code, used in Kleppmann's notes, is `t = max(t, t_msg) + 1`.

```
class LamportClock:
    def __init__(self):
        self.t = 0

    def local_or_send(self):
        self.t += 1          # IR1
        return self.t        # attach to outgoing message on send

    def receive(self, t_msg):
        self.t = max(self.t, t_msg) + 1   # IR2
        return self.t
```
*A complete Lamport clock. One integer per process, one integer per message.*

**Animation: Lamport timestamps for the three-node run**
1. All three counters start at 0. Each row holds the timestamps of that node's events in local order; a dash marks an unused slot.
2. a1 is a local event on A: increment, so L(a1) = 1.
3. c1 is a local event on C: C's counter also goes from 0 to 1. Two unrelated events now share timestamp 1.
4. a2 sends m1: A increments to 2 and attaches 2 to the message.
5. b1 receives m1 carrying 2. B sets its counter to max(0, 2) + 1 = 3, so the receive is later than the send.
6. a3 is local on A: 2 + 1 = 3. It ties with b1, although the two events are concurrent.
7. b2 sends m2: B increments 3 to 4 and attaches 4.
8. c2 receives m2 carrying 4. C sets max(1, 4) + 1 = 5. Every happened-before edge in the run now goes from a smaller to a larger number.

**Predict:** In the run above, L(a3) = 3 and L(b2) = 4. Does that mean a3 happened before b2?

*Answer:* **No.** The diagram from lesson 1 showed a3 and b2 are concurrent: no message leaves A after a2. The Clock Condition only works one way. If $a \to b$ then $L(a) < L(b)$, so a smaller timestamp tells you $b \not\to a$, but it cannot tell you whether $a \to b$ or $a \parallel b$.

Lamport timestamps can tie (b1 and a3 both have 3). To get a **total order**, break ties with any fixed order on process ids. Lamport writes this order with a double arrow, $a \Rightarrow b$, read here as "a is ordered before b", not as "implies". He defines it so that a is ordered before b if $C(a) < C(b)$, or the timestamps are equal and $a$'s process comes first. This total order extends happened-before, which is exactly what replicas need to agree on one sequence of operations. Lamport used it to build a distributed mutual exclusion algorithm that grants the resource to requests in this total order.

$$
a \Rightarrow b \iff C(a) < C(b) \;\lor\; \big(C(a) = C(b) \land P(a) < P(b)\big)
$$
*Read the double arrow as "is ordered before" and the two-headed arrow as "exactly when": a is ordered before b when a's timestamp is smaller, or the timestamps tie and a's process comes first. With A before B in the process order, (3, A) for a3 sorts before (3, B) for b1.*

Here is the total order doing real work. Lamport's **mutual exclusion** algorithm lets processes share one resource with no coordinator, granting it in total order. Each process keeps a private request queue sorted by (timestamp, process id). The paper assumes messages between any two processes arrive in the order sent (**FIFO channels**) and are never lost. Five rules:

1. To request, send a timestamped request to everyone and put it in your own queue.
2. On a request, queue it and send back a timestamped acknowledgment.
3. To release, remove your request and send a timestamped release to everyone.
4. On a release, remove that process's request from your queue.
5. Enter when your request is first in your queue *and* you have received a message from every other process stamped later than your request.

**Animation: Lamport mutual exclusion: two requests with the same timestamp**
1. Simplified start: the resource is free (the paper starts with it granted to one process; here a receive and its reply share one clock tick). A and B request at once; both counters go from 0 to 1, so the requests are (1,A) and (1,B).
2. C receives A's request: max(0, 1) + 1 = 2, and acks with 2. Then B's request: clock 3, ack 3. C's queue holds (1,A), (1,B), sorted by timestamp and then process id.
3. A and B each receive the other's request: max(1, 1) + 1 = 2, and each acks with 2. All three queues now hold the same two requests in the same order.
4. A gets the acks from C and B (clock 3, then 4). Its request (1,A) is first in its queue and both others have sent something stamped later than 1, so A enters.
5. B has heard from everyone too (clock 4, then 5), but (1,A) sorts before (1,B): the timestamps tie and A comes first in process order. B waits. The tie-break is what makes every process agree.
6. A finishes and releases with stamp 5. B and C remove (1,A) (both clocks become 6). B's own request is now first, so B enters. Every number here comes from a simulation of the five rules.

Why the assumptions matter. When A enters, rule 5 plus FIFO channels mean A has already seen every request ordered before its own: any such request from B was sent before B's later-stamped message and therefore arrived first. The algorithm also needs every process to keep answering. If C crashes, nobody ever hears from C again and nobody can enter.

Lamport notes the approach generalizes: describe the synchronization as a **state machine** of commands, and have every process apply the commands in the same total order. That is the idea behind state machine replication, which the separate *Raft and Paxos consensus* course builds with consensus instead of timestamps from every process.

> **warn:** Lamport clocks do not detect concurrency. From $L(a) < L(b)$ you may conclude only that b did not happen before a. Any code that treats a larger Lamport timestamp as "definitely caused by" is wrong.

Lamport also pointed out an **anomaly**. A user issues request A on one computer, then phones a friend who issues request B on another. The phone call is outside the system, so B can get a smaller timestamp than A and be ordered first. Lamport gives two fixes: the user can pass request A's timestamp to the friend so B is stamped later, or the system can use physical clocks synchronized well enough to satisfy the paper's **Strong Clock Condition**: the Clock Condition extended to causality that runs outside the system, like the phone call, so that whenever a happened before b, counting such outside links too, $C(a) < C(b)$. The second motivated the physical-clock half of the paper and, decades later, hybrid clocks.

What does "synchronized well enough" mean? Lamport states two conditions on each physical clock $C_i(t)$ at real time $t$:

- **PC1** (bounded drift): $|dC_i(t)/dt - 1| < \kappa$ for every clock, with $\kappa \ll 1$; for crystal clocks $\kappa \le 10^{-6}$.
- **PC2** (bounded skew): $|C_i(t) - C_j(t)| < \epsilon$ for every pair of clocks.

Let $\mu$ be less than the shortest time any message (including one outside the system, like the phone call) takes between processes; at best it is the distance divided by the speed of light. To rule out the anomaly, every clock must read later than any other clock's earlier reading once $\mu$ has passed, and the paper shows PC1 and PC2 guarantee this when the inequality below holds. Its synchronization rule only ever sets a receiver's clock *forward*, to at least the message timestamp plus the minimum delay, since setting a clock back could break the Clock Condition.

$$
\frac{\epsilon}{1 - \kappa} \le \mu
$$
*Lamport's condition for avoiding anomalous behavior: the skew, inflated slightly by drift, must be no larger than the fastest possible causal link. Clocks 1 ms apart cannot reliably order two events linked by a message faster than 1 ms.*

**Quiz:** A node's Lamport counter is 7. It receives a message stamped 4. What timestamp does the receive event get (using t = max(t, t_msg) + 1)?
A. 5
B. 7
C. 8
D. 12

*Answer:* C. 8. max(7, 4) + 1 = 8. The receive must be later than both the node's previous event (7) and the send (4). Answer 5 would put the receive before the node's own earlier event, breaking IR1. Answer 12 adds instead of taking the max.

**Quiz:** Two events have Lamport timestamps L(x) = 5 and L(y) = 9. Which conclusion is valid?
A. x happened before y
B. y did not happen before x
C. x and y are concurrent
D. x happened about 4 ms before y

*Answer:* B. y did not happen before x. If y happened before x, the Clock Condition would force L(y) < L(x), which is false. That is all you can conclude: x may have happened before y, or they may be concurrent. Lamport timestamps have no unit of time.

**Quiz:** In Lamport's mutual exclusion, A's request is (4,A) and B's is (4,B), and each has received later-stamped messages from every other process. Who enters first?
A. A, because equal timestamps are ordered by process id and A comes first
B. B, because it received its acknowledgments later
C. Both, because the requests are concurrent
D. Neither, until one retries with a new timestamp

*Answer:* A. A, because equal timestamps are ordered by process id and A comes first. Every queue sorts by (timestamp, process id), so (4,A) is first everywhere and A enters; B waits for A's release. Concurrent requests still need one agreed order, which is exactly what the tie-break supplies. When acknowledgments arrived does not enter the order.

## Lesson 4: Vector clocks: detecting concurrency exactly

Lamport clocks lose information because one integer cannot say *which* processes contributed to it. **Vector clocks**, proposed independently by Fidge (1988) and Mattern (1989), keep one counter per process. For $n$ nodes, a vector timestamp is $\langle t_1, \ldots, t_n \rangle$, where $t_i$ is the number of events at node $i$ that this event depends on.

The rules mirror Lamport's:

- On any event at node $i$, increment your own entry $T[i]$.
- Attach the whole vector to each message.
- On receive, take the element-wise maximum of your vector and the message's vector, then increment $T[i]$.

```
class VectorClock:
    def __init__(self, i, n):
        self.i, self.T = i, [0] * n

    def local_or_send(self):
        self.T[self.i] += 1
        return list(self.T)        # copy travels with the message

    def receive(self, T_msg):
        self.T = [max(a, b) for a, b in zip(self.T, T_msg)]
        self.T[self.i] += 1
        return list(self.T)
```
*Vector clock for node i of n.*

**Animation: Vector timestamps for the same run**
1. Each node starts with the vector [0,0,0], one entry per node in the order A, B, C.
2. a1 on A: increment A's own entry. [1,0,0] means one event from A is known.
3. c1 on C: increment C's entry to get [0,0,1].
4. a2 sends m1: [2,0,0] travels with the message.
5. b1 receives [2,0,0]: take the element-wise max with [0,0,0], then increment B's entry: [2,1,0]. B now knows A's first two events.
6. a3 on A: [3,0,0]. Compare with B's entries later: A's entry is larger here, B's entry is larger there.
7. b2 sends m2 with [2,2,0].
8. c2 merges [2,2,0] into [0,0,1] to get [2,2,1], then increments its own entry: [2,2,2]. The vector lists exactly how many events of each node c2 depends on.

Compare vectors entry by entry. $T \le T'$ if every entry of $T$ is at most the matching entry of $T'$. $T < T'$ if $T \le T'$ and they differ. If neither $T \le T'$ nor $T' \le T$, the vectors are **incomparable**. Kleppmann's notes state the payoff:

$$
V(a) < V(b) \iff a \to b \qquad V(a) \parallel V(b) \iff a \parallel b
$$
*In words: the vector of a is below the vector of b exactly when a happened before b, and the two vectors are incomparable exactly when a and b are concurrent. Unlike Lamport clocks, both directions hold. The vector order is exactly the happened-before order.*

Why both directions hold. If $a \to b$, a path of process steps and messages leads from a to b. Along it, entries never decrease (increments and element-wise maxima only grow them), and b's own step adds an increment that a cannot contain, so $V(a) < V(b)$. Conversely, suppose a is the $k$-th event at node $i$, so $V(a)[i] = k$. Only node $i$ increments entry $i$, so for $V(b)[i] \ge k$ the value $k$ must have reached b, either along node $i$'s own events or through a chain of messages that left node $i$ at or after a. Either way that is a happened-before path from a to b. Mattern turns this into a shortcut: for a at node $i$ and any other event b, $a \to b$ exactly when $V(a)[i] \le V(b)[i]$.

**Animation: Happened-before computed from vector timestamps**
1. Cell (row, column) is 1 if the row event happened before the column event, -1 if the column event happened before the row event, 0 if they are concurrent (or the same event). Every value comes from comparing vectors.
2. a3 [3,0,0] vs b2 [2,2,0]: A's entry is larger in a3, B's entry is larger in b2. Neither vector is below the other, so the cell is 0: concurrent. Lamport gave 3 < 4 and could not tell.
3. a1 [1,0,0] is below c2 [2,2,2] in every entry, so a1 happened before c2. Row a1 is mostly 1: almost everything later depends on it, except a1 vs c1.
4. Row a3 is all 0 except against a1 and a2. a3 sent no messages, so nothing after it on other nodes could have seen it.

> **key:** Lamport clocks give one-way causality in one integer. Vector clocks give exact causality and detect concurrency, at the cost of one integer per node in every timestamp and every message.

That cost is why vector clocks appear where the set of writers is small, such as Dynamo-style *version vectors* kept per data item, and not as a cluster-wide timestamp. The HLC paper cites Dynamo, Amazon's replicated key-value store described in a 2007 paper, as using them. A version vector is a vector clock attached to each stored value instead of each event: one counter per replica that has updated the value, so comparing two versions tells the store whether one replaces the other or they conflict. It stays small because only a few replicas write any one item. The HLC paper calls space proportional to the number of nodes prohibitive for large systems. Neither Lamport nor vector clocks relate to physical time, so you also cannot ask either one for "the state as of 10:00"; lesson 6 shows how hybrid clocks answer that.

Vector clocks also assume a fixed, known set of $n$ processes. When nodes join, every vector must grow, and an entry for a node that left can only be dropped once no live timestamp still needs it for comparisons. Version vectors keep this manageable by tracking, per data item, only the replicas that wrote it. They bring their own problems (sibling explosion, and the dotted version vectors that fix it), which the separate *Replication and quorums* course covers in depth.

**Quiz:** Event x has vector [3,0,0] and event y has [2,2,0]. What is their relation?
A. x happened before y, because 3 is larger than 2
B. y happened before x, because its sum is larger
C. They are concurrent
D. They are the same event

*Answer:* C. They are concurrent. x is larger in A's entry and y is larger in B's entry, so neither vector is less than or equal to the other. Incomparable vectors mean concurrent events. Sums and single entries are not meaningful comparisons.

**Quiz:** A service has 2,000 stateless frontends that all write to a shared database, and wants timestamps for snapshot reads. Why is a vector clock a poor fit?
A. Every timestamp and message would carry about 2,000 counters, and vectors still cannot express a physical time like 10:00
B. Vector clocks cannot be compared at all once there are more than 64 nodes
C. Vector clocks require synchronized physical clocks
D. Vector clocks only work with exactly three nodes

*Answer:* A. Every timestamp and message would carry about 2,000 counters, and vectors still cannot express a physical time like 10:00. Vector size grows with the number of participants, so each row version and each RPC would carry thousands of integers. Vector clocks also have no relation to wall time, so a snapshot "as of 10:00" is not expressible. This gap is what hybrid logical clocks target.

## Lesson 5: Hybrid logical clocks: Lamport order that stays near real time

Kulkarni, Demirbas and colleagues proposed **hybrid logical clocks (HLC)** in 2014 to get the best of both worlds. Their problem statement asks for a timestamp $l.e$ for every event $e$ such that:

1. $e \to f$ implies $l.e < l.f$ (Lamport's one-way causality);
2. it needs $O(1)$ integers, a fixed number no matter how many nodes there are, unlike a vector;
3. it fits in bounded space;
4. it stays close to the physical clock: $|l.e - pt.e|$ is bounded, where $pt$ is the node's NTP-synchronized time.

The **naive algorithm** in the paper just mixes in the physical clock: on a send or local event $l := \max(l+1, pt)$, on receive $l := \max(l+1, l.m+1, pt)$. It satisfies requirements 1 and 2, but the paper shows $l - pt$ can grow without bound. The single number tries to be both "largest physical time seen" and "event counter", so whenever events arrive faster than the clock ticks, the +1s pile up and there is no safe moment to pull $l$ back down.

**Animation: Naive hybrid clock drifts away from physical time**
1. Simplified model: clocks perfectly synced, a message relayed through E events every millisecond with zero delay. With E = 1 the naive clock keeps up: each +1 is matched by the physical clock's tick.
2. With E = 3 every millisecond adds 3 to l but only 1 to pt, so l minus pt grows by 2 per ms: 20 ms after 10 ms (computed by simulation). It keeps growing as long as events outpace the clock, because l cannot be reset without breaking causality.
3. HLC keeps l equal to the largest physical time seen (0 drift here). The extra events go into c, which climbs to E minus 1 within a millisecond and resets to 0 when pt advances.

The fix is one level of indirection. HLC splits the timestamp into two parts:

- $l$: the largest physical time this node has heard of, from its own clock or from any message;
- $c$: a small counter that orders events that share the same $l$.

Timestamps compare **lexicographically**: $(l, c) < (l', c')$ if $l < l'$, or $l = l'$ and $c < c'$. Here is the algorithm from Figure 5 of the paper.

```
def send_or_local(pt):
    global l, c
    l_old = l
    l = max(l_old, pt)
    c = c + 1 if l == l_old else 0
    return (l, c)

def receive(lm, cm, pt):
    global l, c
    l_old = l
    l = max(l_old, lm, pt)
    if l == l_old == lm:
        c = max(c, cm) + 1
    elif l == l_old:
        c = c + 1
    elif l == lm:
        c = cm + 1
    else:
        c = 0
    return (l, c)
```
*HLC for one node (Kulkarni et al., Figure 5). pt is the node's physical clock reading; (lm, cm) is the timestamp carried by the message.*

**Animation: Node B receives m1 = (10, 0) while its clock reads 7**
1. B's state is (6, 0) from a local event at pt = 6. Message m1 arrives from A stamped (10, 0); B's physical clock reads 7 because A runs 3 ms ahead.
2. Remember the old l so we can tell where the new value came from.
3. l becomes the largest of B's own l, the message's l and B's physical clock: max(6, 10, 7) = 10. B adopts A's larger time instead of its own wall clock.
4. l came from the message only (10 equals lm, not l_old), so c = cm + 1 = 1. The receive is now (10, 1), strictly after the send's (10, 0).
5. Result (10, 1). A wall-clock stamp would have said 7, earlier than the send at 10. HLC keeps l within the clock skew of pt: 10 minus 7 = 3 ms.

**Animation: HLC timestamps (l, c) across three nodes**
1. Lesson 1's messages (m1 A to B, m2 B to C) with physical clocks and some extra local events. B has a local event at pt 6, (6,0); C's c1 at pt 8 gets (8,0). With nobody ahead of them, l simply equals the physical clock and c is 0.
2. A, whose clock is 3 ms ahead, sends m1 at pt 10 stamped (10,0). B receives it when its own clock reads 7 and stamps (10,1).
3. B's next events at pt 8 and 9 still see l = 10 ahead of pt, so l stays and c counts: (10,2), then (10,3) for the send of m2.
4. C receives m2 at pt 9. Its own l is 8, the message has l = 10, so C adopts 10 and sets c = 3 + 1: (10,4).
5. B's physical clock passes 10. At pt 11 the max is the physical clock, so l = 11 and c resets: (11,0). C does the same at pt 12: (12,0). Ties never pile up for long.

The paper proves the properties that make this useful:

- **Theorem 1:** $e \to f \Rightarrow (l.e, c.e) < (l.f, c.f)$, so HLC can replace a Lamport clock.
- **Theorem 2:** $l.f \ge pt.f$ for every event.
- **Corollary 1:** $|l.f - pt.f| \le \epsilon$, where $\epsilon$ is the clock synchronization bound. In the trace, the largest gap is 3 ms, exactly A's lead.
- **Corollary 3:** $c.f \le N(\epsilon + 1)$ for $N$ nodes, assuming the physical clock advances at least one unit between events on a node.
- **Corollary 4:** if every message takes long enough for every node's clock to advance by at least $d$, then $c \le \epsilon / d + 1$.

$$
l.f > pt.f \;\Rightarrow\; \exists g:\; g \to f \,\land\, pt.g = l.f
$$
*Theorem 3: if l is ahead of the local clock, some causally earlier event really read that physical time. l is never invented.*

**Predict:** B's state is (10, 2). It receives a message stamped (10, 5) while its physical clock reads 9. What is the new timestamp?

*Answer:* **(10, 6).** l = max(10, 10, 9) = 10, which equals both the old l and the message's l. That is the first branch: c = max(2, 5) + 1 = 6. Taking the max of both counters is what makes the receive later than both the previous local event (10, 2) and the send (10, 5).

> **warn:** HLC is still one-way like Lamport: $(l, c)$ ordering never tells you two events are concurrent. Its gain is closeness to real time and constant size, not concurrency detection.

**Quiz:** A node is at (10, 3). It performs a local event when its physical clock reads 11. What timestamp does the event get?
A. (10, 4)
B. (11, 0)
C. (11, 4)
D. (11, 1)

*Answer:* B. (11, 0). l = max(10, 11) = 11, which differs from the old l, so c resets to 0: (11, 0). The reset is what keeps c bounded: as soon as the physical clock catches up with l, all accumulated ties are forgotten.

**Quiz:** A node at (10, 3) receives a message stamped (8, 7) when its physical clock reads 9. What is the result?
A. (10, 8)
B. (8, 8)
C. (9, 0)
D. (10, 4)

*Answer:* D. (10, 4). l = max(10, 8, 9) = 10 equals only the old l, so c = 3 + 1 = 4, giving (10, 4). The message's counter 7 is ignored because its l is smaller: (8, 7) is already less than (10, 3). Taking max(c, cm) + 1 here would be a bug that inflates c.

## Lesson 6: Consistent cuts and snapshots: what clocks are for

Lesson 4 ended on a question neither Lamport nor vector clocks could answer: what was the state of the system *as of* some time? A tiny example shows why it is hard. Three bank branches A, B and C hold 100 each, so the bank holds 300. B sends 20 to A. An auditor asks every branch for its balance "at 10:00" by its own clock. If B's clock reaches 10:00 just before it sends and A's just after it receives, the auditor adds 120 + 100 + 100 = 320. The 20 was counted twice, and no branch made a mistake.

A **cut** picks a prefix of every process's events: everything up to some point on each node. It is the distributed version of "now". Friedemann Mattern calls a cut **consistent** when it is closed under happened-before: if an event is in the cut, so is every event that happened before it. Prefixes already respect process order, so only a message can break this. A cut is consistent exactly when every message received inside it was also sent inside it. A message sent inside but received outside is fine: at the cut it is simply in flight.

Mattern shows that the events at the edge of a consistent cut could all have happened at the same real instant in some possible run, so the global state along it is one the system could really have been in.

**Animation: Cuts through the three-node run**
1. The run from lesson 1. A cut keeps a prefix of each row; write it as event counts per node, so (2, 1, 1) keeps a1, a2, b1 and c1.
2. Cut (2, 1, 1): m1's send a2 and its receipt b1 are both inside, and m2 has not been sent. Everything inside has its causes inside: consistent.
3. Cut (1, 2, 2) keeps b1, the receipt of m1, but not a2, its send. A message arrives from outside the cut, so no real instant looks like this: inconsistent.
4. Cut (2, 2, 1) contains m2's send b2 but not its receipt c2. That is allowed: the global state simply has m2 in flight from B to C. Consistent.

With the vector timestamps from lesson 4 the check is mechanical. A vector says how many events of each node an event depends on. If a cut keeps $k_i$ events of node $i$, no kept event may depend on more than $k_i$ events of node $i$. Mattern states it as a theorem: a cut is consistent exactly when the element-wise maximum of the vectors of its last events on each node equals $(k_1, \ldots, k_n)$.

**Animation: Vector test for a cut: counts kept versus what kept events saw**
1. Cut (2, 1, 1). Its last events are a2 [2,0,0], b1 [2,1,0] and c1 [0,0,1]. The element-wise maximum is [2,1,1], equal to the counts kept: consistent.
2. Cut (1, 2, 2). Last events a1 [1,0,0], b2 [2,2,0] and c2 [2,2,2] give a maximum of [2,2,2]. Some kept event depends on 2 events of A, but the cut keeps 1: inconsistent.
3. Cut (2, 2, 1). Last events a2 [2,0,0], b2 [2,2,0] and c1 [0,0,1] give [2,2,1], equal to the counts: consistent, with m2 in flight.

```
from itertools import product

V = {"A": [[1,0,0], [2,0,0], [3,0,0]],   # vector timestamps of the run
     "B": [[2,1,0], [2,2,0]],
     "C": [[0,0,1], [2,2,2]]}

def consistent(cut):                     # cut = events kept per node
    last = [V[n][k - 1] for n, k in zip("ABC", cut) if k > 0]
    seen = [max((v[i] for v in last), default=0) for i in range(3)]
    return seen == list(cut)             # Mattern: max of vectors == counts

for cut in [(2, 1, 1), (1, 2, 2), (2, 2, 1)]:
    print(cut, consistent(cut))
cuts = list(product(range(4), range(3), range(3)))
print(sum(map(consistent, cuts)), "of", len(cuts), "cuts are consistent")
```
*Mattern's test on the course's run. Real output: (2, 1, 1) True, (1, 2, 2) False, (2, 2, 1) True, and 18 of 36 cuts are consistent.*

Vector clocks test a cut after the fact. To *take* a consistent snapshot of a running system, Chandy and Lamport's 1985 algorithm records every process's state and every channel's in-flight messages without stopping anything. It assumes channels that are error-free, deliver in the order sent and have unbounded buffers. A special **marker** message separates "before the snapshot" from "after" on each channel:

- **Marker sending rule:** after a process records its state, it sends one marker on each outgoing channel before sending anything else on it.
- **Marker receiving rule:** when a process receives a marker on channel $c$: if it has not recorded its state, it records it now and records $c$ as empty; otherwise it records $c$'s state as the messages that arrived on $c$ after it recorded its own state and before this marker.

Any process starts a snapshot by recording its own state and following the sending rule.

**Animation: Chandy-Lamport snapshot of three branches (total 300)**
1. Each branch starts with 100. B sends 20 to A; while it is in flight, B holds 80 and A still holds 100.
2. A starts the snapshot: it records its own state, 100, sends a marker on each outgoing channel and starts recording its incoming channels from B and C.
3. The 20 reaches A after A recorded but before any marker from B, so it is recorded as in flight on the channel from B to A. A's balance becomes 120; the snapshot keeps 100.
4. B receives A's marker. It has not recorded yet, so it records 80, records the channel from A as empty and sends its own markers.
5. C receives A's marker, records 100 and sends its markers. The remaining markers close every channel; only the channel from B to A held anything.
6. Recorded: A 100, B 80, C 100, plus 20 in flight from B to A, total 300 (computed by simulation). The naive 10:00 audit counted the 20 twice and got 320.

Timestamps give a second route with no markers at all. Take any clock that satisfies the Clock Condition ($e \to f$ implies $T(e) < T(f)$), pick a threshold $X$, and let the cut be every event with $T \le X$. It is consistent: if f is in the cut and $e \to f$, then $T(e) < T(f) \le X$, so e is in too.

Lamport clocks give such cuts, but a threshold like 17 means nothing to a person asking about 10:00. Wall clocks give meaningful thresholds but break the condition (a receipt can be stamped before its send), so a wall-clock cut can be inconsistent. HLC has both properties: Theorem 1 gives the Clock Condition and Corollary 1 keeps $l$ within $\epsilon$ of physical time. The HLC paper therefore takes a snapshot "at time $t$" by reading every node's state at HLC $(t, 0)$.

**Animation: Wall-clock cut versus HLC cut on lesson 5's trace**
1. The HLC trace from lesson 5, one row per node, events in local order. Cells show each event's physical clock reading. A sent m1 at its pt 10; B received it at B's pt 7, because A runs 3 ms fast.
2. Wall-clock snapshot at 9: keep every event with pt at most 9 (green). B's receipt of m1 is kept but A's send is not, a message received but never sent: inconsistent.
3. The same events labeled with HLC (l, c), computed by script. The receipt of m1 is (10, 1), after the send's (10, 0), as Theorem 1 promises.
4. HLC snapshot at l at most 9: only B's (6, 0) and C's (8, 0). No message crosses the cut backwards, so it is consistent, and 9 is still a physical time, within the skew.
5. HLC snapshot at l at most 10 keeps both sends and both receipts: consistent again. Every threshold works, because HLC never stamps an effect below its cause.

The paper adds *virtual dummy events* so that every node has an event exactly at $(t, 0)$ for any $t$, and notes the snapshot corresponds to global time in the window $[t - \epsilon, t]$. Databases that stamp every row version with an HLC get this almost for free. In CockroachDB, a query ending in `AS OF SYSTEM TIME '-1h'` (or an absolute timestamp) runs against the database contents as of that time, as long as it is inside the garbage collection window set by the `gc.ttlseconds` zone setting. Its `follower_read_timestamp()` returns a timestamp a few seconds before statement time (about 4.2 s with default settings), which the docs describe as safe for follower reads (reads served by a nearby replica instead of the one that handles writes). Spanner offers the same as snapshot reads at a chosen timestamp, which a replica can serve once its safe time (the timestamp up to which it knows it has applied every write) has reached it. (How a multiversion store keeps and discards those versions is covered in the separate *MVCC and transaction isolation levels* course.)

> **warn:** Reading every node "at 10:00" by its own wall clock does not give a consistent cut: a node whose clock is behind can include the receipt of a message whose send is excluded elsewhere. A snapshot needs a causality-respecting clock (Lamport, vector or HLC) or a protocol such as Chandy-Lamport.

> **key:** A consistent cut is closed under happened-before: a global state the system could really have been in. Markers take one from a live system, any causality-respecting timestamp threshold names one, and HLC makes that threshold a real time.

**Quiz:** In the three-node run, is the cut (3, 1, 2) consistent? It keeps a1 to a3, b1, and c1 to c2.
A. Yes: every node keeps at least one event
B. No: a3 is concurrent with b2, so both must be kept
C. Yes: m1's send and receipt are both inside
D. No: c2 receives m2, but m2's send b2 is outside the cut

*Answer:* D. No: c2 receives m2, but m2's send b2 is outside the cut. c2's vector is [2,2,2], so it depends on 2 events of B while the cut keeps only b1. Equivalently, the receipt of m2 is inside and its send is not. Concurrent events never have to be kept together, and m1 being fine does not rescue m2.

**Quiz:** Why does the "every branch reports its balance at 10:00 by its own clock" audit count 320 instead of 300, and what fixes it?
A. Money in flight is lost, so it undercounts; resend the transfer
B. Clock drift; repeat the audit until two totals agree
C. B's clock read 10:00 before it sent the 20 and A's after it arrived, so the 20 sits in two balances; a consistent cut cannot keep a receipt without its send
D. Only the initiator's clock is accurate, so A should broadcast its time first

*Answer:* C. B's clock read 10:00 before it sent the 20 and A's after it arrived, so the 20 sits in two balances; a consistent cut cannot keep a receipt without its send. The wall-clock cut kept A's receipt while excluding B's send, the inconsistency Mattern's definition rules out. Chandy-Lamport records the 20 once, as channel state, and an HLC threshold would order the send before the receipt. Repeating the audit or broadcasting a time does not stop clocks from disagreeing.

## Lesson 7: HLC in production: 64 bits, bounded c, and max clock offset

The paper packs an HLC into the 64-bit NTP timestamp format. NTP time has 32 bits of seconds and 32 bits of fraction of a second. HLC keeps only the top 48 bits of the physical time for $l$ (always rounding up), which is the 32 bits of seconds plus 16 fraction bits. Sixteen fraction bits split a second into $2^{16}$ steps, which is 65,536, so the resolution is $2^{-16}$ s, one second divided by 65,536, about 15.3 microseconds. The remaining 16 bits hold $c$, enough for values up to 65535. Because $l$ comes first, comparing the packed integers compares $(l, c)$ lexicographically. The paper rounds up (takes the ceiling) without spelling out why. One consequence is that the truncated $l$ is never below the physical time it came from, so Theorem 2 ($l \ge pt$) survives the truncation; rounding down could leave $l$ up to one 15.3 microsecond step behind $pt$.

```
def ntp64(seconds, frac32):            # NTP timestamp: 32 bits seconds, 32 bits fraction
    return (seconds << 32) | frac32

def l48(pt, round_up=True):            # keep the top 48 bits of pt
    return -(-pt >> 16) if round_up else pt >> 16

def pack(l, c):                        # l in the top 48 bits, c in the low 16
    assert 0 <= c < 1 << 16
    return (l << 16) | c

pt = ntp64(3_900_000_000, 0x9ABCDEF1)
for up in (True, False):
    l = l48(pt, up)
    print(f"round_up={up}: l<<16 - pt = {(l << 16) - pt:+d} (l >= pt: {(l << 16) >= pt})")
a, b = pack(l48(pt), 7), pack(l48(pt) + 1, 0)
print("packed (l,7) < (l+1,0):", a < b, "| resolution us:", round(1e6 / 2**16, 2))
```
*Packing an HLC into 64 bits. Real output: round_up=True: l<<16 - pt = +8463 (l >= pt: True); round_up=False: l<<16 - pt = -57073 (l >= pt: False); packed (l,7) < (l+1,0): True | resolution us: 15.26.*

Is 16 bits enough for $c$? The bound $N(\epsilon + 1)$ from lesson 5 is a worst case. The authors measured real deployments on AWS with nodes messaging each other as fast as they could, which is the hardest case because short delays make many receives land on the same $l$.

**Animation: How large c gets in practice (16 AWS nodes)**
1. From the HLC paper: 16 nodes in one AWS region sending to each other continuously, average NTP offset 16 ms. c = 0 for 66.96% of events and the largest value seen was 7.
2. Same setup after NTP converged to an average offset of 6 ms: c = 0 rises to 75.43%, and c of 0 or 1 covers 93.94% of events. c = 7 was not reported (shown as 0).

In a wide area network (WAN) run across four AWS regions the paper reports $c = 0$ for about 95% of events and $c = 1$ for the rest: cross-region delays exceed the clock skew, so a message's $l$ is usually already in the receiver's past. In simulations, a **straggler** node held at the edge of the allowed skew reached $c$ up to 97 at that node only, without raising $c$ elsewhere.

For resilience the paper adds two local actions: ignore a message whose $l$ is too far ahead of the local clock (a likely corrupted sender), and if bounds are ever violated, reset $l$ and $c$ to $pt$ and 0.

**CockroachDB**, a distributed SQL database that spreads data and transactions across many nodes, uses HLC for every transaction timestamp. Its `Timestamp` holds an `int64` wall time in nanoseconds plus an `int32` logical counter. The gateway, the node that received the client's request and coordinates its transaction, picks a transaction's timestamp from its HLC, every request carries the sender's HLC time, and receivers update their clocks with it. The code differs slightly from Figure 5: `Update` only takes the max and the next `Now` call does the increment, which yields the same ordering.

```
// Simplified from cockroachdb/cockroach pkg/util/hlc/hlc.go
type Timestamp struct {
    WallTime int64 // nanoseconds since the Unix epoch
    Logical  int32 // orders events with equal WallTime
}

// Now: timestamp for a local event or an outgoing request.
func (c *Clock) Now() Timestamp {
    pt := c.physicalNow()
    if c.ts.WallTime >= pt {
        c.ts.Logical++ // wall time is ahead, so the logical clock ticks
    } else {
        c.ts.WallTime, c.ts.Logical = pt, 0
    }
    return c.ts
}

// Update: fold in a timestamp received from another node.
func (c *Clock) Update(rt Timestamp) {
    if rt.WallTime > c.ts.WallTime {
        c.ts = rt
    } else if rt.WallTime == c.ts.WallTime && rt.Logical > c.ts.Logical {
        c.ts.Logical = rt.Logical
    }
}
```
*Locking and clock-jump checks removed. UpdateAndCheckMaxOffset additionally rejects a remote wall time more than the max offset ahead of the local clock, the paper's ignore rule.*

CockroachDB also assumes a **maximum clock offset** between any two nodes, 500 ms by default. The bound must actually hold, so nodes compare clocks over RPC heartbeats. Per the docs, a node that finds its clock out of sync with at least half of the other nodes by 80% of the max offset (0.8 x 500 = 400 ms by default) shuts itself down. What the max offset is *for*, uncertainty intervals and their comparison with Spanner's commit wait, is the subject of lesson 8.

> **key:** An HLC fits in 64 bits as 48 bits of rounded-up physical time and 16 bits of counter, compares as a plain integer, and in measured deployments c rarely exceeds a handful. Production systems still enforce a bound on clock offset, and lesson 8 shows what that bound is for.

**Quiz:** An operator lowers CockroachDB's max offset to 250 ms. Using the 80% rule, at what offset from at least half of the other nodes will a node shut itself down?
A. 250 ms
B. 125 ms
C. 200 ms
D. 400 ms

*Answer:* C. 200 ms. 0.8 x 250 = 200 ms. 400 ms is the threshold for the 500 ms default. A tighter max offset makes spurious self-termination more likely when clocks or networks wobble; lesson 8 shows what it buys in return (smaller uncertainty windows, fewer read restarts).

**Quiz:** Why does the paper keep l and c in separate fields instead of using the naive single counter max(l+1, l.m+1, pt)?
A. To save space: two fields are smaller than one
B. So l can stay at the largest physical time seen until pt catches up, keeping l minus pt bounded, while c carries the tie-breaking
C. Because vector clocks require two fields
D. So c can track the number of nodes in the cluster

*Answer:* B. So l can stay at the largest physical time seen until pt catches up, keeping l minus pt bounded, while c carries the tie-breaking. In the naive version the +1s are mixed into the same number as physical time, so l can drift arbitrarily far ahead. Separating them lets HLC throw away the counter (c = 0) whenever pt or a message brings a new, larger l, which is what bounds both l minus pt and c.

## Lesson 8: Living with uncertainty: commit wait versus uncertainty restarts

Lesson 7 gave CockroachDB a max offset without a use for it yet. Here is the problem it solves, in one timeline from the Cockroach Labs post *Living without atomic clocks*. Node N1's clock is accurate and node N2's lags by 100 ms. Transaction T1 commits on N1 at timestamp 150 ms. An observer sees the commit and 50 ms later, at true time 200 ms, starts T2 on N2, which stamps it from its own clock: 100 ms. T2 really started after T1 finished, yet anyone reading by timestamp sees T2 first. The post calls this a **causal reverse**; it can only happen when the two transactions touch disjoint sets of keys, and CockroachDB still allows it: the uncertainty restarts described next protect reads of the same key, not of disjoint ones.

**Animation: Causal reverse: true order versus timestamp order**
1. Plotted by true time: T1 commits at 150 ms; an observer sees it and starts T2 at 200 ms. Real-time order: T1, then T2.
2. Plotted by timestamp: N1 is accurate, so T1 keeps 150; N2 lags by 100 ms, so T2 is stamped 100. Sorted by timestamp, T2 comes first: the causal reverse.
3. An HLC alone cannot help: no database message carried T1's timestamp to T2, only the observer did. This is lesson 3's phone-call anomaly inside a database.

Spanner's answer is to make clock uncertainty explicit. **TrueTime**'s `TT.now()` returns an interval `[earliest, latest]` guaranteed to contain the absolute time at which it was called; the instantaneous error bound $\epsilon$ is half its width. `TT.after(t)` is true once t has definitely passed, `TT.before(t)` while it definitely has not arrived.

Each datacenter has time masters, most with GPS receivers and some (Armageddon masters) with atomic clocks, because the two fail in different ways. A daemon on every machine polls several masters and rejects liars with a variant of Marzullo's algorithm, much like NTP's selection step casting off falsetickers in lesson 2. The daemon polls every 30 s and, between polls, assumes worst-case drift of 200 microseconds per second: 30 x 0.2 = 6 ms of growth over a poll interval, plus about 1 ms of communication delay to the masters. That is why $\epsilon$ is a sawtooth from about 1 to 7 ms in the 2012 paper, and the average bound $\bar\epsilon$ is about 4 ms.

Two rules give **external consistency**: if T1 commits before T2 starts, T1's timestamp is smaller (the separate *Consistency models* course compares it with linearizability, defined at the end of this lesson).

- **Start:** the coordinator leader (the Spanner server that runs the transaction's commit) gives a read-write transaction a commit timestamp $s$ no less than `TT.now().latest`, read after the commit request arrives.
- **Commit wait:** no client may see the transaction's data until `TT.after(s)` is true.

The arithmetic: write the leader's clock as true time plus an error $e$, with $|e| \le \epsilon$. The request arrives at true time $t$, so latest is $t + e + \epsilon$; take $s$ equal to it. At a later true time $t'$, earliest is $t' + e - \epsilon$ (assuming $e$ and $\epsilon$ hold steady during the wait). `TT.after(s)` becomes true when $t' + e - \epsilon > t + e + \epsilon$, that is when $t' > t + 2\epsilon$. The error cancels: the wait is $2\epsilon$, about 8 ms at $\epsilon = 4$ ms, which is why the paper says the expected wait is at least $2\bar\epsilon$.

$$
s_1 < t_{abs}(e_1^{commit}) < t_{abs}(e_2^{start}) \le t_{abs}(e_2^{server}) \le s_2
$$
*The Spanner paper's proof. Commit wait puts T1's timestamp before its real commit; T2 starts after that commit; T2's commit request reaches its coordinator no earlier than T2 starts; and the start rule gives T2 a timestamp no less than the true time then.*

```
import random
random.seed(1)
EPS = 4.0                                  # TrueTime error bound, ms
def tt_now(t, err):                        # node clock = t + err, |err| <= EPS
    c = t + err
    return (c - EPS, c + EPS)              # always contains true time t

def run(trials, wait):
    bad, waits = 0, []
    for _ in range(trials):
        e1, e2 = random.uniform(-EPS, EPS), random.uniform(-EPS, EPS)
        t = 1000.0                         # true time T1's commit request arrives
        s1 = tt_now(t, e1)[1]              # s1 = TT.now().latest
        if wait:                           # commit wait: until TT.after(s1)
            while tt_now(t, e1)[0] <= s1:  # earliest must pass s1
                t += 0.01
            waits.append(t - 1000.0)
        t2 = t + random.uniform(0, 1.0)    # client sees commit, starts T2 elsewhere
        s2 = tt_now(t2, e2)[1]
        bad += s2 <= s1
    return bad, (sum(waits) / len(waits) if waits else 0.0)

for wait in (False, True):
    bad, w = run(20000, wait)
    print(f"commit wait={wait}: T2 got a timestamp <= T1's in {bad} of 20000 runs; mean wait {w:.2f} ms")
```
*Simulated TrueTime with epsilon 4 ms and random clock errors inside the bound. Real output: commit wait=False: T2 got a timestamp <= T1's in 8697 of 20000 runs; mean wait 0.00 ms. commit wait=True: T2 got a timestamp <= T1's in 0 of 20000 runs; mean wait 8.01 ms.*

**Predict:** A team copies Spanner's commit wait onto plain NTP and configures a 100 ms bound on each clock's error. Roughly what does that add to every read-write transaction?

*Answer:* **About 200 ms per commit**, twice the bound. That is the reason CockroachDB does not wait out its 500 ms max offset on writes: the Cockroach Labs post calls eating NTP offsets on every write impractical, and mentions that early CockroachDB had a hidden `--linearizable` switch doing essentially this, since removed. Commit wait is only cheap when the bound is small, which is what TrueTime's GPS and atomic clocks, or a PTP hardware clock, buy.

CockroachDB keeps writes fast and makes reads do the work. When a transaction starts, the gateway takes a provisional timestamp $ts$ from its HLC and adds the max offset from lesson 7 (500 ms by default) to get an **uncertainty interval** $[ts,\ ts + \text{max offset}]$. A value stamped below $ts$ is definitely in the past and is read; a value above the upper bound was definitely written later and is ignored. A value inside the interval might have been written before the transaction started, on a node whose clock was ahead, so the transaction performs an **uncertainty restart**: its timestamp moves just above that value, and the upper bound stays where it was.

**Animation: CockroachDB uncertainty interval and restart**
1. Simplified numbers. T starts on a gateway whose HLC reads 1000. With the default max offset of 500 ms, its uncertainty interval is [1000, 1500]: a write stamped in that range might have happened before T started on a slower clock.
2. Key z has a version at 900, below T's timestamp. T simply reads it: it is definitely in T's past.
3. Key y has a version at 1600, above the interval's upper bound 1500. Even with maximal skew it was written after T began, so T ignores it.
4. Key x has a version at 1200, inside the interval. T cannot tell if it came first, so it performs an uncertainty restart: its timestamp moves just above 1200 and it will now see that value.
5. The upper bound stays at 1500, so the window shrank from 500 ms to 300 ms. Restarts never extend past the original interval, and observed timestamps (next) limit them to at most one per node.

Why at most once per node? A transaction also keeps an **observed timestamp** for each node it visits: a reading of that node's HLC taken when the transaction first reaches it. HLC readings on one node only grow, and a node's clock is never below the local timestamp (roughly, its own clock reading at write time) of any write it has served. So the reading is a promise: a value whose local timestamp is above it was written after the visit and cannot have happened before the transaction began. On later reads served by that node, CockroachDB caps the uncertainty interval at the observed timestamp. A value below the cap can still be uncertain, as the example below shows, but a restart there moves the read timestamp to at least the observed timestamp, which leaves the capped window on that node empty, so no later read from it can be uncertain again (CockroachDB source, package `uncertainty`).

**Animation: Observed timestamps cap uncertainty per node**
1. The example from CockroachDB's source: a transaction with read timestamp 1 and a large global limit reads key a on node A. A also returns its clock reading, 5: the observed timestamp for A.
2. Another transaction writes key b on node A at timestamp 4 and commits.
3. Reading b, the window on node A is [1, 5), from the read timestamp up to the observation, not the global limit. 4 falls inside, so the transaction must restart.
4. It restarts with a read timestamp of at least 5. On A its window [read timestamp, 5) is now empty, so no further read on A can be uncertain: at most one restart per node.

Side by side:

- **Spanner** adds about $2\epsilon$ to every read-write commit, partly overlapped with replicating the commit (the paper measured commit wait at about 5 ms in single-replica tests). Reads do not restart for clock reasons, though a read at a timestamp may wait for the replica's safe time.
- **CockroachDB** adds nothing to writes. A read restarts only when it meets a value written inside its window, which depends on how often the same rows are read and written at nearly the same time; per the blog, usually once (a 2 ms read becomes 4 ms), and never for longer than the max offset.
- **When the bound is wrong:** Spanner's guarantee rests on TrueTime's interval really containing true time; CockroachDB's docs warn of stale reads once clocks exceed the max offset, and nodes shut down at 80% of it (lesson 7).

The ideas mix. CockroachDB's GLOBAL tables push writes into the future and commit-wait until the HLC passes them, and a **causality token**, the maximum timestamp a transaction saw, can be passed along an external chain like lesson 3's phone call.

**Animation: Commit wait is about twice the clock error bound**
1. Waiting out uncertainty costs about twice the bound. Points take bounds from AWS's EC2 measurements, the Spanner paper and CockroachDB's default (its 500 ms max offset is already a gap between two clocks, so about 250 ms per clock); the line applies the 2 x bound rule to each.
2. At CockroachDB's default 500 ms, commit wait would add about half a second to every write, so it restarts reads instead. With microsecond bounds from a PTP hardware clock, waiting becomes nearly free.

> **key:** HLC gives causality-respecting timestamps that look like wall time and fit in 64 bits. It does not make clocks agree: systems that need real-time guarantees still have to assume a skew bound and either wait it out (Spanner) or retry within it (CockroachDB).

> **warn:** If clocks drift beyond the configured max offset, CockroachDB's docs warn that single-key **linearizability** (each operation appears to take effect at one instant between its start and finish) between causally dependent transactions can be violated: a read can miss a write that finished before the read began (a stale read). HLC preserves the order it has seen, but it cannot fix a node whose clock is silently far behind. Run NTP or a similar time service and monitor the offset.

**Quiz:** TrueTime reports epsilon = 3 ms, steady during the commit. Roughly how long does commit wait keep a read-write transaction's data invisible after its timestamp is chosen?
A. About 6 ms
B. About 3 ms
C. About 1.5 ms
D. 0 ms, because the timestamp already includes the bound

*Answer:* A. About 6 ms. s is set to latest, which is 1 epsilon ahead of true time, and TT.after(s) needs earliest, 1 epsilon behind true time, to pass s: 2 x 3 = 6 ms. Waiting only epsilon would leave a window where a later transaction on a slow clock could get a smaller timestamp.

**Quiz:** A CockroachDB transaction has timestamp 5000 ms with a 500 ms max offset. It reads key k, whose newest version is stamped 5300 ms. What happens?
A. It ignores the version because 5300 is after 5000
B. It performs an uncertainty restart with a timestamp just above 5300, keeping the 5500 upper bound
C. It aborts the other transaction that wrote the version
D. It waits 500 ms, as Spanner's commit wait would

*Answer:* B. It performs an uncertainty restart with a timestamp just above 5300, keeping the 5500 upper bound. 5300 lies inside [5000, 5500], so the write may have happened before the transaction began on a node with a faster clock. CockroachDB bumps the read timestamp above 5300 so the value becomes visible, and the upper bound stays at 5500, so the window shrinks. Ignoring it could produce a stale read.

**Quiz:** A CockroachDB transaction with read timestamp 1000 (max offset 500) first read from node B when B's clock read 1100. Later it reads a key on node B whose newest value has local timestamp 1250. What happens?
A. Uncertainty restart, because 1250 is inside [1000, 1500]
B. It waits until 1500
C. It aborts the writer
D. It ignores the value: on node B its window is capped at the observed 1100, so B wrote this value after the transaction's first visit

*Answer:* D. It ignores the value: on node B its window is capped at the observed 1100, so B wrote this value after the transaction's first visit. On node B the interval is [1000, 1100), from the read timestamp up to the observed timestamp. A local timestamp of 1250 means B's clock had already passed 1100 when it wrote the value, so the write cannot have happened before the transaction started. Without the observation, 1250 inside [1000, 1500] would have forced a restart.

## Sources

- [Lamport, Time, Clocks, and the Ordering of Events in a Distributed System (1978)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [Kulkarni et al., Logical Physical Clocks and Consistent Snapshots (HLC tech report, 2014)](https://cse.buffalo.edu/tech-reports/2014-04.pdf)
- [Mattern, Virtual Time and Global States of Distributed Systems](https://www.vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf)
- [Kleppmann, Concurrent and Distributed Systems lecture notes (Cambridge)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)
- [Corbett et al., Spanner: Google's Globally-Distributed Database (OSDI 2012)](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf)
- [CockroachDB docs: Transaction layer (time and hybrid logical clocks)](https://www.cockroachlabs.com/docs/stable/architecture/transaction-layer)
- [CockroachDB docs: Operational FAQs (clock synchronization)](https://www.cockroachlabs.com/docs/stable/operational-faqs)
- [CockroachDB source: pkg/util/hlc/hlc.go](https://github.com/cockroachdb/cockroach/blob/master/pkg/util/hlc/hlc.go)
- [Cockroach Labs blog: Living without atomic clocks](https://www.cockroachlabs.com/blog/living-without-atomic-clocks/)
- [Kingsbury, The trouble with timestamps](https://aphyr.com/posts/299-the-trouble-with-timestamps)
- [RFC 5905: Network Time Protocol Version 4 (Mills et al.)](https://datatracker.ietf.org/doc/html/rfc5905)
- [Linux man page: clock_gettime(2)](https://man7.org/linux/man-pages/man2/clock_gettime.2.html)
- [Google Public NTP: Leap smear](https://developers.google.com/time/smear)
- [Linux kernel docs: PTP hardware clock infrastructure](https://docs.kernel.org/driver-api/ptp.html)
- [Meta engineering: Building a more accurate time service at Facebook scale (2020)](https://engineering.fb.com/2020/03/18/production-engineering/ntp-service/)
- [Meta engineering: How Precision Time Protocol is being deployed at Meta (2022)](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)
- [Amazon EC2 docs: Precision clock and time synchronization](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.html)
- [AWS Compute Blog: Microsecond-accurate clocks on Amazon EC2 instances](https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances/)
- [AWS ClockBound (GitHub)](https://github.com/aws/clock-bound)
- [Chandy and Lamport, Distributed Snapshots: Determining Global States (1985)](https://lamport.azurewebsites.net/pubs/chandy.pdf)
- [CockroachDB docs: AS OF SYSTEM TIME](https://www.cockroachlabs.com/docs/stable/as-of-system-time)
- [CockroachDB source: pkg/kv/kvserver/uncertainty/doc.go](https://github.com/cockroachdb/cockroach/blob/master/pkg/kv/kvserver/uncertainty/doc.go)
