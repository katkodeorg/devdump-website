# Streaming sensor pipelines: event time, watermarks, online filters

Move sensor readings from devices through MQTT and Kafka into stream processing: watermarks and late data, silent devices, joins and state, online filters, resampling, compression, exactly-once, and a lab.

Applied AI · Core · 11 lessons · about 148 minutes · https://devdump.katkode.com/courses/streaming-sensor-pipelines

Why it matters: Sensor streams are filtered and resampled as signals.

Prerequisites: [Signal processing basics: sampling, the FFT and filters](https://devdump.katkode.com/courses/signal-processing-basics.md)

## What you will learn

- Explain why sensor pipelines must window by event time and how a watermark decides when a window fires
- Compute which readings are on time, late or dropped given an out-of-orderness bound and allowed lateness
- Detect silent devices with MQTT Keep Alive, retained Will messages and per-device processing-time timers
- Compute an EMA, a 1-D Kalman filter, a running median and Welford statistics online, and compare lag and error
- Choose MQTT QoS, Kafka keys and partitions, state backends, TTL and join bounds for a sensor fleet
- Resample irregular readings onto a grid with LOCF or linear rules, time-weighted means and a maximum gap
- Choose per hop between dedupe by id, idempotent upserts and transactional sinks, and explain what each costs
- Measure dropped readings, corrections and latency of watermark settings with a simulated stream

## Lesson 1: Two clocks: why sensor readings arrive out of order

A sensor pipeline moves a continuous flow of readings (temperature, vibration, power) from devices to storage and analytics. The data never ends, so you cannot wait for "all of it" before computing. Worse, it does not arrive in the order it was measured: devices batch messages, radios drop and retry, gateways go offline and later flush a backlog, and every hop has queues.

This course builds such a pipeline step by step: ingest and buffering, device health, windowed aggregation with watermarks, joins and keyed state, online filtering and anomaly flags, resampling, downsampling and compression, delivery guarantees, and finally a simulator you run yourself.

**Animation: A typical sensor pipeline, edge to storage**
1. Sensors measure and publish small messages. Each reading carries the time the device measured it: its event time.
2. A lightweight MQTT broker accepts the device connections. A bridge copies messages into a Kafka topic, keyed by device id so one device's readings stay in one partition.
3. The stream processor reads the log, groups readings into event-time windows, filters them and flags anomalies. The time it sees each record is its processing time.
4. Results go to a time-series database (downsampled, with retention) and to an alerting path. Every hop adds delay, buffering and a chance of duplicates.

Three names in that figure come back in lesson 2. **MQTT** (originally MQ Telemetry Transport, after IBM's MQ message-queue products) is a lightweight publish/subscribe protocol: a device publishes small messages to a server called a **broker**, which forwards them to every program that subscribed. Each MQTT message also picks a delivery level, its *quality of service*, which decides whether it may be lost or duplicated on the way.

**Apache Kafka** is a durable log: it stores messages in a named stream, a **topic**, split into ordered slices called **partitions**, so later stages can read and re-read them. **Retention** means a store deletes data once it is older than a set age.

Every reading has two timestamps. The Dataflow paper (Akidau et al. at Google, presented at the VLDB, Very Large Data Bases, conference in 2015; it describes the programming model behind Google Cloud Dataflow) defines **event time** as "the time at which the event itself actually occurred", recorded by the clock of the system that generated it, and **processing time** as "the time at which an event is observed at any given point during processing", by the pipeline's clock.

Event time of a reading never changes. Processing time keeps growing as the record flows through each stage. The gap between the two is the **skew**, and it varies from record to record.

**Animation: Twelve readings from one sensor, in arrival order**
1. The processor sees these 12 temperature readings in this order (arrival = processing time). The device stamped each with its own event time.
2. Delay is arrival minus event time. Most readings take under a second, but e3, e6, e8 and e10 take 3 to 6 s, and e12 arrives 21.6 s late (the sensor was offline and buffered it).
3. Out of order: e3 (t = 2) arrives after e2 (t = 4); e6 (t = 9) after e5 (t = 13); e8, e10 and e12 likewise. Sorting by arrival does not sort by event time.

Here is the toy stream the whole course uses: one temperature sensor, 12 readings. Suppose you want the mean temperature for each 10 second interval. The naive approach buckets readings by when they arrive, which is easy because arrivals are in order. The figure below shows why that answers the wrong question.

**Animation: Mean temperature per 10 s window: two clocks, two answers**
1. Processing-time windows (bucket by arrival): 20.2, 22.375, 21.1. The 20-30 s bucket includes e10 (measured at 19 s) and e12 (measured at 7 s).
2. Event-time windows over all 12 readings (bucket by measurement time): 20.367, 22.45, 21.35. Same data, different answer; only these describe what the sensor saw in each interval.

> **key:** Window by **event time** (when the device measured) whenever the result should describe the physical world. Processing time describes your pipeline, not your sensor: a network hiccup would change a temperature average.

Event time has its own catch: it is only as good as the device clock. Cheap devices drift, reboot to a default date, or never synced their clock. A clock running behind makes fresh readings look late; a clock running ahead stamps readings in the future. Common defenses are syncing device clocks (for example with NTP, the Network Time Protocol, which sets a device clock from a time server over the network), having the gateway stamp an ingestion time as a fallback, and rejecting or clamping timestamps that are implausibly far from the ingestion time.

> **warn:** Misconception: "out of order is rare, so I can ignore it". In the toy, 5 of 12 readings arrive after a reading with a later event time. Mobile, battery-powered and intermittently connected devices make this the normal case, not an edge case.

**Quiz:** A gateway loses its uplink for 30 s and then forwards all buffered readings at once. You compute per-10 s averages by processing time. What happens to the 30 s of readings?
A. They are averaged into the windows in which they were measured, just later
B. They all land in the single window in which they arrived, and the three earlier windows show missing data
C. Kafka reorders them by event time before the processor sees them
D. MQTT QoS 1 guarantees they are delivered in event-time order

*Answer:* B. They all land in the single window in which they arrived, and the three earlier windows show missing data. Processing-time windows bucket by arrival. The burst lands in one window (inflating its count) and the earlier windows look empty. Kafka keeps the order in which records were written to a partition; it does not sort by event time.

**Quiz:** Which timestamp should you use to decide whether a machine overheated between 14:00:00 and 14:00:10?
A. Processing time at the stream processor
B. Kafka's append time for the record
C. The event time the sensor stamped on the reading
D. The time the database row was written

*Answer:* C. The event time the sensor stamped on the reading. Only the event time refers to when the physical measurement happened. The other three are processing times at different stages, each shifted by network and queueing delay.

## Lesson 2: Ingest: MQTT at the edge, a Kafka log in the middle

Devices are small, battery powered and on flaky links, so they usually speak **MQTT**, the publish/subscribe protocol from lesson 1: clients publish messages to named topics on a broker, and subscribers receive messages for topics they subscribed to. The MQTT 5.0 spec says it runs "over TCP/IP, or over other network protocols that provide ordered, lossless, bi-directional connections".

Each message is published with a **Quality of Service** level:

- **QoS 0, at most once**: sent once, no acknowledgment. Can be lost.
- **QoS 1, at least once**: the receiver answers PUBACK (publish acknowledgment); the sender keeps the message and, after a reconnect, re-sends it until PUBACK arrives. Never lost, but duplicates can occur.
- **QoS 2, exactly once**: a four-packet handshake: PUBLISH, PUBREC (publish received), PUBREL (publish release), PUBCOMP (publish complete). The receiver remembers the packet id from PUBLISH until PUBREL arrives, so a re-sent PUBLISH with that id is not delivered a second time.

**Animation: MQTT QoS 1: a lost acknowledgment creates a duplicate**
1. QoS 1 (at least once): the sensor sends PUBLISH with a packet id and keeps the message until it gets PUBACK.
2. The broker forwards the message to its subscriber and acknowledges, but the PUBACK is lost (for example, the radio link drops).
3. The sensor reconnects, resuming its session (state kept across connections, including unacknowledged messages), and re-sends the unacknowledged PUBLISH (MQTT 5 only resends on reconnect). The spec requires the DUP (duplicate) flag set to 1 on a re-delivery.
4. The broker cannot tell that it already forwarded this message, so the subscriber receives e7 twice. Nothing was lost, but downstream must tolerate duplicates.

QoS applies per hop: sensor to broker, and broker to each subscriber. The spec says a message delivered to a subscriber gets the minimum of the QoS it was published with and the maximum QoS granted to that subscription (a subscriber asks for a maximum QoS when it subscribes, and the broker grants that level or a lower one). So a QoS 2 publish to a QoS 0 subscription is delivered at QoS 0. QoS 2 costs two round trips per message, which is why many fleets use QoS 1 and make the downstream tolerate duplicates.

The broker is a router, not a durable history. The middle of the pipeline is usually an **Apache Kafka** topic: a replicated, append-only log split into **partitions**. Kafka's servers, also called brokers, store the log. Key every record by device id: Kafka writes records with the same key to the same partition, and a **consumer** reads a partition in the order records were written, so one device's readings stay in order (there is no order across partitions). Consumers that share a group name form a **consumer group**, and each partition is read by exactly one member. Each consumer tracks its **offset**, the position of the next record, and commits it so a replacement resumes there. Reading deletes nothing: retention keeps records, so a new job can replay last week's readings. How partitions, offsets and rebalancing work inside is covered in lessons 2 to 5 of the *Stream processing: logs, Kafka, Flink and exactly-once* course.

**What is in a message.** Kafka stores bytes, so producers and consumers must agree on their meaning, which changes when firmware adds a field. A common answer is a binary format with a declared schema, Avro or Protobuf, plus a **schema registry** that stores every version and checks each new one first. [Confluent's docs](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) define the modes: **BACKWARD**, the default (consumers on the new schema read old data: upgrade consumers first); **FORWARD** (old consumers read new data, so upgrade producers first); **FULL** (both); and TRANSITIVE variants checked against all earlier versions. Adding or removing an optional field (in Avro, one with a default) passes all three. Industrial MQTT fleets often use [Eclipse Sparkplug](https://sparkplug.eclipse.org/specification/version/3.0/documents/sparkplug-specification-3.0.0.pdf), whose B encoding is a Protobuf payload: each edge node publishes a BIRTH message with all its current metric values, and registers a DEATH message as its MQTT Will (lesson 3).

Devices can also send less: Sparkplug recommends **report by exception**, publishing a metric only when it changes, and a **deadband** turns "changes" into "moves by more than a threshold", in OPC UA's definition a new report only when the absolute difference from the last reported value exceeds the deadband ([OPC UA Part 4, DataChangeFilter](https://reference.opcfoundation.org/Core/Part4/v105/docs/7.22.2)), which leaves the irregular report-on-change data that lesson 8 resamples with time weighting.

> **warn:** Per-partition order is *write* order, not event-time order. If sensor A's readings were written late (e12 in our toy), they sit in the log after newer ones. Kafka removes the network chaos between bridge and processor, but it cannot undo disorder that happened before the write.

Flink, the open-source stream processor this course uses for its examples, periodically saves a **checkpoint**: a consistent snapshot of the job's state together with these offsets, so after a crash it rewinds and replays.

What happens when a stage is slower than its input? Flink's tasks are joined by bounded buffers, so a slow stage **backpressures** its upstream until the source reads more slowly (the backpressure lesson of the *Stream processing: logs, Kafka, Flink and exactly-once* course shows the mechanism). With Kafka in front, nothing is dropped: records wait in the log, and the waiting amount is the **consumer lag**. For a sensor fleet the usual trigger is a burst: a site reconnects and flushes its backlog, or firmware raises the reporting rate.

**Animation: Backlog when input outruns processing**
1. 5000 records/s arrive, 4000/s are processed. The gap of 1000/s piles up: after 10 minutes, 600,000 records wait in Kafka.
2. When processing keeps up (rate at least equal to arrivals), lag stays at zero. Backpressure only matters while the input rate exceeds what the slowest stage can absorb.
3. A 7000/s burst against 4000/s: lag grows 3000/s, 1.8 million records in 10 minutes. Once the burst ends, the backlog drains at (processing minus arrival) per second.

A simple fluid model makes the arithmetic clear (simplified: real arrivals are bursty and processing rates vary). With arrival rate $\lambda$ (records per second in) and processing rate $\mu$ (records per second out), every second adds $\lambda$ records and removes $\mu$, so the backlog grows by lambda minus mu each second. After an overload lasting $t$ seconds, the lag is that difference multiplied by $t$. With 5000 records/s in and 4000/s processed for 10 minutes (600 s), lag is 1000 x 600 = 600,000 records. If input then drops to 3000/s, the backlog drains at 1000/s, taking another 600,000 / 1000 = 600 s.

Two rules follow. Retention must exceed the worst lag you will ever accumulate, or unread data is deleted. And a lagging pipeline produces late results, which in event time looks like slow watermarks (lesson 4).

> **key:** Kafka turns backpressure from data loss into delay: as long as retention covers the backlog, a slow consumer only falls behind. The bounded buffers inside the processor are what make the slowdown propagate instead of growing memory without bound.

**Quiz:** A team keys Kafka records by gateway id instead of device id. There are 3 gateways, the topic has 12 partitions, and the consumer group has 12 consumers. How many consumers receive records?
A. 12: Kafka spreads each key over all partitions
B. 1: the group leader reads for everyone
C. At most 3: each gateway id maps to a single partition, and each partition is read by one consumer of the group
D. 24: two consumers per partition

*Answer:* C. At most 3: each gateway id maps to a single partition, and each partition is read by one consumer of the group. Records with the same key go to the same partition, so 3 keys fill at most 3 partitions (fewer if two hash to the same one), and each partition goes to exactly one consumer in a group. Keying by device id spreads the load while keeping each device in order.

**Quiz:** Sensors publish at QoS 1. Your rollup job sums energy readings per minute and the totals are occasionally slightly too high. Most likely cause?
A. QoS 1 can lose messages, and losses push sums up
B. QoS 1 retries after a lost PUBACK, so a reading can be delivered twice and counted twice
C. Kafka reorders records within a partition
D. MQTT always runs over UDP, which duplicates packets

*Answer:* B. QoS 1 retries after a lost PUBACK, so a reading can be delivered twice and counted twice. At least once means no loss but possible duplicates. A sum counts a duplicate twice. The fix is to deduplicate on a reading id (device id plus sequence number) or to write results idempotently (so that writing the same result twice leaves the same outcome as writing it once), covered in lesson 10.

## Lesson 3: Device health: keep-alive, Last Will and detecting silence

Lessons 1 and 2 dealt with readings that arrive late or twice. The most common sensor fault is different: readings that never arrive. A battery dies, a cable is cut, firmware hangs. A pipeline that only reacts to incoming records computes nothing for that sensor, so nothing alerts.

Tiny example: our toy sensor sends e9 (t = 22 s) at 22.5 s and then goes quiet. An event-time job reports the window [20,30) (from 20 s up to, not including, 30 s) only once its **watermark**, its running estimate of how far event time has got (here the newest event time seen minus 2 s; lesson 4 builds it step by step), passes 30. The watermark is stuck at 20 and only this sensor could move it, so the window never fires. No anomaly flag trips, and a dashboard keeps showing 21.4 C as the latest value. Two layers can notice the silence: the MQTT connection, and a timer in the stream processor.

The MQTT 5.0 spec gives each connection a **Keep Alive**, a time in seconds that the client sends in its CONNECT packet: the longest gap permitted between the end of one control packet the client sends and the start of the next. With nothing else to send, the client sends PINGREQ (ping request) to stay inside it.

If the broker receives nothing from the client within **one and a half times** the Keep Alive period, it must close the connection as if the network had failed. With Keep Alive 60 s, a dead device is noticed after at most 90 s. A value of 0 turns the mechanism off; the spec notes that typical values are a few minutes, and the maximum, 65,535 s, is a little over 18 hours.

At connect time the client can also register a **Will Message** (often called Last Will and Testament): a topic and payload that the broker stores and publishes on the client's behalf if the connection ends badly. The spec lists, among others, an I/O error or network failure seen by the broker, the client failing to communicate within the Keep Alive time, and the connection closing without a normal DISCONNECT. A normal DISCONNECT (reason code 0x00) deletes the Will.

The **Will Delay Interval** (default 0) makes the broker wait before publishing it. If the client reconnects to its session within that delay, the Will is not sent at all; the spec suggests this for riding out short network blips.

The Will Delay Interval, session expiry and reason codes are MQTT 5 features. Many gateways still speak MQTT 3.1.1, which has Keep Alive and the Will Message but none of these.

A PUBLISH with the **RETAIN** flag set makes the broker replace the topic's stored retained message with this one and deliver it to future subscribers whose subscriptions match (a retained message with an empty payload removes it). The Will can be retained too, through the Will Retain flag.

Together they give the common **status topic** pattern. The device connects with a retained Will of `offline` on `devices/A/status`, then publishes a retained `online` to the same topic. A dashboard that subscribes at any later time immediately receives the current status, without waiting for the next reading.

**Animation: Status topic: retained online, retained Will offline**
1. Sensor A connects with Keep Alive 60 s and a Will: payload offline on devices/A/status, Will Retain set. Then it publishes a retained online to that topic.
2. Readings flow as usual. The broker forwards each one to subscribers; the retained status stays stored on the broker.
3. The sensor's battery dies. Its next PINGREQ never arrives, and nothing else does either. The broker waits up to 1.5 x 60 = 90 s.
4. The broker closes the connection as if the network had failed and, after the Will Delay Interval, publishes the Will. Because Will Retain is set, offline replaces online as the topic's retained message.
5. A dashboard that subscribes an hour later gets the retained status at once, flagged RETAIN = 1. No reading has to arrive for it to know A is down.

> **warn:** Keep Alive detects a dead *connection*, not a dead *sensor*. A gateway that holds one MQTT connection for twenty sensors keeps pinging while one sensor behind it is unplugged, and a device whose measuring loop hangs may keep its network stack alive. The spec also lets a broker that itself fails defer Will messages until it restarts. So check for missing data in the pipeline as well.

In Flink, a `KeyedProcessFunction` is called for every record of a keyed stream (here keyed by device) and can use **keyed state**, values Flink keeps separately for each key, and **timers**: callbacks registered for a future time. Flink's docs give the two kinds: an **event-time timer** fires when the watermark advances to or past the timer's timestamp; a **processing-time timer** fires when the wall clock of the machine running the task reaches it.

The silence detector: on each reading, delete the device's pending timer and register a new one at now plus the timeout. If the timer ever fires, no reading arrived in time, so emit a missing-data alert. Timers are checkpointed with the state and restored after a failure, and Flink keeps at most one timer per key and timestamp.

```
from pyflink.common.typeinfo import Types
from pyflink.datastream.functions import KeyedProcessFunction, RuntimeContext
from pyflink.datastream.state import ValueStateDescriptor

TIMEOUT_MS = 10_000      # alert after 10 s without a reading

class SilenceDetector(KeyedProcessFunction):
    def open(self, runtime_context: RuntimeContext):
        self.deadline = runtime_context.get_state(
            ValueStateDescriptor("deadline", Types.LONG()))

    def process_element(self, reading, ctx: 'KeyedProcessFunction.Context'):
        timers = ctx.timer_service()
        old = self.deadline.value()
        if old is not None:
            timers.delete_processing_time_timer(old)   # it spoke: cancel
        new = timers.current_processing_time() + TIMEOUT_MS
        timers.register_processing_time_timer(new)
        self.deadline.update(new)

    def on_timer(self, timestamp: int, ctx: 'KeyedProcessFunction.OnTimerContext'):
        self.deadline.clear()
        yield ("missing data", ctx.get_current_key(), timestamp)

# readings.key_by(lambda r: r["device"]).process(SilenceDetector())
```
*A PyFlink sketch of the pattern (not run). The timer service calls are the ones in Flink's Python API reference; the structure follows the CountWithTimeoutFunction example in the Process Function docs.*

**Animation: Toy sensor goes silent after e9: two kinds of timer**
1. Suppose e10 to e12 never come: the last reading is e9, arriving at 22.5 s. Each arrival re-arms the timers (simplified: only arrivals from 13.4 s on are drawn).
2. Processing-time timer: armed at arrival plus 10 s, so after e9 it waits until 32.5 s on the wall clock.
3. Nothing arrives, the wall clock reaches 32.5 s and the timer fires: missing data for sensor A, 10 s after its last reading.
4. An event-time timer at e9's event time plus 10 s (32) needs the watermark to reach 32. After e9 it is 22 - 2 = 20 and only this sensor's readings could raise it, so that timer never fires.

**Predict:** Many sensors share one Kafka partition, so the others keep the watermark moving. Does an event-time timer now detect a silent sensor reliably?

*Answer:* It fires, but at the wrong moment and not always. The alert time now depends on other devices' traffic: if they are slow or bursty, the watermark crawls and the alert is late. And when the silence is shared, a gateway or a whole partition going quiet, nothing moves the watermark and no event-time timer fires at all, which is exactly the case you most need to see. "Nothing has arrived for 10 s" is a statement about the wall clock, so it needs a processing-time timer.

**Animation: A 30 s gateway outage: timeout choice decides false alerts**
1. The gateway from lesson 1's quiz loses its uplink from 40 s to 70 s, then flushes its buffer. The sensors were fine all along; only their readings were delayed.
2. With a 10 s timeout, every sensor behind the gateway raises a missing-data alert at 50 s, then recovers at 70 s when the backlog arrives: false dead alerts for the whole site.
3. With a 45 s timeout the timer would fire at 85 s, but the flush at 70 s re-arms it first. No false alert; the price is that a truly dead sensor is reported 45 s after it stops.

Choosing the timeout is a tradeoff between detection delay and false alerts. It must exceed the device's normal reporting interval with room for jitter, and ideally the outages you expect to ride out. Different device types need different timeouts, so keep it per key (for example in the device metadata that lesson 5 joins in).

Better still, alert on the cause: give the gateway its own retained status topic and Will, and while it reports `offline`, emit one gateway alert instead of one alert per sensor behind it. With a million devices, Flink's docs suggest **timer coalescing**: round the deadline down to a full second, so there is at most one timer per key per second and fewer timers to checkpoint.

> **key:** Missing data is invisible to event-time logic. Use MQTT Keep Alive and a retained Will for connection health, and a per-device processing-time timer, reset by each reading, for data health. Set the timeout above normal gaps and alert on the gateway before its sensors.

**Quiz:** You want an alert when any of 50,000 sensors sends nothing for 2 minutes. Several sensors share each Kafka partition, and whole gateways sometimes go offline together. Which mechanism fits?
A. An event-time window of 2 minutes that emits a count of 0
B. Publishing every reading at MQTT QoS 2 so that none can be lost
C. An event-time timer at the last reading's timestamp plus 2 minutes
D. A processing-time timer per sensor, re-registered at now plus 2 minutes on every reading

*Answer:* D. A processing-time timer per sensor, re-registered at now plus 2 minutes on every reading. A window that receives no readings is never created, so it never emits 0, and QoS only protects messages that are actually sent. An event-time timer waits for the watermark, which stalls when a whole gateway or partition goes quiet. A processing-time timer fires on the wall clock whether or not data arrives.

**Quiz:** Sensor B died at 03:00 and its broker published B's Will (offline, Will Retain set) on devices/B/status. A new dashboard starts at 09:00 and subscribes to devices/+/status. What does it see for B?
A. offline, delivered immediately with RETAIN = 1, because the retained Will replaced the online message
B. Nothing until B publishes again
C. online, because the retained online message from connect time is never replaced
D. offline only if the dashboard connected before 03:00

*Answer:* A. offline, delivered immediately with RETAIN = 1, because the retained Will replaced the online message. Publishing with the retain flag replaces the topic's stored retained message, and a new subscription receives the current retained message at once. The retained Will therefore overwrote online, and any later subscriber learns B is offline without waiting for data.

## Lesson 4: Windows, watermarks and allowed lateness, step by step

A **window** slices an endless stream into finite chunks you can aggregate. The common shapes are **fixed** (tumbling) windows, **sliding** windows that overlap, and **sessions**, which end after a gap of inactivity per key; lesson 7 of the *Stream processing: logs, Kafka, Flink and exactly-once* course treats them in general. We write a window as [0,10): it includes time 0 and excludes time 10. One catch matters for plants and buildings: Flink aligns tumbling and sliding windows to the Unix epoch (midnight UTC, 1 January 1970), so a daily window runs from midnight to midnight UTC, and a local day needs a window offset (Flink's docs use -8 hours for China).

**Animation: Three window shapes over the same 30 s of event time**
1. Tumbling (fixed) windows: fixed size, no overlap, aligned. Every reading belongs to exactly one window: [0,10), [10,20), [20,30).
2. Sliding windows: size 10 s, a new one every 5 s, so they overlap and each reading belongs to 2 windows (drawn on two lanes). Useful for a smooth "last 10 s" metric updated every 5 s.
3. Session windows: no fixed size; a session ends after a gap of inactivity. With a 4 s gap, our readings at 1, 2, 4, ... 22 s form one session and the reading at 27 s (5 s after 22) starts another.

With event-time windows a new question appears: when is window [0,10) complete? A stream processor answers with a **watermark**, its running claim that event time has reached t, so no more readings stamped at or below t are expected. For real devices it is a guess: nobody knows when an offline sensor will reconnect. When the watermark passes a window's end, the window **fires**: it computes its aggregate from its **state**, the readings kept so far, and emits the result.

We use the usual heuristic, a bound $B$ on out-of-orderness (Flink's `forBoundedOutOfOrderness`): the watermark is the largest event time seen minus $B$. Lesson 8 of the *Stream processing: logs, Kafka, Flink and exactly-once* course derives it and shows how it combines across Kafka partitions. On the toy, with whole seconds:

$$
W = \max_{\text{seen}} t_{\text{event}} - B, \qquad \text{fire } [s, s+10) \text{ when } W \ge s + 10, \qquad \text{delete it when } W \ge s + 10 + L
$$
*In words: W is the largest event time seen minus B. Window [s, s+10) fires when W reaches s+10, and its state is deleted when W reaches s+10+L. B is the bound (2 s here); L is the allowed lateness (5 s here), explained next. Simplified: Flink emits watermarks periodically, not per record.*

A reading is **late** if the watermark has already passed its window's end. Flink drops late readings by default (allowed lateness 0). With **allowed lateness** $L$ it keeps the window's state until the watermark passes end plus $L$, and each late reading makes the window fire again with a corrected result. Anything later is dropped, or routed to a **side output**: a second stream that an **operator** (one processing step, such as the window aggregation) emits next to its results.

**Predict:** e6 (t = 9) arrives at processing time 14.0 s, after e5 (t = 13) has pushed the watermark to 11. Window [0,10) has already fired with 4 readings. What happens to e6?

*Answer:* With allowed lateness 0, e6 would be dropped: the watermark (11) is past the window end (10). With allowed lateness 5, the window's state lives until W reaches 15, so e6 is added and the window **fires a second time** with count 5 and mean 20.32 instead of 20.2. Downstream receives two results for the same window and must treat the second as a correction.

**Animation: Tumbling 10 s windows, B = 2 s, allowed lateness 5 s**
1. Rules for this walk-through: watermark W = (max event time seen) minus 2. A window [s, s+10) fires when W reaches s+10; its state is kept until W reaches s+15 (5 s allowed lateness), then deleted.
2. e1 to e4 arrive. e3 (t = 2) is out of order, but W is only 2 when it arrives, far below 10, so it simply joins window [0,10). After e4, max = 8 and W = 6.
3. e5 (t = 13) raises max to 13, so W = 11 and passes 10: window [0,10) fires with e1 to e4: count 4, mean 20.2 C.
4. e6 (t = 9) arrives with W = 11: behind the watermark, so late. But 11 < 10 + 5, so the window still exists. The reading is added and the window fires again: count 5, mean 20.32 C.
5. e7 (t = 16) moves W to 14. e8 (t = 11) is out of order but 14 < 20, so it is on time for window [10,20).
6. e9 (t = 22) moves W to 20. Window [10,20) fires with e5, e7, e8: mean 22.9, max 26.5. Window [0,10) passes 10 + 5 = 15, so its state is deleted.
7. e10 (t = 19) is late (W = 20 is past 20) but within lateness (20 < 25). Window [10,20) fires again: count 4, mean 22.45.
8. e11 (t = 27) moves W to 25, so window [10,20) is now deleted too. Then e12 (t = 7) arrives, 21.6 s after it was measured. Its window was deleted at W = 15: dropped (or sent to a side output).
9. Final tally: 9 on time, 2 late but accepted (e6, e10), 1 dropped (e12). Window [20,30) holds e9 and e11 and will fire only when W reaches 30.

Here each firing carries the full, refined window (count 5, mean 20.32 the second time): the **accumulating** mode, so a consumer must overwrite the earlier result, never add to it. The alternatives are **discarding**, where a firing carries only the readings that arrived since the last one, and **retracting**, which withdraws the old value before sending the new one. Early results before the watermark, and which mode suits which sink, are the subject of the triggers and accumulation lesson in the *Stream processing: logs, Kafka, Flink and exactly-once* course.

> **warn:** Two different knobs, often confused. The bound $B$ moves the watermark (how long to wait before the first result). The allowed lateness $L$ keeps state after that (how long to accept corrections). Raising $B$ delays every result; raising $L$ costs state memory and extra firings but does not delay the first result.

A watermark can be wrong in both directions, too fast (e12 falls behind it) or too slow. For sensors, "too slow" usually means a silent site: an operator's watermark is the minimum over its inputs, tracked per Kafka partition, so a partition that only a dead gateway fed freezes every window downstream until `withIdleness` marks it idle (lesson 8 of the *Stream processing: logs, Kafka, Flink and exactly-once* course covers both cases).

**Predict:** A sensor with a misconfigured clock sends one reading stamped 60 s in the future, between e7 and e8. With B = 2 s, what happens?

*Answer:* The maximum event time jumps to 76 (16 + 60), so W jumps to 74. Window [10,20) fires at once with only e5 and e7, and because W is already past end plus 5, its state and that of [0,10) (which already fired) are deleted immediately. Then e8 (t = 11), e9, e10, e11 and e12 all arrive behind a watermark that is far past their windows' cleanup point: **all dropped**. One bad clock silently discards correct data from every other reading that shares that watermark. Clamp or reject timestamps far ahead of ingestion time before they reach the watermark generator.

**Predict:** Session windows with a 4 s gap split the toy into [1,26) and [27,31). Suppose allowed lateness keeps both alive and a late reading stamped 24.5 s arrives. What happens to the sessions?

*Answer:* It **merges them** into one session, [1,31). The new reading is 2.5 s after 22 and 2.5 s before 27, both within the 4 s gap, so it bridges the two. Flink's docs note exactly this: for session windows, late firings can merge windows, as a late element may bridge the gap between two existing ones, and the merged window fires again. Merging is why a session window needs a merging trigger and a mergeable aggregate: (count, sum) or Welford's (n, mean, M2) combine exactly (lesson 6), a buffered list concatenates, but a stored mean alone cannot be combined correctly without its count.

> **key:** Watermark = the processor's estimate of how far event time has progressed. It decides when a window first fires; allowed lateness decides how long the window can still be corrected; anything beyond is dropped or side-output. Every choice trades latency for completeness.

**Quiz:** Rerun the toy with B = 7 s instead of 2 s (L still 5 s). Which readings are late or dropped?
A. e6 and e10 late, e12 dropped, exactly as before
B. No reading is late, and e12 is still dropped
C. Nothing is late or dropped
D. Every out-of-order reading is dropped

*Answer:* B. No reading is late, and e12 is still dropped. When e6 arrives, max = 13 so W = 6 < 10: on time. When e10 arrives, max = 22 so W = 15 < 20: on time. e12 arrives with W = 27 - 7 = 20, past 10 + 5 = 15: still dropped. The price: window [0,10) now first fires at processing time 22.5 s (when e9 arrives) instead of 13.4 s.

**Quiz:** Readings are keyed by site, and each of 8 sites lands in its own Kafka partition. One site loses its uplink for an hour. Per-minute windows stop producing results for every site. Why?
A. Kafka blocks all partitions when one is empty
B. Allowed lateness is too large
C. Tumbling windows require data from every site
D. The operator's watermark is the minimum over its inputs, and the silent site's partition never advances

*Answer:* D. The operator's watermark is the minimum over its inputs, and the silent site's partition never advances. Watermarks are tracked per partition and combined with a minimum, so the silent partition pins it and no window end is passed. Marking idle inputs (withIdleness) lets the other sites proceed; when the site returns, its backlog may then be late.

## Lesson 5: Joins and keyed state: enrichment, two-sensor joins, bounded state

A raw reading says little on its own: `A, t = 1 s, 20.0`. To be useful it needs context (sensor A's calibration offset, its machine, its units) and often a second sensor (the humidity next to the temperature). Both are **joins**. In a stream both sides are unbounded, so every streaming join must answer one extra question: how long may each element wait in state for a partner?

This lesson covers the two joins sensor pipelines use most, then asks how big per-device state gets and how it is cleaned up: lesson 4's windows, and the running statistics that lesson 6 builds (Welford's mean and variance, three numbers, and an EMA, one number), used here only for their size.

Enrichment with a small, slowly changing table, such as device metadata, uses Flink's **broadcast state** pattern. The metadata stream is broadcast to every parallel task of the operator; each task stores it in a local map, its broadcast state; the readings stream stays keyed by device, and each reading looks up its entry.

Flink's docs set the rules. The broadcast side may write that state and the keyed side may only read it, because tasks do not talk to each other and must all hold the same contents. Updates must not depend on order. Broadcast state lives in memory even with the RocksDB backend (below), and every task checkpoints its own copy.

A lookup uses the entry the task holds when the reading is *processed*, not when it was *measured*, so a replay or a backlog (like e12's) can enrich it differently, breaking lesson 10's rule that replays must be deterministic. For values that change over time, such as calibration offsets, use an event-time temporal join (`FOR SYSTEM_TIME AS OF` in Flink SQL; lesson 17 of the *Stream processing: logs, Kafka, Flink and exactly-once* course).

**Animation: Broadcast state: every task holds the full metadata map**
1. Readings are keyed by device, so each device's readings go to one task. Each task keeps the Welford and EMA state of its own devices.
2. The metadata stream is not keyed: every update is sent to every task, which writes it into its copy of the broadcast state.
3. Reading A, 20.0 C reaches task 1, which reads A's offset from its local map (read-only on this side) and emits 19.7 C with A's location attached.

Correlating two sensors uses Flink's **interval join** (lesson 15 of the *Stream processing: logs, Kafka, Flink and exactly-once* course covers streaming joins in general): a humidity reading b joins a temperature reading a of the same machine when $a.ts + \text{lower} \le b.ts \le a.ts + \text{upper}$. It is an inner, event-time join, the bounds are inclusive, and each pair carries the larger timestamp. Worked example: temperature readings at 7, 8, 9, 11 and 13 s, humidity readings from a sensor on the same machine at 5, 10, 12 and 16 s, and bounds of -2 s and +2 s.

**Animation: Interval join (plus or minus 2 s) versus a 10 s tumbling window join**
1. Two keyed streams for the same machine. Neither side knows when the other's readings will arrive, so both must be buffered in state for a while.
2. Interval join: each temperature reading t matches humidity readings in [t - 2, t + 2]. 7 matches 5; 8 and 9 match 10; 11 matches 10 and 12; 13 matches 12. Six pairs, all within 2 s.
3. Window join with 10 s tumbling windows: pairs only inside [0,10) or [10,20). 9 and 10 are 1 s apart but straddle the boundary, so they never meet; 8 meets 5 instead.
4. The window join also pairs readings that are far apart: 11 with 16 (5 s) and 13 with 10. Nine pairs, two of the six close ones missing. The window edge, not the time gap, decides.

The interval join's state stays bounded: once the watermark passes $a + \text{upper}$, no humidity reading can still match a, so a is dropped, and likewise on the other side. Per machine the buffer is about the reading rate times the interval width plus B. A window join instead keeps each window's readings from both sensors until it fires, plus L. Choose the interval join when "close in time" is what you mean: it is the honest translation of "humidity within 2 s of this temperature".

**Quiz:** A tumbling 10 s window join between temperature and humidity misses a pair at 19.5 s and 20.5 s, only 1 s apart. Why?
A. The watermark dropped the humidity reading as late
B. Window joins pair elements only when both fall in the same window, and 19.5 and 20.5 fall in [10,20) and [20,30)
C. Window joins are outer joins and emit the pair with a null
D. The bounds of a window join are exclusive

*Answer:* B. Window joins pair elements only when both fall in the same window, and 19.5 and 20.5 fall in [10,20) and [20,30). Flink's window join is an inner join over elements that share a key and a window. The window boundary at 20 s separates the two readings regardless of how close they are. An interval join with bounds of -2 s and +2 s pairs them.

Now size the state. Keyed state costs per-key bytes times the number of keys. For 100,000 devices: Welford's (n, mean, M2) plus one EMA value is 4 eight-byte numbers, 32 bytes, so 3.2 MB in total. A window that aggregates incrementally (count, sum, min, max) holds 32 bytes per open window; with 5 s allowed lateness a device has up to 2 open 10 s windows, so 6.4 MB.

Buffering raw readings instead, as Flink does when a window uses a ProcessWindowFunction without an incremental aggregate, costs 16 bytes per reading (timestamp and value) at 1 reading per second: about 15 readings for a 10 s window with 5 s lateness, 24 MB in total, and 3,600 readings for a 1 hour window, 5,760 MB. Flink's docs add that sliding windows store one copy of each element per window it belongs to.

**Animation: Keyed state for 100,000 devices at 1 reading per second**
1. Raw payload only, simplified: real backends add per-entry overhead (serialized keys, object headers; the docs say RocksDB adds 8 bytes per value when TTL is on). Buffering a 1 hour window dwarfs everything else.
2. Replace the buffered 1 hour window by an incremental aggregate (count, sum, min, max): 32 bytes per device, 3.2 MB (40 bytes with M2). Flink's ReduceFunction and AggregateFunction do this.

Devices also disappear: they are decommissioned, renamed or replaced, and their keyed state stays forever unless something removes it. Flink's **state time-to-live (TTL)** handles that: a `StateTtlConfig` gives keyed state an expiry time, with per-entry expiry for lists and maps. By default the timer is refreshed on create and write, expired values are never returned, and they are removed when read and also in the background (incrementally for the heap backend, by a RocksDB compaction filter for RocksDB). TTL is measured in processing time only, and the docs call cleanup best effort. The same tool bounds the dedupe state in lesson 10.

```
from pyflink.common.time import Time
from pyflink.common.typeinfo import Types
from pyflink.datastream.state import ValueStateDescriptor, StateTtlConfig

# Expire a device's statistics 7 days after they were last written
ttl = StateTtlConfig \
    .new_builder(Time.seconds(7 * 24 * 3600)) \
    .set_update_type(StateTtlConfig.UpdateType.OnCreateAndWrite) \
    .set_state_visibility(StateTtlConfig.StateVisibility.NeverReturnExpired) \
    .build()

stats = ValueStateDescriptor("welford", Types.PICKLED_BYTE_ARRAY())
stats.enable_time_to_live(ttl)
```
*PyFlink, adapted from the State TTL example in Flink's docs (not run here). The TTL must exceed the longest normal silence, or a quiet but healthy device loses its statistics.*

Where does keyed state live? Flink's default **HashMapStateBackend** keeps it as objects on the heap: fast, but limited by memory. **EmbeddedRocksDBStateBackend** keeps serialized bytes in RocksDB on local disk: limited by disk instead, with incremental checkpoints, but slower on every access (lesson 10 of the *Stream processing: logs, Kafka, Flink and exactly-once* course compares them).

Rule of thumb from the numbers above: O(1) aggregates for 100,000 devices fit easily on the heap. Long buffered windows for millions of devices need RocksDB, or better, an incremental aggregate.

> **key:** Every streaming join and every keyed state needs a bound. Interval joins bound state by the interval plus the watermark delay; broadcast state copies a small table to every task; TTL removes state of devices that vanished; and incremental aggregates instead of buffered windows keep per-device state at a few dozen bytes.

**Quiz:** A fleet grows to 2 million devices. The job keeps a buffered 1 hour sliding window with a 1 minute slide per device on HashMapStateBackend, and the TaskManagers (Flink's worker processes) run out of memory. What is the most effective fix?
A. Switch to an incremental AggregateFunction so each window holds a few numbers instead of every reading
B. Raise allowed lateness so windows fire less often
C. Lower the checkpoint interval
D. Move device metadata into broadcast state

*Answer:* A. Switch to an incremental AggregateFunction so each window holds a few numbers instead of every reading. Sliding windows store one copy of each reading per window it belongs to: 60 copies here. An incremental aggregate keeps one small accumulator per window instead. Moving to RocksDB would also help with size, at a per-access cost, but it does not remove the 60-fold duplication.

## Lesson 6: Online filtering: EMA as a low-pass, Welford for anomaly flags

Windows give you summaries every few seconds. Many sensor jobs also need per-reading answers: a smoothed value for a dashboard, a flag when a reading is abnormal. In a stream these must be **online**: one pass, constant memory per sensor, an update per reading. You cannot store the history and recompute.

The workhorse smoother is the **exponentially weighted moving average** (EMA, called EWMA in the NIST/SEMATECH e-Handbook of Statistical Methods, a free reference from the US National Institute of Standards and Technology). NIST uses it in **EWMA charts**: control charts that plot the EWMA of a process measurement against control limits to catch small, slow shifts. With smoothing constant $\alpha$ ($0 < \alpha \le 1$), each new reading $x_n$ updates the output $y_n$:

$$
y_n = \alpha\, x_n + (1-\alpha)\, y_{n-1} \quad\Longrightarrow\quad y_n = \sum_{k \ge 0} \alpha (1-\alpha)^k\, x_{n-k}
$$
*In words: new output is alpha times the new reading plus (1 - alpha) times the old output. Unrolling it gives the sum: a reading k steps old has weight alpha (1 - alpha) to the k, so 0.3, 0.21, 0.147, 0.103, ... for alpha = 0.3. NIST notes alpha of 0.2 to 0.3 as common for EWMA charts.*

From the signal processing prereq (lessons 9 and 10): the EMA is exactly its single pole low-pass $y[n] = a_0 x[n] + b_1 y[n-1]$ with $a_0 = \alpha$ and decay $b_1 = 1 - \alpha$, a first-order **IIR** (infinite impulse response) filter. Writing $z^{-1}$ for a one-sample delay gives the transfer function $H(z) = \alpha / (1 - (1-\alpha) z^{-1})$, and evaluating it on the unit circle, $z = e^{i 2\pi f}$, gives the gain $|H(f)|$ at frequency $f$. The squared size of the denominator is $(1 - c\cos 2\pi f)^2 + (c \sin 2\pi f)^2$ with $c = 1 - \alpha$, which expands to $1 - 2c\cos 2\pi f + c^2$, the expression under the root:

$$
H(z) = \frac{\alpha}{1 - (1-\alpha) z^{-1}}, \qquad |H(f)| = \frac{\alpha}{\sqrt{1 - 2(1-\alpha)\cos(2\pi f) + (1-\alpha)^2}}
$$
*f is in cycles per sample. At f = 0, cos is 1, the square root becomes alpha and the gain is 1. At the Nyquist frequency 0.5, cos is -1, the root becomes 2 - alpha and the gain is alpha / (2 - alpha). Higher frequencies shrink more: a low-pass filter.*

As in the prereq (lesson 9), the cutoff of a low-pass filter is taken at the **-3 dB point**, where the gain is $1/\sqrt{2} \approx 0.707$ and half of the signal power passes.

**Animation: EMA frequency response: a first-order low-pass**
1. alpha = 0.3: gain 1 at f = 0 (a constant passes unchanged), falling to 0.707 near 0.057 cycles per sample and to 0.176 at the Nyquist frequency 0.5.
2. alpha = 0.1: heavier smoothing. The -3 dB point drops to about 0.017 cycles per sample, so only very slow changes pass; the cost is lag.
3. alpha = 0.5: lighter smoothing, -3 dB near 0.115 cycles per sample. With alpha = 1 the gain is 1 everywhere: no filtering at all.

**Animation: EMA with alpha = 0.3, updated as each reading arrives**
1. Initialize with the first reading: y = 20.0. Each update is y = 0.3 times the reading plus 0.7 times the old y. The only state is one number.
2. e2 to e4: y moves 30 percent of the way toward each reading: 20.03, 20.111, 20.198.
3. e5 is a spike of 26.5. The EMA rises only to 22.088: 0.3 x 26.5 + 0.7 x 20.198. A low-pass filter attenuates a one-sample jump.
4. After the spike, the EMA decays back toward about 21.3; each step keeps 70 percent of the previous excess. Final value 21.092.

**Predict:** The EMA above ran in arrival order and ended at 21.092. Run the same 12 readings in event-time order instead. Same final value?

*Answer:* No: 21.54 instead of 21.092. The EMA weights recent inputs most, so its output depends on order. In arrival order the last input is e12 (20.6, measured at 7 s); in event order the last is e11 (21.3, measured at 27 s). For a smoother that should reflect the physical signal, feed it event-ordered data (for example per window after the watermark passes), or accept that late readings are applied out of sequence.

Real sensors are not sampled at perfectly even intervals, so a fixed $\alpha$ weights a 3 s gap the same as a 1 s gap. A common fix comes from the continuous first-order low-pass, whose output $y$ moves toward the input $x$ at rate $(x - y)/\tau$. The **time constant** $\tau$ is how long it takes to cover 63 percent of a step. Holding the input constant over a gap of $\Delta t$ and solving this equation, the distance $x - y$ shrinks by the factor $e^{-\Delta t/\tau}$, so the output covers the fraction $1 - e^{-\Delta t/\tau}$ of it. That is exactly an EMA update with $\alpha = 1 - e^{-\Delta t/\tau}$, recomputed for each gap. With $\tau = 3$ s, a 1 s gap gives $\alpha = 0.2835$ and a 3 s gap, one full time constant, gives $0.6321$ (the 63 percent).

For anomaly flags you need the running mean and variance. The textbook one-pass formula, sum of squares minus $n$ times the squared mean, subtracts two large nearly equal numbers. Chan, Golub and LeVeque (a 1979 Stanford report, published at COMPSTAT 1982) point out that this can cause gross cancellation and even negative variances, whereas **updating** formulas add a nonnegative term at each step. Welford's update (1962) is the standard one:

$$
\delta = x_n - \bar{x}_{n-1}, \quad \bar{x}_n = \bar{x}_{n-1} + \frac{\delta}{n}, \quad M_{2,n} = M_{2,n-1} + \delta\,(x_n - \bar{x}_n), \quad s^2 = \frac{M_{2,n}}{n-1}
$$
*In words: delta is the new reading minus the old mean; the mean moves delta / n toward the reading; M2 grows by delta times delta2, where delta2 is the new reading minus the new mean; the two distances point the same way, so the term is never negative. State per sensor: three numbers (n, mean, M2).*

Read the state like this: $M_2$ is the sum of squared distances of the readings from their mean, so $M_2/(n-1)$ is the sample variance $s^2$ and $s$ is the standard deviation. The divisor is $n - 1$, not $n$, because the distances are measured from the sample's own mean, which sits closer to the readings than the true mean does; dividing by $n - 1$ corrects that underestimate.

To flag anomalies, the code computes a **z-score**, $z = (x - \bar{x})/s$ with $\bar{x}$ the running mean: how many standard deviations a new reading sits from the mean so far. After a **warm-up** of 4 readings (with fewer, $s$ means little), it flags a reading whose z-score is above 3. For normally distributed noise about 99.7 percent of readings lie within 3 standard deviations of the mean, so normal readings rarely trip the flag.

**Animation: Welford's update over the first readings**
1. State starts at n = 0, mean = 0, m2 = 0. Reading e1 = 20.0 arrives.
2. First reading: delta = 20.0, mean becomes 20.0, delta2 = 0, so m2 stays 0. One point has no spread.
3. e2 = 20.1: delta = 0.1, mean = 20.05, delta2 = 0.05, m2 = 0.1 x 0.05 = 0.005.
4. e3 = 20.3: delta = 0.25, mean = 20.1333, delta2 = 0.1667, m2 = 0.005 + 0.0417 = 0.0467.
5. e4 = 20.4: delta = 0.2667, mean = 20.2, delta2 = 0.2, m2 = 0.1. Sample variance = 0.1 / 3 = 0.0333, standard deviation 0.1826.
6. e5 = 26.5 arrives. Before updating, check it against the current stats: n = 4 meets the warm-up, z = (26.5 - 20.2) / 0.1826 = 34.5. Flagged as an anomaly.
7. Then update with e5: delta = 6.3, mean = 21.46, delta2 = 5.04, m2 = 0.1 + 31.752 = 31.852. Variance jumps to 7.963 (standard deviation 2.822).
8. After all 12 readings: n = 12, mean = 21.225, m2 = 32.8025, variance 2.982. A two-pass computation gives the same values, in any arrival order.

The flag in the code scores each reading against the statistics of the readings *before* it: e5 is compared with the mean and standard deviation of e1 to e4. The order of check-then-update matters: updating first would let the reading vote on whether it is normal.

Welford state also **merges**. Chan, Golub and LeVeque (1979) give the combination for two partial states $(n_a, \bar{x}_a, M_{2,a})$ and $(n_b, \bar{x}_b, M_{2,b})$, for example from two parallel tasks or two rollup buckets. Worked on e1 to e6, split into halves: e1 to e3 give (3, 20.1333, 0.04667) and e4 to e6 (20.4, 26.5, 20.8) give (3, 22.5667, 23.2867). Then $\delta = 2.4333$, the mean is $20.1333 + 2.4333 \times 3/6 = 21.35$ and $M_2 = 0.04667 + 23.2867 + 2.4333^2 \times 9/6 = 32.215$, exactly what a single pass over all six gives (sample variance 6.443).

$$
n = n_a + n_b, \quad \delta = \bar{x}_b - \bar{x}_a, \quad \bar{x} = \bar{x}_a + \delta\,\frac{n_b}{n}, \quad M_2 = M_{2,a} + M_{2,b} + \delta^2\,\frac{n_a n_b}{n}
$$
*In words: the merged mean moves from mean a toward mean b by the share of points in b; M2 adds both halves' spreads plus a term for how far apart the two means are. This makes variance mergeable across partitions, windows and rollups.*

**Animation: Running standard deviation after each reading**
1. Before the spike the sensor's spread is 0.18 C. One 26.5 reading lifts it to 2.82 C, and it decays only slowly as normal readings accumulate.
2. Masking: after e12 the standard deviation is still 1.73 C, so a new reading of 25.0 C (almost 4 C above normal) scores z = 2.19 and is not flagged. The spike made the detector blind.

> **warn:** Two opposite failure modes. **Masking**: if flagged readings update the stats, one spike inflates the variance and hides later anomalies (above). **Lockout**: if flagged readings are skipped, a genuine level shift is flagged forever; in our data, skipping flagged readings makes e6 to e11 (all near 21 C) score z between 3.3 and 6.6 against a 4-reading warm-up. Real detectors use longer warm-ups, decaying statistics (exponentially weighted mean and variance), or robust measures such as the median.

> **key:** Online operators keep O(1) state per key and update per reading. Mean and variance via Welford are order-independent; the EMA is not. Both are cheap enough to run per sensor in the stream processor.

**Quiz:** You set alpha = 0.05 on a vibration sensor sampled at 100 Hz to remove noise. Operators complain the smoothed signal reacts to real changes too slowly. What is the tradeoff?
A. Small alpha lowers the cutoff frequency: more noise removed, but more lag
B. Small alpha raises the cutoff frequency, so it should react faster; the bug is elsewhere
C. Alpha only affects the DC gain (the gain at zero frequency), not the response time
D. An EMA has no lag because it is computed online

*Answer:* A. Small alpha lowers the cutoff frequency: more noise removed, but more lag. The EMA's gain falls off above a cutoff that shrinks with alpha. Heavy smoothing means the output needs many samples to follow a step: weights decay as (1 - alpha) to the k, so with alpha = 0.05 a step is still about 36 percent unfollowed after 20 samples (0.95 to the power 20 is about 0.36).

**Quiz:** Two parallel tasks each computed Welford state for half of a sensor's readings. Can you get the exact overall variance?
A. No, variance needs all raw values in one place
B. Yes, by averaging the two variances
C. Yes, by combining (n, mean, M2) of both halves with a pairwise merge formula
D. Only if both halves have the same mean

*Answer:* C. Yes, by combining (n, mean, M2) of both halves with a pairwise merge formula. Averaging variances ignores the difference between the two means. Chan, Golub and LeVeque give a merge: M2 = M2a + M2b + delta squared x na x nb / (na + nb), with delta the difference of means. This is what makes mean and variance easy to parallelize across partitions.

## Lesson 7: Three online filters compared: EMA, 1-D Kalman filter, running median

Lesson 6's EMA smooths noise in one multiply-add per reading, but it treats every reading alike: the 26.5 C spike e5 still pulled it to 22.088. Two other online filters are common in sensor pipelines. A **Kalman filter** is built from a model of how fast the true value can change and how noisy the sensor is, and works out from them how much to trust each reading. A **running median** ignores isolated spikes almost entirely. On the toy, the median of the last five readings when e5 arrives is 20.3 C.

This lesson builds the one-dimensional Kalman filter, then measures all three on the same synthetic stream: error, spike damage and lag.

Welch and Bishop's introduction (UNC technical report TR 95-041) starts from the problem Kalman solved in 1960: estimate the state $x$ of a process $x_k = A x_{k-1} + w_{k-1}$ from measurements $z_k = H x_k + v_k$, where $w$ (process noise, variance $Q$) and $v$ (measurement noise, variance $R$) are independent, white and normally distributed. For one temperature sensor take $A = H = 1$: the true temperature is a **random walk** that drifts by noise of variance $Q$ per step, and each reading is the truth plus sensor noise of variance $R$. The filter keeps two numbers per sensor: the estimate $\hat{x}$ and its error variance $P$.

$$
\text{predict: } P^- = P + Q \qquad \text{correct: } K = \frac{P^-}{P^- + R}, \quad \hat{x} \leftarrow \hat{x} + K\,(z - \hat{x}), \quad P = (1-K)\,P^-
$$
*Welch and Bishop's equations for their scalar example. The time update (predict) adds the drift uncertainty Q; the measurement update (correct) moves the estimate toward the reading by the gain K, between 0 and 1, and shrinks P.*

Read the gain as a ratio of doubts. If the estimate is shaky compared with the sensor ($P^-$ large next to $R$), $K$ is near 1 and the filter jumps to the reading. If the sensor is noisy compared with the estimate, $K$ is small and the filter barely moves. $R$ can be measured by logging the sensor while the true value is steady; Welch and Bishop note that $Q$ is harder, because the true value cannot be observed, and is usually tuned.

Their worked example estimates a constant voltage with $Q = 10^{-5}$, $R = 0.01$ and a first guess with $P_0 = 1$. Running those equations: the gain is 0.990 at step 1, 0.103 at step 10 and 0.0312 at step 100, settling at 0.0311. Early on the filter behaves like a running mean (gain near 1/k); later it becomes a fixed-gain EMA, as the report notes that with constant Q and R both P and K stabilize quickly.

**Animation: The 1-D Kalman filter over the toy readings (Q = 0.01, R = 0.04)**
1. Start with the first guess 20.0 C and P = 1: the filter is very unsure. R = 0.04 says the sensor noise has standard deviation 0.2 C, and Q = 0.01 says the true temperature may drift by about 0.1 C per step.
2. e1 = 20.0: P_prior = 1.01, so K = 1.01 / 1.05 = 0.962. The estimate jumps almost all the way to the reading (here it already equals it) and P falls to 0.0385.
3. e2 = 20.1: P_prior = 0.0485, K = 0.548: now the estimate and the reading are trusted about equally. x = 20.0548, P = 0.0219.
4. e3 = 20.3 and e4 = 20.4: K falls to 0.444, then 0.410. Each reading adds information, so P shrinks: 0.0178, then 0.0164. x = 20.2604.
5. e5 = 26.5, the spike: K = 0.397, so the estimate jumps to 22.7403. The filter assumed normal noise; a 6 C glitch is not in its model.
6. e6 = 20.8: K = 0.393, x = 21.9778. The gain is settling near its steady value 0.390 for this Q and R: from here on the filter is an EMA with alpha 0.39.

$$
P^-_\infty = \frac{Q + \sqrt{Q^2 + 4QR}}{2}, \qquad K_\infty = \frac{P^-_\infty}{P^-_\infty + R}
$$
*Steady state: P stops changing when P = (1 - K) P- and P- = P + Q. Substituting P = R P- / (P- + R) gives P-^2 - Q P- - Q R = 0, whose positive root is shown. K depends only on Q / R.*

**Animation: Steady-state Kalman gain against Q / R**
1. Dividing the steady-state equation by R shows K depends only on r = Q / R. A sensor much noisier than the drift (small r) gets a small gain: heavy smoothing.
2. Q / R = 0.05 gives K = 0.2 exactly, the alpha used in the lab below. A fixed-Q Kalman filter is an EMA whose alpha was derived from two variances instead of guessed.

The **running median** keeps the last $w$ readings per sensor and outputs their median. It is not a linear filter, so it has no frequency response like the EMA's, but it has a property no linear filter has: a spike that occupies fewer than half of the window cannot move the output to the spike's value. The cost is a buffer of $w$ readings per sensor (still O(1) per key) and a lag: a causal median of 5 follows a step only once 3 of the 5 readings are past it, 2 samples late. Here the median is used as a filter; scoring anomalies against the median and the MAD (median absolute deviation: the median of the readings' distances from their median) is a separate topic, taught in lesson 1 of the anomaly-detection course, an optional pointer outside this course's prerequisites.

```
import math, random
random.seed(3)
N = 600                                     # 1 reading per second
truth = [20 + 0.5 * math.sin(2 * math.pi * k / 300)
         + (2.0 if k >= 300 else 0.0) for k in range(N)]   # step at 300 s
z = [x + random.gauss(0, 0.2) for x in truth]               # noise sd 0.2
spikes = sorted(random.sample(range(10, N), 6))
for k in spikes:
    z[k] += 5.0                                             # glitches

def ema(xs, a=0.2):
    y, out = xs[0], []
    for x in xs:
        y = a * x + (1 - a) * y; out.append(y)
    return out

def kalman(xs, Q=0.002, R=0.04):            # random walk: A = H = 1
    x, P, out = xs[0], 1.0, []
    for zk in xs:
        P = P + Q                           # predict: uncertainty grows
        K = P / (P + R)                     # gain: trust in the reading
        x = x + K * (zk - x)                # correct
        P = (1 - K) * P
        out.append(x)
    return out

def median(xs, w=5):                        # last w readings only
    return [sorted(xs[max(0, i - w + 1):i + 1])[min(i, w - 1) // 2]
            for i in range(len(xs))]

def score(y):
    rmse = math.sqrt(sum((a - b) ** 2 for a, b in zip(y, truth)) / N)
    spike = max(abs(y[k] - truth[k]) for k in spikes)
    lag = next(i for i in range(300, N) if y[i] > truth[i] - 0.2) - 300
    return f"rmse {rmse:.3f}  worst spike error {spike:.2f}  step lag {lag:2} s"

for name, y in [("raw", z), ("EMA a=0.2", ema(z)), ("Kalman", kalman(z)),
                ("median 5", median(z)), ("median 5 + EMA", ema(median(z)))]:
    print(f"{name:15} {score(y)}")
```
*Lab: a 600 s synthetic stream (sine plus a 2 C step at 300 s, noise standard deviation 0.2 C, six +5 C glitches) through all three filters. Standard library only.*

Output (seeded, so it reproduces exactly):

```
raw             rmse 0.535  worst spike error 5.10  step lag  0 s
EMA a=0.2       rmse 0.212  worst spike error 1.06  step lag 10 s
Kalman          rmse 0.212  worst spike error 1.06  step lag 10 s
median 5        rmse 0.162  worst spike error 0.19  step lag  2 s
median 5 + EMA  rmse 0.183  worst spike error 0.12  step lag 12 s
```

**rmse** is the root mean square error against the truth over all 600 s, **worst spike error** the largest error at a glitch, and **step lag** the seconds until the output comes within 0.2 C of the truth after the step.

**Animation: Same stream, five outputs**
1. Root mean square error in C. EMA and Kalman are identical: with Q = 0.002 and R = 0.04 the gain settles at 0.2, the EMA's alpha. The median wins because this stream has glitches.
2. Worst error at a glitch in C. A linear filter passes a fixed fraction of every spike: alpha = 0.2 lets 1 C of a 5 C spike through. The median removes it; median then EMA leaves 0.12 C.
3. Step lag in seconds. Smoothing costs delay: 10 s for the EMA and Kalman, 2 s for the median, 12 s for both in series. A spike detector fed by the smoothed value inherits this delay.

```
# Q sets the steady-state gain; with Q = 0.002 and R = 0.04 it is 0.2,
# the same as the EMA above, so after warm-up the two filters coincide.
for Q in [0.0002, 0.002, 0.02]:
    Pm = (Q + math.sqrt(Q * Q + 4 * Q * 0.04)) / 2   # steady predicted P
    print(f"Q {Q:<6}  steady gain {Pm / (Pm + 0.04):.3f}  "
          f"{score(kalman(z, Q=Q))}")

# What the Kalman filter adds: gaps. Scale Q by the time since the last
# reading, so after a silence the filter trusts the next reading more.
def kalman_dt(readings, q=0.002, R=0.04):
    (t0, x), P, out = readings[0], 1.0, []
    for t, zk in readings:
        P += q * (t - t0); t0 = t
        K = P / (P + R); x += K * (zk - x); P *= 1 - K
        out.append((t, round(K, 3), round(x, 2)))
    return out

gap = [(k, z[k]) for k in range(280, 300)] + [(k, z[k]) for k in range(330, 334)]
for t, K, x in kalman_dt(gap)[-6:]:
    print(f"t {t}  gain {K}  estimate {x}  truth {truth[t]:.2f}")
est = kalman_dt(gap)[19][2]                    # estimate at t = 299
print("fixed gain 0.2 at t 330:", round(est + 0.2 * (z[330] - est), 2))
```
*Continue in the same file: tuning Q, and what the Kalman filter adds for gaps.*

Output:

```
Q 0.0002  steady gain 0.068  rmse 0.281  worst spike error 0.51  step lag 42 s
Q 0.002   steady gain 0.200  rmse 0.212  worst spike error 1.06  step lag 10 s
Q 0.02    steady gain 0.500  rmse 0.311  worst spike error 2.57  step lag  2 s
t 298  gain 0.2  estimate 19.88  truth 19.98
t 299  gain 0.2  estimate 19.85  truth 19.99
t 330  gain 0.636  estimate 21.41  truth 22.29
t 331  gain 0.407  estimate 21.82  truth 22.30
t 332  gain 0.314  estimate 21.98  truth 22.31
t 333  gain 0.267  estimate 22.14  truth 22.32
fixed gain 0.2 at t 330: 20.34
```

Raising Q raises the gain: less lag, more noise and spike damage, and the reverse for small Q. The Kalman filter earns its place on irregular streams. Scaling Q by the time since the last reading makes P grow during a gap, so after 30 s of silence (which here hides the 2 C step) the next reading gets gain 0.636 and the estimate jumps to 21.41 C, where a fixed alpha of 0.2 reaches only 20.34 C. Lesson 6's $\alpha = 1 - e^{-\Delta t/\tau}$ is the same idea for the EMA.

> **warn:** Misconception: "the Kalman filter is optimal, so it handles glitches". It is optimal only for the noise it models, independent white noise with known variances; a +5 C glitch is not that noise, and the filter moved 1.06 C toward it, like the EMA. Put a running median, or a spike check against the median, in front of it. Kalman filters with several state variables, such as position and velocity for tracking, are beyond this course.

> **key:** EMA: one number per sensor, fixed gain, guess alpha. 1-D Kalman: two numbers, gain derived from Q and R, adapts during warm-up and after gaps, steady state equals an EMA. Running median: w numbers, removes spikes, lags by about half the window. Measure error, spike damage and lag on your own data.

**Quiz:** A vibration sensor's readings are mostly clean but a loose connector produces single-sample spikes of 10 times the signal. Alerts must fire within 2 samples of a real level change. Which online filter fits best?
A. An EMA with alpha 0.05
B. A Kalman filter with very small Q
C. A running median of 3 or 5 readings
D. No filter: alert on the raw value

*Answer:* C. A running median of 3 or 5 readings. Single-sample spikes occupy less than half of a 3 or 5 reading window, so the median removes them, and its lag is 1 or 2 samples. A small alpha or small Q damps the spikes only by lagging every real change by tens of samples, and raw values alert on every glitch.

**Predict:** A 1-D Kalman filter with fixed Q and R runs on a sensor that reports once per second without gaps. After a few hundred readings, how does its output differ from an EMA with alpha equal to the steady-state gain?

*Answer:* It does not, apart from rounding. With constant Q and R, P and K converge to fixed values (Welch and Bishop note this), and the correct step $\hat{x} + K(z - \hat{x})$ is then exactly the EMA update with alpha = K. In the lab the two filters give identical errors. The Kalman filter differs only while P is still converging, after gaps when Q is scaled by elapsed time, or when R changes per reading.

## Lesson 8: Resampling irregular readings onto a time grid

Readings rarely arrive on a neat grid. Devices jitter, skip readings, or report only when the value changes. Many consumers need exactly one value per interval: a join of two sensors with different rates, a feature vector for a model, a chart with one point per minute. **Resampling** turns irregular readings into a regular grid, and it raises two questions a rollup does not: what is the value *between* readings, and what if there is no reading at all?

Tiny example: the toy's readings in [0,10) are at 1, 2, 4, 7, 8 and 9 s. A 1 s grid needs a value at 3, 5 and 6 s, where nothing was measured.

Two interpolation rules cover most cases. TimescaleDB's `time_weight` docs name them. **LOCF** (last observation carried forward) "fills in the gap by assuming that the value remains constant until the next value is seen", and is most useful "when a measurement is taken only when a value changes": setpoints, valve states, counters. **Linear** "fills in missing data by interpolating linearly between the start and end points of the gap", the right default for slowly varying physical quantities such as temperature.

LOCF uses only the past, so a stream can emit it at once. Linear needs the *next* reading, so a stream must wait for it: one more source of latency.

**Animation: Putting the toy's 0-10 s readings on a 1 s grid**
1. Six readings in event-time order, three empty grid points. (e12, the reading at 7 s, is included: the database has it even though the stream dropped it.)
2. LOCF repeats the last reading: 3 s takes 20.3 (from 2 s); 5 and 6 s take 20.1 (from 4 s). A staircase: right for a setpoint, slightly off for a temperature that was rising toward 20.6.
3. Linear draws straight lines: 3 s is halfway from 20.3 to 20.1, so 20.2; 5 and 6 s lie a third and two thirds of the way from 20.1 to 20.6: 20.267 and 20.433.

The same choice changes averages. A plain bucket mean gives every reading equal weight, however long it stood for. A **time-weighted average** weights each value by how long it held, which is the integral of the interpolated signal divided by the duration. With LOCF the integral is a sum of rectangles; with linear interpolation it is the trapezoid rule (TimescaleDB accepts `trapezoidal` as an alias for `linear`).

$$
\bar{x}_{\text{LOCF}} = \frac{\sum_i x_i\,(t_{i+1} - t_i)}{t_n - t_1}, \qquad \bar{x}_{\text{linear}} = \frac{\sum_i \tfrac{1}{2}(x_i + x_{i+1})(t_{i+1} - t_i)}{t_n - t_1}
$$
*Sums run over consecutive pairs of readings, from the first reading at t_1 to the last at t_n. In words: each value, or each pair's midpoint, is weighted by the time until the next reading.*

Worked on the toy's [0,10) bucket, over the 8 s from the first reading (1 s) to the last (9 s); an average over the whole bucket would also need the last value before it and, for linear, the first value after it, which is what TimescaleDB Toolkit's `interpolated_average` takes. The plain mean of the six readings is 20.367. LOCF: 20.0 for 1 s, 20.3 for 2 s, 20.1 for 3 s, 20.6 for 1 s and 20.4 for 1 s, a total of 161.9 over 8 s, so **20.2375**. Trapezoids: 20.15 + 40.4 + 61.05 + 20.5 + 20.6 = 162.7 over 8 s, so **20.3375**. The plain mean overweights the cluster of readings at 7 to 9 s; LOCF weights 20.1 heavily because it stood for 3 s.

**Predict:** A device reports only on change. In [0,10) it sends 20.0 at 0 s, then 24.0, 24.2, 24.1 and 23.9 at 5, 5.5, 6 and 6.5 s during a brief excursion, and 20.0 again at 7 s, where it stays. Plain mean of the six readings versus the LOCF time-weighted mean over [0,10)?

*Answer:* Plain mean: (20.0 + 24.0 + 24.2 + 24.1 + 23.9 + 20.0) / 6 = **22.7**. Time-weighted with LOCF: 20.0 for 5 s, the four excursion values for 0.5 s each (2 s in total), 20.0 for the last 3 s: (100 + 48.1 + 60) / 10 = **20.81**. The device sends more often while the value changes, so a burst of fast samples biases the plain mean toward the burst. For report-on-change and irregular sensors, use time weighting.

Gaps need a policy too. TimescaleDB's `time_bucket_gapfill` creates a row for every bucket, and "if you don't provide a gapfilling algorithm, such as locf or interpolate, gaps are left as NULL". NULL is often the honest answer. Carrying 21.4 C forward through the dead sensor of lesson 3 would draw a flat, healthy-looking line for an hour.

A common rule is a **maximum gap**: interpolate or carry a value forward only across gaps up to a limit tied to the sensor's normal interval (say 3 missed readings), and emit NULL beyond it. Combine it with lesson 3's health signal: if the device or its gateway was offline, mark the bucket as missing, not filled.

```
-- One row per sensor per minute, gaps filled two ways (TimescaleDB)
SELECT
  time_bucket_gapfill('1 minute', time) AS minute,
  sensor_id,
  avg(temperature)              AS raw_avg,      -- NULL in empty buckets
  locf(avg(temperature))        AS carried,      -- last value carried forward
  interpolate(avg(temperature)) AS linear        -- straight line across gap
FROM sensor_data
WHERE time >= now() - INTERVAL '1 day'
  AND time <  now()            -- gapfill needs both bounds
GROUP BY minute, sensor_id
ORDER BY minute;

-- Time-weighted mean per minute instead of a plain mean
SELECT time_bucket('1 minute', time) AS minute, sensor_id,
       average(time_weight('Linear', time, temperature)) AS tw_mean
FROM sensor_data
GROUP BY minute, sensor_id;
```
*Adapted from TimescaleDB's time_bucket_gapfill and time_weight examples (not run here). Use the plain avg only for regularly sampled sensors.*

Aligning two sensors with different rates: put each on the shared grid with its own rule (LOCF for a valve state, linear for temperature, both with a maximum gap), then join on the grid timestamp. Alternatively join the raw streams with lesson 5's interval join and resample afterwards. Either way, record which values were measured and which were filled, so a model does not learn from invented data.

Finally, a warning from the prereq. A bucket mean is a low-pass filter (a boxcar, the plain average of the samples in the bucket) followed by **decimation**: keeping one value per bucket. Downsampling 1 s readings to 1 minute moves the Nyquist frequency to one cycle per 120 s, and the boxcar suppresses faster components only partly. A 50 s oscillation of amplitude 1, averaged per minute, comes out as a fake 300 s wave of amplitude about 0.15. For vibration and other fast signals, use a proper anti-alias filter and polyphase resampling, as lessons 1 and 11 of signal-processing-basics show, and keep max and min next to the mean.

> **key:** Resampling is a modeling decision: LOCF for values that hold until changed, linear for smooth physical quantities, time weighting for irregular or report-on-change data, NULL beyond a maximum gap, and an anti-alias filter before decimating fast signals.

**Quiz:** A valve reports open (1) or closed (0) only when it changes. It reported 1 at 10:00:00 and 0 at 10:00:45. What should the 1 minute grid value for 10:00 be if you want the fraction of time open?
A. 0.5, the plain mean of the two reports
B. 0.75, the LOCF time-weighted mean over the minute
C. 0.375, the linear time-weighted mean over the minute
D. NULL, since only two readings arrived

*Answer:* B. 0.75, the LOCF time-weighted mean over the minute. The valve was open for 45 of 60 s, so the LOCF time-weighted mean, 0.75, is the fraction of time open. Linear interpolation would invent half-open states between reports, and the plain mean ignores how long each state lasted.

**Quiz:** A dashboard shows a perfectly flat temperature for a sensor overnight. The resampling job uses locf() with no limit. What is the most likely explanation, and the fix?
A. The temperature really was constant; LOCF is exact
B. Linear interpolation would have shown the true curve
C. The watermark held the window open all night
D. The sensor stopped reporting and LOCF carried its last value forward; cap the gap and emit NULL beyond it

*Answer:* D. The sensor stopped reporting and LOCF carried its last value forward; cap the gap and emit NULL beyond it. LOCF without a limit fills any gap, however long, with the last value: a dead sensor looks healthy. A maximum gap, and lesson 3's missing-data alert, show the outage instead of hiding it. Linear interpolation across the gap would invent data too.

## Lesson 9: Downsampling, retention and compressing raw sensor data

Raw sensor data is large and its value decays: you need every reading from the last hour to debug a device, but only per-minute summaries from last year. Time-series databases build this in. InfluxDB, an open-source time-series database, has a guide for its version 1 that pairs **retention policies** (delete data older than a duration) with **continuous queries** that periodically aggregate and write results elsewhere. Its example keeps 10 second data for two hours and 30 minute means for 52 weeks.

TimescaleDB, a time-series extension of PostgreSQL, offers **continuous aggregates**: materialized aggregates (query results computed ahead of time and stored as a table), typically grouped with `time_bucket`, a function that rounds each timestamp down to the start of its fixed-size bucket. They are refreshed automatically in the background and incrementally: changes to older data invalidate only the affected buckets, which are then recomputed. They can be stacked: minute **rollups** (tables of per-bucket summaries) feeding hourly ones. Unlike a stream window, a database bucket has no watermark, so a late reading like e12 still updates its bucket at the next refresh, as long as that bucket lies inside the refresh policy's window (its start_offset says how far back from now each refresh looks).

**Animation: Downsampling 12 raw rows into 10 s rollups**
1. The database stores all 12 readings by event time, including e12 (20.6): an insert has no watermark, so late data still lands in its bucket. Buckets 0-10 s, 10-20 s, 20-30 s hold 6, 4 and 2 readings.
2. A rollup keeps a few numbers per bucket: count 6, 4, 2; mean 20.367, 22.45, 21.35. The 0-10 s mean differs from the stream job's 20.32 because the stream dropped e12.
3. Keep min and max too. The 10-20 s mean of 22.45 hides that one reading hit 26.5; the max preserves the spike after the raw rows are gone.
4. Retention then deletes the raw rows after a short period while rollups are kept much longer. 12 rows became 3; at one reading per second per sensor, a 10 s rollup has 10x fewer rows, a 1 minute rollup 60x fewer.

> **tip:** Store mergeable parts (count, sum, min, max, and M2 if you need variance), not just the mean. The mean of the first two rollups above is (20.367 + 22.45) / 2 = 21.408, but the true mean of those 10 readings is (6 x 20.367 + 4 x 22.45) / 10 = 21.2. Weighting by count needs the count.

A rollup bucket mean is also a filter: an average over the bucket followed by keeping one value per bucket. Lesson 8 showed what that does to irregular samples and fast signals (time weighting, aliasing), so roll up from data that was resampled with care, and keep min and max for the extremes.

Before rollups, the raw points themselves need storing compactly. Facebook's Gorilla paper (Pelkonen et al., VLDB 2015) stores each point as a 64-bit timestamp and a 64-bit double, 16 bytes, and compresses each series with two tricks.

**Timestamps: delta of deltas.** Most series report at a fixed interval, so the paper stores $D = (t_n - t_{n-1}) - (t_{n-1} - t_{n-2})$. Deltas of 60, 60, 59 and 61 s give D = 0, -1 and 2. D = 0 is stored as a single 0 bit; D in [-63, 64] as the bits 10 plus 7 bits; larger ranges use longer codes. The paper reports that about 96 percent of its timestamps compress to one bit. A 1 Hz sensor with steady timing costs about 1 bit per timestamp; the toy's irregular event times 1, 2, 4, 7, 8, 9 give D = 1, 1, -2, 0.

**Values: XOR with the previous value.** If two doubles are close, their sign, exponent and first mantissa bits match, so their bitwise XOR is mostly zeros. An XOR of zero (same value) is stored as one 0 bit. Otherwise a 1 bit, then either 0 and the meaningful bits, reusing the previous value's window of leading and trailing zeros, or 1, 5 bits giving the number of leading zeros, 6 bits giving the length of the meaningful part, and the meaningful bits themselves.

In Facebook's data about 51 percent of values took a single bit, 30 percent the reuse case (26.6 bits on average) and 19 percent the new-window case (36.9 bits on average). With 2 hour blocks, the paper reports an average of **1.37 bytes per point**, a 12x reduction from 16 bytes.

**Animation: Bits to store the second of two readings with Gorilla's XOR step**
1. A raw double is 64 bits. Repeating a value costs 1 bit. 20.0 then 20.5 differ in a single mantissa bit (16 leading zeros, 47 trailing): 2 + 5 + 6 + 1 = 14 bits.
2. Decimals hurt: 0.1 has no exact binary form, so 20.1's mantissa is a long repeating pattern. Its XOR with 20.0 has 44 meaningful bits: 57 bits, barely below 64. Noisy decimals like 20.27 after 20.13: 58.
3. Store the same readings as whole centi-degrees (2000.0, 2010.0, as doubles): the XOR has 3 meaningful bits, 16 bits in total. The paper notes integer values compress especially well.

**Predict:** A temperature sensor reports with 0.01 C resolution but its last digit is pure noise. Will Gorilla-style compression do well on it, and what cheap change helps most?

*Answer:* Poorly: each value differs from the last in the noisy low digits, and decimal fractions fill the mantissa with meaningful bits, about 57 to 58 bits per value in the examples above. Two changes help. Round to the resolution you trust, for example 0.1 C, so repeats (1 bit) become common. And store fixed-point integers (centi-degrees) so the XOR touches only a few bits. Compression rewards slowly changing, quantized values and punishes noise, so filter or round before storing if the noise carries no information.

**Quiz:** Which design gives the most useful long-term history for detecting rare overheating at the lowest storage cost?
A. Keep raw readings forever
B. Keep raw data for days and 1-minute rollups with count, mean, min and max for years
C. Keep only 1-hour means for years
D. Keep only the latest reading per sensor

*Answer:* B. Keep raw data for days and 1-minute rollups with count, mean, min and max for years. Short raw retention covers debugging, and long-lived rollups with min and max keep the extremes that a mean hides, at a fraction of the rows. Hourly means alone would average away a 30 second overheat.

**Quiz:** You store 1 reading per second per sensor as raw doubles with Gorilla-style compression. Values are given to two decimals and the last digit is noise. Which change shrinks storage most without losing real information?
A. Switch the timestamps to millisecond resolution
B. Store each value as a decimal string
C. Round to one decimal and store values as integer tenths, so repeats and small XORs become common
D. Compress the timestamps with plain deltas instead of delta of deltas

*Answer:* C. Round to one decimal and store values as integer tenths, so repeats and small XORs become common. Noisy decimal fractions fill the mantissa, so most values cost close to 64 bits after XOR. Rounding to the trusted resolution creates exact repeats (1 bit each) and integer-valued doubles XOR to a few meaningful bits. Finer timestamps and plain deltas make timestamps larger, not smaller.

> **key:** Two levers keep sensor storage small. Compress raw points (delta-of-delta timestamps, XOR-encoded values: about 1.37 bytes per point in Gorilla's data, much worse for noisy decimals, where newer codecs such as Chimp, VLDB 2022, and ALP, SIGMOD 2024, do better) and keep them briefly; keep rollups of mergeable parts (count, sum, min, max, M2) for years.

## Lesson 10: End-to-end exactly-once: transactional sinks and deduplication

Lesson 2 showed MQTT QoS 1 delivering a reading twice, lesson 4 showed a window firing twice, and lesson 9's rollups assume each reading is counted once. This lesson recalls what Kafka and Flink promise, then focuses on what they cannot fix: duplicates created before the pipeline's guarantees begin, and which guarantee each hop of a sensor pipeline has.

The vocabulary, from Kafka's design docs: **at most once** (commit the read position, then process: may lose), **at least once** (process, then commit: may redeliver; Kafka's default) and **exactly once**, meaning each record's *effect* happens once. Inside Kafka that comes from the **idempotent producer** (the broker drops a producer's own retried duplicates) and **transactions**, which make output records and the consumer's new offsets visible together; readers must set `isolation.level=read_committed`. Inside Flink it comes from **checkpoints**: snapshots of all operator state plus source offsets, restored with a rewind after a failure, so state reflects each reading once. The *Stream processing: logs, Kafka, Flink and exactly-once* course explains this machinery step by step.

Effects *outside* Flink, such as rows in a database, are another matter. The operator that writes results out is the **sink**. An **upsert** (update or insert) writes a row by key, replacing any existing row with the same key.

**Animation: Crash and replay: at-least-once vs exactly-once output**
1. The job reads sensor records from offset 40 and checkpoints its state together with the source offset.
2. It reads 50-59, fires window [10,20) and writes count 4, mean 22.45 to the sink. Then it crashes before the next checkpoint completes.
3. Recovery restores the last checkpoint (offset 50) and rewinds the source. Records 50-59 are processed again and the window fires again.
4. With a plain append (INSERT) the sink now has two rows for the same window: at-least-once. An upsert keyed by (sensor, window) or a transactional sink that commits only with the checkpoint makes the effect happen once.

A **transactional sink** commits together with the checkpoint. Flink's `KafkaSink` with `DeliveryGuarantee.EXACTLY_ONCE` pre-commits a Kafka transaction when the checkpoint reaches the sink and commits it once the checkpoint completes, a two-phase commit. The price is visibility: Flink's Kafka connector docs say it "delays record visibility effectively until a checkpoint is written". With a 60 s checkpoint interval, a rollup produced just after a checkpoint waits up to about 60 s, plus the checkpoint's own duration, before a read_committed reader sees it, and `transaction.timeout.ms` must stay well above the longest checkpoint plus restart time, or Kafka may expire the transaction and lose the data.

The alternative is an **idempotent sink**: upsert each result by a deterministic key such as (sensor, window). A replay recomputes the same result for the same key and overwrites it, so an at-least-once pipeline still converges to exactly one row per window, and results are visible immediately. It needs deterministic results: a value that depends on processing time or arrival order changes on replay.

**Predict:** MQTT QoS 1 delivered e7 (21.2 C) twice into window [10,20), and the job does not deduplicate. Using the final accepted set e5, e7, e8, e10, what mean does the window report?

*Answer:* Count 5 instead of 4, mean (26.5 + 21.2 + 21.2 + 21.0 + 21.1) / 5 = **22.2** instead of 22.45. Checkpoints cannot fix this: the duplicate entered *before* the pipeline's exactly-once boundary, so to the job it is a distinct record. Only deduplication on a reading id (device id plus a per-device sequence number) removes it.

Duplicates created upstream need **deduplication by id**: give every reading a per-device sequence number at the source, and drop a (device id, sequence number) already seen. In Flink that is keyed state per device holding recent ids, with a TTL (lesson 5) that exceeds the longest redelivery delay, for example the longest time a device can stay offline holding unacknowledged QoS 1 messages. A TTL too short lets late redeliveries through; one too long only costs memory.

```
# Window [10,20) of the toy as delivered by MQTT QoS 1: e7 arrives twice
arrivals = [  # (device, seq, event time s, value C, arrival s)
    ("A", 5, 13, 26.5, 13.4), ("A", 7, 16, 21.2, 16.3),
    ("A", 7, 16, 21.2, 16.9),                    # redelivery, DUP=1
    ("A", 8, 11, 21.0, 17.0), ("A", 10, 19, 21.1, 23.5)]

def dedupe(records, ttl=60.0):
    seen = {}                                    # (device, seq) -> expiry
    for dev, seq, t, v, now in records:
        for k in [k for k, exp in seen.items() if exp <= now]:
            del seen[k]                          # TTL: forget old ids
        if (dev, seq) in seen:
            continue                             # duplicate: drop it
        seen[(dev, seq)] = now + ttl
        yield dev, seq, t, v

def mean(xs):
    return round(sum(xs) / len(xs), 3)

raw = [r[3] for r in arrivals]
clean = [r[3] for r in dedupe(arrivals)]
print("without dedupe:", len(raw), "readings, mean", mean(raw))
print("with dedupe:   ", len(clean), "readings, mean", mean(clean))
```
*Plain Python version of the dedupe step, run on the e7 duplicate from the predict above. Output:
without dedupe: 5 readings, mean 22.2
with dedupe:    4 readings, mean 22.45*

> **key:** Checkpoints, transactions and upserts make the pipeline exactly-once from Kafka onward. They cannot remove a duplicate that entered before that, such as an MQTT QoS 1 redelivery: to the job it is a distinct reading. Give every reading a per-device sequence number and drop (device id, sequence number) pairs already seen, with a TTL longer than the longest redelivery delay.

Which hop gives what, and what to add:

- **Sensor to MQTT broker**: QoS 0 can lose, QoS 1 can duplicate, QoS 2 is exactly once for that hop only. Add sequence numbers at the device.
- **Broker to Kafka bridge**: at-least-once only if it acknowledges each MQTT message after Kafka has acknowledged the record; acknowledging first makes it at-most-once, and MQTT 5 shared subscriptions (`$share/group/topic`) let several bridge instances split the load. Dedupe downstream: an idempotent producer only stops the bridge's own Kafka retries from adding copies, not MQTT redeliveries or a bridge restart.
- **Kafka**: idempotent producer and transactions give exactly once inside Kafka; readers need read_committed.
- **Flink state**: exactly once through checkpoints and replay.
- **Sink**: transactional (two-phase commit, delayed visibility) or idempotent upsert (immediate, needs a deterministic key). A plain append is at-least-once.

> **warn:** Misconception: "QoS 2 at the device makes the pipeline exactly-once". MQTT QoS covers one hop. The bridge, Kafka producer, stream job and sink each need their own guarantee, and a single at-least-once hop reintroduces duplicates.

**Quiz:** Your sink appends one row per window firing. With allowed lateness 5 s, window [0,10) fires at count 4 and later at count 5. A dashboard sums all rows per window. What goes wrong and what fixes it?
A. The window is counted as 4 + 5 = 9 readings; write with an upsert keyed by (sensor, window) since firings are accumulating
B. Nothing; the second firing contains only the late reading
C. Late firings are never sent to sinks
D. The fix is to set allowed lateness higher

*Answer:* A. The window is counted as 4 + 5 = 9 readings; write with an upsert keyed by (sensor, window) since firings are accumulating. In accumulating mode each firing is the full refined result, so appending both rows double counts. Overwrite by window key, or use discarding mode and have the consumer add deltas, or emit retractions.

**Quiz:** A bridge from MQTT to Kafka sends each device its PUBACK as soon as a reading arrives, then produces the reading to Kafka. It crashes with 200 readings acknowledged but not yet in Kafka. What does this hop guarantee?
A. Exactly once
B. At least once
C. At most once: the devices discarded those readings after the PUBACK, so they are lost
D. Exactly once, if the devices publish at QoS 2

*Answer:* C. At most once: the devices discarded those readings after the PUBACK, so they are lost. Acknowledging before the next hop has the data is the at-most-once pattern: the sender forgets the message, the bridge loses it. Acknowledge only after Kafka has acknowledged the record (at least once) and dedupe downstream. QoS 2 protects the device-to-bridge hop only.

**Quiz:** A Flink job writes per-minute sensor rollups to Kafka with DeliveryGuarantee.EXACTLY_ONCE and a 5 minute checkpoint interval. A dashboard reading with read_committed shows each minute up to about 5 minutes late. What is happening, and what is a reasonable fix?
A. Kafka transactions are slow; switch the dashboard to read_uncommitted to see aborted data too
B. Allowed lateness delays every window by 5 minutes
C. Results become visible only when the checkpoint commits the transaction; shorten the checkpoint interval, or feed the dashboard from an idempotent upsert keyed by (sensor, minute)
D. The watermark is 5 minutes behind

*Answer:* C. Results become visible only when the checkpoint commits the transaction; shorten the checkpoint interval, or feed the dashboard from an idempotent upsert keyed by (sensor, minute). The exactly-once Kafka sink commits its transaction on each checkpoint, so visibility waits for the next checkpoint. Shorter intervals cut the delay at the cost of more checkpoint work. An upsert by a deterministic key gives correct, immediately visible values with at-least-once delivery. Reading uncommitted data brings back duplicates.

## Lesson 11: Build it: an event-time pipeline in about 150 lines of Python

Time to run everything. This lab is a small simulator in six parts, about 150 lines of plain Python 3 (standard library only). Paste the parts in order into one file, `pipeline.py`, and run it; the whole file runs in well under a second. It replays a generated stream of 3,000 readings and the course's 12-reading toy through the stages of lessons 4 and 10: bounded-out-of-orderness watermark, tumbling windows with allowed lateness, a timestamp sanity clamp, dedupe by (device, sequence number) and an upsert sink. Then it adds clock skew, a crash between checkpoints, and a bounded queue.

```
import random
from collections import defaultdict

def make_stream(n_dev=5, secs=600, seed=1, skew=None, dup_p=0.0):
    """One reading per device per second. Returns records in arrival order."""
    rng = random.Random(seed)
    skew = skew or {}
    recs = []
    for d in range(n_dev):
        for s in range(secs):
            t_true = s + rng.random()               # when it was measured
            delay = rng.expovariate(1 / 0.3)         # network, mean 0.3 s
            if rng.random() < 0.05:
                delay += rng.uniform(2, 8)           # a retry or a slow hop
            arrival = t_true + delay
            if d == 0 and 200 <= t_true < 230:       # device 0 offline 30 s,
                arrival = 230 + rng.random()         # then flushes its buffer
            r = dict(dev=d, seq=s, t_true=t_true,
                     ts=t_true + skew.get(d, 0.0),   # stamped by device clock
                     value=20 + rng.gauss(0, 0.2), arrival=arrival)
            recs.append(r)
            if rng.random() < dup_p:                 # QoS 1 redelivery
                recs.append(dict(r, arrival=arrival + rng.uniform(0.5, 3)))
    return sorted(recs, key=lambda r: r["arrival"])
```
*Part 1: five devices, one reading per second for 600 s. Network delay is exponential with mean 0.3 s, 5 percent of readings get an extra 2 to 8 s, and device 0 is offline from 200 s to 230 s and then flushes its buffer.*

Each record carries two event times: `t_true`, when the reading was really taken, and `ts`, what the device's own clock stamped (the same unless a skew is given). The pipeline sees only `ts` and `arrival`. Keeping `t_true` lets us score the output against the truth, which a real pipeline never can.

```
def run(recs, B=2.0, L=0.0, size=10, dedupe=False, clamp=None):
    wm = mx = float("-inf")
    state, fired, sink, first, log = {}, set(), {}, {}, []
    seen, st = set(), defaultdict(int)
    def fire(k, now):
        sink[k] = state[k][:]  # accumulating result, upsert
        first.setdefault(k, now)
        log.append((i, k, state[k][0]))   # (offset, window, count)
    for i, r in enumerate(recs):
        now, ts = r["arrival"], r["ts"]
        if dedupe:
            if (r["dev"], r["seq"]) in seen:
                st["dup_dropped"] += 1; continue
            seen.add((r["dev"], r["seq"]))
        if clamp is not None and ts > now + clamp:
            ts = now; st["clamped"] += 1   # clock in the future
        k = (r["dev"], ts // size * size)
        if k[1] + size + L <= wm:          # past end + lateness: drop
            st["dropped"] += 1; continue
        s = state.setdefault(k, [0, 0.0])
        s[0] += 1; s[1] += r["value"]
        if k in fired:                     # late but allowed: fire again
            st["late_refire"] += 1; fire(k, now)
        mx = max(mx, ts); wm = mx - B
        for w in list(state):
            if w[1] + size <= wm and w not in fired:
                fired.add(w); fire(w, now)
            if w[1] + size + L <= wm:
                del state[w]               # cleanup
    i = len(recs)
    for w in state:                        # end of input: flush
        if w not in fired: fire(w, None)
    lat = [first[w] - w[1] - size for w in first if first[w] is not None]
    st["latency"] = sum(lat) / len(lat)
    return sink, st, log
```
*Part 2: the operator. One shared watermark for all devices (as for one Kafka partition), windows keyed by (device, window start), accumulating firings written to an upsert sink, and a log of every firing for part 5.*

The three conditions are lesson 4's formulas: a window [s, s + 10) fires when $W \ge s + 10$, its state is deleted when $W \ge s + 10 + L$, and a reading for a deleted window is dropped. Simplified: the watermark advances on every record (Flink emits it periodically), and the scan over open windows is fine for a toy but not for a million keys. The latency measured is the processing time of a window's first result minus the window's end.

```
def truth(recs, size=10):
    """Exact per-window counts: each (dev, seq) once, by true event time."""
    t = {}
    for r in recs:
        t[(r["dev"], r["seq"])] = r
    out = defaultdict(int)
    for r in t.values():
        out[(r["dev"], r["t_true"] // size * size)] += 1
    return out

recs = make_stream()
exact = truth(recs)
n = len(recs)
print(f"{n} readings, {len(exact)} windows")
print(" B    L   dropped  late refires  wrong windows  mean 1st-result latency")
for B in [0, 1, 2, 5, 10]:
    for L in [0, 10, 60]:
        sink, st, _ = run(recs, B=B, L=L)
        wrong = sum(1 for k, c in exact.items() if sink.get(k, [0])[0] != c)
        print(f"{B:2} {L:4}  {st['dropped']:6}  {st['late_refire']:10}"
              f"  {wrong:9}  {st['latency']:9.2f} s")
```
*Part 3: score the output against exact per-window counts and sweep the bound B and the allowed lateness L.*

Output:

```
3000 readings, 300 windows
 B    L   dropped  late refires  wrong windows  mean 1st-result latency
 0    0     135           0         99       0.35 s
 0   10      15         119          2       0.39 s
 0   60       0         133          0       0.45 s
 1    0      79           0         57       1.34 s
 1   10      10          68          1       1.36 s
 1   60       0          77          0       1.43 s
 2    0      62           0         43       2.32 s
 2   10      10          51          1       2.35 s
 2   60       0          60          0       2.41 s
 5    0      33           0         15       5.38 s
 5   10      10          22          1       5.39 s
 5   60       0          31          0       5.44 s
10    0      15           0          2      10.35 s
10   10       6           8          1      10.39 s
10   60       0          14          0      10.39 s
```

**Animation: Dropped readings and first-result latency against the bound B**
1. Readings dropped out of 3,000 with no allowed lateness (L = 0). Every reading delayed by more than B behind the newest reading is lost.
2. With L = 10 s drops fall to 6 to 15, almost all from device 0's 30 s outage. Late readings now cause refirings instead: 119 at B = 0, 8 at B = 10.
3. With L = 60 s nothing is dropped, not even the outage backlog: every window ends correct, at the cost of 14 to 133 corrections and state kept 60 s longer.
4. Mean latency of the first result in seconds: about B plus the typical 0.3 s network delay. L barely changes it (0.35 to 0.45 s at B = 0); it mainly adds corrections later.

The sweep confirms lesson 4's warning about two knobs. B buys completeness of the *first* result with latency, one second per second. L buys *eventual* correctness with state and corrections, without delaying the first result. Only L rescues a 30 s outage short of B = 30 s. For a dashboard, small B plus generous L plus an upsert sink is usually the right shape.

```
# The course toy: 12 readings, B = 2 s, L = 5 s
t = [1, 4, 2, 8, 13, 9, 16, 11, 22, 19, 27, 7]
a = [1.2, 4.5, 5.0, 8.6, 13.4, 14.0, 16.3, 17.0, 22.5, 23.5, 27.8, 28.6]
v = [20.0, 20.1, 20.3, 20.4, 26.5, 20.8, 21.2, 21.0, 21.4, 21.1, 21.3, 20.6]
toy = [dict(dev=0, seq=i, ts=t[i], t_true=t[i], arrival=a[i], value=v[i])
       for i in range(12)]
sink, st, _ = run(toy, B=2, L=5)
print("toy:", dict(st))
print({k[1]: (c, round(s / c, 3)) for k, (c, s) in sorted(sink.items())})

# Clock skew: device 3 runs ahead of the others
for sk in [0, 5, 60]:
    for clamp in [None, 2.0]:
        rs = make_stream(skew={3: sk})
        sink, st, _ = run(rs, B=2, L=10, clamp=clamp)
        ex = truth(rs)
        wrong = sum(1 for k, c in ex.items() if sink.get(k, [0])[0] != c)
        print(f"skew {sk:2} s clamp {clamp}: dropped {st['dropped']:4}"
              f"  clamped {st['clamped']:4}  wrong windows {wrong}")
```
*Part 4: reproduce the course's tally on the toy, then give device 3 a clock that runs ahead and try the clamp.*

Output:

```
toy: {'late_refire': 2, 'dropped': 1, 'latency': 2.95}
{0: (5, 20.32), 10: (4, 22.45), 20: (2, 21.35)}
skew  0 s clamp None: dropped   10  clamped    0  wrong windows 1
skew  0 s clamp 2.0: dropped   10  clamped    0  wrong windows 1
skew  5 s clamp None: dropped   22  clamped    0  wrong windows 5
skew  5 s clamp 2.0: dropped   10  clamped  569  wrong windows 41
skew 60 s clamp None: dropped 2395  clamped    0  wrong windows 246
skew 60 s clamp 2.0: dropped   10  clamped  600  wrong windows 39
```

The toy matches lesson 4: 9 readings on time, 2 late refirings (e6, e10), 1 dropped (e12), and final means 20.32, 22.45 and 21.35. A clock 60 s ahead drags the shared watermark forward and drops 2,395 readings, all of them from the four *healthy* devices; clamping timestamps more than 2 s ahead of arrival restores the drops to the baseline 10.

> **warn:** The clamp is a guard against wild clocks, not a fix for skew. With 5 s of skew it rewrote 569 of device 3's 600 timestamps to arrival times and left 41 windows wrong; without it only 5 windows had a wrong count, yet every one of device 3's readings sat in a window 5 s off (a constant shift keeps 10 readings per window, so counts hide it). Fix modest skew at the source: sync device clocks (NTP, lesson 1) or correct each device's offset at the gateway.

```
# Duplicates from QoS 1 redelivery: count with and without dedupe
rs = make_stream(dup_p=0.02)
ex = truth(rs)
for dd in [False, True]:
    sink, st, _ = run(rs, B=2, L=60, dedupe=dd)
    total = sum(c for c, s in sink.values())
    print(f"dedupe {dd}: counted {total}, exact {sum(ex.values())},"
          f" duplicates removed {st['dup_dropped']}")

# Crash between checkpoints. The job checkpoints at offset 2000 and
# crashes at offset 2600; recovery replays offsets 2000 to 2599.
rs = make_stream()
sink, st, log = run(rs, B=2, L=60)
ckpt, crash = 2000, 2600
append = [e for e in log if e[0] < crash] + [e for e in log if e[0] >= ckpt]
def dash(rows):                        # dashboard sums every row
    return sum(c for _, k, c in rows)
upsert = {k: c for _, k, c in append}  # same key overwrites
print("firings", len(log), "rows after replay", len(append))
print("append, no crash:", dash(log), " append + replay:", dash(append))
print("upsert:", sum(upsert.values()), " exact:", sum(truth(rs).values()))
```
*Part 5: QoS 1 duplicates with and without dedupe, then a crash between checkpoints with an append sink versus an upsert sink.*

Output:

```
dedupe False: counted 3072, exact 3000, duplicates removed 0
dedupe True: counted 3000, exact 3000, duplicates removed 72
firings 360 rows after replay 428
append, no crash: 3467  append + replay: 4139
upsert: 3000  exact: 3000
```

Without dedupe, 2 percent redeliveries inflate the count by 72. An append sink is wrong twice: accumulating refirings alone give 3,467 instead of 3,000 (each correction adds a full row), and replaying offsets 2000 to 2599 adds 68 duplicate rows, for a summed count of 4,139. The upsert table is exact both times, which is lesson 10's point.

```
# Backpressure: a source, a bounded queue of capacity C, a slower operator.
# 120 s at 5000 readings/s into an operator that handles 4000/s, then 3000/s.
def queue_sim(policy, C=50_000, dt=0.1):
    q = lag = dropped = 0.0                # in-queue, waiting in Kafka, lost
    peak_q = peak_lag = worst_delay = 0.0
    for step in range(int(600 / dt)):
        t = step * dt
        arrive = (5000 if t < 120 else 3000) * dt
        lag += arrive                      # everything lands in Kafka first
        if policy == "block":              # read only what fits
            take = min(lag, C - q)
        else:                              # read everything
            take = lag
        lag -= take
        q += take
        if policy == "drop" and q > C:     # bounded, drop the overflow
            dropped += q - C; q = C
        peak_q = max(peak_q, q)
        q -= min(q, 4000 * dt)             # operator drains 4000/s
        worst_delay = max(worst_delay, (q + lag) / 4000)
        peak_lag = max(peak_lag, lag)
    return peak_q, peak_lag, dropped, worst_delay

for p in ["block", "drop", "unbounded"]:
    peak, lag, drop, d = queue_sim(p)
    print(f"{p:9}: peak queue {peak:7,.0f}  peak Kafka lag {lag:7,.0f}"
          f"  dropped {drop:6,.0f}"
          f"  worst delay {d:5.1f} s")
```
*Part 6: a fluid model of a bounded queue between a Kafka source and a slow operator: 5,000 readings/s for 120 s, then 3,000/s, into an operator that handles 4,000/s.*

Output:

```
block    : peak queue  50,000  peak Kafka lag  70,400  dropped      0  worst delay  30.0 s
drop     : peak queue  50,000  peak Kafka lag       0  dropped 70,400  worst delay  12.4 s
unbounded: peak queue 120,400  peak Kafka lag       0  dropped      0  worst delay  30.0 s
```

**block** is backpressure (lesson 2): the source reads only what fits, the queue stays bounded at 50,000, and the excess waits in Kafka as consumer lag (70,400 at the peak), so nothing is lost and the worst delay is 30 s. **drop** caps delay at about 12.4 s by discarding 70,400 readings. **unbounded** loses nothing either but holds 120,400 readings in the operator's memory: in a real process that is how a job runs out of memory.

Exercises:

1. Rerun part 3 with a 120 s outage. Which L avoids drops, and how much state does it keep?
2. Add a side output: return the dropped records instead of counting them, and write them to a second sink.
3. Keep (count, mean, M2) per window and merge two windows with lesson 6's Chan, Golub and LeVeque formula.
4. Feed part 1's stream through lesson 7's Kalman filter per device, scaling Q by the time between readings.
5. Port part 2 to PyFlink with `WatermarkStrategy.for_bounded_out_of_orderness`, a tumbling event-time window, `allowed_lateness` and a local Kafka.
6. Port part 2 to Flink SQL with `WATERMARK FOR ts AS ts - INTERVAL '2' SECOND` (B = 2 s), then find the same knobs elsewhere: Kafka Streams calls allowed lateness the grace period, Spark Structured Streaming's `withWatermark` has a single delay and no separate allowed lateness, and Apache Beam has `withAllowedLateness` and accumulating panes.

> **key:** A pipeline is easy to test offline: generate a stream with known truth, replay it in arrival order, and score every knob. Measured here: first-result latency is about B plus the network delay; L turns drops into corrections; a fast clock poisons a shared watermark; and an upsert sink absorbs both refirings and replays.

**Quiz:** In the sweep, B = 2 s and L = 0 dropped 62 readings, and B = 2 s and L = 10 s dropped 10. What were those 10, and what setting saves them?
A. Duplicates; turn on dedupe
B. Readings from device 0's 30 s offline window, which arrive about 30 s late; L = 60 s, or any L of about 20 s or more, keeps their windows open
C. Readings with clock skew; turn on the clamp
D. Readings dropped by the bounded queue; raise its capacity

*Answer:* B. Readings from device 0's 30 s offline window, which arrive about 30 s late; L = 60 s, or any L of about 20 s or more, keeps their windows open. With L = 10 s, device 0's [200, 210) window is deleted when the watermark reaches 220, before the backlog arrives at 230 s, so its 10 readings are dropped. L = 60 s keeps the window and nothing is lost. The stream in part 3 has no duplicates, skew or queue.

**Quiz:** Part 6's block policy and unbounded policy both lost nothing and both had a 30 s worst delay. Why prefer block?
A. Block keeps the backlog in Kafka, which is durable and bounded by retention, while unbounded keeps it in the operator's memory, which grows until the process fails
B. Block is faster
C. Unbounded drops readings once memory is full, so they are the same
D. Block avoids consumer lag

*Answer:* A. Block keeps the backlog in Kafka, which is durable and bounded by retention, while unbounded keeps it in the operator's memory, which grows until the process fails. Both delay the same readings equally, but where the backlog lives matters. Backpressure leaves it in the log (consumer lag), which survives a crash and is limited only by retention; an unbounded in-memory queue grows with the overload and is lost with the process.

## Sources

- [Akidau et al., The Dataflow Model (PVLDB 8, 2015)](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf)
- [Apache Flink docs: Windows](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/)
- [Apache Flink docs: Generating Watermarks](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/event-time/generating_watermarks/)
- [Apache Flink docs: Stateful Stream Processing (checkpoints)](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/)
- [Apache Flink docs: Monitoring Back Pressure](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/monitoring/back_pressure/)
- [Apache Kafka: Introduction](https://kafka.apache.org/intro)
- [Apache Kafka: Design (consumer position, delivery semantics)](https://kafka.apache.org/41/design/design/)
- [OASIS MQTT Version 5.0 specification](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html)
- [InfluxDB v1: Downsample and retain data](https://docs.influxdata.com/influxdb/v1/guides/downsample_and_retain/)
- [TimescaleDB: About continuous aggregates](https://www.tigerdata.com/docs/use-timescale/latest/continuous-aggregates/about-continuous-aggregates)
- [NIST/SEMATECH e-Handbook: EWMA control charts](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm)
- [Chan, Golub, LeVeque: Updating formulae and a pairwise algorithm for computing sample variances (COMPSTAT 1982; Stanford report 1979)](https://doi.org/10.1007/978-3-642-51461-6_3)
- [Apache Flink docs: Process Function (timers)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/process_function/)
- [Apache Flink docs: Joining (window and interval joins)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/joining/)
- [Apache Flink docs: Working with State (state TTL)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/state/)
- [Apache Flink docs: State Backends](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/)
- [Apache Flink docs: The Broadcast State Pattern](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/broadcast_state/)
- [Apache Flink docs: Kafka connector (delivery guarantees)](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/)
- [Apache Flink blog: End-to-end exactly-once processing with two-phase commit (2018)](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/)
- [PyFlink API reference: functions (TimerService)](https://nightlies.apache.org/flink/flink-docs-stable/api/python/reference/pyflink.datastream/functions.html)
- [TimescaleDB: time_bucket_gapfill()](https://www.tigerdata.com/docs/reference/timescaledb/hyperfunctions/time_bucket_gapfill/time_bucket_gapfill)
- [TimescaleDB: time_weight()](https://docs.timescale.com/api/latest/hyperfunctions/time-weighted-calculations/time_weight/)
- [Pelkonen et al., Gorilla: A Fast, Scalable, In-Memory Time Series Database (PVLDB 8, 2015)](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)
- [Welch and Bishop, An Introduction to the Kalman Filter (UNC TR 95-041)](https://techreports.cs.unc.edu/papers/95-041.pdf)
