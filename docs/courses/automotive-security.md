# Automotive and vehicle security

How cars are networked and attacked, and how they are defended: CAN and SecOC, diagnostics, secure boot and OTA, keyless relays, connected-car APIs, EV charging, UN R155 and ISO/SAE 21434 TARA.

Security · Advanced · 16 lessons · about 192 minutes · https://devdump.katkode.com/courses/automotive-security

Why it matters: Automotive OEM security roles (regulated by UN R155 since 2022/2024).

Prerequisites: [IoT and embedded device security](https://devdump.katkode.com/courses/iot-embedded-security.md)

## What you will learn

- Explain why CAN has no sender authentication and how arbitration and error confinement can be abused
- Build and verify a SecOC-style authenticated frame with a truncated CMAC and a freshness counter
- Compare weak UDS seed-key schemes with per-ECU challenge-response and certificate authentication
- Explain how SHE secure boot and Uptane's split trust contain tampered firmware and stolen update keys
- Explain why relay attacks defeat strong fob cryptography and how distance bounding counters them
- Trace the Jeep, CAN injection and Kia portal cases to the control that would have broken each
- Compute an ISO/SAE 21434 risk value from attack potential and impact, and map it to UN R155 duties

## Lesson 1: Inside a modern car: ECUs, domains, zones and gateways

A modern car is a network of small computers. Each one is an **ECU** (electronic control unit): a microcontroller with its own firmware that runs one job, such as fuel injection, braking, a door module or the radio. Stephen Checkoway and colleagues at UC San Diego and the University of Washington described cars in 2011 as "tens of heterogeneous processors" running "millions of lines of code" over internal networks such as CAN ([USENIX Security 2011](https://www.usenix.org/legacy/events/sec11/tech/full_papers/Checkoway.pdf)).

Tiny example: you press the unlock button on a key fob. A radio receiver ECU checks the fob's code, puts a message on an internal bus, and the door ECUs on that bus drive the lock motors. Three computers took part in one click, and none of them was the one you think of as "the car's computer".

The way ECUs and wires are organised is called the **E/E architecture** (electrical and electronic architecture). Two layouts matter:

- **Domain architecture**: ECUs and their cabling are grouped by function, such as powertrain (engine, transmission), chassis (brakes, steering), body (doors, lights, seats) and infotainment. Each domain has its own bus.
- **Zone architecture**: functions are grouped by *where they sit* in the car. A zone controller in each region of the car collects local sensors and actuators and forwards their data to a central computer. Texas Instruments' [white paper](https://www.ti.com/lit/pdf/spry345) says zones reduce the number of ECUs and cable length, and that the body domain will be one of the first to move to zones.

Between buses sits a **gateway** ECU: it receives frames on one bus and copies only the ones it is configured to forward onto another.

Three ECUs face the outside world and need names:

- **Telematics control unit (TCU)**: the cellular modem module that talks to the maker's cloud (remote unlock, location, emergency calls).
- **Head unit** or **IVI** (in-vehicle infotainment): the dashboard screen with radio, navigation, Bluetooth, USB and often Wi-Fi.
- **OBD-II port** (on-board diagnostics, second generation): the connector under the dashboard that workshops plug testers into.

Checkoway's team sorted every way in into three classes: **indirect physical** (mechanics' tools, CDs, USB), **short-range wireless** (Bluetooth, keyless entry, tyre pressure sensors) and **long-range wireless** (cellular telematics, broadcast radio). They compromised a sedan through each class, including a crafted song file and a phone call to the car's modem.

**Animation: Domain layout: three ways in, one gateway**
1. Inside: ECUs grouped into domains, each domain on its own bus. Brakes and steering sit on chassis; engine on powertrain; doors and lights on body.
2. Outside connections: the telematics unit (cellular), the head unit (Bluetooth, USB, Wi-Fi) and the OBD-II port. Each is an attacker position from the IoT course's threat model.
3. The gateway decides what crosses. If it forwards everything, a bug in the head unit becomes a bug in the brakes. Here it lets the head unit and telematics reach only the body bus.
4. The workshop path is wide on purpose: a diagnostic tester must reach every ECU. That is why diagnostics need their own authentication (lesson 8).
5. Simplified: many real cars have several gateways, and older ones put the head unit directly on two buses (the Jeep, lesson 7). Zone designs move the gateway role into zone controllers.

The question a defender asks of any architecture is the one from the IoT course's threat model, made concrete: from each entry point, which safety-relevant ECUs can a compromised component send frames to? The code below models the gateway's forwarding table as data and answers that question for a flat design and a filtered one.

```
# Which safety ECUs can each entry point reach? A flat design puts
# everything on one bus; a gateway forwards only routes in its table.
ENTRY = {"cellular": "telematics", "bluetooth": "head_unit",
         "obd_port": "diag_link"}
SAFETY = {"brakes": "chassis", "steering": "chassis", "engine": "powertrain"}

def reach(entry, routes):
    src = ENTRY[entry]
    return sorted(e for e, bus in SAFETY.items() if bus in routes.get(src, []))

flat = {s: ["chassis", "powertrain", "body"] for s in ENTRY.values()}
gated = {"telematics": ["body"],              # remote lock/unlock only
         "head_unit": ["body"],               # display, audio, climate
         "diag_link": ["chassis", "powertrain", "body"]}  # workshop

for name, routes in [("flat bus", flat), ("gateway", gated)]:
    for e in ENTRY:
        print(f"{name:8} {e:9} -> {reach(e, routes) or 'no safety ECU'}")
```
*Reachability is the first thing to compute for a vehicle design: which entry points can talk to which buses.*

```
flat bus cellular  -> ['brakes', 'engine', 'steering']
flat bus bluetooth -> ['brakes', 'engine', 'steering']
flat bus obd_port  -> ['brakes', 'engine', 'steering']
gateway  cellular  -> no safety ECU
gateway  bluetooth -> no safety ECU
gateway  obd_port  -> ['brakes', 'engine', 'steering']
```
*Output of the code above (a real run).*

**Defender view.** The output shows why gateway configuration is a security control and not just plumbing. The flat design gives a cellular bug the brakes; the filtered design limits it to body functions. The OBD-II path stays wide, so it must be protected by authentication rather than routing. Later lessons fill in each layer: authenticated frames (SecOC), diagnostic access control, signed updates, and monitoring by an intrusion detection system.

> **warn:** A common misconception is that cars are safe because the internal buses are "not on the internet". The 2011 study and the 2015 Jeep case both reached safety ECUs from long-range wireless without touching the car. What matters is the path from each external interface, not whether the bus itself has an IP address.

**Quiz:** A maker moves to a zone architecture with one central computer. Which security question becomes MORE important, not less?
A. Whether the OBD-II port is still under the dashboard
B. Whether LIN is still used for window motors
C. What the central computer and zone controllers forward between zones, since they now route almost all traffic
D. Whether ECUs still use microcontrollers

*Answer:* C. What the central computer and zone controllers forward between zones, since they now route almost all traffic. Zones concentrate routing in a few powerful nodes. Their forwarding rules decide what a compromised zone or connected service can reach, exactly the gateway question from the figure, now for the whole car. The other options do not change the trust boundaries.

**Quiz:** Checkoway and colleagues compromised a car by having it play a crafted song file. Which of their attack-surface classes is that?
A. Indirect physical access
B. Long-range wireless
C. Short-range wireless
D. Direct physical access to the CAN bus

*Answer:* A. Indirect physical access. The file reaches the car on a CD or as a file the owner plays: the attacker never touches the car, but the input arrives through a physical medium. The paper calls this indirect physical access.

## Lesson 2: CAN byte by byte: identifiers, broadcast and arbitration

**CAN** (Controller Area Network) is the bus most ECUs still share. Robert Bosch GmbH published the CAN 2.0 specification in 1991 ([Bosch CAN 2.0](http://esd.cs.ucr.edu/webres/can20.pdf)) for bit rates up to 1 Mbit/s; today it is standardised as ISO 11898-1 together with its faster successor CAN FD ([CAN in Automation](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea)).

Tiny example, from "Remote Exploitation of an Unaltered Passenger Vehicle" (2015) by Charlie Miller and Chris Valasek, security researchers who took remote control of a Jeep Cherokee (lesson 7; [CISA advisory](https://www.cisa.gov/news-events/ics-advisories/icsa-15-260-01)): the tachometer needle is driven by a frame with identifier `0x1FC` carrying 8 data bytes, `07 47 4C C1 70 00 45 48`. The first two bytes, `0x0747`, are 1863: the engine speed in RPM to display. The last two bytes are a counter and a checksum. Nothing in the frame says which ECU sent it or which ECU should read it.

A CAN data frame, field by field, as the Bosch spec defines it:

1. **Start of frame**: one dominant bit that tells every node a frame is starting.
2. **Arbitration field**: the **identifier**, 11 bits in the standard format or 29 bits in the extended format, plus one bit, RTR (remote transmission request), that marks data versus remote-request frames.
3. **Control field**: includes the **DLC** (data length code), the number of data bytes.
4. **Data field**: 0 to 8 bytes.
5. **CRC field**: a 15-bit cyclic redundancy check (CAN FD uses 17 or 21 bits) that catches electrical corruption.
6. **ACK slot**: any node that received the frame correctly overwrites this bit, so the sender knows *someone* heard it.
7. **End of frame**.

The spec is explicit about addressing: "The IDENTIFIER does not indicate the destination of the message, but describes the meaning of the data". Every node sees every frame and filters by identifier. That makes CAN cheap and flexible, and it is the root of its security problem (next lesson).

How do ECUs share one bus without a coordinator? Each bit on the bus is either **dominant** (logical 0) or **recessive** (logical 1). If any node drives a dominant bit, the whole bus reads 0, like a wired-AND. When the bus is idle, several nodes may start at once. Each one sends its identifier from the most significant bit and listens while sending. A node that sends recessive 1 but hears dominant 0 has "lost arbitration and must withdraw without sending one more bit".

The result: the frame with the **lowest identifier** always wins, without any bits being lost. Identifiers are therefore priorities as well as names, and a node that floods the lowest identifier (`0x000`) can starve everyone else.

**Animation: Three ECUs arbitrate for the bus**
1. Three ECUs start sending at the same moment with identifiers 0x244, 0x0C4 and 0x0C8, most significant bit first. The bus row shows what everyone hears.
2. Bit 10: all send 0, bus reads 0, nobody notices anything.
3. Bit 9: 0x244 sends recessive 1 but hears dominant 0. It stops at once and becomes a receiver. Its frame will retry when the bus is free.
4. Bits 8 to 4: the two remaining identifiers agree, so both keep sending.
5. Bit 3: 0x0C8 sends 1, 0x0C4 sends 0. The bus reads 0 and 0x0C8 withdraws.
6. 0x0C4 finishes its identifier and the rest of its frame. Lowest identifier wins, and no bus time was wasted on the collision.

```
# Bitwise arbitration on a wired-AND bus: 0 (dominant) beats 1 (recessive).
# Each node sends its 11-bit identifier MSB first and listens as it sends.
def arbitrate(ids):
    contenders = set(ids)
    for bit in range(10, -1, -1):                 # ID-10 first
        sent = {i: (i >> bit) & 1 for i in contenders}
        bus = min(sent.values())                  # any 0 pulls the bus to 0
        lost = {i for i, b in sent.items() if b != bus}
        if lost:
            print(f"bit {bit:2}: bus={bus}, dropped out: "
                  + ", ".join(f"0x{i:03X}" for i in sorted(lost)))
        contenders -= lost
    return contenders.pop()

winner = arbitrate([0x244, 0x0C4, 0x0C8])
print(f"winner: 0x{winner:03X} (lowest identifier = highest priority)")
```
*The figure's arbitration, computed. Bits are numbered 10 (sent first) down to 0, so bit 9 is the figure's index 1.*

```
bit  9: bus=0, dropped out: 0x244
bit  3: bus=0, dropped out: 0x0C8
winner: 0x0C4 (lowest identifier = highest priority)
```
*Output of the code above (a real run).*

**Predict:** A compromised ECU starts sending frames with identifier 0x000 back to back. What happens to the other ECUs on that bus?

*Answer:* They never win arbitration again. Identifier 0 is all dominant bits, so every other sender loses on the first bit that differs and keeps retrying. This is a denial of service built from the protocol's own priority rule: the Hacking and Countermeasure Research Lab's public car-hacking dataset records exactly this attack, frames with ID `0000` every 0.3 ms ([HCRL dataset](https://ocslab.hksecurity.net/Datasets/car-hacking-dataset)). A defender sees it as a sudden flood of one unexpected identifier, which is trivial for an intrusion detector to flag (lesson 5).

> **key:** A CAN identifier names the *content* of a frame and sets its *priority*. It never names the sender. Every node receives every frame and decides by identifier whether to act on it.

**Quiz:** The CAN spec says the identifier "does not indicate the destination of the message". What does a door ECU do with a frame whose identifier it is configured to accept?
A. Checks the sender's address before acting
B. Asks the gateway whether the sender is allowed
C. Ignores it unless the ACK slot shows the gateway sent it
D. Acts on it, because the identifier alone says what the data means

*Answer:* D. Acts on it, because the identifier alone says what the data means. There is no sender address to check. Message filtering by identifier is the whole addressing scheme, and the ACK slot only proves that some node received the frame. Any authorisation has to be added on top (SecOC, lesson 6).

**Quiz:** Two frames start at the same time: 0x100 and 0x0FF. Which wins, and why?
A. 0x100, because it was queued first
B. 0x0FF, because it is the lower identifier, so it sends a dominant 0 first where they differ
C. Neither: both are destroyed and retried later
D. The one with more data bytes

*Answer:* B. 0x0FF, because it is the lower identifier, so it sends a dominant 0 first where they differ. 0x100 is 001 0000 0000 and 0x0FF is 000 1111 1111. At bit 8 the first sends 1 and the second sends 0; the bus reads 0 and 0x100 withdraws. CAN arbitration never destroys the winning frame.

## Lesson 3: Why CAN trusts everyone, and how its error rules can be abused

Put the last lesson's facts together. A frame has no sender field. Every node hears every frame. A receiver acts on identifier and data alone. So any ECU, or any device spliced into the wires, can send *any* identifier, and receivers cannot tell it from the genuine sender. That is what "CAN has no authentication" means.

Tiny example: the stability control ECU on the chassis bus normally receives wheel speed from the ABS (anti-lock braking system) ECU under one identifier. A compromised infotainment chip on the same bus sends that identifier with a speed of zero. The stability control ECU accepts it exactly as it would accept the real one.

Two features look like protection but are not:

- **The CRC** detects electrical noise. Anyone forging a frame computes a correct CRC as part of sending it; the CAN controller does it automatically.
- **Counters and checksums inside the data**, like the Jeep tachometer frame's last two bytes, exist for functional safety: they catch a stuck or garbled sender. Miller and Valasek's 2015 paper notes that a 2010 Toyota Prius's checksum was "an integer addition checksum (limited to 1-byte)" and was "trivial to figure out by analyzing several messages". A checksum with no secret key can be recomputed by anyone.

CAN was designed for a closed set of ECUs that trust each other, where reliability mattered and attackers were not in the model. UN Regulation 155, the cybersecurity type-approval rule (lesson 15), now lists "Malicious internal (e.g. CAN) messages" as threat 11.1 in its Annex 5.

> **warn:** A frequent mistake in design reviews: "the message has a rolling counter and a checksum, so it cannot be spoofed". Without a secret key, both are computable by an attacker who has watched a few frames. Only a keyed authenticator (lesson 6) stops forgery.

CAN's reliability features can also be turned against it. Every node keeps two counts, a **transmit error count** (TEC) and a **receive error count**. The Bosch spec's rules for a transmitter, simplified:

- each error while transmitting adds 8; each successful frame subtracts 1;
- at TEC 128 or more the node becomes **error passive** (it may only signal errors quietly);
- at TEC 256 or more it is **bus off**: "not allowed to have any influence on the bus", until it has seen 128 occurrences of 11 recessive bits.

These rules make a faulty node remove itself instead of jamming the car. Kyong-Tak Cho and Kang G. Shin (University of Michigan) showed at ACM CCS 2016 that a compromised ECU can cause bit errors in a chosen victim's frames on purpose, raising *the victim's* TEC until it goes bus off ([paper](https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2016/ktcho_busoff_CCS_16.pdf)). They demonstrated this **bus-off attack** on a prototype bus and on two real vehicles.

**Animation: Victim's transmit error count under targeted errors**
1. Ordinary noise: 1 error in 10 transmissions. Each error adds 8, nine clean frames subtract 9, so the count stays at zero. The rules tolerate noise.
2. Half the victim's frames hit an error: the count climbs 3.5 per frame. It would cross error passive (128) after about 37 frames.
3. An attacker forces an error on every transmission: +8 each time. Error passive at frame 16, bus off at frame 32, and the victim falls silent.

The model in the plot is simplified (real counts also depend on retransmissions and on the attacker's own counter), but the arithmetic is the spec's. The defender's question is how to tell an attack from a bad wire. Cho and Shin's countermeasure watches for consecutive errors during transmission of the same frame, a pattern noise rarely produces. The code below applies the counting rules and a two-in-a-row alert, as an IDS (intrusion detection system, lesson 5) would raise it.

```
# Fault confinement from the CAN 2.0 spec, for one transmitter:
# +8 to the transmit error count (TEC) per error, -1 per clean frame.
# TEC >= 128: error passive. TEC >= 256: bus off (node goes silent).
def state(tec):
    return "bus off" if tec >= 256 else "error passive" if tec >= 128 else "error active"

def run(events, alert_after=2):
    tec, streak, log = 0, 0, []
    for n, ev in enumerate(events, 1):
        if ev == "error":
            tec, streak = tec + 8, streak + 1
        else:
            tec, streak = max(tec - 1, 0), 0
        if streak == alert_after:
            log.append(f"frame {n}: IDS alert, {streak} errors in a row on this ID")
        if state(tec) != "error active" and (not log or state(tec) not in log[-1]):
            log.append(f"frame {n}: TEC={tec} -> {state(tec)}")
        if tec >= 256:
            break
    return log

for name, events in [("noisy wire, 1 error per 10 frames", (["ok"] * 9 + ["error"]) * 20),
                     ("an error forced on every transmission", ["error"] * 40)]:
    print(name + ":")
    for line in run(events) or ["stays error active, no alert"]:
        print("  " + line)
```
*Fault confinement rules from Bosch CAN 2.0, part A, applied to a single transmitter.*

```
noisy wire, 1 error per 10 frames:
  stays error active, no alert
an error forced on every transmission:
  frame 2: IDS alert, 2 errors in a row on this ID
  frame 16: TEC=128 -> error passive
  frame 32: TEC=256 -> bus off
```
*Output of the code above (a real run).*

**Defender view.** Prevention on plain CAN is hard: a node that can drive the wires can always disturb them. Detection is practical. Signals worth logging as security events: bursts of error frames on one identifier, an ECU entering bus off while the car is moving, and a known periodic message that suddenly stops. Cho and Shin note that error bursts also come from faults such as improper bus termination, so an alert should open an investigation rather than trigger drastic action.

**Quiz:** An engineer says: "Our brake frames carry a 4-bit counter and an 8-bit checksum, so a compromised head unit on the same bus cannot spoof them." What is wrong?
A. The checksum uses no secret, so the head unit can watch a few frames, learn the pattern and compute valid counters and checksums for its own frames
B. Nothing: the counter prevents replay and the checksum prevents forgery
C. Only the CRC matters, and the head unit cannot compute a CRC
D. Spoofing is impossible because the brake ECU checks the sender address

*Answer:* A. The checksum uses no secret, so the head unit can watch a few frames, learn the pattern and compute valid counters and checksums for its own frames. Counters and checksums protect against faults, not adversaries. Miller and Valasek derived such checksums by inspection. A forger also gets the CRC for free from its CAN controller, and there is no sender address.

**Quiz:** Why does the bus-off attack work even though it never forges a single valid frame?
A. It floods identifier 0x000
B. It overwrites the victim's firmware
C. It exploits the fault-confinement rules: forced errors raise the victim's transmit error count until the victim disconnects itself
D. It changes the bus bit rate

*Answer:* C. It exploits the fault-confinement rules: forced errors raise the victim's transmit error count until the victim disconnects itself. The victim's own error handling switches it off once its count passes 255. That is why Cho and Shin describe it as an abuse of error handling, and why their defence counts consecutive errors rather than inspecting frame contents.

## Lesson 4: Beyond classical CAN: CAN FD, CAN XL, LIN, FlexRay and Ethernet

Cars use several networks side by side, each chosen for cost and timing. Security options depend on which one carries a message, mostly because of one number: **how many bytes fit in a frame**. An authenticator needs room.

Tiny example: a door ECU's "unlock" signal needs 4 bytes. On classical CAN there are 8 bytes in a frame, so adding a 4-byte authenticator fills it exactly. A 6-byte signal plus the same authenticator does not fit at all.

The networks you will meet, with figures from onsemi's [in-vehicle networking overview](https://onsemi.com/pub/Collateral/TND6015-D.PDF) and CAN in Automation (CiA), the CAN users' and makers' association:

- **LIN** (Local Interconnect Network): a 12 V single-wire bus up to 20 kbit/s for cheap sensors and actuators such as window motors. One master node ("commander" in the newest ISO edition, per the [LIN standards page](https://lin-cia.org/standards/)) controls who talks, so there is no arbitration.

The CAN family and FlexRay:

- **Classical CAN**: up to 1 Mbit/s, 0 to 8 data bytes.
- **CAN FD** (flexible data rate): developed by Bosch from 2011. The arbitration phase stays at most 1 Mbit/s, then a bit-rate-switch bit lets the data phase run faster, and the payload grows to 64 bytes ([CiA](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea)).
- **CAN XL**: data fields from 1 to 2048 bytes and bit rates of 20 Mbit/s and higher ([CiA](https://www.can-cia.org/can-knowledge/can-xl)).
- **FlexRay**: up to 10 Mbit/s, with traffic scheduled in fixed time slots (onsemi compares it to a train timetable), plus redundancy and fault tolerance for systems that need deterministic timing.

**Automotive Ethernet** carries the heavy traffic (cameras, central computers, zone backbones):

- **100BASE-T1** ([IEEE 802.3bw](https://www.ieee802.org/3/bw/), approved 27 October 2015): 100 Mbit/s over a single twisted pair, point to point, so a switch is needed for more than two nodes. 1000BASE-T1 does the same at 1 Gbit/s.
- **10BASE-T1S** ([IEEE 802.3cg](https://www.ieee802.org/3/cg/), approved 7 November 2019): 10 Mbit/s that can run as a multidrop bus like CAN, taking turns under PLCA (physical layer collision avoidance), where a coordinator sends a beacon and each node gets a transmit opportunity.

Above Ethernet, ECUs often talk **SOME/IP** (Scalable service-Oriented MiddlewarE over IP), a protocol from **AUTOSAR** (AUTomotive Open System ARchitecture, a partnership of carmakers, suppliers and electronics and software companies that has standardised ECU software since 2003, per its [FAQ](https://www.autosar.org/faq)) for calling services and subscribing to events. Its [specification](https://www.autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_PRS_SOMEIPProtocol.pdf) says a server "may reject" unauthorized clients but leaves those policies "beyond the scope of this specification".

> **warn:** Moving from CAN to Ethernet does not by itself add security. Texas Instruments' zone architecture paper warns that "Ethernet-based attack methods and tools common on the internet will be largely applicable to road vehicles". IP inside the car brings IP's attacks (spoofing, scanning, flooding) along with its bandwidth.

Security add-ons follow the room available. AUTOSAR's SecOC (lesson 6) uses 4 bytes of security data in its first profile (a 1-byte freshness value and a 3-byte tag) so it can squeeze into classical CAN. CAN XL defines an optional data-link security layer, **CANsec**, still "under development in CiA 613-2": a 4-byte header with a freshness value and a 16-byte authentication tag. The code computes what each choice costs in a frame.

```
# Does a signal plus its authentication still fit in one frame?
MAX_PAYLOAD = {"Classical CAN": 8, "CAN FD": 64, "CAN XL": 2048}
SECOC_P1 = 1 + 3        # 8-bit truncated freshness + 24-bit truncated MAC
CANSEC = 4 + 16         # CANsec header + authentication tag (CiA 613-2 draft)

def check(bus, data_bytes, sec_bytes, scheme):
    total = data_bytes + sec_bytes
    fits = total <= MAX_PAYLOAD[bus]
    share = 100 * sec_bytes / total
    print(f"{bus:13} {scheme:9} {data_bytes:2}+{sec_bytes:2}={total:2} bytes "
          f"{'fits' if fits else 'does NOT fit':12} security share {share:3.0f}%")

check("Classical CAN", 4, SECOC_P1, "SecOC P1")
check("Classical CAN", 6, SECOC_P1, "SecOC P1")
check("CAN FD", 6, SECOC_P1, "SecOC P1")
check("CAN FD", 48, 16, "full MAC")
check("CAN XL", 6, CANSEC, "CANsec")
```
*Payload limits per CiA; SecOC Profile 1 sizes per AUTOSAR; CANsec sizes per CiA's CAN XL page (draft).*

```
Classical CAN SecOC P1   4+ 4= 8 bytes fits         security share  50%
Classical CAN SecOC P1   6+ 4=10 bytes does NOT fit security share  40%
CAN FD        SecOC P1   6+ 4=10 bytes fits         security share  40%
CAN FD        full MAC  48+16=64 bytes fits         security share  25%
CAN XL        CANsec     6+20=26 bytes fits         security share  77%
```
*Output of the code above (a real run).*

**Animation: How much of the frame the security bytes take**
1. A 4-byte signal with SecOC Profile 1 on classical CAN: half the 8 bytes are authentication. It fits, just.
2. A 6-byte signal needs 10 bytes with the authenticator: impossible on classical CAN without splitting it into two frames, which AUTOSAR allows as a separate cryptographic PDU.
3. CAN FD fits the same 10 bytes in one frame, and even a full 16-byte MAC next to 48 bytes of data costs only a quarter of the frame.
4. CANsec's 20 bytes are large next to a 6-byte signal but small in a 2048-byte CAN XL frame. Security cost depends on payload size as much as on the scheme.

**Quiz:** A team wants to authenticate a 7-byte steering-angle signal on a classical CAN bus with a 4-byte authenticator. What is a realistic option?
A. Shorten the CRC to make room
B. Send the authenticator in a second, linked frame, or move the signal to CAN FD
C. Use 29-bit identifiers, which carry more data
D. Put the authenticator in the ACK slot

*Answer:* B. Send the authenticator in a second, linked frame, or move the signal to CAN FD. Classical CAN carries at most 8 data bytes. AUTOSAR SecOC can split a secured PDU into the authentic PDU plus a separate cryptographic PDU, at the cost of extra bus load; CAN FD gives 64 bytes. Identifier length, CRC and ACK cannot carry payload.

**Quiz:** Why might a designer pick FlexRay over CAN for a brake-by-wire system despite both lacking built-in authentication?
A. FlexRay encrypts every slot
B. FlexRay has no identifiers, so it cannot be spoofed
C. FlexRay is cheaper per node than LIN
D. FlexRay's fixed time slots and redundant channels give deterministic timing, which a safety function needs

*Answer:* D. FlexRay's fixed time slots and redundant channels give deterministic timing, which a safety function needs. The draw is determinism and fault tolerance, not security. Time slots do make some injections easier to notice (a frame in a slot that should be empty), but forgery protection still has to be added on top.

## Lesson 5: Detecting attacks on the bus: timing, IDs and the IDS manager

If you cannot yet stop a forged frame, you can often notice it. Most CAN traffic is **periodic**: an ECU sends the same identifier every 10, 20 or 100 ms, all day, for the car's whole life. An injected frame has to share that identifier with the genuine sender, so the identifier suddenly arrives twice as often, or more.

Tiny example: identifier `0x0C4` normally arrives every 10 ms. An attacker who wants receivers to act on fake values must out-shout the real ECU, so they send it every 1 ms. A detector that knows the 10 ms period sees frames 1 ms apart and raises an alert, without understanding what the data means.

An **IDS** (intrusion detection system) for CAN typically combines a few cheap rules:

- **Allowlist of identifiers** per bus: anything else (fuzzing, a stray tool) is suspicious at once.
- **Timing**: each periodic identifier must not arrive much sooner than its period.
- **Payload plausibility**: values in range, consistent with related signals (speed against wheel speeds).
- **Context**: diagnostic requests while driving, error-frame bursts (lesson 3), an ECU that goes silent.

The public [HCRL car-hacking dataset](https://ocslab.hksecurity.net/Datasets/car-hacking-dataset) from Korea University's Hacking and Countermeasure Research Lab, logged through the OBD-II port of a real vehicle, contains exactly these attack shapes: DoS with ID `0000` every 0.3 ms, fuzzing with random IDs every 0.5 ms, and spoofed RPM and gear frames every 1 ms, each row flagged T (injected) or R (normal).

**Animation: A spoofed identifier arriving too often**
1. Normal: identifier 0x0C4 every 10 ms. The IDS has learned this period from clean traffic.
2. From 22 ms an injector sends 0x0C4 every 2 ms with its own values (the code uses 1 ms). Receivers cannot tell which frames are genuine.
3. The timing rule fires on every frame closer than half a period to the previous 0x0C4, including the genuine frames at 30 and 40 ms. The rule flags the identifier as under attack, not which copy is fake.

```
import random
random.seed(7)
PERIOD_MS = {0x0C4: 10, 0x244: 20, 0x3E8: 100}   # learned from clean traffic

def traffic(ms, inject=None):
    frames = []
    for cid, p in PERIOD_MS.items():
        t = random.uniform(0, p)
        while t < ms:
            frames.append((t, cid, "R"))
            t += p + random.uniform(-0.5, 0.5)      # normal jitter
    if inject:                                     # (start, stop, id, every)
        a, b, cid, every = inject
        frames += [(a + k * every, cid, "T") for k in range(int((b - a) / every))]
    return sorted(frames)

def ids(frames):
    last, alerts = {}, []
    for t, cid, truth in frames:
        if cid not in PERIOD_MS:
            alerts.append((t, cid, truth, "unknown ID"))
        elif cid in last and t - last[cid] < 0.5 * PERIOD_MS[cid]:
            alerts.append((t, cid, truth, "too soon"))
        last[cid] = t
    return alerts

for name, inj in [("clean", None), ("spoof 0x0C4 every 1 ms", (300, 400, 0x0C4, 1.0)),
                  ("fuzz unknown ID 0x7A1", (300, 310, 0x7A1, 0.5))]:
    f = traffic(1000, inj)
    a = ids(f)
    injected = sum(1 for x in f if x[2] == "T")
    caught = sum(1 for x in a if x[2] == "T")
    false = sum(1 for x in a if x[2] == "R")
    print(f"{name:24} frames={len(f):4} injected={injected:3} "
          f"flagged={caught:3} false alarms={false}")
```
*Synthetic traffic only: three periodic identifiers with jitter, then a spoof and a fuzz burst. Truth flags T and R mimic the HCRL dataset's format.*

```
clean                    frames= 161 injected=  0 flagged=  0 false alarms=0
spoof 0x0C4 every 1 ms   frames= 260 injected=100 flagged= 99 false alarms=10
fuzz unknown ID 0x7A1    frames= 180 injected= 20 flagged= 20 false alarms=0
```
*Output of the code above (a real run).*

Read the output carefully. The unknown-ID rule is exact: 20 of 20 fuzz frames, no false alarms. The timing rule catches 99 of 100 spoofed frames (the first one arrived after a long enough gap) but also flags 10 genuine frames that happened to land just after a fake one. That is not a bug in the detector; the timing rule alone cannot tell which copy is real (physical-layer fingerprinting research can, at extra cost). The alert tells responders *which signal* is under attack and when.

AUTOSAR also defines where these alerts go. Security sensors in the software report **security events**; the **IdsM** (Intrusion Detection System Manager) filters and qualifies them by configurable rules, stores qualified events in the ECU or forwards them to the **IdsR** (IDS Reporter), "which might pass the QSEv data to a security operation center (SOC) in the backend", per its [specification](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_IntrusionDetectionSystemManager.pdf). QSEv means qualified security event. In the backend a **VSOC** (vehicle security operations centre) correlates events across the fleet.

UN R155 makes this monitoring a duty: the maker's processes must "monitor for, detect and respond to cyber-attacks", the monitoring must be continual and include "vehicles after first registration", and results go to the approval authority "at least once a year" ([R155 text](https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng/pdf), 7.2.2.2, 7.2.2.4 and 7.4.1).

> **key:** Timing and allowlist rules are cheap, explainable and catch the injection patterns seen in real datasets. They detect; they do not prevent, and on plain CAN they cannot say which frame is genuine. Pair them with authentication where it matters.

**Quiz:** A periodic identifier normally arrives every 20 ms. The IDS sees it at 0, 20, 21, 40, 41 and 60 ms. What is the best reading?
A. A second sender is injecting the same identifier roughly once per period, which the timing rule should flag
B. Normal jitter; ignore
C. The genuine ECU has crashed
D. A fuzzing attack with random identifiers

*Answer:* A. A second sender is injecting the same identifier roughly once per period, which the timing rule should flag. Frames 1 ms after the expected ones are far inside half a period. Jitter on the real ECU is fractions of a millisecond. Fuzzing would show identifiers outside the allowlist; a crash would show a gap, not extra frames.

**Quiz:** Why does R155 require monitoring "after first registration" rather than only testing before sale?
A. Because testing before sale is optional
B. Because new attacks appear during the years a vehicle is on the road, and only fleet monitoring reveals them
C. Because the IDS needs a cellular connection to work
D. Because type approval expires after one year

*Answer:* B. Because new attacks appear during the years a vehicle is on the road, and only fleet monitoring reveals them. Cars stay in service for many years and attack techniques change (the 2023 CAN injection thefts used a method nobody had planned for). Monitoring and yearly reporting keep the risk assessment current.

## Lesson 6: SecOC: authenticating CAN frames with a MAC and a freshness value

The fix for "anyone can send any identifier" is to make a frame prove it came from someone holding a secret key. That proof is a **MAC** (message authentication code): a short tag computed from the message and a key shared by sender and receivers. Without the key, an attacker cannot compute a tag that verifies, and changing even one bit of the message changes the correct tag completely. A MAC needs no public-key maths, so a small ECU can compute it in microseconds.

Tiny example: the body controller sends "unlock" as 4 bytes. It appends a counter value and a 3-byte tag. The door ECU recomputes the tag with its copy of the key; a match means the frame came from a key holder and was not altered.

AUTOSAR specifies this as **SecOC** (Secure Onboard Communication) ([protocol spec](https://www.autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_PRS_SecOcProtocol.pdf)). Its terms:

- **Authentic PDU**: the original payload (PDU, protocol data unit, is AUTOSAR's name for a unit of data handed to a bus).
- **Freshness value** (FV): a monotonic counter or timestamp, so an old frame cannot be replayed.
- **Data identifier**: 16 bits naming which secured PDU this is, so a tag for one signal cannot be reused on another.
- The tag is computed over `DataId | authentic PDU | complete freshness value`, and the secured PDU on the bus is `authentic PDU | truncated FV | truncated MAC`.

**Profile 1** ("24Bit-CMAC-8Bit-FV") uses AES-128 CMAC (a MAC built from the AES block cipher, defined in NIST SP 800-38B) and sends only the 8 least significant bits of the counter and the 24 most significant bits of the MAC.

**Animation: Building a secured frame, then replaying it**
1. The authentic payload: 4 bytes meaning unlock. On plain CAN this is the whole story, and anyone can send it.
2. Append the low 8 bits of the sender's freshness counter (1). The full counter is longer; both sides track it, so 8 bits are enough to resynchronise.
3. Append 24 bits of CMAC over DataId, payload and the full counter. The frame is now exactly 8 bytes, the classical CAN maximum.
4. Receiver: last accepted counter was 0, low byte 01 gives full FV 1, MAC matches. Accept, and remember 1.
5. A later lock frame advances the counter to 2. Now the attacker replays the recorded unlock frame, byte for byte.
6. Low byte 01 is not above 2, so the receiver assumes a wrap: full FV 257. The tag was computed for FV 1, so it does not match. Reject.

```
# SecOC-style authentication (shape of AUTOSAR Profile 1): AES-128 CMAC over
# DataId | payload | full freshness value; send 8 low FV bits + 24 MAC bits.
from cryptography.hazmat.primitives.cmac import CMAC
from cryptography.hazmat.primitives.ciphers import algorithms

KEY = bytes(range(16))          # demo key; real keys live in an HSM per ECU pair
DATA_ID = 0x0042

def mac24(payload, fv):
    c = CMAC(algorithms.AES(KEY))
    c.update(DATA_ID.to_bytes(2, "big") + payload + fv.to_bytes(4, "big"))
    return c.finalize()[:3]                       # 24 most significant bits

def send(payload, fv):
    return payload + bytes([fv & 0xFF]) + mac24(payload, fv)

class Receiver:
    def __init__(self):
        self.last = 0                             # last accepted full FV
    def verify(self, frame):
        payload, low, tag = frame[:-4], frame[-4], frame[-3:]
        fv = (self.last & ~0xFF) | low            # rebuild the full counter
        if fv <= self.last:
            fv += 0x100                           # low byte wrapped
        if mac24(payload, fv) != tag:
            return "REJECT"
        self.last = fv
        return f"accept (FV={fv})"

rx = Receiver()
f1 = send(b"\x01\x00\x00\x00", 1)                 # "unlock": counter 1
f2 = send(b"\x00\x00\x00\x00", 2)                 # "lock":   counter 2
print("genuine unlock:", rx.verify(f1))
print("genuine lock:  ", rx.verify(f2))
print("replayed unlock:", rx.verify(f1))
forged = b"\x01\x00\x00\x00" + bytes([3]) + b"\x00\x00\x00"
print("forged, guessed tag:", rx.verify(forged))
```
*Run in a scratch venv with the cryptography package. Simplified: real SecOC also counts failed verifications and keys come from a hardware security module (HSM, lesson 9), not a constant.*

```
genuine unlock: accept (FV=1)
genuine lock:   accept (FV=2)
replayed unlock: REJECT
forged, guessed tag: REJECT
```
*Output of the code above (a real run).*

Why does truncation to 24 bits not make forgery easy? A forger who cannot compute the MAC must guess the tag, and each guess is one frame on the bus. The specification itself is frank: truncation "results in a lower security level", and it notes that NIST considers 64-bit and longer MACs sufficient against guessing, while shorter lengths need "careful judgment by a security expert". On a car bus each guess costs a frame, shows up on an IDS and counts against the receiver's verification failure counter. That is the trade-off behind AUTOSAR's profiles using 24 or 28 MAC bits.

$$
P(\text{one guess verifies}) = 2^{-24} = \frac{1}{16\,777\,216}
$$
*Chance that a single forged frame with a random 24-bit tag is accepted, for a fixed payload and freshness value.*

Freshness needs care too. SecOC requires the sender to "Generate Authenticator" before it will "Increment Freshness Counter", and the receiver tracks the last accepted value so that equal or older counters fail. Profile 2 sends no freshness at all and "shall only be used if no synchronized freshness value is established": with it, a recorded frame replays perfectly.

Two limits to remember. A MAC uses one **shared** key: every ECU that can verify a signal could also forge it, so keys are assigned per group of communicating ECUs and stored in hardware (lesson 9). And SecOC protects frames, not the bus: the bus-off attack (lesson 3) can still silence an authenticated sender.

> **warn:** Check configuration, not just the algorithm. The SecOC software module has an API, `SecOC_VerifyStatusOverride`, that can force verification results to pass when `SecOCEnableForcedPassOverride` is configured. A production ECU that leaves such an override reachable (for example through a diagnostic routine) accepts forged frames. Profile 2 without freshness, or one key shared by a whole model, undo protection the same way.

**Quiz:** A receiver accepts any SecOC frame whose MAC verifies, but does not track the last accepted freshness value. Which attack still works?
A. Forging a new tag without the key
B. The bus-off attack
C. Replaying a genuine frame recorded earlier, since its tag is still valid for the counter it carries
D. Reading the payload, which SecOC encrypts

*Answer:* C. Replaying a genuine frame recorded earlier, since its tag is still valid for the counter it carries. The recorded frame's MAC matches its own counter, so without a check that the counter moved forward it verifies again. SecOC authenticates but does not encrypt, and bus-off is unaffected either way.

**Quiz:** Why is the 16-bit data identifier included in the MAC input?
A. So that a valid tag for one signal cannot be moved onto a frame for a different signal that shares the key
B. To make the MAC longer
C. Because CAN frames have no identifier
D. To carry the freshness value

*Answer:* A. So that a valid tag for one signal cannot be moved onto a frame for a different signal that shares the key. If two signals shared a key and the MAC covered only payload and counter, an attacker could take a validly tagged payload of one signal and present it as another. Binding the data identifier into the input closes that cross-signal reuse.

## Lesson 7: Case: the 2015 Jeep, from head unit to CAN bus

The IoT course told the network half of this case: a Uconnect head unit reachable over the Sprint cellular network, CVE-2015-5611, and recall 15V-461 for about 1.4 million vehicles. This lesson follows the attack *inside* the car, because that is where the in-vehicle lessons of this course meet. The chip-level details below come from Charlie Miller and Chris Valasek's 91-page paper, "Remote Exploitation of an Unaltered Passenger Vehicle" (2015; not linked because it contains working exploit code). The outline is confirmed by CISA's advisory [ICSA-15-260-01](https://www.cisa.gov/news-events/ics-advisories/icsa-15-260-01) (commands reaching brakes and steering, the 16 July patch, Sprint's port block) and NHTSA's [recall summary](https://static.nhtsa.gov/odi/inv/2015/INCLA-RQ15004-9129.PDF).

Tiny example of the core problem: the head unit had two chips. The big one ran the radio and apps and faced the network. The small one sat on the CAN buses. If the small chip accepts any firmware the big one hands it, the two chips are one security domain.

The 2014 Jeep Cherokee's head unit:

- A Texas Instruments **OMAP-DM3730** system-on-chip running the QNX operating system. It "does not have direct access to the CAN bus".
- A Renesas **V850ES/FJ3** microcontroller that is the one "responsible for interacting with" both the interior CAN bus (CAN-IHS) and the primary CAN-C bus. It runs on low power, watches CAN traffic, and wakes the OMAP when needed.

The steps, at the level of what broke:

1. A **D-Bus** service (D-Bus is a message system that is "typically used for inter-process communication", that is, for programs on one machine to call each other) listened on TCP port 6667, with authentication "open to anonymous" users. One of its services had a method that executed shell commands.
2. The V850 could be reprogrammed from the OMAP, and "no cryptographic signatures are used to verify the firmware is legitimate". Modified V850 firmware accepted commands from the OMAP and put arbitrary frames on CAN.
3. On CAN-C, ordinary frames such as the tachometer's were accepted from any sender (lesson 3).

**Animation: Inside the Uconnect head unit: two chips, one trust domain**
1. The design intent: the network-facing OMAP has no CAN access; only the small V850 talks to the buses.
2. Step 1: from the carrier network, an anonymous connection to D-Bus on port 6667 reaches a method that runs commands on the OMAP.
3. Step 2: the OMAP reflashes the V850. No signature check, so the CAN chip now runs whatever the compromised side wrote.
4. Step 3: the V850 sends frames on both buses. ECUs on CAN-C accept them because CAN has no sender authentication.
5. The fix: patched software (version 15.26.1) left the unit no longer accepting incoming TCP/IP packets, and Sprint blocked port 6667 on its network. Step 1 closed; steps 2 and 3 remained design lessons.

Physical effects were limited in an instructive way. Diagnostic messages "are more powerful than normal messages", but "most ECUs will ignore diagnostic messages if the car is traveling at speed, usually faster than 5-10 mph", so the brake and steering effects that needed diagnostic sessions only worked at low speed, "unless the attacker can figure out how to forge a speed". Read that last clause again: the safety gate depended on a speed value that itself arrives as an unauthenticated CAN frame.

Disclosure timeline from the paper: October 2014, the exposed D-Bus service reported to FCA; March 2015, the V850 reprogramming; May 2015, reachability over cellular; 16 July 2015, Chrysler released a patch; 21 July, the Wired article; 24 July, Sprint blocked port 6667 traffic and Chrysler voluntarily recalled 1.4 million vehicles (NHTSA records recall 15V-461 as launched on 23 July, the date the IoT course uses).

```
# An ECU refuses diagnostic sessions above walking speed. Where does
# "speed" come from? Another frame on the same unauthenticated bus.
def diag_gate_v1(bus_frames):
    speed = bus_frames.get("speed_kph", 0)          # last speed frame seen
    return "session OPEN" if speed < 8 else "refused (moving)"

def diag_gate_v2(bus_frames, tester_authenticated):
    s = bus_frames.get("speed_kph_secoc")           # (value, mac_ok) or None
    if s is None or not s[1]:
        return "refused (speed not authenticated)"
    if s[0] >= 8:
        return "refused (moving)"
    return "session OPEN" if tester_authenticated else "refused (no tester auth)"

driving = {"speed_kph": 90, "speed_kph_secoc": (90, True)}
spoofed = dict(driving, speed_kph=0)                # extra frame says "parked"
forged = dict(spoofed, speed_kph_secoc=(0, False))  # attacker cannot make a MAC

print("v1 driving:", diag_gate_v1(driving))
print("v1 spoofed:", diag_gate_v1(spoofed))
print("v2 forged :", diag_gate_v2(forged, tester_authenticated=False))
print("v2 parked, workshop tester:",
      diag_gate_v2({"speed_kph_secoc": (0, True)}, tester_authenticated=True))
```
*Toy model: an ECU gating diagnostics on a speed value from the bus (v1) versus an authenticated speed plus tester authentication (v2).*

```
v1 driving: refused (moving)
v1 spoofed: session OPEN
v2 forged : refused (speed not authenticated)
v2 parked, workshop tester: session OPEN
```
*Output of the code above (a real run).*

**What fixed it, and what should have existed.** The recall closed the network path. The design lessons for every vehicle are the ones this course covers next:

- A chip that bridges an exposed processor to CAN must accept only **signed firmware** (lessons 9 and 10), or the bridge is not a boundary.
- Safety ECUs should not act on frames they cannot authenticate (lesson 6), and should not gate dangerous services on unauthenticated inputs such as speed.
- Diagnostic services need **authenticated testers** (next lesson).
- A **gateway** between the head unit and CAN-C, instead of the head unit sitting on CAN-C itself, would have limited what even a compromised head unit could send (lesson 1).
- **Monitoring**: unusual diagnostic requests while driving are a high-value IDS signal (lesson 5).

> **key:** A separate "safety" microcontroller adds no security if the internet-facing processor can rewrite its firmware. Count the trust boundary where verification happens, not where the chips are.

**Quiz:** The Uconnect's OMAP chip had no direct CAN access. Why did that not protect the CAN buses?
A. Because CAN-IHS and CAN-C were the same bus
B. Because the D-Bus service ran on the V850
C. Because Sprint routed CAN frames
D. Because the OMAP could reprogram the V850, which did have CAN access, and the V850 did not verify firmware signatures

*Answer:* D. Because the OMAP could reprogram the V850, which did have CAN access, and the V850 did not verify firmware signatures. The paper states that the V850 "can be re-flashed" and that "no cryptographic signatures are used to verify the firmware". Code on the OMAP could therefore become code on the CAN chip.

**Quiz:** ECUs refused diagnostic sessions above 5 to 10 mph. Why is that a weak security control, although a sensible safety one?
A. Diagnostic sessions are encrypted
B. Speed is measured by GPS, which can be jammed
C. The speed value the ECU checks arrives as an ordinary CAN frame, which a compromised node can forge
D. The rule only applies to 29-bit identifiers

*Answer:* C. The speed value the ECU checks arrives as an ordinary CAN frame, which a compromised node can forge. A gate is only as trustworthy as its input. On a bus without authentication, a forged "speed 0" frame satisfies the check; the paper itself notes the bypass "unless the attacker can figure out how to forge a speed".

## Lesson 8: Diagnostics: OBD-II, UDS and security access

Workshops must read fault codes, change settings and reflash ECUs. That power arrives through the **OBD-II port** (OBD: on-board diagnostics) using **UDS** (Unified Diagnostic Services, ISO 14229-1). UDS is a request-response protocol: a tester sends a one-byte service ID plus parameters, the ECU answers positively or with a **negative response code** (NRC).

Tiny example: a tester sends `22` (ReadDataByIdentifier) with an identifier for the software version. The ECU answers with the version. Harmless. The same protocol, after the right steps, also accepts `34` (RequestDownload) and `36` (TransferData): new firmware.

The UDS services that matter for security, as AUTOSAR's diagnostic module ([Dcm spec](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticCommunicationManager.pdf)) implements them:

- `10` DiagnosticSessionControl: switch from the default session to an extended or programming session, where more services are allowed.
- `27` SecurityAccess: unlock protected services with a seed and key.
- `29` Authentication: unlock with certificates (newer).
- `2E` WriteDataByIdentifier, `31` RoutineControl, `11` ECUReset, `14` ClearDiagnosticInformation.
- `34`, `36`, `37`: RequestDownload, TransferData, RequestTransferExit (reflashing).
- `3E` TesterPresent keeps a session alive.

SecurityAccess is a challenge-response: subfunction "requestSeed" (an odd value) returns a **seed**; the tester computes a **key** from it and sends it with "sendKey". Wrong keys get NRC `35` (invalidKey); too many get `36` (exceededNumberOfAttempts), after which a delay timer runs and requests get `37` (requiredTimeDelayNotExpired).

**Animation: Unlocking an ECU: seed and key, then certificates**
1. The tester opens an extended diagnostic session. Many services stay locked until security access succeeds.
2. SecurityAccess requestSeed: the ECU returns a seed. Its size and randomness matter: a 16-bit seed has only 65,536 values.
3. The tester computes the key with the maker's algorithm and secret. If the secret is the same in every car of a model, extracting it once from tester software unlocks them all.
4. A listener on the bus sees seed and key. With a reversible algorithm (XOR with a constant) one pair reveals the secret.
5. UDS Authentication (29) instead: the tester presents a certificate from the maker's PKI, then proves it holds the private key for this session's challenge.

What goes wrong in practice is the seed-to-key algorithm. In their 2015 paper, Miller and Valasek describe porting the Jeep's from mechanics' tool software and finding that "the algorithms involve some secrets and simple bitwise manipulations, as these techniques seem to be ubiquitous within the automotive industry". A secret in every tester laptop is not a secret for long. The code shows the toy pattern and why one observed exchange is enough.

```
import secrets
# Weak toy (the pattern, not any real vendor's algorithm): a 16-bit seed and
# key = seed XOR a constant baked into every ECU of the model.
MODEL_CONST = 0x5A3C

def ecu_expected_key(seed):
    return seed ^ MODEL_CONST

seed = secrets.randbits(16)               # ECU's answer to "requestSeed"
key = ecu_expected_key(seed)              # a genuine tester's "sendKey"
learned = seed ^ key                      # anyone who saw both bytes on the bus
print("constant learned from one exchange:", learned == MODEL_CONST)
new_seed = secrets.randbits(16)
print("forged key accepted for a fresh seed:",
      (new_seed ^ learned) == ecu_expected_key(new_seed))
print("seed space:", 2 ** 16, "(a repeated seed is more likely than not by request 302)")
```
*Vulnerable pattern (toy): a reversible key function with a constant shared by every ECU of the model.*

```
constant learned from one exchange: True
forged key accepted for a fresh seed: True
seed space: 65536 (a repeated seed is more likely than not by request 302)
```
*Output of the code above (a real run).*

```
import hmac, hashlib, secrets
# Better: a per-ECU secret held in the ECU's HSM (the maker's backend
# computes answers for authorised testers), a 128-bit random challenge,
# HMAC, one use per challenge, and a lockout after failed attempts.
class Ecu:
    MAX_FAILS = 3
    def __init__(self, secret):
        self.secret, self.fails, self.challenge = secret, 0, None
    def request_seed(self):
        self.challenge = secrets.token_bytes(16)
        return self.challenge
    def send_key(self, answer):
        if self.fails >= self.MAX_FAILS:
            return "NRC 0x36 exceededNumberOfAttempts"
        want = hmac.new(self.secret, self.challenge or b"", hashlib.sha256).digest()
        ok = self.challenge is not None and hmac.compare_digest(answer, want)
        self.challenge = None                       # single use
        self.fails = 0 if ok else self.fails + 1
        return "unlocked" if ok else "NRC 0x35 invalidKey"

backend_secret = secrets.token_bytes(32)            # this ECU only
ecu = Ecu(backend_secret)
ch = ecu.request_seed()
answer = hmac.new(backend_secret, ch, hashlib.sha256).digest()
print("authorised tester:", ecu.send_key(answer))
print("replayed answer:  ", ecu.send_key(answer))
for i in range(3):
    ecu.request_seed()
    print(f"guess {i + 1}:          ", ecu.send_key(secrets.token_bytes(32)))
```
*Defender-side pattern: per-ECU secret, 128-bit challenge, HMAC, single use, lockout. The NRC values match the UDS codes in AUTOSAR's Dcm.*

```
authorised tester: unlocked
replayed answer:   NRC 0x35 invalidKey
guess 1:           NRC 0x35 invalidKey
guess 2:           NRC 0x35 invalidKey
guess 3:           NRC 0x36 exceededNumberOfAttempts
```
*Output of the code above (a real run).*

Why the fix works: each ECU has its own secret, so extracting one tells you nothing about the next car; the answer is an HMAC (a keyed hash), which cannot be inverted to recover the secret; the 128-bit random challenge never repeats in practice, so a recorded answer is useless; and the attempt counter turns guessing into a lockout. A stronger design keeps the secret out of the tester entirely: the tester asks the maker's backend to compute the answer for an authenticated, logged workshop user.

UDS **Authentication** (service `29`) moves to certificates. AUTOSAR's Dcm supports "verifyCertificateUnidirectional", "verifyCertificateBidirectional" and "proofOfOwnership", and notes that certificate-based access "can be limited in time or bound to certain vehicles or ECUs only". AUTOSAR implements only the certificate (PKI) variant; challenge-response authentication under service 29 is left to custom code.

**Defender view.** UN R155's Annex 5 lists "Diagnostic access (e.g. dongles in OBD port) used to facilitate an attack" (threat 18.3), with mitigation M22, security controls on external interfaces. Concretely:

- Gateways should allow diagnostic sessions only from the OBD-II path, and only while stationary, using an authenticated speed.
- Log every SecurityAccess and Authentication attempt, success or failure, as a security event (lesson 5). A burst of invalidKey responses is an attack signal.
- Treat aftermarket OBD dongles (insurance trackers, fleet devices) as a remote interface into the car: they often have their own cellular or Bluetooth link.

**Predict:** A maker uses a strong HMAC for sendKey but the ECU generates seeds with a 16-bit counter that resets to 0 at every power-up. What breaks?

*Answer:* The challenge repeats. After each power cycle the ECU issues the same sequence of seeds, so an attacker who recorded a genuine tester's sendKey for seed 0 can replay it after the next reboot. Strong MAC, weak freshness: the same failure as SecOC without a freshness check (lesson 6). Seeds must come from a random number generator with enough bits, as in the code's 128-bit challenge.

**Quiz:** Why does a per-ECU secret matter more than a longer seed?
A. It makes the seed exchange faster
B. Extracting the secret from one ECU or one tester tool then unlocks only that ECU, not every vehicle of the model
C. UDS requires it for service 0x10
D. It removes the need for an attempt counter

*Answer:* B. Extracting the secret from one ECU or one tester tool then unlocks only that ECU, not every vehicle of the model. The scale question from the IoT threat model: a shared secret turns one extraction into a fleet-wide key. A longer seed only stops replays and brute force against one ECU.

**Quiz:** An ECU returns NRC 0x37 to SecurityAccess. What does that tell the tester?
A. The delay timer after too many failed attempts has not expired
B. The key was wrong
C. The service is not supported in this session
D. The ECU has unlocked

*Answer:* A. The delay timer after too many failed attempts has not expired. 0x37 is requiredTimeDelayNotExpired. 0x35 is invalidKey, 0x36 exceededNumberOfAttempts (which starts the delay), and 0x7F means the service is not supported in the active session.

## Lesson 9: Keys inside the ECU: SHE, HSMs and secure boot

SecOC, seed-key with per-ECU secrets and signed updates all assume an ECU can keep a key secret and refuse to use it when its own code has been tampered with. The IoT course taught the general tools: a chain of trust that starts in ROM, and per-device keys in a secure element. Cars have their own standard building block for this.

Tiny example: a brake ECU holds the SecOC key for brake frames. If an attacker replaces its bootloader (the Jeep's V850, lesson 7, accepted unsigned firmware), the new code could use that key to sign anything. The goal is that modified code finds the key **locked**.

**SHE** (Secure Hardware Extension; the specification's glossary also says Security Hardware Extension) is a small security module built into automotive microcontrollers. It was specified by **HIS** (Hersteller Initiative Software; Hersteller is German for manufacturer) and is republished by AUTOSAR ([SHE functional specification](https://www.autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_TR_SecureHardwareExtensions.pdf)). It is built around AES-128, with CMAC for MACs, and holds keys in fixed slots that software can use but not read.

SHE's key slots:

- **MASTER_ECU_KEY**: the owner's key, used only to update other slots.
- **BOOT_MAC_KEY** and **BOOT_MAC**: the key and stored reference MAC for secure boot.
- **KEY_1 ... KEY_n**: application keys, for example SecOC keys.

Each slot carries flags: write protection, boot protection (unusable if secure boot failed), debugger protection (disabled when a debugger is attached), key usage (encryption or MAC) and wildcard (whether a key may be updated without naming this chip's unique ID). New keys arrive through an update protocol of messages M1 to M3, authenticated with a CMAC under a key the sender must already know.

SHE's secure boot works like this. Code in the microcontroller's ROM reads the first stage of user code, the "SHE Bootloader", and pipes it to SHE, which computes its CMAC with BOOT_MAC_KEY and compares it with BOOT_MAC. On the first boot after a BOOT_MAC_KEY is written, SHE simply stores the computed MAC ("autonomous bootstrap"); after that, every boot is checked.

The important detail is what happens on a mismatch. By default SHE does **not** stop the CPU. Its "sanctions" are: set status bits that say the boot failed, and lock every key marked boot-protected. An optional mode, "Enforcing authenticated software", refuses to start non-authentic code at all, and must be configured in one-time-programmable memory so it cannot be switched off.

**Animation: SHE secure boot: measure, compare, lock keys**
1. At reset, ROM code reads the SHE Bootloader from flash and pipes it to SHE before running it.
2. SHE computes CMAC(BOOT_MAC_KEY, bootloader) and compares it with BOOT_MAC. Match: boot OK, keys usable.
3. The application then asks SHE for SecOC MACs with KEY_1. It never sees the key itself.
4. A tampered bootloader: the CMAC differs. In default mode the code still runs, but boot-protected keys are locked.
5. The tampered ECU cannot produce valid SecOC tags, so other ECUs reject its frames. Secure boot plus SecOC turns firmware tampering into a detectable, contained failure.

```
# SHE-style secure boot, simplified: on a BOOT_MAC mismatch the code still
# runs, but boot-protected keys lock, so it cannot sign SecOC frames.
from cryptography.hazmat.primitives.cmac import CMAC
from cryptography.hazmat.primitives.ciphers import algorithms

def cmac(key, data):
    c = CMAC(algorithms.AES(key)); c.update(data); return c.finalize()

class She:
    def __init__(self, boot_mac_key, secoc_key):
        self.boot_mac_key = boot_mac_key
        self.boot_mac = None                      # learned on first boot
        self.keys = {"SECOC_KEY": (secoc_key, True)}   # (key, boot_protected)
        self.boot_ok = False
    def secure_boot(self, bootloader):
        m = cmac(self.boot_mac_key, bootloader)
        if self.boot_mac is None:                 # autonomous bootstrap
            self.boot_mac = m
        self.boot_ok = (m == self.boot_mac)
    def mac(self, slot, msg):
        key, protected = self.keys[slot]
        if protected and not self.boot_ok:
            return "ERROR: key locked (boot failed)"
        return cmac(key, msg)[:3].hex()

mod = She(bytes(16), bytes(range(16)))
genuine = b"bootloader v3" + bytes(100)
mod.secure_boot(genuine)                          # factory: learn BOOT_MAC
mod.secure_boot(genuine)
print("genuine boot :", mod.boot_ok, mod.mac("SECOC_KEY", b"brake 0%"))
mod.secure_boot(b"bootloader v3" + b"\x90" + bytes(99))   # one byte patched
print("patched boot :", mod.boot_ok, mod.mac("SECOC_KEY", b"brake 0%"))
```
*Toy model of SHE's default sanction: the boot completes, but boot-protected keys refuse to work.*

```
genuine boot : True a56eae
patched boot : False ERROR: key locked (boot failed)
```
*Output of the code above (a real run).*

ECUs that need more use a full **HSM** (hardware security module): a separate core with its own memory that also does public-key cryptography, so it can verify firmware signatures and certificates (needed for UDS service 29 and for over-the-air updates, next lesson). The principle is the same: keys stay inside, use is gated on a verified boot.

Ken Tindell, chief technology officer of Canis Automotive Labs, notes that even older ECUs without SHE hardware could run a software-emulated SHE in about 3 KB of code and 200 bytes of RAM, at about 40 microseconds per operation, but that ECUs must then be "provisioned with secret keys (typically at the factory) so that each vehicle uses different keys", and re-provisioned when an ECU is replaced or moved ([CAN injection post](https://kentindell.github.io/2023/04/03/can-injection/)). Key provisioning, not cryptography, is usually the hard part.

> **warn:** SHE secure boot in its default mode is a *key gate*, not a *boot blocker*. If no keys are marked boot-protected, or if the application never uses SHE keys for anything that others verify, a failed secure boot changes nothing an attacker cares about. Check which keys carry the boot protection flag.

**Quiz:** An ECU's SHE reports a failed secure boot, but the ECU keeps sending frames. What prevents those frames from being trusted?
A. Nothing; SHE in default mode only sets a status bit
B. Boot-protected keys are locked, so the ECU cannot compute valid SecOC tags and receivers reject its authenticated frames
C. SHE erases the application from flash
D. The CAN controller refuses to transmit

*Answer:* B. Boot-protected keys are locked, so the ECU cannot compute valid SecOC tags and receivers reject its authenticated frames. SHE's default sanctions set the status bits and lock boot-protected keys. Protection therefore depends on receivers verifying SecOC tags made with those keys. Erasing flash or blocking transmission is not part of the default behaviour.

**Quiz:** Why does SHE disable debugger-protected keys while a debugger is attached?
A. To save power
B. Because JTAG uses the same pins as CAN
C. To speed up flashing
D. Because a debugger can run or alter arbitrary code, so keys must not be usable by code that was not measured at boot

*Answer:* D. Because a debugger can run or alter arbitrary code, so keys must not be usable by code that was not measured at boot. A debugger bypasses the boot measurement. The IoT course's debug-port lesson made the same point: locking debug access protects secrets. SHE ties key availability to that state and only re-enables the slots after a reset.

## Lesson 10: Over-the-air updates: UN R156 and the Uptane framework

An over-the-air (OTA) update lets a maker fix a car without a workshop visit. The Jeep recall needed USB sticks mailed to owners; a car with secure OTA could have been fixed without any mailing. But an update channel that can rewrite every ECU in a fleet is the most valuable target a car maker owns.

Tiny example: a maker's update server is compromised. If cars install whatever that server signs, one breach reaches every vehicle at once. The IoT course covered signed images and anti-rollback for one device. A car adds two problems: dozens of ECUs from different suppliers that must stay mutually compatible, and an online server that must decide which car gets what.

**UN Regulation 156** (software update and software update management system) sets the legal floor ([text](https://eur-lex.europa.eu/eli/reg/2021/388/oj/eng/pdf)). The maker needs a certified **SUMS** (software update management system: "organizational processes and procedures" for delivering updates), and each vehicle type may carry an **RXSWIN** (RX software identification number) that identifies the type-approval-relevant software, with an "auditable register" of what belongs to each RXSWIN. For the vehicle itself:

- "The authenticity and integrity of software updates shall be protected" (7.2.1.1).
- After a failed or interrupted update, the vehicle must "restore systems to their previous version" or reach a safe state (7.2.2.1.1).
- Updates run only with enough power to finish or recover (7.2.2.1.2).
- The user is told the purpose, the expected time and which functions are unavailable (7.2.2.2), and if updating while driving is unsafe, the car cannot be driven during it (7.2.2.3).

R156 says *what*; **Uptane** is a published design for *how*. The [Uptane Standard 2.1.0](https://uptane.org/docs/latest/standard/uptane-standard) builds on The Update Framework (TUF), which it cites, and splits trust between two repositories:

- **Image repository**: holds every image and signed metadata about it (hashes, sizes, hardware identifiers). It is "primarily controlled by human actors, and updated relatively infrequently", so its signing keys can stay away from automated online servers.
- **Director repository**: "mostly controlled by automated, online processes". It reads a vehicle's report of what is installed and signs instructions saying which image each ECU should install.

Each repository has TUF's four roles: **Root** (distributes and revokes the other keys), **Targets** (signs image metadata), **Snapshot** (which Targets files go together) and **Timestamp** (signals that new metadata exists). In the car, a **Primary** ECU downloads everything and checks it; **Secondary** ECUs receive images from the Primary.

**Animation: Uptane: two repositories must agree before an ECU installs**
1. The Image repository, run by people and updated rarely, signs what exists. The Director signs what this particular car should install, online.
2. The Primary performs full verification: all four roles on both repositories, then checks that the Director's chosen image matches the Image repository's entry (hash, length, hardware id, release counter).
3. Secondaries get images through the Primary. A Secondary that cannot do more must still do partial verification: check the time and the Director's Targets metadata for itself.
4. Director key stolen: the attacker can sign instructions, but the image they name must also be signed by the separately controlled Image repository. A malicious image fails the match.
5. The Primary reports a signed vehicle version manifest back to the Director: what each ECU runs and any attack it detected. That report is also monitoring data for the security team.

```
import json, hashlib
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey as K

image_key, director_key = K.generate(), K.generate()  # held by separate parties
def signed(key, body):
    raw = json.dumps(body, sort_keys=True).encode()
    return {"body": body, "sig": key.sign(raw)}
def valid(pub, md):
    try: pub.verify(md["sig"], json.dumps(md["body"], sort_keys=True).encode()); return True
    except Exception: return False

def entry(blob, ctr): return {"sha256": hashlib.sha256(blob).hexdigest(), "hw": "brake-v2", "ctr": ctr}
v1, v2, evil = b"brake fw 1", b"brake fw 2", b"brake fw evil"
image_repo = signed(image_key, {"fw1": entry(v1, 1), "fw2": entry(v2, 2)})

def primary_check(director, ecu_hw="brake-v2", installed_ctr=2):
    if not (valid(image_key.public_key(), image_repo) and valid(director_key.public_key(), director)):
        return "REJECT: bad signature"
    name, want = director["body"]["file"], director["body"]["target"]
    have = image_repo["body"].get(name)
    if have != want: return "REJECT: Director and Image repo disagree"
    if want["hw"] != ecu_hw: return "REJECT: wrong hardware"
    if want["ctr"] < installed_ctr: return "REJECT: rollback (release counter)"
    return f"INSTALL {name}"

print(primary_check(signed(director_key, {"file": "fw2", "target": entry(v2, 2)})))
# Director's online key stolen: it can sign, but cannot change the Image repo.
print(primary_check(signed(director_key, {"file": "fw2", "target": entry(evil, 2)})))
print(primary_check(signed(director_key, {"file": "fw1", "target": entry(v1, 1)})))
```
*Toy check with Ed25519 signatures (cryptography package). Simplified: real Uptane verifies Root, Timestamp, Snapshot and Targets on both repositories, with signature thresholds.*

```
INSTALL fw2
REJECT: Director and Image repo disagree
REJECT: rollback (release counter)
```
*Output of the code above (a real run).*

The two rejections are the point of the design. A stolen Director key lets an attacker *choose among genuine images*, not ship new ones. And the **release counter**, which the standard recommends in the metadata both repositories must match, "can be used to prevent rollback attacks even in cases where the Director repository is compromised".

The standard's threat model names attacks worth knowing by name: **freeze** (keep sending "a properly signed, but old" bundle so the car never learns of a fix), **rollback** (install an older vulnerable version), **mix-and-match** (combine individually valid images that do not work together; Snapshot metadata defends against it), **partial bundle** (let only some ECUs update), **slow retrieval** and **endless data** (starve or flood the download), and **arbitrary software**. Timestamp metadata with an expiry is what defeats freeze: stale metadata is rejected even if correctly signed.

> **key:** Split trust so that one stolen key is not enough: keys handled by people for *what is allowed to exist*, online keys for *who gets what*, and a version floor the online side cannot lower. Then make the car report what it runs.

**Quiz:** An attacker steals the Director repository's online signing key. With Uptane full verification on the Primary, what can they do?
A. Install any firmware they write on any ECU
B. Nothing at all
C. Instruct ECUs to install genuine images listed in the Image repository, but not new malicious ones and not images below the release counter
D. Read all images in plaintext

*Answer:* C. Instruct ECUs to install genuine images listed in the Image repository, but not new malicious ones and not images below the release counter. The Director's choice must match an Image repository entry signed with the Image repository's separate keys, and the release counter blocks rollback. The attacker keeps limited power (for example, withholding updates), which is why the Director's key still needs protection and monitoring.

**Quiz:** A car keeps receiving correctly signed metadata, but it is three months old and lists no new versions. Which Uptane mechanism detects this freeze attack?
A. Expiring Timestamp metadata, which must be fresh to be accepted
B. Mix-and-match protection in Snapshot
C. The hardware identifier
D. Partial verification

*Answer:* A. Expiring Timestamp metadata, which must be fresh to be accepted. Signatures alone cannot show that data is current. Timestamp metadata is re-signed often with a short expiry, so a frozen copy eventually expires and the ECU knows it is being withheld updates.

## Lesson 11: Keyless entry: relay attacks, weak fob crypto and distance bounding

Car keys became radios in stages, and each stage has its own weakness:

- **Immobiliser transponder**: a chip in the key that answers the car over low-frequency radio from a few centimetres, so the engine control unit agrees to run.
- **RKE** (remote keyless entry): the button on the fob sends a code over UHF (ultra high frequency) radio (315 or 433 MHz) with a range of 10 to 100 metres.
- **PKES** (passive keyless entry and start): you keep the key in your pocket. The car sends low-frequency (LF) beacons or challenges (the paper's relay worked at 135 kHz) with a range of about a metre; the key wakes, computes a response and answers on UHF. A valid answer opens the doors; another exchange from inside the car allows the engine to start.

These figures are from Aurelien Francillon, Boris Danev and Srdjan Capkun of ETH Zurich, NDSS 2011 ([paper](https://www.ndss-symposium.org/wp-content/uploads/2017/09/franc.pdf)).

Tiny example of the flaw they named: the short LF range was the car's only evidence that the key was near. As the paper puts it, "instead of verifying that the correct key is in its physical proximity, the car verifies if it can communicate with the correct key".

A **relay attack** exploits exactly that. One device near the car picks up the LF signal and passes it over a longer link to a second device near the key, which re-emits it. The key answers; the car hears a cryptographically perfect response. The researchers stress that the relay is "completely independent of the modulation, protocol, or presence of strong authentication and encryption": nothing is decrypted or forged, the real key does all the cryptography.

What they measured, on 10 car models from 8 manufacturers: relaying only the car-to-key direction was enough; the key could be up to 50 m away, non line-of-sight; on some models the key could be woken from 8 m; and the cars tolerated added delays of 35 microseconds up to tens of milliseconds before rejecting a response. Light travels about 10.5 km in 35 microseconds, a round trip of over 5 km each way, so those timeouts said nothing about distance.

**Animation: A relay stretches the car's 1 metre LF range**
1. Normal use: the key is within about a metre, hears the LF challenge and answers on UHF. Proximity is implied by LF range alone.
2. Relay: device A near the car captures the LF challenge and sends it over a long-range link to device B near the key (a house, a cafe).
3. Device B re-emits the challenge. The genuine key computes the correct response with its genuine secret.
4. The key's UHF reply reaches the car directly (UHF carries tens of metres). The car verifies it: correct. Doors unlock; the same trick starts the engine.
5. With distance bounding the car times the exchange. The relay's cable, radio and electronics add hundreds of nanoseconds: the computed distance is far beyond 2 m. Rejected.

**Distance bounding** is the principled fix. The verifier sends a challenge, the prover replies, and the verifier measures the round-trip time, subtracts the prover's known processing time and converts the rest into distance at the speed of light, about 0.3 m per nanosecond. A relay can only add delay, never remove it, so, as Francillon and colleagues put it, "the attacker cannot convince them that they are closer than they really are, just further". The timing must be measured in nanoseconds; that is why modern systems use **UWB** (ultra-wideband) radio, whose very short pulses allow precise time-of-flight ranging (IEEE 802.15.4z).

**Animation: What a time-of-flight check concludes about a relayed key**
1. Owner at 1.5 m, no relay: bound 1.5 m, under the 2 m threshold. With a 20 ns relay delay each way, even a 1 m relay link pushes the bound past 2 m.
2. A hypothetical relay with zero electronics delay still adds its path length: any real relay distance shows up in the bound.
3. Simplified model: assumes the fob's reply time is exact and the signal is measured cleanly. Ghost Peak (below) attacks the second assumption.

```
# Time of flight: radio covers about 0.3 m per nanosecond. A relay can only
# ADD delay, so measuring the round trip puts an upper bound on distance.
C = 0.299792458                        # metres per nanosecond

def rtt_ns(distance_m, relay_extra_ns=0.0):
    return 2 * distance_m / C + relay_extra_ns

def bound_m(rtt):                      # assumes the fob's reply time is known
    return rtt * C / 2                 # and subtracted (here: zero)

cases = {
    "owner at the door, 1.5 m": rtt_ns(1.5),
    "relay, fob 30 m away":     rtt_ns(1.5) + rtt_ns(30, relay_extra_ns=2 * 20),
}
for name, t in cases.items():
    old = "open" if t <= 35_000 else "refuse"          # accepts up to 35 us
    new = "open" if bound_m(t) <= 2.0 else "refuse"    # bound of 2 m
    print(f"{name:26} RTT {t:7.1f} ns | bound {bound_m(t):5.1f} m | "
          f"timing-blind car: {old:6} | distance bounding: {new}")
```
*Toy time-of-flight check. The 35 microsecond acceptance window is the smallest maximum delay Francillon and colleagues measured on a real car.*

```
owner at the door, 1.5 m   RTT    10.0 ns | bound   1.5 m | timing-blind car: open   | distance bounding: open
relay, fob 30 m away       RTT   250.1 ns | bound  37.5 m | timing-blind car: open   | distance bounding: refuse
```
*Output of the code above (a real run).*

UWB is not magic. Patrick Leu and colleagues (ETH Zurich and TU Darmstadt) presented **Ghost Peak** at USENIX Security 2022 ([paper page](https://www.usenix.org/conference/usenixsecurity22/presentation/leu)): "the first over-the-air attack on IEEE 802.15.4z High-Rate Pulse Repetition Frequency (HRP)" ranging, which made pairs of Apple U1 chips, and U1 chips working with NXP and Qorvo UWB chips (chip families also used for car entry), report 0 m when the devices were 12 m apart, with success probabilities up to 4% and a device costing about USD 65. Distance bounding is only as strong as the receiver's handling of the physical signal.

**A different weakness: weak fob cryptography.** In 2018 researchers at COSIC, an imec group at KU Leuven, showed that the Pektron PKES system used on the Tesla Model S relied on **DST40**, a proprietary cipher whose key had already been shown too short in 2005. NVD's entry [CVE-2018-16806](https://nvd.nist.gov/vuln/detail/CVE-2018-16806) records the method: "a 5.4 TB precomputation, followed by wake-frame reception and two challenge/response operations, to clone a key fob within a few seconds". They reported to Tesla on 31 August 2017; Tesla paid a USD 10,000 bounty and added options to disable passive entry and require a PIN to drive ([imec release](https://www.imec-int.com/en/articles/security-flaws-in-passive-keyless-entry-and-start-systems)). Relay attacks borrow the real key; this attack *copied* it.

**Defender view.** Immediate measures from the ETH paper: shield the key in a metal case (a Faraday cage) when not in use, or a software option to switch passive entry off, both at a cost in convenience. Engineering measures: UWB ranging with careful receiver design, modern ciphers with full-length keys, PIN-to-drive, and logging of unlock and start events so that a theft investigation can see when the car believed its key was present. Note that the ETH team points out a relay attack leaves "no physical traces of car entry", so only the car's own logs can show what happened.

**Quiz:** A maker upgrades its PKES fob from a 40-bit cipher to AES-128. Does this stop relay attacks?
A. Yes, because the relay cannot decrypt AES
B. Yes, if the challenge is longer
C. No, because the relay forwards the genuine key's signals and never needs to understand them; only proximity checks stop it
D. No, because AES is also 40-bit in fobs

*Answer:* C. No, because the relay forwards the genuine key's signals and never needs to understand them; only proximity checks stop it. The relay is protocol-independent. Stronger cryptography fixes cloning attacks like the DST40 case, but the car still receives a valid response from the real key. Only measuring distance (or the owner disabling passive entry) addresses relaying.

**Quiz:** Why do round-trip timeouts of 35 microseconds give no relay protection?
A. Because radio is slower than light
B. Because 35 microseconds lets a signal travel about 10.5 km, so any practical relay fits inside it
C. Because the key's processing time is longer than 35 microseconds
D. Because LF signals cannot be timed

*Answer:* B. Because 35 microseconds lets a signal travel about 10.5 km, so any practical relay fits inside it. Distance bounding needs nanosecond resolution: 1 ns of round-trip time is about 15 cm of distance. A window of tens of microseconds was set for protocol timing, not distance.

## Lesson 12: Case: CAN injection theft through a headlight, 2023

In 2022 Ian Tabor, an automotive cybersecurity researcher, found the front bumper and headlight wiring of a Toyota RAV4 he owned pulled apart, twice. Days after the second time the car was stolen. Tabor investigated with Noel Lowdon of the vehicle forensics firm Harper Shaw, and Ken Tindell of Canis Automotive Labs analysed the CAN side and published it on 3 April 2023 ([CAN Injection: keyless car theft](https://kentindell.github.io/2023/04/03/can-injection/)). Tabor also found websites selling such "emergency start" devices, at prices of up to 5,000 euros. It is the CAN-has-no-authentication lesson turned into a product.

Tiny example of the idea: the smart key receiver ECU normally announces on the bus that a valid key is present. If something else announces the same thing, nothing on the bus can tell the difference.

What happened, at the level of mechanism:

1. **Access**: pulling back the bumper exposes the headlight connector, which carries the control CAN bus. The smart key receiver ECU is connected to that same bus, and on the RAV4 the headlight was the easiest place to reach it from outside.
2. **Silencing**: the device's modified CAN transceiver overrides the bus so that no other device can drive a dominant bit; other ECUs' frames fail and they go through CAN error recovery. The car logged many fault codes (DTCs, diagnostic trouble codes) showing lost communication with the lighting ECU and other systems.
3. **Impersonation**: the device sent frames equivalent to "key validated, unlock immobilizer", as if from the smart key receiver.
4. **Forwarding**: the gateway ECU copied those frames to the powertrain bus, where the engine ECU accepted them and released the immobiliser. A further frame told the door ECU to unlock.

The hardware was hidden in the case of a Bluetooth speaker. A neighbour's Toyota Land Cruiser was stolen soon after.

**Animation: CAN injection: one bus reached from outside, trust copied inward**
1. Normal: the smart key receiver checks the key by radio and announces "key valid" on the control CAN bus. The gateway forwards it to the engine ECU.
2. Access: the thief reaches the same bus at the headlight connector, outside the locked cabin.
3. Silencing: dominant override holds other nodes off the bus; their frames fail and fault codes are logged.
4. Impersonation: the injector sends "key validated". The gateway cannot tell it from the real receiver and forwards it; the engine ECU unlocks the immobiliser.
5. A second injected frame unlocks the doors. Nothing was hacked in software; the network simply believed a frame.

Tindell proposed two levels of fix. A **quick fix** in software: the gateway "could be re-programmed to only forward a smart key CAN frame if it has recently transmitted a CAN frame without problems", since this injector necessarily disturbs the bus (quoting Ian Fleming: "Once is happenstance, twice is coincidence, and three times is enemy action"). The **real fix** is cryptographic, a "Zero Trust" approach in which ECUs require proof that messages are genuine, for example with a software-emulated SHE (lesson 9), unique keys per vehicle, and the bus overhead of authentication tags.

The code compares the three gateway policies on the owner's normal unlock and on the thief's sequence.

```
# Gateway policy for the "key validated" frame (toy model of the 2023 case).
# Each bus event: (time_ms, kind, detail).
def gateway(events, policy):
    last_error = -10_000
    for t, kind, detail in events:
        if kind == "error_frame":
            last_error = t
        elif kind == "key_ok":
            if policy == "forward all":
                print(f"  t={t}: forwarded to powertrain bus")
            elif policy == "quiet bus" and t - last_error < 500:
                print(f"  t={t}: DROPPED, bus errors {t - last_error} ms ago; log event")
            elif policy == "mac" and detail != "valid MAC":
                print(f"  t={t}: DROPPED, authenticator check failed; log event")
            else:
                print(f"  t={t}: forwarded to powertrain bus")

owner = [(0, "key_ok", "valid MAC")]
# Injector overpowers the bus: real ECUs' frames fail, errors pile up.
thief = [(0, "error_frame", ""), (40, "error_frame", ""),
         (120, "key_ok", "no MAC")]
for policy in ["forward all", "quiet bus", "mac"]:
    print(policy, "| owner:"); gateway(owner, policy)
    print(policy, "| thief:"); gateway(thief, policy)
```
*Toy gateway policies. "quiet bus" is in the spirit of Tindell's quick fix, not a real product's logic; "mac" stands for a SecOC-style check.*

```
forward all | owner:
  t=0: forwarded to powertrain bus
forward all | thief:
  t=120: forwarded to powertrain bus
quiet bus | owner:
  t=0: forwarded to powertrain bus
quiet bus | thief:
  t=120: DROPPED, bus errors 80 ms ago; log event
mac | owner:
  t=0: forwarded to powertrain bus
mac | thief:
  t=120: DROPPED, authenticator check failed; log event
```
*Output of the code above (a real run).*

Read the trade-off in the output. The heuristic stops this exact injector but relies on the attacker disturbing the bus; a better injector that waits for a quiet moment would pass. The authenticator check stops any sender without the key, whatever its timing, but needs keys provisioned per vehicle and room in the frame (lesson 4).

**Defender view.** Prevention: authenticate security-critical frames such as key validation and immobiliser release end to end (SecOC from the smart key receiver to the engine ECU), and do not route them over buses that are reachable from outside the cabin. Detection: a burst of communication fault codes on a parked car, followed by a start, is exactly the IDS signal of lessons 3 and 5. Response: the fix is a software update to many ECUs, the case for secure OTA (lesson 10).

> **warn:** It is tempting to call this a physical attack and declare it out of scope: "if they can pull off the bumper, they can do anything". The thieves needed no key, no tools beyond a disguised gadget, and a few minutes outside the car. Threat models must include every wire reachable without entering the vehicle.

**Quiz:** Why did the gateway forward the thieves' "key validated" frame to the engine ECU?
A. The gateway forwards that identifier by design, and on plain CAN it cannot tell an injected frame from the smart key receiver's
B. The thieves reprogrammed the gateway
C. The frame carried a valid SecOC tag
D. The engine ECU was on the same bus as the headlight

*Answer:* A. The gateway forwards that identifier by design, and on plain CAN it cannot tell an injected frame from the smart key receiver's. Forwarding by identifier is the gateway's job. Without an authenticator, the injected frame is byte-for-byte what the genuine receiver would send. The case write-up describes the gateway copying the frame to the powertrain bus.

**Quiz:** Tindell's quick fix forwards a smart key frame only if the gateway has recently transmitted a frame without problems. What is its main weakness?
A. It blocks the owner's genuine key
B. It needs AES hardware
C. It only works on CAN FD
D. An attacker who can inject without causing errors (for example, when the genuine ECU is silent) is not detected

*Answer:* D. An attacker who can inject without causing errors (for example, when the genuine ECU is silent) is not detected. The heuristic keys on a side effect of this particular injector. That makes it a good fast mitigation and a poor final answer, which is why the write-up pairs it with cryptographic authentication.

## Lesson 13: The cloud is part of the car: connected-car API failures

Every remote feature, such as unlocking from a phone app, needs a backend that sends commands to the car's telematics unit. That backend is also reached by dealer portals, fleet tools and partners. If any of them can issue commands for a car it should not control, the attacker does not need to touch the vehicle at all. The IoT course made the same point with the Verkada case: the maker's cloud is part of the device.

Tiny example: a dealer website lets staff add a new owner to a car after a sale. If the site checks only that you are logged in as *some* dealer, not that this car is one of *your* sales, anyone who can become a dealer can take over any car.

That pattern has a name in the OWASP API Security Top 10 (OWASP: Open Worldwide Application Security Project): [API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/), BOLA. An API checks *who you are* but not whether *this object* (this VIN, this account) is yours.

In January 2023 Sam Curry, a web security researcher, and colleagues (Neiko Rivera, Brett Buerhaus, Maik Robert, Ian Carroll, Justin Rhinehart and Shubham Shah) published "Web Hackers vs. The Auto Industry" ([summary](https://www.malwarebytes.com/blog/news/2023/01/security-vulnerabilities-in-major-car-brands-revealed)). The write-up (unlinked: it shows the requests) reports remote control and account takeover "via VIN" at Kia, Honda, Infiniti, Nissan and Acura; via owner email at Hyundai and Genesis; single sign-on flaws exposing staff tools at BMW, Rolls-Royce and Mercedes-Benz; and leaked AWS keys at SiriusXM. A VIN (vehicle identification number) is printed on the windscreen: it identifies a car, it does not authorise anyone to control it.

**Case: the Kia dealer portal, 2024.** Neiko Rivera, Sam Curry, Justin Rhinehart, Ian Carroll and Kenneth Lugo found that the Kia Connect dealer site exposed dealer-only API functions (write-up "Hacking Kia", not linked; [news summary](https://www.malwarebytes.com/blog/news/2024/09/millions-of-kia-vehicles-were-vulnerable-to-remote-attacks-with-just-a-license-plate-number)). What broke: anyone could register an account that received a session with dealer functions, and those functions looked up a car by VIN (which third-party services derive from a licence plate), returned the owner's contact details, and could add another account as the car's primary owner, with no check that this dealer had anything to do with this car.

The result, per the write-up: tracking and commands such as "unlock, start, or honk" in "about 30 seconds", on Kia vehicles built after 2013, with or without a Kia Connect subscription. Timeline: reported 11 June 2024; Kia reported the fix 14 August; disclosed late September 2024. The researchers state that Kia "validated this was never exploited maliciously".

**Animation: BOLA in a dealer API: logged in is not the same as allowed**
1. A self-registered dealer account gets a valid session token. Authentication succeeded, correctly: this is a real account.
2. The account asks for a car's owner by VIN. The API checks the token, not whether this dealer handles this car.
3. It then makes itself the primary owner. Again only the token is checked. No message reaches the real owner.
4. Owner-level commands now flow through the normal telematics path to the car. The car does exactly what it was designed to do.

```
# A dealer API that reassigns a connected car's owner (toy model).
VEHICLES = {"VIN123": {"owner": "ana@example.com", "dealer": "D-7"}}
SESSIONS = {"tok-real": {"dealer": "D-7", "verified": True},
            "tok-self": {"dealer": "D-99", "verified": False}}  # self-registered
NOTIFY = []

def set_owner_v1(token, vin, email):
    s = SESSIONS.get(token)
    if not s:                                   # authenticated? yes. authorised?
        return "401"
    VEHICLES[vin]["owner"] = email              # never asked
    return "200 owner changed"

def set_owner_v2(token, vin, email, sale_record=None):
    s = SESSIONS.get(token)
    if not s or not s["verified"]:
        return "403 dealer account not verified"
    car = VEHICLES.get(vin)
    if not car or car["dealer"] != s["dealer"]:
        return "403 vehicle not handled by this dealer"   # object-level check
    if not sale_record:
        return "409 no completed sale for this VIN"
    NOTIFY.append((car["owner"], f"Owner change for {vin} requested"))
    car["owner"] = email
    return "200 owner changed; previous owner notified"

print("v1 self-registered:", set_owner_v1("tok-self", "VIN123", "x@evil.test"))
VEHICLES["VIN123"]["owner"] = "ana@example.com"          # reset the demo
print("v2 self-registered:", set_owner_v2("tok-self", "VIN123", "x@evil.test"))
print("v2 real dealer, no sale:", set_owner_v2("tok-real", "VIN123", "b@example.com"))
print("v2 real dealer, sale:", set_owner_v2("tok-real", "VIN123", "b@example.com", "S-881"))
print("notifications:", NOTIFY)
```
*Toy model of the pattern, not Kia's code (which is not public). v1 authenticates; v2 also authorises the object and notifies the owner.*

```
v1 self-registered: 200 owner changed
v2 self-registered: 403 dealer account not verified
v2 real dealer, no sale: 409 no completed sale for this VIN
v2 real dealer, sale: 200 owner changed; previous owner notified
notifications: [('ana@example.com', 'Owner change for VIN123 requested')]
```
*Output of the code above (a real run).*

Why v2 works: it rejects accounts that were never verified as dealers; it checks that *this* VIN belongs to *this* dealer (object-level authorisation, the actual BOLA fix); it requires evidence of a sale before an ownership change; and it tells the previous owner, which turns a silent takeover into a visible one.

Two more cases show other backend failure classes:

- **Subaru, November 2024**: in their write-up "Hacking Subaru" (January 2025, not linked), Sam Curry and Shubham Shah report that the STARLINK admin portal's password-reset endpoint reset employee accounts without a confirmation token, and its second factor was enforced only in the browser. Access gave remote start, lock and unlock, and a year of location history "accurate to within 5 meters". Their timeline puts the fix about 16 hours after the report ([Carscoops](https://www.carscoops.com/2025/01/subaru-starlink-flaw-could-have-let-hackers-unlock-and-track-millions-of-drivers/): within 24 hours).

**Toyota T-Connect, 2022**: a subcontractor published part of the T-Connect site's source code, including an access key to a customer-data server, in a public GitHub repository in December 2017. It was found on 15 September 2022; 296,019 email addresses and customer numbers were exposed; Toyota made the repository private at once and changed the key two days later ([The Register](https://www.theregister.com/2022/10/11/toyota_source_code_email_leak/)).

**Defender view.** UN R155 Annex 5 starts with back-end threats: "Abuse of privileges by staff (insider attack)" and "Unauthorized internet access to the server". The controls are ordinary web security applied with fleet-scale consequences: object-level authorisation on every endpoint that takes a VIN or account ID; verified onboarding for dealer and partner accounts; server-side enforcement of every authentication factor; secret scanning in code repositories; and monitoring that alerts on ownership changes, a single account touching many VINs, or remote commands to cars far from the account's usual pattern. Each command a car receives should be traceable to an authorised human or service.

**Quiz:** An API endpoint `POST /vehicles/{vin}/unlock` requires a valid owner session token. Which test best checks for BOLA?
A. Send the request with no token
B. Send the request with owner A's valid token for a VIN that belongs to owner B
C. Send a malformed VIN
D. Send the request twice quickly

*Answer:* B. Send the request with owner A's valid token for a VIN that belongs to owner B. BOLA is about the object, not the login. A valid token for the wrong object is exactly the case a missing ownership check lets through; the other tests probe authentication, input validation and rate limiting.

**Quiz:** In the Subaru case, what did enforcing the second factor only in the browser mean?
A. The second factor was secure because browsers are sandboxed
B. The second factor was sent by SMS
C. The server did not require the second factor, so a client that skipped the browser's prompt still had access
D. Employees had to use a hardware key

*Answer:* C. The server did not require the second factor, so a client that skipped the browser's prompt still had access. Any check that runs only in the client can be skipped by a client that behaves differently. The write-up describes bypassing the prompt by removing a client-side overlay; the server must enforce every factor.

## Lesson 14: EV charging: ISO 15118 Plug and Charge and OCPP

Charging an electric vehicle (EV) involves more parties than filling a tank, and each link is a network protocol:

- **EV to charging station**: ISO 15118, which carries **Plug and Charge**: the car identifies its charging contract by certificate, with no card or app.
- **Charging station to its operator's backend**: **OCPP** (Open Charge Point Protocol), run by a **CPO** (charge point operator) whose backend is the **CSMS** (charging station management system).
- **Contracts and billing**: an **eMSP** (e-mobility service provider) sells the driver a charging contract usable at many CPOs.

Tiny example: you plug in at a motorway charger you have never used. Within seconds charging starts and the bill reaches your eMSP. For that, the station must trust the car's contract, the car must trust the station, and the station must trust commands from a CSMS somewhere on the internet.

Plug and Charge rests on a public-key infrastructure (PKI), described by Adrian Kailus, Dustin Kern and Christoph Krauss ([arXiv 2403.06632](https://arxiv.org/abs/2403.06632)). It has four parts, each with up to two sub-CAs under a root:

- **CPO PKI**: certificates for charging stations, used to authenticate the station in TLS. Its root is the **V2G root CA** (V2G: vehicle-to-grid).
- **OEM PKI** (original equipment manufacturer): the carmaker's **provisioning certificate** in each car, with a unique Provisioning Certificate Identifier (PCID): the car's initial trust anchor for installing contract credentials. Under ISO 15118-20 the OEM also issues a **vehicle certificate** for TLS.
- **eMSP PKI**: issues the **contract certificate** (with a unique contract ID, the eMAID, e-Mobility Account Identifier) and its private key. That private key is encrypted with the public key of the car's provisioning certificate, so only that car can use it.
- **CPS PKI** (certificate provisioning service): signs the contract data, chaining to the V2G root, so the car need not know every eMSP's root.

The first edition, ISO 15118-2, authenticates only the station in TLS and the car by challenge-response inside the tunnel; ISO 15118-20 uses mutual TLS with the vehicle certificate.

**Animation: Plug and Charge: whose certificate proves what**
1. TLS first: the charging station presents a certificate from the CPO PKI, which chains to the V2G root that the car trusts.
2. The car was built with an OEM provisioning certificate. When a contract is first installed, the contract's private key arrives encrypted to that certificate's public key.
3. The eMSP creates the contract certificate; the CPS signs the package under the V2G root. The car verifies up to the V2G root without knowing the eMSP's own root.
4. Charging: the car proves its contract to the station; the station reports to its operator's CSMS over OCPP, ideally on mutually authenticated TLS (profile 3).

Real deployments struggle with the TLS layer. CharIN (Charging Interface Initiative), an EV charging industry association, published a [guide in April 2026](https://www.charin.global/media/pages/technology/knowledge-base/03858ecdca-1779802496/20260418_charin_implementation_guide_for_tls_with_iso_15118_-_avoidance_and_handling_of_wrong_implementations_-2.pdf) because "ISO 15118-2 requires TLS 1.2 for Plug & Charge, while ISO 15118-20 requires TLS 1.3 with mutual authentication": cars now offer both versions, many chargers implement only -2 with libraries that pick TLS 1.3 by default, and handshakes fail. CharIN recommends TLS 1.2 only for -2 and TLS 1.3 only for -20. (TLS 1.3 is now RFC 9846.)

Long-lived roots raise a planning question. NIST's [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) deprecates RSA and elliptic-curve signatures after 2030 and disallows them after 2035, while cars and chargers bought today will still be in service then. V2G, OEM and eMSP PKIs need a migration path to post-quantum signatures.

**OCPP security profiles**, from the Open Charge Alliance's [Security Operations Guide](https://openchargealliance.org/wp-content/uploads/2026/01/ocpp_security_operations_guide-2.pdf) (January 2026):

- **Profile 1**, basic authentication over unsecured transport, "by itself is not secure": no CSMS authentication, no secure channel. It exists for networks where a VPN protects the link, and a CPO "SHALL NOT use this in untrusted networks".
- **Profile 2**, TLS with HTTP basic authentication: OCPP requires a password of at least 16 characters, and the CSMS must watch for brute force of station ID and password.
- **Profile 3**, TLS with client-side certificates on both ends.

OCPP 2.x without profile 2 "is NOT considered a valid OCPP 2.x implementation". Downgrades are restricted: never to profile 1, from 3 to 2 only if a setting allows it, and once it connects with a higher profile it deletes its lower-profile connection settings, so an attacker who disrupts the link cannot force a fallback. A CSMS "SHALL NOT accept unknown Charging Station IDs" during provisioning.

```
# Charging station management system (CSMS) admission rules, following the
# OCPP security profiles: 1 = basic auth, no TLS; 2 = TLS + basic auth;
# 3 = TLS with client certificates on both sides.
KNOWN = {"CS-001": {"best_profile_seen": 3}, "CS-002": {"best_profile_seen": 2}}

def admit(station, profile, password=None, client_cert_ok=False, private_vpn=False):
    rec = KNOWN.get(station)
    if rec is None:
        return "reject: unknown station id"
    if profile < rec["best_profile_seen"]:
        return f"reject: downgrade from profile {rec['best_profile_seen']}"
    if profile == 1 and not private_vpn:
        return "reject: profile 1 on an untrusted network"
    if profile == 2 and (password is None or len(password) < 16):
        return "reject: password shorter than 16 characters"
    if profile == 3 and not client_cert_ok:
        return "reject: client certificate invalid"
    rec["best_profile_seen"] = max(rec["best_profile_seen"], profile)
    return f"accept (profile {profile})"

print(admit("CS-001", 3, client_cert_ok=True))
print(admit("CS-001", 2, password="x" * 20))         # attacker forces a fallback
print(admit("CS-002", 2, password="hunter2"))
print(admit("CS-002", 2, password="Vq7#pL2z!mR9xT4w"))
print(admit("CS-999", 3, client_cert_ok=True))
```
*Toy CSMS admission policy implementing the guide's rules: no profile 1 on untrusted networks, no downgrade, 16-character minimum, unknown IDs rejected.*

```
accept (profile 3)
reject: downgrade from profile 3
reject: password shorter than 16 characters
accept (profile 2)
reject: unknown station id
```
*Output of the code above (a real run).*

**Defender view.** A charger is an internet-connected device on a street corner. The OCPP guide treats tampering with stations "in the field" and stolen SIM cards as realistic; it advises not running local interfaces or OCPP services as root, and not shipping well-known root CA bundles, because the station should trust only its own PKI. For the backend, the CSMS is the high-value target: one compromise reaches every station. Monitor station identities, failed logins, firmware update commands and unusual remote stop or start patterns across the fleet.

**Quiz:** Under ISO 15118 Plug and Charge, why is the contract certificate's private key encrypted to the car's OEM provisioning certificate?
A. So that only the specific car holding the matching provisioning private key can install and use the contract credentials
B. To compress it
C. Because the charging station needs to read it
D. Because TLS 1.2 requires it

*Answer:* A. So that only the specific car holding the matching provisioning private key can install and use the contract credentials. The eMSP generates the key pair, so it must deliver the private key securely. Encrypting it to the provisioning certificate's public key binds it to one vehicle, as Kailus, Kern and Krauss describe.

**Quiz:** A charging station has connected with security profile 3. Its connection is then disrupted, and on reconnect it is offered only profile 1. What should happen under OCPP's rules?
A. Accept profile 1 temporarily to keep charging available
B. Refuse: a station that connected with a higher profile removes lower-profile settings and must not fall back, and the CSMS must not accept the lower profile either
C. Accept profile 2 but not 1, with no other condition
D. Use profile 1 if the password is 16 characters

*Answer:* B. Refuse: a station that connected with a higher profile removes lower-profile settings and must not fall back, and the CSMS must not accept the lower profile either. The guide says stations remove lower-profile connection profiles after connecting with a higher one, so "a Charging Station SHALL thus not fall back", and the CSMS must refuse the lower profile. Allowing a fallback would let any network disruption become a downgrade attack.

## Lesson 15: UN R155, R156 and ISO/SAE 21434: risk assessment by the numbers

**UN Regulation 155** (UN R155) is a United Nations Economic Commission for Europe (UNECE) vehicle regulation, adopted in Geneva on 24 June 2020 and in force since 22 January 2021; the [UN treaty record](https://treaties.un.org/doc/Publication/MTDSG/Volume%20I/Chapter%20XI/XI-B-16-155.en.xml) lists 59 parties applying it, including the EU, Japan, the Republic of Korea and the UK. It covers vehicles of categories L, M, N and O "fitted with at least one electronic control unit" ([consolidated text](https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng/pdf)). The EU made it mandatory through its General Safety Regulation ([Regulation (EU) 2019/2144](https://eur-lex.europa.eu/eli/reg/2019/2144/oj/eng/pdf)), Annex II row D4 "Protection of vehicle against cyberattacks": type approval refused for new types from 6 July 2022, and registration of non-compliant new vehicles prohibited from 7 July 2024.

Tiny example of what it demands: before a new model can be approved, the maker must show a risk assessment that considered every threat in R155's Annex 5 (CAN messages, diagnostics, back-end servers, updates) and the mitigations chosen for each.

R155 has two layers:

- **CSMS** (cyber security management system, not lesson 14's charging CSMS): the organisation's processes, certified by an approval authority. The certificate "shall remain valid for a maximum of three years". Processes must cover risk identification and treatment, testing, supplier risks, and to "monitor for, detect and respond to cyber-attacks", including vehicles after first registration, with reports to the authority "at least once a year".
- **Vehicle type**: for each model, the maker must "perform an exhaustive risk assessment", treat the risks with "Proportionate mitigations", include every relevant mitigation from Annex 5 Parts B and C (or justify an alternative), test before approval, and use cryptographic modules "in line with consensus standards".

Its companion **UN R156** (lesson 10) does the same for software updates. R155 says what must be achieved, not how. The industry method is the standard **ISO/SAE 21434** (Road vehicles: Cybersecurity engineering), developed jointly by ISO and SAE International from 2016 and released in August 2021.

The core of ISO/SAE 21434 is **TARA** (threat analysis and risk assessment). Its steps, as summarised by Abouelnaga and Jakobs ([arXiv 2307.02261](https://arxiv.org/abs/2307.02261)):

1. **Asset identification**: what has value, and which property (integrity, confidentiality, availability) matters. Example: the "key validated" frame; integrity.
2. **Damage scenarios**: what harm a compromise causes. Example: car driven away by a thief.
3. **Impact rating** in four categories, safety, financial, operational and privacy, each **severe, major, moderate or negligible** (safety ratings derived from ISO 26262, the functional safety standard).
4. **Threat scenarios** and **attack path analysis** (attack trees, or bottom-up from vulnerabilities).
5. **Attack feasibility**: high, medium, low or very low.
6. **Risk value** from 1 (minimum) to 5 (maximum), from impact and feasibility.
7. **Risk treatment**: avoid, reduce, share or transfer, or retain, per the fortiss white paper ([arXiv 2012.15080](https://arxiv.org/abs/2012.15080)).

For feasibility the standard offers three approaches: attack potential, CVSS-based, and attack vector. The **attack potential** approach adds five factor scores. Simon Unger and colleagues ([arXiv 2307.14114](https://arxiv.org/abs/2307.14114)) reproduce the example values from the standard's informative annex:

- elapsed time: up to 1 day 0, 1 week 1, 1 month 4, 6 months 17, more 19;
- specialist expertise: layman 0, proficient 3, expert 6, multiple experts 8;
- knowledge of the item: public 0, restricted 3, confidential 7, strictly confidential 11;
- window of opportunity: unlimited 0, easy 1, moderate 4, difficult 10;
- equipment: standard 0, specialized 4, bespoke 7, multiple bespoke 9.

A total of 0 to 13 means feasibility **high**, 14 to 19 **medium**, 20 to 24 **low**, 25 and above **very low**. A low score means an easy attack.

**Animation: ISO/SAE 21434 example risk matrix (impact by feasibility)**
1. Risk values 1 to 5. Rows: impact. Columns: attack feasibility. Severe impact never drops below 2, however hard the attack.
2. Design phase, before tools exist: spoofing the key-validated frame takes an expert about a month with restricted knowledge, an easy window and specialized equipment. Potential 18, medium feasibility, severe impact: risk 4.
3. After a ready-made injector is sold to thieves: a layman, within a day, public know-how, an easy window and specialized equipment. Potential 5, high feasibility: risk 5. The same threat moved because the world changed.
4. With per-vehicle keys and authenticated key frames, a forger needs bespoke work and secret knowledge: potential 46, very low feasibility, risk 2.

```
# ISO/SAE 21434 TARA, attack-potential approach (example values from the
# standard's informative annex, as reproduced by Unger et al., 2023).
TIME = {"<=1 day": 0, "<=1 week": 1, "<=1 month": 4, "<=6 months": 17, ">6 months": 19}
EXPERTISE = {"layman": 0, "proficient": 3, "expert": 6, "multiple experts": 8}
KNOWLEDGE = {"public": 0, "restricted": 3, "confidential": 7, "strictly confidential": 11}
WINDOW = {"unlimited": 0, "easy": 1, "moderate": 4, "difficult": 10}
EQUIPMENT = {"standard": 0, "specialized": 4, "bespoke": 7, "multiple bespoke": 9}

def feasibility(potential):
    if potential <= 13: return "high"
    if potential <= 19: return "medium"
    if potential <= 24: return "low"
    return "very low"

RISK = {"negligible": [1, 1, 1, 1], "moderate": [1, 2, 2, 3],
        "major": [1, 2, 3, 4], "severe": [2, 3, 4, 5]}
COLS = ["very low", "low", "medium", "high"]

def tara(name, impact, t, ex, kn, wi, eq):
    p = TIME[t] + EXPERTISE[ex] + KNOWLEDGE[kn] + WINDOW[wi] + EQUIPMENT[eq]
    f = feasibility(p)
    print(f"{name:40} potential {p:2} -> {f:8} x {impact:8} = risk {RISK[impact][COLS.index(f)]}")

# Threat: spoofed "key validated" frame lets a thief drive the car away.
tara("design phase: first discovery", "severe",
     "<=1 month", "expert", "restricted", "easy", "specialized")
tara("after a device is sold to thieves", "severe",
     "<=1 day", "layman", "public", "easy", "specialized")
tara("same, with authenticated key frames", "severe",
     ">6 months", "multiple experts", "strictly confidential", "easy", "bespoke")
```
*Attack potential factor values and feasibility bands as reproduced by Unger et al. (2023); the scenario ratings are this course's illustration.*

```
design phase: first discovery            potential 18 -> medium   x severe   = risk 4
after a device is sold to thieves        potential  5 -> high     x severe   = risk 5
same, with authenticated key frames      potential 46 -> very low x severe   = risk 2
```
*Output of the code above (a real run).*

Two lessons hide in that output. First, TARA ratings are **judgements that expire**: the second row is the same threat as the first after tooling appeared, which is why R155 requires continual monitoring and why a TARA must be revisited when incidents happen elsewhere. Second, the treatment changed *feasibility*, not *impact*: theft stays severe, so risk can fall only to 2. Whether 2 is acceptable is a risk-treatment decision that should be documented along with who made it.

The fortiss white paper's worked example is a headlamp system whose body controller sends on/off requests over CAN, with a gateway separating it from a navigation ECU with cellular and Bluetooth interfaces. In 2023, thieves used exactly a headlamp's CAN connection; a TARA that rated the headlamp bus as low-value would have missed that it also carried key validation.

> **warn:** A TARA done once for type approval and filed away satisfies nobody. R155's vehicle-type rules require mitigations for the risks identified, its CSMS rules require responses to new threats "within a reasonable timeframe", and attack feasibility drops every time a tool is published or sold.

**Quiz:** Using the example values, an attack needs up to 1 week (1), a proficient attacker (3), restricted knowledge (3), easy window (1) and specialized equipment (4). Its impact is major. What is the risk value?
A. 2
B. 3
C. 4
D. 5

*Answer:* C. 4. Potential = 1+3+3+1+4 = 12, which is 13 or less, so feasibility is high. Major impact with high feasibility gives 4 in the example matrix. A common slip is to treat a low potential score as low feasibility; it is the reverse.

**Quiz:** Which statement about UN R155 is correct?
A. It requires a certified cyber security management system and a per-type risk assessment covering Annex 5 threats, plus continual monitoring after sale
B. It prescribes specific algorithms such as AES-128 CMAC for CAN
C. It applies only to electric vehicles
D. It replaces ISO/SAE 21434

*Answer:* A. It requires a certified cyber security management system and a per-type risk assessment covering Annex 5 threats, plus continual monitoring after sale. R155 sets outcomes and processes: CSMS certification (valid up to three years), an exhaustive risk assessment per vehicle type, Annex 5 mitigations and monitoring with yearly reporting. It asks for consensus-standard cryptography without naming algorithms, and ISO/SAE 21434 is the usual method for meeting it.

## Lesson 16: A secure vehicle end to end, and where to practise

Put the course together as one design. No single control would have stopped every case you studied; each case was stopped, or would have been, by a different layer. That is the argument for defence in depth in a car: the layers fail independently, so an attacker must break several.

Tiny example: the 2023 CAN injection needed physical access to a bus, an unauthenticated key frame, and a gateway willing to forward it. Authenticating that one frame breaks the chain even if the other two remain.

**Animation: Layers of a defended vehicle, from cloud to CAN frame**
1. Backend: object-level authorisation, verified partner onboarding, secret scanning, monitoring of ownership changes (Kia, Subaru, Toyota cases).
2. Connectivity: no inbound listeners on telematics and head units; carrier-side filtering; signed updates with split trust (Jeep, Uptane).
3. Gateways and zones: forward only what each source needs; diagnostics only from the OBD path, authenticated, while stationary.
4. In-vehicle network: SecOC on security- and safety-critical signals; IDS rules for timing, unknown IDs and error bursts (CAN injection, bus-off).
5. ECU: secure boot that locks keys, per-ECU secrets in SHE or an HSM, debug ports locked (IoT course), modern ciphers in key fobs.
6. Around all of it: security events flow to a vehicle SOC, and R155 processes turn incidents into updated TARAs and OTA fixes.

```
# Each real case as a chain of steps; a control "breaks" a step.
CASES = {
    "Jeep 2015":          ["reach head unit over cellular", "run code on head unit",
                           "reflash CAN chip unsigned", "send frames to safety ECUs"],
    "CAN injection 2023": ["reach CAN wires at headlamp", "silence real ECU",
                           "fake key-validated frame", "gateway forwards it"],
    "Kia portal 2024":    ["register as dealer", "look up car by VIN",
                           "add self as owner", "send remote commands"],
    "PKES relay":         ["relay LF/UHF radio", "car accepts long round trip"],
}
CONTROLS = {
    "no inbound ports / carrier filtering": {"reach head unit over cellular"},
    "signed ECU firmware":                  {"reflash CAN chip unsigned"},
    "gateway allow-list":                   {"send frames to safety ECUs"},
    "error-aware gateway (heuristic)":      {"silence real ECU"},
    "SecOC on key/safety frames":           {"fake key-validated frame", "send frames to safety ECUs"},
    "object-level authorisation + notify":  {"add self as owner"},
    "verified dealer onboarding":           {"register as dealer"},
    "UWB distance bounding":                {"car accepts long round trip"},
}
for case, steps in CASES.items():
    hits = [c for c, s in CONTROLS.items() if s & set(steps)]
    print(f"{case:19} broken by {len(hits)}: {', '.join(hits)}")
```
*Each case as a chain of steps; count the controls from this course that break at least one step.*

```
Jeep 2015           broken by 4: no inbound ports / carrier filtering, signed ECU firmware, gateway allow-list, SecOC on key/safety frames
CAN injection 2023  broken by 2: error-aware gateway (heuristic), SecOC on key/safety frames
Kia portal 2024     broken by 2: object-level authorisation + notify, verified dealer onboarding
PKES relay          broken by 1: UWB distance bounding
```
*Output of the code above (a real run).*

The output makes the depth visible. The Jeep chain had four separate places to break; the relay attack has essentially one technical fix (distance bounding) plus the owner's own behaviour; the Kia chain is pure backend. When you review a vehicle design, write the chains for its likely attacks and check that each has at least two independent breaks, then turn those into TARA treatments and test cases.

**The legal line.** Test only vehicles, ECUs, accounts and services you own or have written permission to test. The connected-car researchers in this course reported to the makers first, and in the Kia and Subaru cases published only after the fixes were confirmed; that is the model to follow. Where a maker publishes a vulnerability disclosure policy, it tells you what testing is authorised and how to report.

**Where to practise legally, on your own machine:**

- Linux's **SocketCAN** stack includes a virtual CAN driver, `vcan`; its virtual interfaces "allow the transmission and reception of CAN frames without real CAN controller hardware" ([kernel CAN guide](https://docs.kernel.org/networking/can.html)). On a Linux machine or VM you can create a virtual bus and run this course's IDS and SecOC ideas against your own simulated ECUs, with no car attached.
- The [HCRL car-hacking dataset](https://ocslab.hksecurity.net/Datasets/car-hacking-dataset) gives real logged traffic with labelled DoS, fuzzing and spoofing injections: a good test set for the timing and allowlist detector from lesson 5.
- AUTOSAR's SecOC, Dcm and SHE specifications are free to read; they are the documents much production ECU software is built to.
- For broader skills (cryptography, web API testing, reverse engineering), [CyLab Security Academy](https://cylabacademy.org/), Carnegie Mellon's free security education programme and capture-the-flag practice.

> **key:** Cars fail where trust is assumed: CAN trusts every sender, keyless entry trusts that radio means proximity, dealer APIs trust any logged-in dealer, and gateways trust identifiers. Every control in this course replaces one assumption with a check: a MAC, a signature, a timed exchange, an object-level authorisation.

**Quiz:** A team must choose one control to add first to a car whose key-validation frame travels unauthenticated over a bus exposed at the headlights. Which gives the most direct protection against the 2023 attack?
A. Encrypting the telematics link
B. Moving the OBD-II port
C. SecOC-style authentication of the key-validation frame with per-vehicle keys, checked by the ECU that releases the immobiliser
D. A longer UDS seed

*Answer:* C. SecOC-style authentication of the key-validation frame with per-vehicle keys, checked by the ECU that releases the immobiliser. The attack's decisive step is a forged key-validation frame. Authenticating that frame end to end defeats it whatever bus the thief reaches. The other controls address different chains.

**Quiz:** Why count "independent breaks" per attack chain rather than total controls?
A. Because regulators require exactly two
B. Because several controls that all depend on the same assumption (for example, all trusting the gateway) fail together, giving less depth than their number suggests
C. Because each control costs the same
D. Because attackers only ever use one step

*Answer:* B. Because several controls that all depend on the same assumption (for example, all trusting the gateway) fail together, giving less depth than their number suggests. Defence in depth works when layers fail for different reasons. Two filters in the same gateway are one break if the gateway is compromised; a gateway rule plus a MAC checked at the receiver are two.

## Sources

- [CISA ICSA-15-260-01: Harman-Kardon Uconnect vulnerability (Jeep, 2015)](https://www.cisa.gov/news-events/ics-advisories/icsa-15-260-01)
- [Checkoway et al.: Comprehensive Experimental Analyses of Automotive Attack Surfaces (USENIX Security 2011)](https://www.usenix.org/legacy/events/sec11/tech/full_papers/Checkoway.pdf)
- [Bosch CAN Specification 2.0 (1991)](http://esd.cs.ucr.edu/webres/can20.pdf)
- [CAN in Automation: CAN FD, the basic idea](https://www.can-cia.org/can-knowledge/can-fd-the-basic-idea)
- [onsemi: Basics of In-Vehicle Networking](https://onsemi.com/pub/Collateral/TND6015-D.PDF)
- [Texas Instruments: How a Zone Architecture Paves the Way to a Fully Software-Defined Vehicle](https://www.ti.com/lit/pdf/spry345)
- [Cho and Shin: Error Handling of In-vehicle Networks Makes Them Vulnerable (CCS 2016)](https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2016/ktcho_busoff_CCS_16.pdf)
- [AUTOSAR: Secure Onboard Communication protocol specification (R24-11)](https://www.autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_PRS_SecOcProtocol.pdf)
- [AUTOSAR: Diagnostic Communication Manager specification (R24-11)](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticCommunicationManager.pdf)
- [AUTOSAR: Secure Hardware Extensions (HIS SHE) specification](https://www.autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_TR_SecureHardwareExtensions.pdf)
- [AUTOSAR: Intrusion Detection System Manager specification](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_IntrusionDetectionSystemManager.pdf)
- [Uptane Standard for Design and Implementation 2.1.0](https://uptane.org/docs/latest/standard/uptane-standard)
- [Francillon, Danev and Capkun: Relay Attacks on Passive Keyless Entry and Start Systems (NDSS 2011)](https://www.ndss-symposium.org/wp-content/uploads/2017/09/franc.pdf)
- [Leu et al.: Ghost Peak, distance reduction attacks on HRP UWB ranging (USENIX Security 2022)](https://www.usenix.org/conference/usenixsecurity22/presentation/leu)
- [NVD: CVE-2018-16806 (Pektron PKES, DST40)](https://nvd.nist.gov/vuln/detail/CVE-2018-16806)
- [Ken Tindell: CAN Injection, keyless car theft (2023)](https://kentindell.github.io/2023/04/03/can-injection/)
- [Malwarebytes: Millions of Kia vehicles were vulnerable to remote attacks with just a license plate number (2024)](https://www.malwarebytes.com/blog/news/2024/09/millions-of-kia-vehicles-were-vulnerable-to-remote-attacks-with-just-a-license-plate-number)
- [Malwarebytes: Security vulnerabilities in major car brands revealed (2023)](https://www.malwarebytes.com/blog/news/2023/01/security-vulnerabilities-in-major-car-brands-revealed)
- [Open Charge Alliance: OCPP Security Operations Guide (2026)](https://openchargealliance.org/wp-content/uploads/2026/01/ocpp_security_operations_guide-2.pdf)
- [Kailus, Kern and Krauss: Self-Sovereign Identity for Electric Vehicle Charging (ISO 15118 PKI background)](https://arxiv.org/abs/2403.06632)
- [UN Regulation No 155, consolidated text (EUR-Lex 2025/5)](https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng/pdf)
- [UN Regulation No 156, software update and SUMS (EUR-Lex 2021/388)](https://eur-lex.europa.eu/eli/reg/2021/388/oj/eng/pdf)
- [Unger et al.: Risk Assessment Graphs (ISO/SAE 21434 attack potential and risk matrix)](https://arxiv.org/abs/2307.14114)
- [HCRL Car-Hacking Dataset (Korea University)](https://ocslab.hksecurity.net/Datasets/car-hacking-dataset)
