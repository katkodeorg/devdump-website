# Transit feeds: GTFS Schedule and GTFS Realtime

How GTFS Schedule models routes, trips, stop times and calendars, how GTFS Realtime describes delays, cancellations and vehicles, and how to turn both into arrival predictions, journeys and measured accuracy.

Applied AI · Core · 10 lessons · about 135 minutes · https://devdump.katkode.com/courses/gtfs-realtime

## What you will learn

- Explain how agency, routes, trips, stop_times, stops and calendar tables join through their IDs
- Compute which trips run on a date from calendar.txt and calendar_dates.txt, and convert times past 24:00:00
- Decode a GTFS Realtime FeedMessage in Python and check field presence correctly
- Compute arrival predictions by joining a TripUpdate to the schedule and propagating delay
- Handle trip-level schedule relationships: CANCELED, DELETED, DUPLICATED, NEW, REPLACEMENT and deprecated ADDED
- Predict arrivals from a vehicle position by snapping it to the shape and using shape_dist_traveled
- Trace Connection Scan and RAPTOR on a small timetable, including a realtime delay
- Build a poller that backs off and reloads the static feed, and measure prediction error by horizon

## Lesson 1: What a GTFS Schedule zip contains and how its tables join

A rider asks a simple question: when does the next bus reach my stop? To answer it, an app needs two kinds of data. The **timetable** says when buses *should* arrive, and it changes a few times a year. **Live data** says where buses *are* and how late they run, and it changes every few seconds.

The General Transit Feed Specification (**GTFS**) splits these on purpose. **GTFS Schedule** is a zip of CSV text files describing the planned service. **GTFS Realtime** is a small binary message, refreshed continuously, that describes deviations from that plan. This course teaches both and, above all, how to join them.

GTFS started as a collaboration between TriMet, the transit agency in Portland, Oregon, and Google, so TriMet data could be imported into Google Maps. It was first called the Google Transit Feed Specification and later renamed. GTFS Realtime was added in 2011, and since 2019 the non-profit MobilityData maintains the standard with the community. The specification text and the protobuf schema (Protocol Buffers, Google's compact binary message format, covered in lesson 3) live in the [google/transit](https://github.com/google/transit) repository and are published at gtfs.org.

A GTFS Schedule dataset is a set of tables, one per `.txt` file. The core ones:

- `agency.txt`: who runs the service, including `agency_timezone`, the time zone every time in the feed is expressed in.
- `stops.txt`: places where riders board, with `stop_id`, name, latitude and longitude.
- `routes.txt`: a **route** is a group of trips shown to riders as one service ("Route 12"), with a `route_type` such as 3 for bus.
- `trips.txt`: a **trip** is one vehicle journey, a sequence of two or more stops at specific times. Each row has `route_id`, `service_id` and `trip_id`.
- `stop_times.txt`: one row per trip per stop, with `arrival_time`, `departure_time`, `stop_id` and `stop_sequence`.
- `calendar.txt` and `calendar_dates.txt`: which dates each `service_id` runs (lesson 2).

**Animation: How the GTFS Schedule tables point at each other**
1. The spine: an agency runs routes, a route groups trips. Each arrow is a foreign ID: trips.txt has a route_id column that must exist in routes.txt.
2. stop_times.txt is the big table: one row per (trip_id, stop_sequence), giving the time a trip reaches a stop_id. Times live here, not in trips.txt.
3. Each trip names a service_id. calendar.txt says which weekdays and date range that service runs; calendar_dates.txt adds or removes single dates.
4. Optional tables: shapes.txt draws the path on a map, frequencies.txt turns one template trip into many trips spaced by a headway, the time between one vehicle and the next.
5. A realtime TripUpdate (the live message carrying a trip's delays, lesson 3) names a trip_id and stop_sequence. The consumer looks that row up in stop_times.txt to find the scheduled time a delay is added to.

Here is the toy feed used for the whole course. One agency in time zone `America/Chicago`, one bus route `R1` (`route_type` 3), five stops `S1` to `S5`, and two trips on service `WKDY`. Trip `T1` leaves S1 at 08:00:00; trip `T2` leaves S1 at 24:40:00, which is 00:40 the next morning.

```
# trips.txt
route_id,service_id,trip_id,shape_id
R1,WKDY,T1,SH1
R1,WKDY,T2,SH1

# stop_times.txt (first and last rows of each trip)
trip_id,arrival_time,departure_time,stop_id,stop_sequence
T1,08:00:00,08:00:00,S1,1
T1,08:30:00,08:30:00,S5,5
T2,24:40:00,24:40:00,S1,1
T2,25:10:00,25:10:00,S5,5
```
*Plain CSV. trip_id is the key that ties everything together, including realtime updates later.*

**Animation: stop_times.txt for the toy route R1, as arrays**
1. The index above each column is stop_sequence (1 to 5). Five stops, all served by both trips. Seconds are :00 here, so only HH:MM is shown.
2. Trip T1 is a morning run. Each (trip_id, stop_sequence) pair is one row of stop_times.txt, so T1 alone is five rows.
3. Trip T2 runs late at night. Its times go past 24:00 because they are measured from the start of the service day the trip belongs to, not from the calendar day.
4. Both trips share the same stops and the same running times (6, 7, 8 and 9 minutes between stops). Only the start differs.

Three precise rules about `stop_times.txt` matter later:

1. The primary key is (`trip_id`, `stop_sequence`). `stop_sequence` must increase along the trip but need not be consecutive: 1, 23, 40 is valid.
2. Arrival and departure times are required for the first and last stop and for any row with `timepoint=1` (an exact time). In between, a row with `timepoint=0` holds an approximate or interpolated time.
3. Times are in `agency_timezone`, never in the stop's own time zone, so they always increase along a trip.

Two optional tables round out the picture. `shapes.txt` lists points (`shape_pt_lat`, `shape_pt_lon`, `shape_pt_sequence`) that trace the vehicle's path on a map; a trip references it by `shape_id`. Both shapes.txt and stop_times.txt may also carry `shape_dist_traveled`, which the spec defines as the actual distance traveled along the shape (in shapes.txt from the first shape point, in stop_times.txt from the first stop), in units the two files must share, increasing along the trip. Lesson 6 uses it to place a moving vehicle between stops.

`frequencies.txt` describes service by **headway**, the time between vehicles: one template trip plus `start_time`, `end_time` and `headway_secs`. With `exact_times=0` the service is truly frequency-based ("every 10 minutes"); with `exact_times=1` it is just a compact way to write a regular timetable.

`stops.txt` is not flat. Its `location_type` says what each row is:

- 0 or empty: a **stop or platform**, where riders board or leave a vehicle (called a platform when it sits inside a station).
- 1: a **station**, a structure or area containing one or more platforms.
- 2: an entrance or exit; 3: a generic node inside a station, used to link pathways; 4: a boarding area on a platform.

`parent_station` builds the hierarchy: a platform may point to its station, while entrances, generic nodes and boarding areas must have a parent. The spec also says every stop_id in `stop_times.txt` must have location_type 0, so a trip stops at a platform, never at a station.

```
# stops.txt (the toy, part)
stop_id,stop_name,location_type,parent_station
CEN,Central,1,
S3,Central platform A,0,CEN
S3B,Central platform B,0,CEN

# transfers.txt
from_stop_id,to_stop_id,transfer_type,min_transfer_time
S3,S3B,2,120

# feed_info.txt
feed_publisher_name,feed_publisher_url,feed_lang,feed_version
Toy Transit,https://example.org,en,2026-07-01a
```
*A station with two platforms, the transfer between them, and the dataset's version string.*

In the toy, stop S3 is platform A of station `CEN` (Central). Platform B, `S3B`, serves a second route used in lesson 8.

Two more files appear later. `transfers.txt` adds rules for changing vehicles between a `from_stop_id` and a `to_stop_id`. `transfer_type` 2 means the change needs at least `min_transfer_time` seconds, which the spec says should cover a typical rider plus a buffer for schedule variance; without a row, trip planners interpolate transfers from time and stop proximity. `feed_info.txt` describes the dataset itself, and its recommended `feed_version` string lets a realtime feed say which schedule it was built against (lesson 7).

> **warn:** A stop can appear twice in one trip, for example on a loop route where the bus starts and ends at the same stop. That is why `stop_sequence`, not `stop_id`, identifies a row of a trip. Code that keys stop times by `stop_id` alone silently overwrites one visit with the other.

**Quiz:** Your app needs the scheduled arrival time of trip T1 at stop S3. Which tables must you read?
A. routes.txt and stops.txt
B. trips.txt and calendar.txt
C. stop_times.txt, filtered by trip_id = T1 and stop_id or stop_sequence
D. frequencies.txt, because every trip has a headway

*Answer:* C. stop_times.txt, filtered by trip_id = T1 and stop_id or stop_sequence. Times live only in stop_times.txt, one row per (trip_id, stop_sequence). trips.txt names the route and service but has no times. frequencies.txt is optional and only used for headway-based or compressed trips.

**Quiz:** A loop route visits stop S1 at stop_sequence 1 and again at stop_sequence 9. A pipeline builds a dictionary keyed by (trip_id, stop_id). What goes wrong?
A. One of the two visits is overwritten, so a time for S1 is lost
B. Nothing, stop_id is unique within a trip by definition
C. The feed is invalid, GTFS forbids repeated stops in a trip
D. Only the shape breaks, times are unaffected

*Answer:* A. One of the two visits is overwritten, so a time for S1 is lost. GTFS explicitly allows a stop to be served more than once in a trip, and best practices recommend listing the first and last stop twice for loops. The unique key is (trip_id, stop_sequence).

**Quiz:** A rider picks "Central" (stop_id CEN, location_type 1) in your app. Which rows of stop_times.txt hold its departures?
A. Rows with stop_id = CEN, since the station is where trips stop
B. Rows whose stop_id is a platform with parent_station = CEN, here S3 and S3B
C. None: stations are only for drawing maps and have no departures
D. Rows found by matching stop_name "Central" across stops.txt

*Answer:* B. Rows whose stop_id is a platform with parent_station = CEN, here S3 and S3B. stop_times.txt may only reference location_type 0 (stops and platforms). A station collects its platforms through parent_station, so the query is all stop_times whose stop_id has parent_station CEN. Matching names is fragile: two stations can share a name.

## Lesson 2: Service days, calendar exceptions and times past 24:00

A row in `stop_times.txt` says 08:13:00, but on which date? The schedule never says directly. A trip runs on the dates when its `service_id` is active, and its times are offsets within that **service day**.

The spec defines a service day as a period used for scheduling that often does not match a calendar day. Service that runs from 08:00 Friday to 02:00 Saturday can be written as 08:00:00 to 26:00:00 on one Friday service day. That is why GTFS times may exceed 24:00:00.

Two files decide which service days are active:

- `calendar.txt`: one row per `service_id` with seven 0 or 1 flags (`monday` to `sunday`) and a `start_date` and `end_date` (both inclusive, format YYYYMMDD).
- `calendar_dates.txt`: one row per (`service_id`, `date`) with `exception_type` 1 (service **added** on that date) or 2 (service **removed**). When a service_id appears in both files, the exceptions modify the weekly pattern. A feed may also omit calendar.txt and list every active date here.

```
# calendar.txt
service_id,monday,tuesday,wednesday,thursday,friday,saturday,sunday,start_date,end_date
WKDY,1,1,1,1,1,0,0,20260601,20260831

# calendar_dates.txt  (Friday July 3, 2026: the US Independence Day holiday)
service_id,date,exception_type
WKDY,20260703,2
```
*The toy calendar: weekdays all summer, minus one holiday.*

```
from datetime import date

CAL = {"WKDY": ([1, 1, 1, 1, 1, 0, 0], date(2026, 6, 1), date(2026, 8, 31))}
EXC = {("WKDY", date(2026, 7, 3)): 2}

def service_active(service_id, d):
    exc = EXC.get((service_id, d))
    if exc == 1:
        return True          # added for this date
    if exc == 2:
        return False         # removed for this date
    days, start, end = CAL[service_id]
    return start <= d <= end and days[d.weekday()] == 1

for d in [date(2026, 7, 2), date(2026, 7, 3), date(2026, 7, 4), date(2026, 7, 6)]:
    print(d, service_active("WKDY", d))
# 2026-07-02 True   (Thursday)
# 2026-07-03 False  (Friday, removed)
# 2026-07-04 False  (Saturday, not in the weekly pattern)
# 2026-07-06 True   (Monday)
```
*Exceptions are checked first; the weekly pattern is the fallback.*

**Predict:** WKDY is removed on Friday July 3. Trip T2 is scheduled 24:40:00 to 25:10:00. Will a T2 bus be on the road on the calendar date Friday July 3 at 01:00?

*Answer:* **Yes.** The T2 that runs at 01:00 on Friday belongs to **Thursday's** service day (25:10:00 on Thursday is 01:10 on Friday). Thursday is active, so it runs. The removal of July 3 kills Friday's service day instead: T1 at 08:00 Friday and the T2 that would run at 00:40 to 01:10 on **Saturday** July 4.

**Animation: Service days versus calendar days around July 3, 2026**
1. Calendar days on the y axis, clock hours on the x axis. On Thursday's service day, T1 runs 08:00 to 08:30 on Thursday.
2. T2 of Thursday's service day is written 24:40:00 to 25:10:00. On the wall clock that is Friday 00:40 to 01:10, so it lands in Friday's lane while still belonging to Thursday.
3. calendar.txt alone says WKDY runs Monday to Friday, so Friday's service day adds T1 on Friday and a T2 that spills into Saturday 00:40 to 01:10.
4. calendar_dates.txt has WKDY, 20260703, exception_type 2: Friday's service day is removed. Both Friday-service trips vanish, including the one on Saturday morning.
5. The surprise: a bus still runs on Friday July 3 at 00:40, because it belongs to Thursday's service day, which was not removed.

To turn a GTFS time into a real instant, take the service date, find its reference point, and add the time as an offset. The spec measures times from **noon minus 12 hours** on the service day. On ordinary days that is midnight, so 25:10:00 is 1 day plus 4,200 seconds, which is 01:10:00 on the next calendar date. A real instant is usually stored as POSIX time, also called Unix time: the number of seconds elapsed since 1970-01-01 00:00:00 UTC, the same count in every time zone.

$$
25{:}10{:}00 = 25 \cdot 3600 + 10 \cdot 60 = 90600\ \text{s} = 86400 + 4200\ \text{s} \;\Rightarrow\; \text{next day } 01{:}10{:}00
$$
*For service day Friday 2026-07-10 in America/Chicago, 25:10:00 is Saturday 2026-07-11 01:10:00 CDT (Central Daylight Time, UTC minus 5 hours), POSIX time 1783750200 (computed with Python's zoneinfo time zone module).*

> **warn:** Why "noon minus 12h" and not midnight? On a daylight saving time (DST) change day they differ. On 2026-03-08 (clocks jump forward in Chicago), noon minus 12h is 23:00 the previous evening, so 08:00:00 lands at 08:00 local wall time. Counting 8 elapsed hours from midnight would land at 09:00. Never parse GTFS times with a datetime library's time-of-day type: values like 25:10:00 are invalid there, and the DST rule is easy to miss.

Why 23:00? Daylight saving time moves clocks forward one hour in spring. In Chicago on 2026-03-08 they skip from 02:00 straight to 03:00, so only 11 real hours pass between midnight and noon. Stepping back 12 real hours from noon therefore lands one hour before midnight, at 23:00 on March 7. Eight real hours after that is 08:00 on the new clock, which is what the timetable means.

Frequency-based trips need one more step. For a `frequencies.txt` row with `exact_times=0`, the template trip's stop times are relative: each instance starts at a time between `start_time` and `end_time`, spaced by `headway_secs`, and keeps the template's running times. Because one `trip_id` then stands for many vehicles, realtime data must also give the instance's `start_time` to say which one it means.

> **key:** A trip runs on date D if its service_id is active on service day D. Its times are offsets from noon minus 12 hours on D, may exceed 24:00:00, and are in agency_timezone. Anything you compute from the schedule must keep the pair (trip_id, service date), not just trip_id.

**Quiz:** A trip's last stop is at 26:05:00 on service day Sunday 2026-07-12 in America/Chicago (no DST change that day). What wall-clock time and date is that?
A. Sunday 02:05
B. Monday 02:05
C. Monday 01:05
D. Invalid, GTFS times must be below 24:00:00

*Answer:* B. Monday 02:05. 26:05:00 is 2 hours 5 minutes past the 24-hour mark, so it is 02:05 on the next calendar date, Monday July 13. The trip still belongs to Sunday's service day and depends on Sunday's calendar entry.

**Quiz:** A feed has WKDY in calendar.txt (Mon to Fri) and a row WKDY, 20260704, exception_type 1 for Saturday July 4. What happens on July 4?
A. Nothing, Saturdays are 0 in calendar.txt so the exception is ignored
B. The feed is invalid because the date is outside the weekly pattern
C. Only trips with times past 24:00:00 run
D. All WKDY trips run on July 4 as an added service day

*Answer:* D. All WKDY trips run on July 4 as an added service day. exception_type 1 adds service on that date even though the weekly pattern says no. calendar_dates.txt modifies calendar.txt; that is exactly how special event or holiday services are added.

## Lesson 3: GTFS Realtime messages and decoding them in Python

GTFS Realtime is defined as a **Protocol Buffers** schema, `gtfs-realtime.proto`, written in `proto2` syntax. `proto2` is the older of the two versions of the protobuf language: each field is marked `optional`, `required` or `repeated` (a list), and a parsed message remembers whether an optional field was actually sent, which matters later in this lesson. Protocol Buffers (protobuf) is a compact binary encoding: a schema lists numbered fields, and the wire format stores field numbers and values rather than names. A producer serializes a message, puts it at a URL, and consumers download and parse it with code generated from the same schema.

There are three main kinds of payload:

- **TripUpdate**: predicted or actual arrival and departure times for a trip, plus cancellations and added trips (the trip-level cases are lesson 5).
- **VehiclePosition**: where a vehicle is (latitude, longitude, optionally bearing, the compass heading in degrees where 0 is north and 90 is east, and speed), which trip it serves, and its status at the current stop.
- **Alert**: a human-readable notice ("stop closed") with a cause, an effect and the routes, stops or trips it affects.

**Animation: Anatomy of a GTFS Realtime FeedMessage**
1. The root message is FeedMessage: exactly one FeedHeader and a repeated list of FeedEntity.
2. Each entity has a feed-unique id and normally exactly one payload: a TripUpdate, a VehiclePosition or an Alert (newer experimental payloads exist too).
3. A TripUpdate identifies one trip instance with a TripDescriptor and lists StopTimeUpdates, each with an arrival and or departure StopTimeEvent.
4. VehiclePosition reuses the same TripDescriptor, so a position and a prediction for the same bus can be paired. Alerts target routes, stops or trips through EntitySelector.

The **FeedHeader** has three fields worth knowing:

- `gtfs_realtime_version`: required; best practices say feeds should be "2.0" or higher.
- `incrementality`: `FULL_DATASET` (the default) means this message replaces all earlier ones. `DIFFERENTIAL` exists in the schema, but the reference says it is currently unsupported and its behavior unspecified.
- `timestamp`: when the content was created, in **POSIX time** (seconds since 1970-01-01 00:00:00 UTC).

> **key:** With FULL_DATASET, each fetch is the entire current state. If a trip's update was in the last message but is missing from this one, the consumer must treat it as having no realtime data now, and the reference is explicit that no TripUpdate does **not** mean the trip is on time.

A **StopTimeUpdate** points at one stop of the trip by `stop_sequence` or `stop_id` (at least one is required; `stop_sequence` is needed when a stop repeats). It carries `arrival` and `departure`, each a **StopTimeEvent** with either `delay` (seconds late; negative means early) or `time` (an absolute POSIX timestamp), plus optional `uncertainty`, which says how sure the prediction is: 0 means completely certain, and leaving it out means unknown. If both are given, `time` wins. Its own `schedule_relationship` is `SCHEDULED` by default, or `SKIPPED` (the vehicle will not stop there) or `NO_DATA` (no realtime timing from here on), plus a few less common values.

Decoding takes a few lines with MobilityData's [gtfs-realtime-bindings](https://github.com/MobilityData/gtfs-realtime-bindings) package (`pip install gtfs-realtime-bindings`), which ships Python classes generated from the proto. The example below builds the toy update for trip T1, serializes it, and parses it back, so it runs without a network. With a live feed you would call `ParseFromString` on the HTTP response body instead.

```
from google.transit import gtfs_realtime_pb2 as rt

feed = rt.FeedMessage()
feed.header.gtfs_realtime_version = "2.0"
feed.header.timestamp = 1783343400          # 2026-07-06 08:10:00 CDT
ent = feed.entity.add(id="tu-T1")
ent.trip_update.trip.trip_id = "T1"
ent.trip_update.trip.start_date = "20260706"
stu = ent.trip_update.stop_time_update.add(stop_sequence=3)
stu.arrival.delay = 120

blob = feed.SerializeToString()             # 48 bytes on the wire

parsed = rt.FeedMessage()
parsed.ParseFromString(blob)
for e in parsed.entity:
    if e.HasField("trip_update"):
        tu = e.trip_update
        for u in tu.stop_time_update:
            print(tu.trip.trip_id, u.stop_sequence,
                  u.arrival.HasField("delay"), u.arrival.delay,
                  u.departure.HasField("delay"), u.departure.delay)
# T1 3 True 120 False 0
```
*Run with gtfs-realtime-bindings installed. Note the last two values: departure.delay reads 0 even though it was never set.*

**Predict:** In the output above, `u.departure.delay` prints 0. Is the bus departing stop 3 exactly on time?

*Answer:* **No, we simply do not know.** In proto2, reading an unset optional field returns its default, and the default for an int32 is 0. Only `HasField("delay")` tells you whether the producer actually sent a value. MobilityData's best practices tell consumers to check presence before using any value for exactly this reason.

Why does an unset field read as 0? Look at the bytes. Each field on the wire is a **record**: a **tag** then a payload. The tag is a varint holding `(field_number << 3) | wire_type`. A **varint** stores an integer in 7-bit groups, least significant first, with the top bit of each byte meaning "another byte follows". Wire type 0 (VARINT) carries integers and enums; wire type 2 (LEN) carries a length and then that many bytes: a string or a whole nested message.

A missing field is simply left out: no record at all. So the parser cannot know a value, and the generated getter returns the default. The protobuf encoding guide also notes that a negative `int32`, such as an early `delay` of -120, always takes ten bytes, because it is stored as a 64-bit two's complement varint.

**Animation: The 48 bytes of the toy TripUpdate, decoded field by field**
1. The serialized FeedMessage from the code above, in hexadecimal. There are no field names anywhere: only numbers, lengths and raw bytes.
2. 0a is tag (1 << 3) | 2: field 1 of FeedMessage (header), wire type LEN, length 0b = 11 bytes. Inside, 0a 03 is field 1, gtfs_realtime_version, 3 bytes of text: "2.0".
3. 18 is field 3 (timestamp), wire type VARINT. The next five bytes hold 7 bits each, low bits first; all but the last have the top bit set. Together they decode to 1783343400.
4. 12 21 is field 2 of FeedMessage (entity), LEN 33: the whole FeedEntity. It starts with 0a 05, field 1 (id), the 5 bytes "tu-T1".
5. 1a 18 is field 3 of FeedEntity (trip_update), LEN 24. Its TripDescriptor is 0a 0e (field 1, 14 bytes): trip_id "T1" (field 1) and start_date "20260706" (field 3).
6. 12 06 is the StopTimeUpdate (field 2, 6 bytes): 08 03 is stop_sequence = 3, 12 02 is arrival (field 2, 2 bytes), and 08 78 is delay (field 1) = 0x78 = 120.
7. Where is departure? Field 3 of StopTimeUpdate would start with tag 1a, and it appears nowhere after the arrival. Absent means no bytes, so HasField is False and the getter returns the default 0.

A **VehiclePosition** has a `position` (required `latitude` and `longitude`), the `trip` it serves, a `vehicle` descriptor with a stable `id`, a `current_stop_sequence` and a `current_status` of `INCOMING_AT`, `STOPPED_AT` or `IN_TRANSIT_TO` (the default), and its own `timestamp` of when the position was measured. Experimental `occupancy_status` (an enum, not a linear scale) and `occupancy_percentage` (100 is the designed capacity; it may exceed 100) report crowding, also per carriage in `multi_carriage_details`. An **Alert** has `informed_entity` (at least one EntitySelector naming an agency, route, route_type, trip or stop), an enumerated `cause` and `effect` such as `NO_SERVICE`, `DETOUR` or `SIGNIFICANT_DELAYS`, translated `header_text` and `description_text`, and time ranges for when to show it.

`current_status` gives `current_stop_sequence` its meaning: with `STOPPED_AT` and 3, the bus is standing at the third stop of its trip; with `IN_TRANSIT_TO` and 3, it has left the stop before and is heading to stop 3. Lesson 6 turns these fields into arrival predictions.

**Quiz:** A consumer receives FULL_DATASET feeds every 30 s. At 08:10 the feed has a TripUpdate for T1. At 08:10:30 it does not. What should the app show for T1?
A. No realtime information: fall back to the schedule and say so, or hide the prediction
B. Keep the 08:10 prediction until a new one arrives
C. Mark T1 as canceled
D. Assume T1 is now exactly on time

*Answer:* A. No realtime information: fall back to the schedule and say so, or hide the prediction. Each FULL_DATASET message is the whole state. A dropped entity means there is no realtime information for it now. It is not a cancellation (that is an explicit CANCELED), and the reference warns that absence must not be read as on time.

**Quiz:** Which way of reading a predicted arrival delay is correct with the Python bindings?
A. Read `stu.arrival.delay` and treat 0 as on time
B. Read `stu.arrival.time` first; if it is 0, the bus is early
C. Check `stu.arrival.HasField("time")` and `HasField("delay")` before using either value
D. Decode the bytes as JSON, since protobuf is a JSON dialect

*Answer:* C. Check `stu.arrival.HasField("time")` and `HasField("delay")` before using either value. Unset optional fields read as defaults (0), so presence must be checked. If both time and delay are present, time takes precedence. Protobuf is a binary format, not JSON.

## Lesson 4: Joining realtime to the schedule and propagating delay

A TripUpdate is meaningless on its own. `delay: 120` means "120 seconds later than the scheduled time", and the scheduled time exists only in `stop_times.txt`. MobilityData's best practices state it plainly: a delay value is meaningless unless you have a clock time in the static feed to add it to. So every consumer does a join.

The join key is the **trip instance**, not just the trip. The `TripDescriptor` identifies it:

- `trip_id`: enough on its own for an ordinary scheduled trip.
- `start_date` (YYYYMMDD): the service date. The reference says it must be given when a trip could be so late that it collides with the same trip on the next day, for example a train that departs at 08:00 and 20:00 daily and is 12 hours late.
- `start_time`: required for frequency-based trips, where one trip_id is a template for many instances.

If no `trip_id` is given, `route_id`, `direction_id` (0 or 1 in trips.txt, telling the two directions of a route apart, such as outbound and inbound), `start_date` and `start_time` together must identify the trip.

Then the StopTimeUpdate is matched to a row of that trip: by `stop_sequence` (which must equal the value in `stop_times.txt`) or by `stop_id`. Finally the prediction is computed. If the event has a `time`, use it. If it has only a `delay`, add it to the scheduled time converted to an instant with the service-day rule from lesson 2.

$$
t_{\text{pred}} = \underbrace{\text{origin}(D)}_{\text{noon} - 12\text{h}} + t_{\text{sched}} + \text{delay} = 1783342800 + 780 + 120 = 1783343700
$$
*Trip T1, stop_sequence 3, service date D = 2026-07-06 in America/Chicago. origin(D) + 08:00:00 is POSIX 1783342800; 08:13:00 is 780 s later; plus 120 s of delay gives 08:15:00 CDT.*

**Predict:** The feed has exactly one StopTimeUpdate for T1: stop_sequence 3, arrival delay 120 s. What are the predicted arrivals at stops 3, 4 and 5?

*Answer:* **08:15, 08:23 and 08:32.** The reference says updates apply to all following stops up to the next specified StopTimeUpdate, so the +120 s at stop 3 carries to 4 and 5 (08:13, 08:21 and 08:30 scheduled, each plus 2 minutes). Stops 1 and 2 get nothing: delay is not propagated backwards.

**Animation: Joining a TripUpdate to trip T1 and propagating its delay**
1. Start from the static schedule of T1 on service date 2026-07-06. Before any realtime data, the delay at every stop is unknown, not zero.
2. The TripUpdate matches trip_id T1 and start_date 20260706. Its only StopTimeUpdate is stop_sequence 3, arrival delay 120 s.
3. The update applies to all following stops until the next StopTimeUpdate. There is none, so +120 s propagates: S4 at 08:23, S5 at 08:32.
4. Stops 1 and 2 stay unknown: delay never propagates backwards. An app shows their scheduled times, or nothing, but not a prediction.
5. Variant: a second StopTimeUpdate at seq 5 with delay 60 s (the bus recovers time). Propagation from seq 3 stops at seq 4, and S5 is 08:31.
6. Variant: seq 3 delay 120 s, seq 4 NO_DATA. NO_DATA also stops propagation and itself propagates, so S4 and S5 have no prediction.

The Trip Updates page of the spec spells out the rules with an example of a 20-stop trip that has updates of 300 s at stop_sequence 3, 60 s at 8, and NO_DATA at 10. Stops 1 and 2 are unknown, 3 to 7 have 300 s, 8 and 9 have 60 s, and 10 to 20 are unknown. Three rules follow:

1. A `SCHEDULED` update (the default) sets a new delay that carries forward.
2. `NO_DATA` also stops the previous delay and carries "unknown" forward.
3. `SKIPPED` does **not** stop propagation: the vehicle will not stop there, but the upstream delay continues past it to later stops.

**Animation: Tracing delay propagation over trip T1**
1. Seconds since the service day origin: 08:00:00 is 28800. The carried delay starts as None, meaning unknown.
2. Seq 1 and 2 have no update and no carried delay, so they get no prediction.
3. Seq 3 has delay 120. It becomes the carried delay: 29580 + 120 = 29700, which is 08:15:00.
4. Seq 4 has no update, so the carried 120 s applies: 30060 + 120 = 30180 (08:23:00).
5. Seq 5 likewise: 30600 + 120 = 30720 (08:32:00). A SKIPPED entry would not reset the delay; NO_DATA would.

Real feeds mix forms. If an event gives `time` but not `delay`, compute the implied delay as time minus scheduled instant before propagating. If an update has `time` for one stop and `delay` for the next, each still sets the carried delay at its own stop. Trip-level `TripUpdate.delay` exists too, but stop-level delays take precedence, and best practices describe it as the observed current deviation rather than a prediction for future stops.

> **warn:** Do not propagate across trips by default. A bus 15 minutes late on T1 may or may not start its next trip late, depending on the layover, the scheduled wait at the end of one trip before the vehicle starts the next. The spec encourages producers to publish TripUpdates for the next trips the same vehicle will run (its block, the chain of trips one vehicle runs, from block_id in trips.txt) when they are confident, precisely so consumers do not have to guess.

> **key:** Prediction at a stop = scheduled instant + the delay from the nearest StopTimeUpdate at or before it, unless that update is NO_DATA. SKIPPED stops are passed through, earlier stops are never filled in, and an absolute time beats a delay.

**Quiz:** Updates for a 6-stop trip: seq 2 delay 60, seq 4 SKIPPED, nothing else. Scheduled times at seq 5 and 6 are 09:10:00 and 09:20:00. What are the predictions at seq 5 and 6?
A. No prediction, because SKIPPED ends propagation
B. 09:11:00 and 09:21:00
C. 09:10:00 and 09:20:00, because the skip resets delay to 0
D. 09:11:00 at seq 5 only, delay never travels more than two stops

*Answer:* B. 09:11:00 and 09:21:00. SKIPPED does not stop delay propagation, so the 60 s from seq 2 carries past the skipped stop to seq 5 and 6. Only another SCHEDULED update or NO_DATA changes the carried value.

**Quiz:** A consumer joins TripUpdates to the schedule using only trip_id. For a daily train with trip_id N8 departing 20:00, the producer sends an update for yesterday's N8, now running 14 hours late. What breaks?
A. Nothing, delays over 12 hours are discarded by protobuf
B. The feed is rejected because delay must be under 3600 s
C. The update cannot be applied because it has no stop_id
D. The update is applied to today's N8, so riders see a wrong prediction

*Answer:* D. The update is applied to today's N8, so riders see a wrong prediction. Without start_date the consumer cannot tell yesterday's instance from today's. The reference requires start_date exactly when such collisions are possible. Always key realtime state by (trip_id, start_date) and, for frequency trips, start_time.

**Quiz:** A StopTimeUpdate has arrival.time = 1783343700 and arrival.delay = 0 (both present). The scheduled instant is 1783343580. Which prediction do you use?
A. 1783343700, because time takes precedence over delay
B. 1783343580, because delay 0 means on time
C. The average of the two
D. Neither, the update is invalid and must be dropped

*Answer:* A. 1783343700, because time takes precedence over delay. The reference says that if both are given, time takes precedence, and normally time should equal scheduled time plus delay. Here they disagree (time implies +120 s), which is a data quality problem worth logging, but time wins.

## Lesson 5: Cancellations, extra trips and detours

So far every TripUpdate said "this scheduled trip is late". Real feeds also say "this trip will not run", "an extra bus is running" and "this bus is taking another street". These are trip-level facts, carried by `TripDescriptor.schedule_relationship`, and they are where apps most often show wrong information.

Tiny example on the toy feed, service date 2026-07-06: at stop S3 the board normally shows T1 at 08:13 and T2 at 24:53 (00:53 the next morning). Each value below changes that board in a different way.

The values, as the realtime reference defines them:

- `SCHEDULED` (default): the trip runs per its GTFS schedule, or close enough to be associated with it.
- `CANCELED`: a trip that existed in the schedule but was removed. Show it as cancelled.
- `DELETED`: removed and **must not be shown** to users, for example when substitute service replaces it and showing many cancellations would distract.
- `DUPLICATED`: a new trip identical to a scheduled one except its service date and start time, which the update gives in its **TripProperties** (the copy's own trip_id, start_date and start_time).
- `NEW`: an extra trip unrelated to existing ones, for example for a sudden crowd. Its full journey comes in the update.
- `REPLACEMENT`: replaces a scheduled trip with a changed schedule or a diverted routing; the full journey is given.
- `UNSCHEDULED`: a frequency-based trip (exact_times 0) with no fixed schedule.

The reference marks NEW, REPLACEMENT and DELETED as experimental.

**Animation: The departure board at S3 under each schedule relationship**
1. Static schedule only, service date 2026-07-06: two trips pass S3. Without realtime data the board shows scheduled times.
2. SCHEDULED with a StopTimeUpdate (lesson 4): T1 is 120 s late at seq 3, so the board shows a live 08:15.
3. CANCELED: T1 stays on the board, marked cancelled, so a rider waiting for it learns it will not come. Any StopTimeUpdates sent with it are overridden.
4. DELETED: T1 disappears from the board entirely. Use it when a replacement trip makes the cancellation noise rather than news.
5. DUPLICATED T1 with TripProperties start_time 08:20:00: a second instance with new trip_id T1-d1. Its times are T1's shifted by 20 min, so S3 is 08:33. T1 itself still runs.
6. NEW trip N1: unrelated to any static trip, so every stop and time comes in its StopTimeUpdates, including S3 at 08:40.
7. Stop-level SKIPPED at S3 for T1: the trip still runs and serves S4 and S5, but not S3. That is different from CANCELED, which removes the whole trip.

Each value tells the consumer what to do with the static rows:

1. **CANCELED or DELETED**: no stop_time_updates are needed, and if any are present the trip-level value takes precedence.
2. **DUPLICATED**: `TripDescriptor.trip_id` names the static trip to copy; `TripProperties.trip_id` gives the copy a new id that must not exist in the static feed, and `start_date` and `start_time` say when it runs. The original is unchanged; cancelling it takes a separate CANCELED update. Trips with exact_times 0 cannot be duplicated.
3. **NEW or REPLACEMENT**: the static stop times are not used. StopTimeUpdates must list every stop, with stop_id, stop_sequence and times, including stops already passed.

**Predict:** T1 is DUPLICATED with TripProperties start_time 08:20:00. Static T1 departs S1 08:00:00 and S2 08:06:00. Predict the copy's departure at S2 if the update gives (a) delay 30, (b) time = 08:26:00.

*Answer:* **(a) 08:26:30, (b) 08:26:00.** The copy's schedule is the original shifted by the offset between the original first departure and start_time, here 20 minutes, so S2 is scheduled at 08:26:00. A `delay` is added to that shifted time. A `time` is used as given, with no offset. This mirrors the reference's own example (10:00 and 10:01 duplicated at 10:30 gives 10:31, plus 30 s of delay gives 10:31:30).

`ADDED` is the value older feeds used for extra trips. The reference now marks it **deprecated because its behavior was unspecified**: a consumer could not tell whether to copy a static trip's stops or not. Best practices say to use DUPLICATED for a copy of an existing trip and NEW for a trip that does not follow an existing stopping pattern. If you consume ADDED anyway, do not guess: log it, and only show it if its updates carry full stop times.

Two more best practices: when no stop of a trip will be visited, send CANCELED rather than marking every stop SKIPPED (unless the trip was NEW or DUPLICATED), and when cancelling over several days, pair the CANCELED updates with an Alert whose effect is NO_SERVICE so riders get an explanation.

**Detours** change where a bus goes, not just when. There are two ways to describe one.

The simple way: an Alert with effect `DETOUR`, plus `SKIPPED` on the stops the bus will miss. The app can say which stops are not served but knows nothing about temporary stops on the detour, and best practices accept a vehicle more than 200 m from its shape only when such a DETOUR alert applies.

The precise way is the experimental **TripModifications** entity. It lists `selected_trips` (trip_ids, optionally a new `shape_id`), the `service_dates` it applies to, and `modifications`: each replaces a span of stops, from `start_stop_selector` to `end_stop_selector`, with `replacement_stops`, and may add a `propagated_modification_delay` to all later stops.

**Animation: A detour around S3: alert plus SKIPPED versus TripModifications**
1. The planned trip: S2 then S3 then S4, along shape SH1.
2. Street closed at S3. Simple description: a DETOUR alert and SKIPPED at S3. Riders learn S3 is not served; the app still draws the old path and knows no detour stop.
3. TripModifications: one modification with start and end stop S3 and replacement_stops [D1], plus a new shape. Stops are renumbered 1 to n on the modified trip.
4. Predictions at D1 need a TripUpdate that points at the modified trip through a ModifiedTripSelector. Producers should also send a normal TripUpdate for consumers that ignore TripModifications.

TripModifications has a service-level objective in the spec: updates are expected about hourly (around 24 times a day), and consumers are expected to ingest a single modification within 5 minutes and a feed with hundreds of detours within 20 minutes. So it is for detours planned hours ahead, not for a bus that turned left two minutes ago. Producers should only send detours happening within the next week, and the service_dates are not meant to be shown to riders; a linked alert carries user-facing dates.

> **warn:** Key realtime state by trip instance, not trip_id. A DUPLICATED copy shares its TripDescriptor.trip_id with the original, so a dictionary keyed by trip_id alone overwrites one with the other. Use (trip_id, start_date, start_time), and for copies the TripProperties.trip_id, which VehiclePositions for the copy must also carry with schedule_relationship DUPLICATED.

> **key:** Trip-level schedule_relationship decides which rows exist: CANCELED keeps the trip and marks it, DELETED hides it, DUPLICATED adds a shifted copy, NEW and REPLACEMENT bring their own complete stop list, and ADDED is deprecated. Stop-level SKIPPED removes one stop, not the trip.

**Quiz:** One poll gives a TripUpdate with T2 CANCELED and, in the VehiclePositions feed, a moving bus whose TripDescriptor says T2. What should a consumer do?
A. Un-cancel T2 and predict from the position, since a moving bus is stronger evidence
B. Merge them: show T2 cancelled at stops behind the bus and live ahead of it
C. Drop both entities until the next poll
D. Show T2 as cancelled and log a conflict: the two feeds disagree about the same trip instance

*Answer:* D. Show T2 as cancelled and log a conflict: the two feeds disagree about the same trip instance. The spec lets a trip-level CANCELED override any stop updates, and nothing lets a position un-cancel a trip. The feeds contradict each other, which best practices treat as an error: TripUpdate and VehiclePosition pairings of trip and vehicle IDs should match. Report it to the producer; the vehicle may be assigned to the wrong trip.

**Quiz:** A trip will skip every one of its stops because of a strike. Which update follows the best practices?
A. TripDescriptor.schedule_relationship CANCELED, plus an Alert with effect NO_SERVICE if it spans days
B. Every StopTimeUpdate marked SKIPPED, so riders see each stop individually
C. DELETED, so riders are not distracted by the strike
D. No TripUpdate at all, since absence means the trip does not run

*Answer:* A. TripDescriptor.schedule_relationship CANCELED, plus an Alert with effect NO_SERVICE if it spans days. Best practices say a trip with no visited stops should be CANCELED rather than all-SKIPPED (unless it was NEW or DUPLICATED). DELETED hides the trip, which leaves riders waiting. Absence of a TripUpdate means no realtime information, not cancellation.

## Lesson 6: From vehicle positions to arrival predictions

Many agencies publish VehiclePositions but weak or no TripUpdates. A position alone answers "where is the bus", not "when will it reach my stop". Turning one into the other is the producer-side problem behind every TripUpdate feed, and consumers solve it too when the agency's predictions are poor.

Tiny example: at 08:17:10 a bus on trip T1 reports latitude 41.901692, longitude -87.665068. Which stops has it passed, how late is it, and when will it reach S4? Four steps answer that: match the position to a trip, snap it to the trip's shape, turn the snap into a distance along the shape, and compare that distance with the schedule.

**Animation: From one GPS fix to arrival predictions**
1. The fix carries its trip. If the producer gives no trip, the consumer must assign one first, which is a common source of wrong predictions.
2. Snap the point onto the trip's shape: project it onto every segment and keep the closest. The result is a distance along the shape, not a lat and lon.
3. shape_dist_traveled in stop_times.txt puts each stop on the same distance axis, so the snapped distance says which stops are behind and which are ahead.
4. Delay at the vehicle's position, applied to the stops ahead, gives arrival predictions. Better predictors replace the constant delay with learned running times.

**Snapping.** A shape is a polyline, a chain of straight segments between shape points. For a segment from A to B and the vehicle point P, the closest point on the segment is the projection of P onto the line AB, clamped to the segment's ends. Work in metres, not degrees: over a few kilometres a local equirectangular projection (scale longitude by the cosine of the latitude) is accurate enough. The Geospatial indexing course covers projections properly, and how an R-tree finds the nearest segment without testing them all.

$$
t = \mathrm{clamp}\!\left(\frac{(P-A)\cdot(B-A)}{\lVert B-A\rVert^2},\,0,\,1\right),\quad F = A + t\,(B-A),\quad d_{\text{along}} = D_A + t\,(D_B - D_A)
$$
*t is how far along the segment the foot point F lies. The offset |P - F| picks the segment; D_A and D_B are the shape_dist_traveled values of the segment's end points.*

```
import math
R, LAT0, LON0 = 6371008.8, 41.88, -87.70          # local projection around the route
def xy(lat, lon):                                 # degrees to metres (equirectangular, simplified)
    return (math.radians(lon - LON0) * R * math.cos(math.radians(LAT0)),
            math.radians(lat - LAT0) * R)
SHAPE = [(41.88, -87.7), (41.88, -87.675842), (41.901584, -87.675842),
         (41.901584, -87.654101), (41.908778, -87.654101), (41.908778, -87.627527)]
DIST = [0, 2000, 4400, 6199, 6999, 9198]          # shapes.txt shape_dist_traveled (m)
def snap(lat, lon):
    P, best = xy(lat, lon), None
    for i in range(len(SHAPE) - 1):
        A, B = xy(*SHAPE[i]), xy(*SHAPE[i + 1])
        dx, dy = B[0] - A[0], B[1] - A[1]
        t = max(0, min(1, ((P[0] - A[0]) * dx + (P[1] - A[1]) * dy) / (dx * dx + dy * dy)))
        off = math.hypot(P[0] - A[0] - t * dx, P[1] - A[1] - t * dy)
        if best is None or off < best[1]:
            best = (i + 1, off, DIST[i] + t * (DIST[i + 1] - DIST[i]))
    return best
seg, off, along = snap(41.901692, -87.665068)
print(f"segment {seg}, {off:.1f} m off the shape, {along:.0f} m along it")
f = (along - 4400) / (6999 - 4400)                # between S3 (08:13:00) and S4 (08:21:00)
sched = 13 * 60 + f * 480                         # seconds after 08:00:00
delay = (17 * 60 + 10) - sched                    # fix taken at 08:17:10
print(f"fraction {f:.3f}, scheduled here {sched:.0f} s after 08:00, delay {delay:+.0f} s")
# segment 3, 12.0 m off the shape, 5292 m along it
# fraction 0.343, scheduled here 945 s after 08:00, delay +85 s
```
*Snap the 08:17:10 fix to shape SH1, then interpolate the schedule at that distance. Output shown as comments (Python 3.9 or later, standard library only).*

**Animation: Projecting the fix onto each segment of SH1**
1. SH1 has 6 points, so 5 segments. Segment 3 runs east from shape point 3 (4400 m, where S3 is) to point 4 (6199 m).
2. Segments 1 and 2 clamp at t = 1: the foot point is their far end, and the fix is 2572 m and 892 m away.
3. Segment 3: t = 0.496, offset 12.0 m. Segments 4 and 5 are 908 m and 1202 m away.
4. Keep the smallest offset: segment 3, so the bus is 5292 m along SH1. 12 m is GPS noise, well inside the 200 m best practices allow.

**Linear referencing.** stop_times.txt gives S3 at 4400 m and S4 at 6999 m, so the bus is between them, a fraction (5292 - 4400) / (6999 - 4400) = 0.343 of the way. GTFS times exist only at stops, so interpolate the schedule by distance: S3 is 08:13:00 and S4 08:21:00, so the schedule puts the bus here at 08:13:00 + 0.343 x 480 s = 08:15:45. It was here at 08:17:10, so the current delay is +85 s. Without shape_dist_traveled you would have to compute stop distances yourself by snapping each stop to the shape, which fails on loops.

$$
\text{delay} = t_{\text{obs}} - \left(t_{S3} + \frac{d - d_{S3}}{d_{S4} - d_{S3}}\,(t_{S4} - t_{S3})\right) = 08{:}17{:}10 - 08{:}15{:}45 = +85\ \text{s}
$$
*Interpolated scheduled time at the vehicle's distance d = 5292 m, then the delay.*

**The simplest ETA** adds that delay to the scheduled time of each stop ahead: S4 at 08:21:00 + 85 s = 08:22:25 and S5 at 08:31:25. That is exactly what a producer does when it sends one StopTimeUpdate with `delay: 85` and lets lesson 4's propagation carry it.

**Better**: use how long each segment actually takes at this time of day. In the synthetic history that lesson 10's lab generates (20 made-up weekday mornings), buses leaving S3 in the 08:00 hour take a median 507 s to S4 instead of the scheduled 480 s, the median dwell (time stopped) at S4 is 24 s, and the median S4 to S5 run is 589 s instead of 540 s. Remaining fraction 0.657 x 507 s from 08:17:10 gives S4 at 08:22:43, then 24 s + 589 s gives S5 at 08:32:56. Lesson 10 uses these same medians and compares the two methods over a whole synthetic day.

**Animation: Time-distance diagram of trip T1 with one GPS fix**
1. The schedule as a line: kinks at stops S2 (2.0 km), S3 (4.4 km) and S4 (7.0 km). The fix sits above the line, so the bus is late.
2. Constant delay: shift the schedule up by 85 s beyond the fix. S4 at 22.4 min (08:22:25), S5 at 31.4 min.
3. Historical medians climb faster: slower peak segments and a dwell at S4 give S4 at 22.7 min (08:22:43) and S5 at 32.9 min (08:32:56). The curve left of the fix is meaningless.
4. Drag the delay: the constant-delay line moves, but the medians line depends only on where and when the bus is, not on the delay so far.

> **warn:** Nearest-segment snapping fails where a shape overlaps itself: loops, out-and-back routes, or a street used twice. The closest segment may belong to the wrong pass. Restrict the search to a window just ahead of the last distance, require distance to grow, and cross-check with current_stop_sequence. Also handle layovers: a bus waiting at the first stop before its departure is not late.

Two more failure modes. **Wrong trip assignment**: near the end of one trip and the start of the next in the same block, the vehicle may report the wrong trip; check that its distance and time are plausible for the trip it claims. **GPS noise**: single fixes jump by tens of metres, which a filter smooths; the Streaming sensor pipelines course covers Kalman and median filters. Matching GPS traces to a road network with hidden Markov models belongs to the Shortest-path routing course.

Production systems exist: [TheTransitClock](https://github.com/TheTransitClock/transitime) is open-source Java software whose stated goal is to turn any type of realtime GPS data into useful public transportation information. Learned running-time models are a forecasting problem; see the Time-series forecasting course.

> **key:** Position to prediction: snap the fix to the trip's shape, read its distance, interpolate the scheduled time at that distance by shape_dist_traveled, and the difference is the current delay. Adding that delay to later stops is the baseline; time-of-day running times are better.

**Quiz:** A fix for trip T1 at 08:10:00 snaps to 3000 m along SH1. S2 is at 2000 m (08:06:00) and S3 at 4400 m (08:13:00). What is the current delay?
A. +240 s, because the bus left S2 at 08:06:00
B. -180 s, because the bus is ahead of schedule
C. +65 s
D. Cannot be computed without a TripUpdate

*Answer:* C. +65 s. Fraction (3000 - 2000) / (4400 - 2000) = 0.4167 of the S2 to S3 run of 420 s is 175 s, so the schedule puts the bus at 3000 m at 08:08:55. It was there at 08:10:00, so it is 65 s late. Using the last stop's time ignores how far the bus has travelled.

**Quiz:** An out-and-back route runs north on one street and returns south on the same street, so its shape overlaps itself. A southbound bus's fix snaps 30 m closer to the northbound pass. What is the right fix?
A. Accept the closer segment, since nearest is always correct
B. Search only segments just ahead of the vehicle's last known distance, so progress keeps increasing
C. Average the two candidate distances
D. Drop shape_dist_traveled and use straight-line distance to the next stop

*Answer:* B. Search only segments just ahead of the vehicle's last known distance, so progress keeps increasing. Distance along the trip can only grow, as the spec requires shape_dist_traveled to increase along the trip. Limiting the search to a window ahead of the previous distance (and checking current_stop_sequence) removes the wrong pass. Averaging lands in the middle of nowhere, and straight-line distance ignores the path.

## Lesson 7: Polling, caching and data quality in production

A GTFS Realtime feed is published at a URL and consumers fetch it over HTTP again and again, which is polling. Feeds are often split by entity type, and best practices explicitly cover separate TripUpdate and VehiclePosition feeds. MobilityData's best practices set expectations on both sides:

- Producers should refresh at least every 30 seconds, or whenever the content changes, and update the header timestamp even when nothing changed.
- Data in the feed should be no older than 90 seconds for TripUpdates and VehiclePositions, and 10 minutes for Alerts.
- Servers should set the Last-Modified response header, the time the content last changed, so consumers can echo it back in an **If-Modified-Since** request header and get a cheap 304 Not Modified answer with no body when nothing changed.
- The header timestamp should never decrease between successive feed iterations.

**Animation: Polling a TripUpdates feed with conditional requests**
1. The agency's automatic vehicle location (AVL) system, which tracks its buses, usually by GPS, feeds the producer, which rebuilds the FULL_DATASET message and stamps a new header timestamp.
2. First fetch: a plain GET returns 200 with the protobuf body and a Last-Modified header. Parse it and remember Last-Modified.
3. Next poll: send If-Modified-Since. Nothing changed, so the server answers 304 with no body, saving bandwidth for both sides.
4. New data arrives, the producer republishes. The next conditional GET gets 200 and a newer header timestamp.
5. Behind a load balancer, a different replica may serve older content. If a header timestamp goes backwards, keep the newer state and ignore the older message.

```
import time, requests
from google.transit import gtfs_realtime_pb2 as rt

URL = "https://example.org/gtfs-rt/tripupdates"   # your agency's feed
last_modified, last_ts, state = None, 0, {}

while True:
    headers = {"If-Modified-Since": last_modified} if last_modified else {}
    r = requests.get(URL, headers=headers, timeout=10)
    if r.status_code == 200:
        feed = rt.FeedMessage()
        feed.ParseFromString(r.content)
        ts = feed.header.timestamp
        if ts >= last_ts:                       # never go backwards
            last_ts = ts
            last_modified = r.headers.get("Last-Modified")
            state = {}                          # FULL_DATASET: replace, do not merge
            for e in feed.entity:
                if e.HasField("trip_update"):
                    d = e.trip_update.trip
                    state[(d.trip_id, d.start_date)] = e.trip_update
    time.sleep(30)
```
*A minimal poller: conditional GET, monotonic header timestamp check, full replacement of state, keyed by (trip_id, start_date). Production code also needs retries, backoff and error logging.*

How stale can a displayed prediction get? Follow one vehicle reading. It can spend up to L seconds, the producer's lag, being processed; then wait up to R seconds, the producer's refresh interval, for the next published message; then wait up to one poll interval before your poller downloads it. In the worst case all three waits are at their maximum, so they add up.

**Animation: Worst-case age of a prediction you display**
1. Simplified model: worst-case age = producer lag + producer refresh + your poll interval, ignoring network time. With R = 30 s and L = 10 s, polling every 30 s gives 70 s.
2. Polling every 60 s pushes the worst case to 100 s, past the 90 s best-practice ceiling for TripUpdates and VehiclePositions.
3. If the producer refreshes every 10 s, a 60 s poll gives 80 s. Your poll interval only helps up to a point: below the producer's refresh you mostly fetch identical data.

**Animation: Requests per day per feed at different poll intervals**
1. 86400 seconds per day divided by the interval. Polling every 10 s is 8640 requests a day for one feed; three feeds triple it.

Caching has two sides. On the network side, conditional requests make polling cheap. On the data side, store the latest FULL_DATASET message as the whole truth, and keep a precomputed index of the static feed: `stop_times` grouped by trip_id and sorted by stop_sequence, plus the active service_ids per date. Joining a realtime update then costs a dictionary lookup instead of a scan.

The static feed changes too. Best practices say a published GTFS dataset should be valid for at least the next 7 days, ideally 30, and changes within 7 days should go out through realtime. The optional `FeedHeader.feed_version` names the `feed_info.feed_version` (lesson 1) a realtime feed was built against, which the next paragraph uses.

The minimal poller above has two gaps. First, the static feed rolls over: when the agency publishes a new zip, trip_ids can change and every join fails until you reload. Reload when `FeedHeader.feed_version` is present and differs from the `feed_info.feed_version` you loaded, or when the share of unmatched trip_ids crosses a threshold. Second, servers push back. RFC 6585 defines **429 Too Many Requests** for rate limiting, optionally with a `Retry-After` header saying how long to wait, and overloaded servers return 5xx errors.

Back off exponentially, with **full jitter**: after n + 1 failures in a row (n counts from 0), sleep a random time between 0 and min(cap, base x 2^n). Jitter spreads clients out so they do not retry in lockstep. In the simulation in AWS's Architecture Blog post, jittered backoff cut the number of calls by more than half with 100 contending clients, compared with plain exponential backoff.

```
import random, time, requests
from google.transit import gtfs_realtime_pb2 as rt

def backoff(attempt, base=2, cap=120):
    return random.uniform(0, min(cap, base * 2 ** attempt))

def poll(url, load_static, interval=30, max_miss=0.05):
    static = load_static()   # has .version and .trips
    last_mod, last_ts, attempt, state = None, 0, 0, {}
    while True:
        try:
            r = requests.get(url, timeout=10,
                headers={"If-Modified-Since": last_mod} if last_mod else {})
        except requests.RequestException: r = None
        if r is None or r.status_code == 429 or r.status_code >= 500:
            wait = backoff(attempt); attempt += 1
            ra = r.headers.get("Retry-After", "") if r is not None else ""
            time.sleep(max(wait, int(ra)) if ra.isdigit() else wait)
            continue
        attempt = 0
        if r.status_code == 200:
            feed = rt.FeedMessage(); feed.ParseFromString(r.content); h = feed.header
            if h.timestamp >= last_ts:
                last_ts, last_mod = h.timestamp, r.headers.get("Last-Modified")
                tus = [e.trip_update for e in feed.entity if e.HasField("trip_update")]
                miss = sum(t.trip.trip_id not in static.trips for t in tus) / max(1, len(tus))
                fv = h.feed_version if h.HasField("feed_version") else None
                if (fv and fv != static.version) or miss > max_miss:
                    static = load_static()   # reload the zip first
                state = {(t.trip.trip_id, t.trip.start_date): t for t in tus}
        time.sleep(interval)
```
*The poller with full-jitter backoff, Retry-After, and a static reload on feed_version change or too many unmatched trips. backoff() implements full jitter.*

```
# output: local test server answering 200, 429 (Retry-After: 5), 503, 200 with feed_version 2026-07-08b, 304
load_static -> 2026-07-01a
server: 200 If-Modified-Since=None
sleep 30.0 s
server: 429 If-Modified-Since=Mon, 06 Jul 2026 13:10:00 GMT
sleep 5.0 s
server: 503 If-Modified-Since=Mon, 06 Jul 2026 13:10:00 GMT
sleep 3.4 s
server: 200 If-Modified-Since=Mon, 06 Jul 2026 13:10:00 GMT
load_static -> 2026-07-08b
sleep 30.0 s
server: 304 If-Modified-Since=Mon, 06 Jul 2026 13:10:00 GMT
sleep 30.0 s
```
*Run against a local test server with sleep() replaced by a print, random.seed(1). The 429 waits the full Retry-After; the 503 waits a jittered 3.4 s; the new feed_version triggers one reload.*

Common data quality problems, all from the reference or best practices:

1. **trip_id not found** in the static feed: the realtime feed was built against a newer or older schedule. Check feed_version, refresh the zip, count unmatched updates.
2. **Missing start_date**: late trips collide with the next day's instance.
3. **Unset fields read as zeros**: a missing delay looks like "on time". Always check presence.
4. **Non-monotonic times**: predicted arrivals should increase from stop to stop; departure should not precede arrival.
5. **Stale data**: header timestamp keeps updating but vehicle timestamps are old. Compare `VehiclePosition.timestamp` with now.
6. **Mismatched IDs between feeds**: a VehiclePosition with vehicle A on trip 4 should pair with a TripUpdate saying the same.
7. **Positions off the route**: best practices expect a vehicle within 200 m of its trip's shape unless a DETOUR alert applies.
8. **Past updates dropped early**: a bus that passed a stop ahead of schedule should keep its update until the scheduled time, or consumers fall back to the schedule.

> **tip:** Validate before you trust. The canonical GTFS Schedule Validator checks a static feed against the spec and best practices (lesson 9 imitates a few of its rules), and checking your own metrics (share of TripUpdates whose trip_id matches, share of stop predictions that decrease, age of vehicle timestamps) catches most problems in a few lines. Lesson 10 computes them on a stream.

> **warn:** A common bug is merging realtime messages instead of replacing state. With FULL_DATASET, a trip missing from the newest message must lose its prediction. Merging keeps stale predictions alive for trips that already finished or were dropped by the producer.

**Quiz:** Your poller sees header timestamps 08:10:30, then 08:10:00, then 08:11:00 from a feed behind a load balancer. What should it do with the 08:10:00 message?
A. Apply it, because the newest download always wins
B. Merge it with the 08:10:30 message entity by entity
C. Ignore it and keep the 08:10:30 state, since the timestamp went backwards
D. Stop polling, the feed is broken

*Answer:* C. Ignore it and keep the 08:10:30 state, since the timestamp went backwards. Best practices say the header timestamp should not decrease, and describe exactly this load balancer case. Keeping the newest state by timestamp avoids flicker between replicas.

**Quiz:** Producer refresh is 30 s and lag is 10 s. You want displayed TripUpdate data never older than the 90 s guideline under the simplified model. What is the longest poll interval that works?
A. 30 s
B. 50 s
C. 60 s
D. 90 s

*Answer:* B. 50 s. Worst-case age = L + R + poll = 10 + 30 + poll must be at most 90, so poll is at most 50 s. At 60 s the worst case is 100 s. The model ignores network time, so real systems leave some margin.

## Lesson 8: Journey planning over GTFS: Connection Scan and RAPTOR

The question most riders ask an app is not "when is the next bus" but "how do I get there". A **journey planner** answers: leaving stop S1 at 07:55, what is the earliest I can reach S7, and with how many changes? It reuses everything so far: service days decide which trips exist, stop times give the timetable, transfers.txt gives change times, and realtime delays change the answer. Road routing on street graphs is a different problem, covered in the Shortest-path routing course.

The toy network for this lesson: route R1's trip **T1** (S1 08:00, S2 08:06, S3 08:13, S4 08:21, S5 08:30); route R2's trips **U1** (S6 08:05, S3B 08:16, S7 08:28) and **U2** (S6 08:20, S3B 08:31, S7 08:43); and a slow direct bus **V1** (S1 08:02, S7 08:50). S3 and S3B are the two platforms of station Central, with a transfers.txt row S3 to S3B of 120 s.

The Connection Scan Algorithm (CSA, by Dibbelt, Pajor, Strasser and Wagner) models the timetable as **connections**: a vehicle driving from one stop to the next without an intermediate halt, the 5-tuple (departure stop, arrival stop, departure time, arrival time, trip). T1 is four connections, V1 one, U1 and U2 two each: nine in total, sorted by departure time.

Before routing, expand service days (lesson 2): in the paper's model a trip is one dated run (the same train on the next day is a different trip), so connections are built for a date from the trips whose service_id is active on it, with times turned into instants. A trip with times past 24:00:00 contributes connections on the next calendar day.

CSA keeps two arrays: S, the earliest known arrival at each stop, and T, a bit per trip saying whether the rider can be sitting in it. It scans every connection in departure order. A connection is **reachable** if its trip bit is set or S at its departure stop is no later than its departure time. A reachable connection sets the trip bit and improves S at its arrival stop and at every stop a footpath leads to. Once S at the target is no later than the next departure, nothing can improve it, so it stops.

**Animation: Connection Scan from S1 at 07:55 to S7**
1. Start: only the source is reached, at 07:55. No trip is boarded yet.
2. 08:00 S1 to S2 on T1: S[S1] = 07:55 is not after 08:00, so it is reachable. T1 is boarded and S2 gets 08:06.
3. 08:02 S1 to S7 on V1: also reachable from S1. S7 gets a first answer, 08:50, with no transfer.
4. 08:05 S6 to S3B on U1: S6 is unreached and U1 is not boarded, so the connection is skipped.
5. 08:06 S2 to S3 on T1: reachable through the trip bit. S3 gets 08:13, and the footpath to platform S3B gives 08:15.
6. 08:13 S3 to S4 on T1 sets S4 to 08:21. Then 08:16 S3B to S7 on U1: S[S3B] = 08:15 is before 08:16, so the rider transfers and S7 improves to 08:28.
7. 08:20 U2 from S6 is unreachable; 08:21 S4 to S5 sets S5. At 08:31, S[S7] = 08:28 is not after the departure, so the scan stops early.

**Predict:** Lesson 4's TripUpdate makes T1 120 s late from S3 onward (S3 at 08:15, S4 08:23, S5 08:32). Rerun CSA from S1 at 07:55. When does the rider reach S7, and how?

*Answer:* **08:43, on U2.** T1 now reaches S3 at 08:15, so the walk to S3B ends at 08:17, one minute after U1 leaves at 08:16. U1's connection is unreachable; U2 at 08:31 is caught and arrives at 08:43, still ahead of V1's 08:50. Nothing in the algorithm changed: apply predicted times to the connections, keep them sorted, and scan again. The CSA paper lists this easy handling of known delays as an advantage.

**Animation: The best journey before and after T1's delay**
1. Schedule: T1 from S1 at 08:00 to S3 at 08:13, 2 minutes to walk to platform S3B, U1 at 08:16, arrive S7 at 08:28. V1 would arrive at 08:50.
2. With T1 120 s late, the walk ends at 08:17, after U1 has left. The connection is missed by one minute.
3. The planner switches to U2 at 08:31 and arrives at 08:43. An app using only the schedule would still promise 08:28.

CSA's transfer model uses **footpaths** between stops, with two rules from the paper: the footpath graph must be transitively closed and obey the triangle inequality, so the best walk between two stops is always a single footpath. A change at the same stop is a loop footpath whose length is the stop's **change time**; without a loop, a rider cannot leave one train and board another there. A transfers.txt row with type 2 maps to a footpath of min_transfer_time; this toy uses a change time of 0 at single stops.

**RAPTOR** (Round-bAsed Public Transit Optimized Router, by Delling, Pajor and Werneck at Microsoft Research) answers a richer question: for every number of trips k, the earliest arrival using at most k trips. It works in **rounds** and uses no priority queue. Its **route** is a set of trips sharing exactly the same sequence of stops, not a GTFS route_id.

Round k has three stages: copy the round k-1 arrivals as upper bounds; scan each route once, starting at the earliest stop **marked** (improved) in the previous round, hopping on the earliest trip catchable there and updating later stops; then relax footpaths from every marked stop. It stops when a round marks nothing. The paper bounds the work at O(K(sum of route lengths + trips + footpaths)) for K rounds.

**Animation: RAPTOR labels per round, from S1 at 07:55**
1. Round 0: only the source is reached, at 07:55, and it is marked. Three RAPTOR routes exist: S1-S2-S3-S4-S5 (T1), S6-S3B-S7 (U1, U2) and S1-S7 (V1).
2. Round 1 scans the routes serving S1. On T1's route the rider hops on T1 and reaches S2 to S5; on V1's route, S7 at 08:50. Footpaths then give S3B 08:15.
3. Round 2 scans routes serving stops marked in round 1. On route S6-S3B-S7 it starts at S3B: the earliest trip leaving at or after 08:15 is U1 (08:16), so S7 improves to 08:28.
4. Round 3 scans routes serving S7, the only stop marked in round 2. S7 ends every route, so nothing improves and RAPTOR stops. Result: (1 trip, 08:50) and (2 trips, 08:28); neither beats the other on both.
5. With T1 late from S3: round 1 gives S3 08:15 and S3B 08:17. In round 2, U1 (08:16) is no longer catchable at S3B, so U2 (08:31) is used and S7 is 08:43.

RAPTOR's output is a **Pareto set**: journeys where no other journey is at least as good on both criteria and better on one. Here a rider can pick "direct, arrive 08:50" or "one change, arrive 08:28"; neither dominates the other. The paper reports that on London's network RAPTOR computed all Pareto-optimal journeys between two random locations an order of magnitude faster than previous approaches, and that it needs no preprocessing, so it works when the timetable changes.

Production planners use these ideas. The OpenTripPlanner documentation's version comparison lists the transit routing algorithm as generalized-cost A* in OTP 1 and multi-criteria range-RAPTOR in OTP 2.

> **warn:** Feed realtime into routing carefully. A CANCELED trip removes its connections; a SKIPPED stop removes boarding and alighting there but the trip still runs; DUPLICATED and NEW trips add connections; predicted times replace scheduled ones. A plan that only works on the schedule, like T1 to U1 above, can be a promise the bus has already broken.

> **key:** CSA scans time-sorted connections once with an arrival array and a trip bit; RAPTOR scans each route once per round and returns earliest arrivals for every number of trips. Both need dated connections from the service calendar, and both take realtime delays by simply using predicted times.

**Quiz:** A GTFS route R9 has trips that run S1-S2-S3-S4 and short-turn trips that run S1-S2-S3 only. A RAPTOR implementation builds one RAPTOR route per route_id. What breaks?
A. RAPTOR routes must have identical stop sequences; R9 must be split into two RAPTOR routes, or trips and stops no longer line up
B. Nothing, RAPTOR routes and GTFS routes are the same thing
C. Only the footpath stage, which ignores route_id
D. The Pareto set gains an extra journey per short-turn trip

*Answer:* A. RAPTOR routes must have identical stop sequences; R9 must be split into two RAPTOR routes, or trips and stops no longer line up. RAPTOR's route scan assumes every trip of a route visits the same stops in the same order, so it can read trip t's time at the i-th stop. Short-turn trips break that indexing. Implementations group trips by stop pattern, not by route_id.

**Quiz:** Stops have a 2 min change time, modelled as loop footpaths, so S[x] for a stop reached by bus is arrival + 2 min. A CSA implementation drops the trip bit and tests only S[dep stop] <= dep time. T1 reaches S2 at 08:06 and leaves at 08:06. What goes wrong?
A. Nothing, the trip bit is only an optimization
B. T1 is reached twice and S2 gets two labels
C. The scan stops too early at S2
D. A rider seated on T1 cannot continue: S[S2] = 08:08 is after 08:06, so the next T1 connection looks unreachable

*Answer:* D. A rider seated on T1 cannot continue: S[S2] = 08:08 is after 08:06, so the next T1 connection looks unreachable. The trip bit is what lets a rider stay seated through a stop. Without it, staying on board is treated as getting off and boarding again, which the change time forbids, so later stops of T1 are never reached.

## Lesson 9: Lab: a synthetic feed in SQLite, service days and validation

Time to run the schedule half of the course on a whole feed. No real agency data is used: a short generator script (not shown; it only writes the CSV rows described here, with lesson 6's SH1 as the shape) creates a synthetic feed that grows the toy. Route R1 now runs every 10 minutes from 07:00 to 09:00 (trips T0700 to T0900, so T0800 is lesson 1's T1) plus the night trip T2440 (lesson 1's T2, 24:40:00 to 25:10:00). Route R2 has U1 and U2 through platform S3B, and route R3 has a frequency template F1. The feed has every file the course used: agency, stops (with station CEN), routes, trips, stop_times with shape_dist_traveled, calendar, calendar_dates (the July 3 holiday), shapes, frequencies, transfers and feed_info.

GTFS is CSV, so loading it is easy; the work is in the types. A time such as 25:10:00 is not a valid time of day in SQLite or Python, so store **seconds since the service-day origin** next to the text. The loader below reads every file into a table of the same name and adds that column, plus an index for "departures at a stop".

```
import csv, glob, os, sqlite3
db = sqlite3.connect("gtfs.db")
for path in sorted(glob.glob("feed/*.txt")):
    name = os.path.basename(path)[:-4]
    rows = list(csv.reader(open(path, newline="")))
    db.execute(f"DROP TABLE IF EXISTS {name}")
    db.execute(f"CREATE TABLE {name} ({', '.join(rows[0])})")
    db.executemany(f"INSERT INTO {name} VALUES ({', '.join('?' * len(rows[0]))})", rows[1:])
# GTFS times can exceed 24:00:00, so store seconds since the service-day origin
db.execute("ALTER TABLE stop_times ADD COLUMN dep_s INTEGER")
db.execute("""UPDATE stop_times SET dep_s =
  CAST(substr(departure_time, 1, instr(departure_time, ':') - 1) AS INTEGER) * 3600
  + CAST(substr(departure_time, -5, 2) AS INTEGER) * 60 + CAST(substr(departure_time, -2) AS INTEGER)""")
db.execute("CREATE INDEX st_stop ON stop_times (stop_id, dep_s)")
db.commit()
print({t: db.execute(f"SELECT count(*) FROM {t}").fetchone()[0]
       for (t,) in db.execute("SELECT name FROM sqlite_master WHERE type='table' ORDER BY name")})
# {'agency': 1, 'calendar': 1, 'calendar_dates': 1, 'feed_info': 1, 'frequencies': 1, 'routes': 3, 'shapes': 6, 'stop_times': 78, 'stops': 9, 'transfers': 1, 'trips': 17}
```
*Load the synthetic feed into a throwaway SQLite database (Python 3.9 or later, sqlite3 3.51). Every column stays text except the derived dep_s.*

**Which services run on a date** is one SQL statement: weekly pattern and date range from calendar.txt, minus removals, plus additions from calendar_dates.txt. **Departures in a wall-clock window** then need two service days: date D itself, and D - 1 for trips whose times are 24:00:00 or later, shifted by 86400 s. Forgetting the second query is the classic after-midnight bug.

```
import sqlite3
from datetime import date, timedelta
db = sqlite3.connect("gtfs.db")
DAYS = ["monday","tuesday","wednesday","thursday","friday","saturday","sunday"]
def active(d):
    ymd = d.strftime("%Y%m%d")
    return [s for (s,) in db.execute(f"""
      SELECT service_id FROM calendar
       WHERE {DAYS[d.weekday()]} = '1' AND start_date <= :d AND end_date >= :d
         AND service_id NOT IN (SELECT service_id FROM calendar_dates
                                 WHERE date = :d AND exception_type = '2')
      UNION
      SELECT service_id FROM calendar_dates WHERE date = :d AND exception_type = '1'""",
      {"d": ymd})]
def departures(stop, day, t0, t1):
    """Departures at stop between wall-clock t0 and t1 (seconds) on calendar date day.
    Service day D-1 contributes trips whose times are 24:00:00 or later."""
    out = []
    for svc_day, shift in [(day - timedelta(days=1), 86400), (day, 0)]:
        for svc in active(svc_day):
            out += db.execute("""
              SELECT st.trip_id, st.departure_time, :sd FROM stop_times st
                JOIN trips t ON t.trip_id = st.trip_id
               WHERE st.stop_id = :stop AND t.service_id = :svc
                 AND st.dep_s BETWEEN :a AND :b ORDER BY st.dep_s""",
              {"stop": stop, "svc": svc, "a": t0 + shift, "b": t1 + shift,
               "sd": svc_day.isoformat()}).fetchall()
    return out
for d in [date(2026, 7, 2), date(2026, 7, 3), date(2026, 7, 4)]:
    print(d, d.strftime("%a"), "active:", active(d),
          "| S3 00:00-01:30:", departures("S3", d, 0, 5400))
```
*Active services per date, and departures in a wall-clock window across two service days.*

```
# output
2026-07-02 Thu active: ['WKDY'] | S3 00:00-01:30: [('T2440', '24:53:00', '2026-07-01')]
2026-07-03 Fri active: [] | S3 00:00-01:30: [('T2440', '24:53:00', '2026-07-02')]
2026-07-04 Sat active: [] | S3 00:00-01:30: []
```
*Departures at S3 between 00:00 and 01:30 on three calendar dates. The third value is the service day each departure belongs to.*

**Predict:** July 3, 2026 is removed from WKDY by calendar_dates.txt. The query above still lists a departure at S3 at 00:53 on Friday July 3, and none at 00:53 on Saturday July 4. Why?

*Answer:* The 00:53 Friday bus is T2440 of **Thursday's** service day (24:53:00 on July 2), and Thursday runs. Saturday's 00:53 bus would belong to Friday's service day, which the holiday removed. The SQL found it because it also searched service day D - 1 with the 86400 s shift. This is lesson 2's timeline, reproduced by a query.

```
import sqlite3
from datetime import datetime, date
from zoneinfo import ZoneInfo
db = sqlite3.connect("gtfs.db")
sec = lambda t: sum(int(x) * m for x, m in zip(t.split(":"), (3600, 60, 1)))
hms = lambda s: "%02d:%02d:%02d" % (s // 3600, s % 3600 // 60, s % 60)
def origin(d, tz):                      # noon minus 12 hours on service day d, as POSIX time
    return int(datetime(d.year, d.month, d.day, 12, tzinfo=ZoneInfo(tz)).timestamp()) - 43200
tz = db.execute("SELECT agency_timezone FROM agency").fetchone()[0]
for trip, a, b, h, exact in db.execute("SELECT * FROM frequencies"):
    starts = list(range(sec(a), sec(b), int(h)))        # end_time is excluded
    print(trip, "exact_times", exact, "starts:", [hms(s) for s in starts])
for d, t in [(date(2026, 7, 6), "25:10:00"), (date(2026, 3, 8), "08:00:00")]:
    p = origin(d, tz) + sec(t)
    print(d, t, "is POSIX", p, datetime.fromtimestamp(p, ZoneInfo(tz)).isoformat())
# F1 exact_times 1 starts: ['06:00:00', '06:15:00', '06:30:00', '06:45:00']
# 2026-07-06 25:10:00 is POSIX 1783404600 2026-07-07T01:10:00-05:00
# 2026-03-08 08:00:00 is POSIX 1772974800 2026-03-08T08:00:00-05:00
```
*Expand frequencies.txt and convert service-day times to instants with the noon-minus-12h origin (zoneinfo, America/Chicago).*

Two details in that output. F1 has `end_time` 06:50:00, not 07:00:00: for `exact_times=1` the spec requires end_time to be greater than the last desired start but less than that start plus `headway_secs`, so 06:45 is the last trip. And on 2026-03-08, the spring daylight saving change, 08:00:00 still lands at 08:00 local time (UTC minus 5 after the change) because the origin is noon minus 12 hours, as lesson 2 warned.

**Validation.** MobilityData's canonical GTFS Schedule Validator checks a zip against the reference and best practices and reports notices at three severities: ERROR for violations of the reference ("required", "must"), WARNING for best practices ("should", "recommend"), and INFO for unexpected findings. It is a Java application run as `java -jar gtfs-validator-cli.jar -i gtfs.zip -o output`, writing report.html and report.json (not run here: it needs Java and a download). To see what its notices mean, the lab breaks a copy of the feed on purpose and checks it with a small script that uses the validator's notice codes for seven of its rules.

**Animation: Five broken trips in the copy of stop_times.txt**
1. One error per trip, columns are stop_sequence 1 to 5. Each maps to an ERROR notice in the validator's rule list.
2. T0710 seq 3 names stop S9, which is not in stops.txt: foreign_key_violation.
3. T0720 arrives at seq 4 at 07:12, before it left seq 3 at 07:33: stop_time_with_arrival_before_previous_departure_time.
4. T0730's last stop has no times. The first and last stop must have both arrival and departure: missing_trip_edge.
5. T0740 seq 2 has 7:46:0. Times must be H:MM:SS, HH:MM:SS or HHH:MM:SS (25:35:00 is fine): invalid_time.
6. T0750 seq 3 has shape_dist_traveled 2000, equal to seq 2. Distances must strictly increase: decreasing_or_equal_stop_time_distance.

```
import csv, re, sys
from geom import snap   # lesson 6's code block saved as geom.py; snap() returns (segment, offset, along)
D = sys.argv[1]
rd = lambda n: list(csv.DictReader(open(f"{D}/{n}.txt", newline="")))
TIME = re.compile(r"^\d{1,3}:\d\d:\d\d$")   # H:MM:SS, HH:MM:SS or HHH:MM:SS
sec = lambda t: sum(int(x) * m for x, m in zip(t.split(":"), (3600, 60, 1)))
stops, out, trips = {s["stop_id"]: s for s in rd("stops")}, set(), {}
for s in stops.values():
    p = stops.get(s["parent_station"])
    if s["location_type"] == "0" and p and p["location_type"] != "1":
        out.add(("ERROR", "wrong_parent_location_type", s["stop_id"]))
for r in rd("stop_times"):
    t = r["trip_id"]; trips.setdefault(t, []).append(r)
    if r["stop_id"] not in stops: out.add(("ERROR", "foreign_key_violation", f"{t} {r['stop_id']}"))
    for f in ("arrival_time", "departure_time"):
        if r[f] and not TIME.match(r[f]): out.add(("ERROR", "invalid_time", f"{t} {r[f]}"))
```
*check.py, part 1: helpers, the parent-station rule, and per-row rules (foreign keys and time format). It reads the copy named on the command line: the five stop_times rows shown in the figure above, plus two edits to stops.txt (S3B and S4).*

```
for t, rows in trips.items():
    rows.sort(key=lambda r: int(r["stop_sequence"]))
    for r in (rows[0], rows[-1]):
        if not (r["arrival_time"] and r["departure_time"]): out.add(("ERROR", "missing_trip_edge", t))
    for a, b in zip(rows, rows[1:]):
        x, y, q = a["departure_time"], b["arrival_time"], b["stop_sequence"]
        if TIME.match(x) and TIME.match(y) and sec(y) < sec(x):
            out.add(("ERROR", "stop_time_with_arrival_before_previous_departure_time", f"{t} seq {q}"))
        if b["shape_dist_traveled"] and float(b["shape_dist_traveled"] or 0) <= float(a["shape_dist_traveled"] or 0):
            out.add(("ERROR", "decreasing_or_equal_stop_time_distance", f"{t} seq {q}"))
for sid in sorted({r["stop_id"] for r in rd("stop_times") if r["trip_id"][0] == "T"} & set(stops)):
    d = snap(float(stops[sid]["stop_lat"]), float(stops[sid]["stop_lon"]))[1]
    if d > 100: out.add(("WARNING", "stop_too_far_from_shape", f"{sid} {d:.0f} m"))
print(*sorted(out), len(out), sep="\n")
# ('ERROR', 'decreasing_or_equal_stop_time_distance', 'T0750 seq 3')
# ('ERROR', 'foreign_key_violation', 'T0710 S9')
# ('ERROR', 'invalid_time', 'T0740 7:46:0')
# ('ERROR', 'missing_trip_edge', 'T0730')
# ('ERROR', 'stop_time_with_arrival_before_previous_departure_time', 'T0720 seq 4')
# ('ERROR', 'wrong_parent_location_type', 'S3B')
# ('WARNING', 'stop_too_far_from_shape', 'S4 300 m')
# 7
```
*check.py, part 2: per-trip rules and the stop-to-shape distance, then its output on the broken copy. On the clean feed it prints 0.*

Two notices did not come from stop_times. S3B's parent_station was changed to S3, a platform; a platform's parent must be a station, so that is wrong_parent_location_type. And S4 was moved about 300 m north: stop_too_far_from_shape is a WARNING because best practices, not the reference, say shapes should pass within 100 m of the stops a trip serves. The real validator checks far more, and its expired_calendar warning would also fire on this feed if validated after its service ended on 2026-08-31.

> **warn:** Do not fix a broken feed silently in your loader. Skipping a trip with a bad time or an unknown stop hides the problem from the agency and from your own metrics. Log the notice with its code and row, keep a count per feed version, and report it upstream; the validator's codes give both sides the same vocabulary.

> **key:** Store GTFS times as seconds since the service-day origin, query two service days for any wall-clock window, and validate every new zip before swapping it in. ERROR notices break the reference; WARNING notices break best practices.

**Quiz:** frequencies.txt has F1, start_time 06:00:00, headway_secs 900, exact_times 1, and you want trips at 06:00, 06:15, 06:30 and 06:45 only. Which end_time is valid?
A. 07:00:00, one headway after the last trip
B. 06:45:00, the last trip's start
C. 06:50:00
D. Any time after 06:45:00

*Answer:* C. 06:50:00. For exact_times 1 the reference requires end_time greater than the last desired start time (06:45) and less than that start plus headway_secs (07:00). 06:50 satisfies both; 07:00 equals the upper bound and 06:45 equals the lower one.

**Quiz:** A departures query for 00:00 to 01:30 on a date only searches service day D. On which kind of trip does it fail?
A. Frequency trips with exact_times 0
B. Trips added by calendar_dates.txt
C. Trips on routes without a shape
D. Trips of the previous service day with times of 24:00:00 or more, such as T2440 at 24:53:00

*Answer:* D. Trips of the previous service day with times of 24:00:00 or more, such as T2440 at 24:53:00. Late-night trips belong to the previous day's service and are written with times past 24:00:00. They only show up if you also query service day D - 1 and shift its times by 86400 s (or, on DST days, use the noon-minus-12h origin).

## Lesson 10: Lab: synthetic realtime feeds and how accurate the predictions are

The last lab runs the realtime half end to end and asks the question agencies and app makers actually care about: **how wrong are the predictions, and how does that grow with the time ahead?** To measure error you need the true arrival times, which a real archive only approximates. Here the truth is known because it is synthetic: a small model generates one service day of route R1 on the lab feed, and a producer turns it into GTFS Realtime messages every 30 s.

The synthetic truth (a simplified model, not real data): each trip leaves S1 a little late (normal with mean 30 s and standard deviation 40 s, clipped at 0 so never early); each segment takes its scheduled time times a random factor (lognormal, sigma 0.08), 15% slower from 07:30 to 08:30; buses dwell 10 to 40 s at S2 to S4, although the schedule has no dwell. From that, the producer publishes three feeds per poll:

- **VehiclePositions**: the true position with 8 m of GPS noise per axis. T0730's clock sticks for 5 minutes (stale timestamps).
- **TripUpdates**: the producer snaps its own fix (lesson 6) and sends one StopTimeUpdate, the current delay at the next stop.
- **Alerts**: NO_SERVICE for the cancelled trip.

Schedule-relationship cases are in the stream: T0820 CANCELED, T0840 SKIPPED at S4, a DUPLICATED copy of T0800 starting at 08:05 (TripProperties trip_id T0800-D1), and for 10 minutes a TripUpdate for T0715, a trip_id that is not in the static feed.

This lab does not use the gtfs-realtime-bindings package, only the protobuf runtime. So the message classes were built from the official gtfs-realtime.proto: `protoc --descriptor_set_out=gtfsrt.desc gtfs-realtime.proto` compiles the schema to a descriptor set (a binary file describing every message, field and enum), and the module below turns it into the same classes, with the same names, under the same import path. Everything in this lab serializes to real protobuf bytes and parses them back.

```
# Stand-in for gtfs-realtime-bindings: message classes built at import time from the
# official gtfs-realtime.proto (compiled by protoc to a descriptor set). Same names and API.
import os
from google.protobuf import descriptor_pb2, descriptor_pool, message_factory
_fds = descriptor_pb2.FileDescriptorSet()
with open(os.path.join(os.path.dirname(__file__), "gtfsrt.desc"), "rb") as f:
    _fds.ParseFromString(f.read())
_pool = descriptor_pool.DescriptorPool()
for _f in _fds.file:
    _pool.Add(_f)
_file = _pool.FindFileByName("gtfs-realtime.proto")
for _name, _d in _file.message_types_by_name.items():
    globals()[_name] = message_factory.GetMessageClass(_d)
```
*A stand-in for google/transit/gtfs_realtime_pb2.py, built from protoc's descriptor set with protobuf's message_factory. With the bindings installed you would not need it.*

```
import numpy as np
from datetime import datetime
from zoneinfo import ZoneInfo
from google.transit import gtfs_realtime_pb2 as rt  # or the stand-in module above
import sim, geom                  # sim.py: the truth model above; geom.py: lesson 6's snap code
from sim import SD, OFF, STARTS   # stop distances (m), scheduled offsets (s), R1 starts
ORIGIN = int(datetime(2026, 7, 6, 12, tzinfo=ZoneInfo("America/Chicago")).timestamp()) - 43200
def tid(s0): return "T%02d%02d" % (s0 // 3600, s0 % 3600 // 60)       # tid(28800) is "T0800"
CANCEL, SKIP = 8*3600 + 1200, (8*3600 + 2400, 3)       # T0820 canceled; T0840 skips S4
rng = np.random.default_rng(2026)
truth = sim.run_day(rng, [s for s in STARTS if s != CANCEL], skip=SKIP)  # {s0: (arr, dep)}
hist = [sim.run_day(np.random.default_rng(100 + k)) for k in range(20)]  # 20 past days
def med(xs): return float(np.median(xs))
MED = {(i, h): med([a[i+1] - d[i] for day in hist for a, d in day.values()
                    if int(d[i] // 3600) == h]) for i in range(4) for h in (7, 8, 9)}
DW = [0] + [med([d[i] - a[i] for day in hist for a, d in day.values()]) for i in (1, 2, 3)] + [0]
DUP = 8*3600 + 300                                      # the copy of T0800 starting 08:05
truth[DUP] = sim.run_day(rng, [DUP])[DUP]
def key(s0): return "T0800-D1" if s0 == DUP else tid(s0)
def sched(s0, j): return s0 + OFF[j]
# at 08:00 to 08:59: MED[(2, 8)] = 507 s (S3 to S4), DW[3] = 24 s, MED[(3, 8)] = 589 s
```
*lab2.py, part 1: setup. sim.py (not shown) implements the truth model described above as run_day(rng, starts, skip); geom.py is lesson 6's snap code, unchanged. The rest of the lab uses only these names.*

```
STATIC = {tid(s): s for s in STARTS}                  # trip_id -> scheduled start (static feed)
def consume_tu(blob):
    """Spec rules: time beats delay, delay carries forward, SKIPPED passes it on, NO_DATA stops it."""
    f = rt.FeedMessage(); f.ParseFromString(blob); out, bad = {}, 0
    SR, SK = rt.TripDescriptor, rt.TripUpdate.StopTimeUpdate
    for e in f.entity:
        t = e.trip_update; td = t.trip
        if td.trip_id not in STATIC: bad += 1; continue
        if td.schedule_relationship in (SR.CANCELED, SR.DELETED): out[td.trip_id] = "canceled"; continue
        s0 = STATIC[td.trip_id]; k = td.trip_id
        if td.schedule_relationship == SR.DUPLICATED:
            h, m, s = map(int, t.trip_properties.start_time.split(":")); s0 = h*3600 + m*60 + s
            k = t.trip_properties.trip_id
        upd = {u.stop_sequence: u for u in t.stop_time_update}; delay, pred = None, {}
        for j in range(5):
            u = upd.get(j + 1)
            if u is not None and u.schedule_relationship == SK.NO_DATA: delay = None
            elif u is not None and u.schedule_relationship == SK.SKIPPED: pred[j] = "skip"; continue
            elif u is not None and u.arrival.HasField("time"): delay = u.arrival.time - ORIGIN - (s0 + OFF[j])
            elif u is not None and u.arrival.HasField("delay"): delay = u.arrival.delay
            if delay is not None: pred[j] = s0 + OFF[j] + delay
        out[k] = pred
    return out, bad, len(f.entity)
```
*lab2.py, part 2. It comes after produce(), the producer, which is not shown: about 40 lines that turn truth into the three feeds per poll as described above. The consumer side of TripUpdates: lesson 4's propagation plus lesson 5's trip-level cases.*

```
exec(open("lab2.py").read().split("BINS = ")[0])
def hms(s): return "%02d:%02d:%02d" % (s // 3600, s % 3600 // 60, s % 60)
f = rt.FeedMessage(); f.header.gtfs_realtime_version = "2.0"
t = f.entity.add(id="tu-T0800").trip_update; t.trip.trip_id = "T0800"; t.trip.start_date = "20260706"
t.stop_time_update.add(stop_sequence=2).arrival.time = ORIGIN + 8*3600 + 6*60 + 150   # explicit time
t.stop_time_update.add(stop_sequence=3).arrival.delay = 60                           # delay only
t.stop_time_update.add(stop_sequence=4, schedule_relationship=rt.TripUpdate.StopTimeUpdate.SKIPPED)
pred = consume_tu(f.SerializeToString())[0]["T0800"]
print({j + 1: (v if v == "skip" else hms(v)) for j, v in pred.items()})
# {2: '08:08:30', 3: '08:14:00', 4: 'skip', 5: '08:31:00'}
```
*Runs lab2.py up to its scoring loop (setup, produce() and both consumers), then feeds consume_tu one hand-made update: a time at seq 2 (implied delay +150 s), a delay at seq 3, SKIPPED at seq 4. Seq 5 inherits seq 3's +60 s across the skip.*

```
def consume_vp(blob, now):
    """ETA from position: remaining part of the current segment plus later segments, by historical medians."""
    f = rt.FeedMessage(); f.ParseFromString(blob); out, stale = {}, 0
    for e in f.entity:
        v = e.vehicle; t = v.timestamp - ORIGIN
        if now - t > 90: stale += 1; continue            # best-practice age limit
        dist = geom.snap(v.position.latitude, v.position.longitude)[2]
        i = next((j for j in range(4) if dist < SD[j+1]), 3)
        s0 = DUP if v.trip.trip_id == key(DUP) else STATIC[v.trip.trip_id]
        start = max(t, s0) if dist < 30 else t             # layover: wait for the scheduled departure
        frac = (SD[i+1] - dist) / (SD[i+1] - SD[i]); eta = start + frac * MED[(i, int(start // 3600))]
        pred = {i + 1: eta}
        for j in range(i + 1, 4):
            eta += DW[j] + MED[(j, int(eta // 3600))]; pred[j + 1] = eta
        out[v.trip.trip_id] = pred
    return out, stale, len(f.entity)
```
*lab2.py, part 3: the VehiclePosition predictor from lesson 6. snap() gives the distance, then the rest of the segment and later segments use the setup's MED and DW medians, with a layover rule and the 90 s staleness limit.*

**Scoring.** At every poll (every 30 s from 06:59 to 09:44:30), for every running trip and every stop it has not reached, compare each predictor with the true arrival. The **horizon** is how far ahead the true arrival is; bucket it into 0-2, 2-5, 5-10 and 10-20 minutes. Report the mean absolute error (MAE) and the **bias**, the mean of predicted minus actual: negative means the prediction is too early, so riders arrive and wait. Three predictors compete: the schedule alone, what an app shows from the TripUpdates feed, and the VehiclePosition predictor.

```
    for s0, (arr, dep) in truth.items():
        if not (dep[0] <= now < arr[4]): continue
        k = key(s0)
        for j in range(1, 5):
            if arr[j] <= now or (s0 == SKIP[0] and j == SKIP[1]): continue
            h = (arr[j] - now) / 60; b = next((b for b in BINS if b[0] <= h < b[1]), None)
            if b is None: continue
            err["schedule"][b].append(sched(s0, j) - arr[j])
            if k in tp and j in tp[k] and tp[k][j] != "skip": err["TripUpdate"][b].append(tp[k][j] - arr[j])
            if k in vpp and j in vpp[k]: err["VP+medians"][b].append(vpp[k][j] - arr[j])

# archived 139 KiB of protobuf over 332 polls
# horizon                      schedule                 TripUpdate                 VP+medians
#  0-2  min  MAE 189 bias -189 n=204  MAE   6 bias   -4 n=202  MAE   5 bias   -0 n=202
#  2-5  min  MAE 189 bias -189 n=306  MAE  21 bias  -15 n=306  MAE  17 bias   -2 n=303
#  5-10 min  MAE 212 bias -212 n=427  MAE  47 bias  -39 n=427  MAE  36 bias   -5 n=424
# 10-20 min  MAE 242 bias -242 n=629  MAE  99 bias  -96 n=613  MAE  55 bias  -13 n=623
# unmatched trip_id share 1.59%, stale vehicle share 0.66%, non-monotonic TripUpdates 0
```
*lab2.py, part 4 (excerpt): inside the loop over polls, tp and vpp are that poll's consume_tu and consume_vp results, BINS the four horizon buckets and err the error lists. Then the full output. Errors in seconds; n counts scored predictions.*

**Animation: Mean absolute error by horizon, synthetic day**
1. Schedule only: about 3 to 4 minutes wrong at every horizon, because every bus in this synthetic day runs late.
2. TripUpdates with one propagated delay: excellent close in (6 s), but 99 s off at 10-20 minutes, and the bias there is -96 s: the delay keeps growing after the update.
3. VehiclePosition plus historical medians: 55 s at 10-20 minutes with a bias of only -13 s, because the medians already include peak slowdowns and dwells.

Read the numbers with care. The propagated delay assumes the bus will lose no more time, but here delay grows along the route (dwells that the schedule ignores, plus the peak), so the far-ahead predictions are systematically early. The median-based predictor fixes most of that bias. Its advantage is flattered, though: its 20 history days came from the same generator as the truth, so they describe it perfectly. On real data, history only approximates the future, and the gap is what learned models try to close; that is the Time-series forecasting course's territory.

**Where do actual arrivals come from in a real archive?** You do not get a truth table. One way, used here, is to derive arrivals from archived VehiclePositions: find the first two consecutive fixes that bracket the stop's distance and interpolate. Doing that here and comparing with the synthetic truth:

```
40 stop arrivals: mean +13.8 s, MAE 14.2 s, max |err| 36 s
```

Derived arrivals are about 14 s late on average: interpolating between a fix before the stop and one taken while the bus dwells there assumes constant speed, so it lands after the true arrival. At S5 they almost never exist, because the snapped distance cannot pass the end of the shape. So on a real archive with 30 s fixes, a 5 s MAE at 0-2 minutes could not be measured: it is below the error of the reference itself. Here it can only be scored because the truth is synthetic.

**Data-quality metrics**, from the same run: 1.59% of TripUpdate entities had a trip_id missing from the static feed (the T0715 bug), 0.66% of VehiclePositions were older than 90 s when fetched (T0730's stuck clock), and no TripUpdate predicted decreasing times. The last is no surprise: a single propagated delay cannot go backwards. Producers that send explicit times for every stop can, and the same check catches them. Compute these per feed version and per hour, and alert on changes rather than on absolute values.

> **warn:** Score the right trip instances. A cancelled trip has no arrivals to score, and showing it as "no prediction" is a different failure from a wrong prediction. A SKIPPED stop has no arrival at all. A DUPLICATED copy must be matched by its own trip_id, or its errors are charged to the original trip, which left five minutes earlier.

> **key:** Measure prediction error by horizon, always with bias next to MAE, against arrivals whose own error you know. A constant propagated delay is accurate close in and early far ahead when delays grow along the route.

**Quiz:** In this lab the TripUpdate predictor's bias goes from -4 s at 0-2 minutes to -96 s at 10-20 minutes. What causes it?
A. GPS noise, which grows with distance from the vehicle
B. Each update carries the current delay forward unchanged, but buses keep losing time to dwells and peak traffic after it
C. The 30 s polling interval
D. Rounding delays to whole seconds

*Answer:* B. Each update carries the current delay forward unchanged, but buses keep losing time to dwells and peak traffic after it. Propagation assumes zero further delay. When later segments run slower than scheduled, every far-ahead prediction is too early, and the more stops ahead, the more time is lost that the prediction ignores. GPS noise and polling add a few seconds, not a trend.

**Quiz:** Your archive derives actual arrivals from 30 s VehiclePositions, with a mean error of +14 s against truth. A vendor claims their predictions have 4 s MAE at 0-2 minutes on that archive. What do you conclude?
A. The vendor is better than the VehiclePosition predictor, which scored 5 s
B. The claim is true but only for the last stop of each trip
C. The claim cannot be verified this way: the reference arrivals are less accurate than the claimed error
D. MAE is the wrong metric, so the claim is meaningless

*Answer:* C. The claim cannot be verified this way: the reference arrivals are less accurate than the claimed error. An evaluation can only resolve errors larger than the error of its ground truth. With derived actuals biased by about 14 s, differences of a few seconds at short horizons are noise. Short horizons need a sharper reference, such as denser fixes or STOPPED_AT events.

## Sources

- [GTFS Schedule reference (gtfs.org)](https://gtfs.org/documentation/schedule/reference/)
- [GTFS Realtime reference (gtfs.org)](https://gtfs.org/documentation/realtime/reference/)
- [GTFS Realtime: Trip Updates (gtfs.org)](https://gtfs.org/documentation/realtime/feed-entities/trip-updates/)
- [gtfs-realtime.proto (google/transit)](https://github.com/google/transit/blob/master/gtfs-realtime/proto/gtfs-realtime.proto)
- [google/transit repository](https://github.com/google/transit)
- [GTFS Realtime best practices (MobilityData)](https://gtfs.org/documentation/realtime/realtime-best-practices/)
- [GTFS Schedule best practices (MobilityData)](https://gtfs.org/documentation/schedule/schedule-best-practices/)
- [gtfs-realtime-bindings (MobilityData)](https://github.com/MobilityData/gtfs-realtime-bindings)
- [About GTFS: history (gtfs.org)](https://gtfs.org/about/)
- [GTFS Realtime: Trip Modifications (gtfs.org)](https://gtfs.org/documentation/realtime/feed-entities/trip-modifications/)
- [GTFS Realtime: Vehicle Positions (gtfs.org)](https://gtfs.org/documentation/realtime/feed-entities/vehicle-positions/)
- [Protocol Buffers encoding guide (protobuf.dev)](https://protobuf.dev/programming-guides/encoding/)
- [Canonical GTFS Schedule Validator (MobilityData)](https://github.com/MobilityData/gtfs-validator)
- [GTFS Validator rules and severities](https://gtfs-validator.mobilitydata.org/rules.html)
- [Dibbelt, Pajor, Strasser, Wagner: Connection Scan Algorithm (arXiv)](https://arxiv.org/abs/1703.05997)
- [Delling, Pajor, Werneck: Round-Based Public Transit Routing (Microsoft Research page, ALENEX 2012; journal version Transportation Science 49(3), 2015, DOI 10.1287/trsc.2014.0534)](https://www.microsoft.com/en-us/research/publication/round-based-public-transit-routing/)
- [OpenTripPlanner: version comparison](https://docs.opentripplanner.org/en/latest/Version-Comparison/)
- [TheTransitClock (transitime)](https://github.com/TheTransitClock/transitime)
- [RFC 6585: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585)
- [Exponential Backoff And Jitter (AWS Architecture Blog)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
