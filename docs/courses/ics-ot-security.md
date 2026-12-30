# Industrial control system and OT security

How plants are controlled (PLCs, ladder logic, SCADA, safety systems), why Modbus and DNP3 trust everyone, what Stuxnet, Ukraine, Triton and Colonial taught, and how OT is segmented, watched and recovered.

Security · Core · 16 lessons · about 185 minutes · https://devdump.katkode.com/courses/ics-ot-security

Why it matters: Stuxnet, the Ukraine grid attacks and Triton: how industrial systems differ and how they are defended.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Explain how OT differs from IT: safety and availability first, real-time loops, long lifetimes and planned patch windows
- Name the parts of a control system (sensor, actuator, PLC, RTU, HMI, historian, SIS) and place them in the Purdue model
- Decode a Modbus/TCP frame by hand and in Python, and explain why classic industrial protocols lack authentication
- Describe at concept level how setpoint changes and spoofed HMI views attack a process, and how independent safety systems limit them
- Analyse Stuxnet, Ukraine 2015, Industroyer, Triton, Colonial Pipeline and Volt Typhoon as a defender
- Design zones and conduits with DMZs, one-way gateways and secure remote access, and write Zeek or Suricata rules for Modbus writes
- Plan OT incident response that puts safety and manual operation first, and map alerts to ATT&CK for ICS

## Lesson 1: What OT and ICS are, and why they are not just IT

Most of security is about **information technology (IT)**: computers that store and move data. This course is about computers that move *things*. NIST (the US National Institute of Standards and Technology) defines **operational technology (OT)** as programmable systems and devices that "interact with the physical environment": they detect or cause a direct change in the physical world. The name contrasts the two: IT handles information, OT runs operations.

An **industrial control system (ICS)** is the best-known kind of OT: the computers that run power grids, water plants, pipelines, refineries and factories. NIST's guide to this field is [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final) (SP means Special Publication). Its third revision, in 2023, widened the title from ICS to OT, because building automation, transport and physical access control systems share the same problems.

**Tiny example.** A water tank must stay between 200 and 300 cm. A sensor measures the level, a controller (here a **PLC**, programmable logic controller, lesson 3) compares it with those two **setpoints** (NIST: "an input variable that sets the desired value"), and a pump fills the tank when the level is low. NIST calls this a **control loop**: sensors, controllers and actuators that "manipulate some controlled process". If the output feeds back into the input, as here, it is a **closed loop**; NIST also names open loop (fixed settings) and manual mode (humans do everything). Operators watch the loop and set values on an **HMI** (human-machine interface, the screens and buttons people use).

We will reuse this tank through the whole course: its setpoints become Modbus registers, its logic becomes ladder logic, and its attack scenario shows why a lying screen is dangerous.

**Animation: A control loop: measure, compare, act, repeat**
1. The process is the physical thing being controlled: a tank whose level must stay between 200 and 300 cm. Water drains out at a steady 3 cm per minute because people downstream use it.
2. A sensor turns a physical property into a number. Level sensor LT-101 reports 195 cm to the controller.
3. The controller compares the measurement with its setpoints (desired values). 195 is below the low setpoint of 200, so it decides: start the pump.
4. The actuator turns a command into physical action: the pump adds 8 cm per minute, so the level rises 5 cm per minute net. The sensor sees the change on the next reading. That feedback is what makes the loop closed.
5. Humans supervise through the HMI: they read status and change setpoints. They do not switch the pump themselves; the controller does, many times a second if needed.
6. At 320 cm the level is at or above the 300 cm high setpoint, so the controller stops the pump and the level drains back. Whoever can change the setpoints or the measurement steers the water.

```
# A closed control loop in miniature: one tank, one pump, one controller.
LOW_SP, HIGH_SP = 200, 300   # setpoints in cm, set by an operator on the HMI
FILL, DRAIN = 8, 3           # cm per minute: pump inflow, constant demand

level, pump = 210, False
for minute in range(0, 60, 5):
    # 1. sensor: the level transmitter measures the process
    measured = level
    # 2. controller: compare the measurement with the setpoints
    if measured < LOW_SP:
        pump = True
    elif measured >= HIGH_SP:
        pump = False
    # 3. actuator: the pump changes the process, which the sensor sees next time
    print(f"t={minute:2d} min  level={level:3d} cm  pump={'ON ' if pump else 'off'}")
    level += 5 * ((FILL if pump else 0) - DRAIN)
```
*Runnable Python. Output: the pump starts at t=5 (195 cm) and stops at t=30 (320 cm), then the level drains. Change HIGH_SP to 380 and rerun: the tank fills far higher with no other sign that anything changed.*

**Why OT security differs.** NIST SP 800-82r3 lists the special considerations:
- **Safety first.** In IT the main concerns are data confidentiality and integrity. In OT "human safety is paramount, followed by protection of the process", and "any security measure that impairs safety is unacceptable".
- **Availability.** Many processes run continuously; outages "must often be planned and scheduled days or weeks in advance". Rebooting, the IT cure-all, "may not be acceptable".
- **Real time.** OT is "time-critical"; delay and jitter (variation in delay) can be unacceptable, while high throughput is not essential.
- **Change management.** Patches must be tested by the vendor and the owner before use, and many OT systems run operating systems the vendor no longer supports.
- **Lifetime and location.** IT parts last about 3 to 5 years, OT parts about 10 to 15 "and sometimes longer", often at remote unstaffed sites.

**Animation: Typical component lifetime in years (NIST SP 800-82r3)**
1. Lower end of NIST's ranges: IT parts are replaced after about 3 years, OT parts after about 10.
2. Upper end: about 5 years for IT and about 15 for OT, 'and sometimes longer'. A controller installed today may still run when today's laptops are long recycled.

> **warn:** A common mistake is to treat a plant like an office network: run an aggressive vulnerability scan, push patches overnight, reboot to clean an infection. NIST warns that indiscriminate use of IT practices in OT 'may cause availability and timing disruptions'. In OT the security team works with control engineers, not around them.

> **key:** IT protects data; OT protects people, equipment and the process. The order of priorities is different (safety and availability first), and every defence in this course is shaped by that.

**Quiz:** A security analyst finds that a plant's HMI computer runs an operating system with no vendor patches. What does NIST's guidance suggest as the first response?
A. Work with control engineers to plan a tested change in a scheduled outage, and meanwhile add other protections (segmentation, letting only approved programs run, monitoring)
B. Leave it alone forever, since OT cannot change
C. Patch or reimage it tonight, as you would an office laptop
D. Unplug it immediately to remove the risk

*Answer:* A. Work with control engineers to plan a tested change in a scheduled outage, and meanwhile add other protections (segmentation, letting only approved programs run, monitoring). NIST notes OT updates must be tested and outages planned days or weeks ahead, and that unsupported operating systems are common. The answer is a planned change plus compensating controls. Unplugging the HMI may blind operators and is itself a safety and availability risk.

**Quiz:** In the tank loop, which component turns a decision into a physical change?
A. The sensor
B. The HMI
C. The actuator (the pump)
D. The setpoint

*Answer:* C. The actuator (the pump). The actuator acts on the process. Sensors measure, the controller decides, the HMI lets humans supervise, and setpoints are the desired values the controller compares against.

## Lesson 2: Inside a plant: sensors, PLCs, RTUs, HMIs, historians and SIS

Before we can defend a plant we need names for its parts. All definitions here come from NIST SP 800-82r3 and its glossary.

- **Sensor**: "produces a voltage or current output that is representative of some physical property" (speed, temperature, flow).
- **Actuator**: converts energy (electric, hydraulic, pneumatic) into motion; "the mechanism by which a control system acts upon an environment". Valves, breakers, switches and motors are actuators.
- **PLC (programmable logic controller)**: "a solid-state control system that has a user-programmable memory" for I/O control, logic, timing, counting and three-mode PID control (proportional-integral-derivative, a standard feedback algorithm). The name says what it replaced: logic that used to be wired in relays became a program (lesson 3).
- **RTU (remote terminal unit)**: a computer at a remote site, classically with radio links where wires are unavailable; PLCs with radios are often used instead.
- **IED (intelligent electronic device)**: a smart field device such as a **protective relay**, which trips a breaker when it sees a fault.

- **HMI (human-machine interface)**: "the hardware or software through which an operator interacts with a controller", from a panel of buttons and lights to a PC showing live graphics.
- **SCADA (supervisory control and data acquisition)**: a system that gathers data and applies control "over long distances", such as grids and pipelines. The name lists its two jobs: supervise remote sites and acquire their data.
- **DCS (distributed control system)**: control "distributed about the process" rather than in one unit, typical inside one large plant such as a refinery.
- **Data historian**: a central database of process values over time, used for trends and analysis.
- **Engineering workstation**: the computer used to configure, program and diagnose controllers.
- **SIS (safety instrumented system)**: an independent system of sensors, logic solvers and final elements that brings the process "to a safe state when predetermined thresholds are violated". It is built to the standard IEC 61511 (IEC is the International Electrotechnical Commission). Lesson 11 is about an attack on one.

**Animation: A SCADA system: control center and field sites (after NIST)**
1. Field sites first. Each has a controller wired to sensors and actuators: a PLC, an RTU (a remote unit built for long-distance links) or an IED such as a protective relay.
2. The control center talks to field sites over long, often shared links. NIST: SCADA was designed for the delays and data-integrity problems of phone lines, microwave and satellite.
3. The control server polls the field and runs alarms. Operators watch and command through the HMI; the historian stores every value for trends and reports.
4. The engineering workstation holds the PLC programs and the tools to change them. For an attacker it is the most valuable machine in the room; for a defender, the one to guard hardest.

**Where they live.** A SCADA system has a control center (control server, HMI, engineering workstations, historian on a LAN) and field sites with RTUs, PLCs and IEDs. NIST notes that field sites "are often equipped with a remote access capability" for diagnostics, over a modem or WAN. A PLC-only system, such as one assembly line, may have no central server at all.

The **basic process control system (BPCS)**, NIST's term for the normal control layer, keeps the process on target. The SIS sits beside it and only acts when the BPCS has failed to keep things safe. NIST: an SIS is "often independent from all other control systems" so that a BPCS failure does not disable it.

```
# A first OT asset inventory for the toy water plant (CSV).
# CISA: an asset inventory is "an organized, regularly updated list
# of an organization's systems, hardware, and software".
asset,role,zone,vendor_model,firmware,talks_to,protocol
LT-101,level sensor (L0),field,example-transmitter,n/a,PLC-1,4-20 mA analog
P-101,pump starter (L0),field,example-starter,n/a,PLC-1,hardwired
PLC-1,tank control (L1),control,example-plc,3.2.1,HMI-1;EWS-1,Modbus/TCP 502
SIS-1,high-high level trip (L1),safety,example-sis,1.4.0,none (stand-alone),hardwired
HMI-1,operator screens (L2),ops,example-hmi,7.0,PLC-1,Modbus/TCP 502
HIST-1,data historian (L3),ops,example-db,12.1,HMI-1,vendor protocol
EWS-1,engineering workstation (L3),ops,Windows 10 LTSC,n/a,PLC-1,vendor tool
```
*An illustrative inventory (vendor names are placeholders). The L0 to L3 levels come from the Purdue model in lesson 4. Each row answers: what is it, where is it, what does it talk to, and how. CISA's 2025 guidance adds an OT taxonomy that ranks assets by function and criticality.*

> **tip:** Learn to read a plant by asking three questions of each box: what physical thing can it change, who can talk to it, and what would happen if it lied. Those three questions drive the rest of this course.

**Quiz:** A refinery's safety system is designed so that it can still shut the unit down even if the main control system has crashed. Which design property is this?
A. Redundancy of the historian
B. Independence of the SIS from the BPCS
C. Real-time scheduling of the HMI
D. Remote access to field sites

*Answer:* B. Independence of the SIS from the BPCS. NIST describes the SIS as often independent from other control systems so that a BPCS failure does not harm SIS function. That independence is exactly what attackers in the Triton case worked to get around.

**Quiz:** Which machine would an attacker most want in order to change a PLC's program, and so which deserves the strongest protection?
A. The data historian
B. A sensor
C. The HMI's display monitor
D. The engineering workstation

*Answer:* D. The engineering workstation. The engineering workstation holds the programming software and project files and can download logic to controllers. Stuxnet and Triton both worked through such machines.

## Lesson 3: How a PLC thinks: the scan cycle and ladder logic

**Where PLCs came from.** Before PLCs, factory logic was built from relays: electrically operated switches wired together in big panels. Control Design's history of PLC programming notes that PLCs appeared "in the early 1970s" as "a replacement for hardwired relay logic panels". To keep electricians comfortable, the first programming language drew the program like the relay wiring diagram it replaced: **ladder logic**, named for its look of two vertical power rails joined by horizontal **rungs**.

The standard **IEC 61131-3** long defined five PLC languages: ladder diagram (LD), function block diagram (FBD), sequential function chart (SFC), structured text (ST) and instruction list (IL); its 2025 edition drops IL. Ladder is still common because, in Control Design's words, electricians "with little or no training" can follow each rung like a schematic. Source: [Control Design, A very short history of PLC programming platforms](https://www.controldesign.com/articles/2017/a-very-short-history-of-plc-programming-platforms/).

**The scan cycle.** A PLC does not react to inputs the instant they change. It loops. MITRE ATT&CK's page on the [I/O image](https://attack.mitre.org/techniques/T0877/) describes it: during each scan "a PLC reads the status of all inputs and stores them in an image table", solves the whole logic program against that snapshot, then "updates the output image table" and writes it to the output modules. NIST puts control loop cycle times "in the order of milliseconds to minutes".

That snapshot matters for security: whoever controls the image tables controls what the logic believes and what the plant does. Stuxnet sat exactly there (lesson 9).

```
Rung 1  Is the level below the low setpoint?
|----[ LT101 < LOW_SP ]----------------------------( LOW  )----|

Rung 2  Is the level at or above the high setpoint?
|----[ LT101 >= HIGH_SP ]--------------------------( HIGH )----|

Rung 3  Start on LOW, keep running (seal-in), stop on HIGH or E-stop
|----[ LOW ]------+----[/ HIGH ]----[/ ESTOP ]-----( PUMP )----|
|                 |
|----[ PUMP ]-----+

Legend:  [ X ]  normally open contact: passes power when X is true
         [/ X ] normally closed contact: passes power when X is false
         ( Y )  coil: Y becomes true if power reaches it
         LOW_SP = 200 cm, HIGH_SP = 300 cm (held in PLC registers)
```
*Ladder logic for the tank, written as text (real tools draw it graphically). Rung 3's parallel branch with the PUMP contact is a seal-in: once started, the pump keeps itself on until HIGH or the E-stop (emergency stop button) breaks the rung.*

**Animation: Six scans of the tank logic (setpoints 200 and 300 cm)**
1. Scan at t=0: the input image holds level 210 and E-stop off. Inputs are copied once per scan, so the logic sees one consistent snapshot.
2. 210 is neither below 200 nor at 300. The pump was off, so the seal-in branch is false too: PUMP stays off.
3. t=5: level 195 < 200, so LOW is true and rung 3 energises the pump.
4. t=10: level 220. LOW is false now, but PUMP from the last scan holds rung 3 on. This seal-in (latch) keeps the pump running between the setpoints.
5. t=30: level 320 >= 300, so HIGH opens the normally closed contact and the pump stops. At t=35 (305 cm) it stays off: no LOW, no seal-in.
6. Any scan with E-stop pressed forces PUMP false whatever the level (250 cm here). Values match the simulation in lesson 1 and were checked by running this function.

**Programs and modes.** The program lives in the PLC's memory and is created on the engineering workstation, then *downloaded* to the controller (and *uploaded* back to compare or back up). Many controllers have a physical **key switch**: NIST notes some PLCs "have physical key switches that are used to place the PLC in a mode that allows for programming changes", so a remote attacker cannot change logic while the key is in RUN. Lesson 11 shows what happened at a plant where the key was left in PROGRAM.

> **warn:** Changing a setpoint and changing the program are different. Setpoints are data the program reads (often over the network, by design, from the HMI). The program is the logic itself. Both can steer the process; defenders must watch and protect both.

**Predict:** In the ladder above, an attacker on the network cannot change the program but can write the HIGH_SP register. What can they make the tank do, and what still limits them?

*Answer:* They can raise HIGH_SP so the pump keeps running past 300 cm, overfilling the tank; or lower LOW_SP so it runs dry. The logic is unchanged and still obeys E-stop, and an **independent** safety system with its own sensor (lesson 8) can still trip. That is why safety functions must not depend on values the network can rewrite.

**Quiz:** In the ladder, why does the pump keep running when the level is at 250 cm after starting at 195?
A. Because the PUMP contact in the parallel branch (seal-in) keeps rung 3 energised until HIGH or ESTOP breaks it
B. Because LOW is still true at 250
C. Because the HMI is holding the pump on
D. Because outputs are only written once a minute

*Answer:* A. Because the PUMP contact in the parallel branch (seal-in) keeps rung 3 energised until HIGH or ESTOP breaks it. LOW is false at 250. The seal-in branch uses the pump's own state to stay on, which is how two-setpoint (hysteresis) control avoids switching the pump on and off rapidly around one value.

**Quiz:** A PLC reads inputs into an image table at the start of each scan. If an attacker could change the input image after it is read but before the logic runs, what would the logic do?
A. Detect the change and fault
B. Act on the false values as if they were real measurements
C. Ignore the input image and read sensors directly
D. Stop scanning

*Answer:* B. Act on the false values as if they were real measurements. MITRE describes the image table as what the user program uses 'instead of directly interacting with physical I/O'. Manipulating it makes correct logic act on false inputs, the essence of Stuxnet's design.

## Lesson 4: The Purdue model: levels from field devices to the enterprise

Plants have hundreds of devices. To decide who may talk to whom, defenders first sort them into layers. The most widely used sorting is the **Purdue model**. It comes from the *Purdue Reference Model for Computer Integrated Manufacturing* (1989), prepared by a committee of the International Purdue Workshop on Industrial Computer Systems (held at Purdue University in Indiana) and edited by Theodore J. Williams; hence the name. NIST notes the ISA-95 standard "grew from the Purdue Enterprise Reference Architecture (PERA), first published by ISA in 1992" (ISA is the International Society of Automation). The original is free at [pera.net](https://www.pera.net/Pera/PurdueReferenceModel/ReferenceModel.html).

The model was written to organise manufacturing computers, not for security. Security people later adopted its levels as natural network boundaries.

**Animation: The Purdue model with DMZ, as drawn in NIST SP 800-82r3**
1. Start at the bottom: the physical process and Level 0, the sensors and actuators wired to it.
2. Level 1 holds the controllers that run the loops; beside them, the safety system with its own sensors and actuators.
3. Level 2 supervises an area: HMIs and SCADA servers. Level 3 runs the whole site: historian, engineering workstations, production scheduling.
4. Levels 4 and 5 are the business: ERP (enterprise resource planning), email, the internet. Between them and Level 3 sits a DMZ (demilitarized zone: a buffer network that neither side fully trusts) where data is handed over.
5. The rule NIST draws from the model: permit connections only between adjacent levels, and prevent Level 4 devices from talking directly to Levels 2, 1 or 0. A direct ERP-to-PLC path defeats the whole design.

**The levels, bottom up** (as in NIST SP 800-82r3, Fig. 16):
- **Level 0, field I/O**: sensors and actuators.
- **Level 1, controller network**: PLCs, RTUs, safety controllers.
- **Level 2, area control**: HMIs and SCADA servers for one area of the plant.
- **Level 3, operations and control**: site-wide systems such as the historian and engineering workstations.
- **DMZ**: the boundary between operations and business. People often call it "Level 3.5"; NIST's figure simply labels it DMZ.
- **Level 4, business planning and logistics**, and **Level 5, enterprise**.

NIST's firewall guidance: rulesets "should be established to only permit connections between adjacent levels", and for a Purdue design, "prevent Level 4 devices from directly communicating with Level 2, 1, or 0 devices". It adds that outbound rules from the control network should be "as stringent as inbound rules".

```
# Purdue levels from the top down; the DMZ sits between enterprise and operations.
ORDER = ["L5 enterprise", "L4 business", "DMZ", "L3 operations",
         "L2 area control", "L1 controllers", "L0 field I/O"]
ASSET = {"email server": "L5 enterprise", "ERP": "L4 business",
         "historian replica": "DMZ", "historian": "L3 operations",
         "eng workstation": "L3 operations", "HMI": "L2 area control",
         "PLC-1": "L1 controllers", "level sensor": "L0 field I/O"}

def check(src, dst):
    gap = abs(ORDER.index(ASSET[src]) - ORDER.index(ASSET[dst]))
    if gap <= 1:
        return "ok: same or adjacent level"
    return f"VIOLATION: skips {gap - 1} level(s)"

for src, dst in [("HMI", "PLC-1"), ("historian", "historian replica"),
                 ("ERP", "historian replica"), ("ERP", "PLC-1"),
                 ("eng workstation", "PLC-1")]:
    print(f"{src:16} to {dst:18} {check(src, dst)}")
```
*Runnable Python. Output: HMI to PLC-1, historian to replica and ERP to replica are adjacent; ERP to PLC-1 skips 3 levels; engineering workstation to PLC-1 skips 1 level.*

**Predict:** The script flags 'eng workstation to PLC-1' as a violation. But engineers must program PLCs. Is the model wrong, or the plant?

*Answer:* Neither. The model is a guide, and real plants have legitimate flows that cross a level. The right response is to make such a flow an **explicit, documented, monitored exception**: only that workstation, only the vendor's programming protocol, ideally only during approved changes (and with the PLC key in PROGRAM only then). NIST's own SCADA example puts engineering workstations on the control center LAN next to the HMI. What must never exist is an *undocumented* path.

> **warn:** The Purdue model is a picture of function, not a security control. Drawing the levels changes nothing until firewalls, a DMZ and monitoring enforce them. Many breached plants had a Purdue diagram on the wall and a flat network in reality.

**Quiz:** Under NIST's Purdue guidance, how should business users get production numbers from the plant historian?
A. Connect directly to the Level 3 historian from Level 4
B. Email the operators
C. Query the PLCs directly so the data is fresher
D. Read a replica of the historian in the DMZ, which the plant pushes data to

*Answer:* D. Read a replica of the historian in the DMZ, which the plant pushes data to. Data is handed over in the DMZ so no business system connects into the control network. A replica historian (pushed from inside, ideally one way) is the classic pattern; lesson 13 adds unidirectional gateways.

**Quiz:** Why does NIST say outbound rules from the control network should be as strict as inbound ones?
A. Because outbound traffic is always faster
B. Because PLCs send too many emails
C. Because an infected control-network machine that can reach the internet or enterprise freely gives attackers a channel out and a path back in
D. Because inbound rules do not work in OT

*Answer:* C. Because an infected control-network machine that can reach the internet or enterprise freely gives attackers a channel out and a path back in. Malware on a Level 2 or 3 host needs to talk to its operator. Strict egress filtering blocks that and limits what a compromised host can reach. NIST calls unmanaged outbound connections 'a significant risk'.

## Lesson 5: Zones and conduits: the ISA/IEC 62443 way to segment

**ISA/IEC 62443** is the main international series of standards for securing industrial automation and control systems (IACS, the standard's own term for ICS). It was developed by the ISA99 committee together with IEC Technical Committee 65, Working Group 10, and covers the whole lifecycle for asset owners, product suppliers, integrators and service providers ([ISA overview](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards)).

Its central design idea is **zones and conduits**. In the words of Phoenix Contact's PLCnext documentation, which follows the standard: a **zone** is "a physical and/or logical group of system components to which the same security requirements apply", and a **conduit** is "a logical grouping of cyber assets dedicated exclusively to communications between two or more zones". Part 62443-3-2, *Security risk assessment for system design*, is where you draw them.

**Animation: Zones joined only by conduits (ISA/IEC 62443 view)**
1. A zone groups assets with the same security requirements, physical or logical. Here: enterprise, DMZ, control center, basic process control (BPCS) and safety (SIS).
2. Zones talk only through conduits: defined, controlled communication channels (in practice firewalls, gateways, or a dedicated link) that carry their own security requirements.
3. Every zone and conduit gets a target security level (SL-T) from the risk assessment. The SIS zone, whose failure could kill people, gets the strictest target and the narrowest conduit.
4. Any path that does not go through a conduit is a design violation: here an office laptop reaching the PLC zone directly. The policy code below flags it.

**How it differs from Purdue.** Purdue sorts by *function* (what level a device works at). Zones sort by *risk and requirements*: two PLCs at Level 1 can be in different zones if one runs a hazardous process. NIST SP 800-82r3 says organisations may segment by the Purdue model, ISA-95 levels, the three-tier IIoT (Industrial Internet of Things) architecture or "a combination", and applies its adjacent-only firewall rule to 62443 architectures too.

**Security levels.** Each zone and conduit is given a **target security level (SL-T)** from the risk assessment. After the controls are built, the **achieved level (SL-A)** is measured against it. The gap between SL-T and SL-A is the work list.

**Default deny.** The practical result is a table: for each pair of zones, the exact services allowed through the conduit, and nothing else.

```
# Conduits: the only flows allowed between zones (default deny).
CONDUITS = {
    ("enterprise", "dmz"):   {"https/443"},           # staff read the replica historian
    ("ops", "dmz"):          {"historian-sync"},       # plant historian pushes out
    ("ops", "control"):      {"modbus/502"},           # HMI polls and writes the PLC
    ("dmz", "ops"):          {"rdp/3389 via jump"},    # remote support, MFA, time-limited
}
ZONE = {"10.0.1.20": "enterprise", "10.1.0.5": "dmz", "10.2.0.10": "ops",
        "10.2.0.11": "ops", "10.3.0.20": "control"}

def decide(src, dst, service):
    pair = (ZONE[src], ZONE[dst])
    if pair[0] == pair[1]:
        return "allow (same zone)"
    if service in CONDUITS.get(pair, set()):
        return "allow (conduit)"
    return "DENY and alert"

flows = [("10.2.0.10", "10.3.0.20", "modbus/502"),   # HMI to PLC
         ("10.0.1.20", "10.3.0.20", "modbus/502"),   # office laptop to PLC
         ("10.0.1.20", "10.1.0.5",  "https/443"),     # office to DMZ historian
         ("10.1.0.5",  "10.0.1.20", "smb/445")]       # DMZ to office share
for f in flows:
    print(f, decide(*f))
```
*Runnable Python. Output: HMI to PLC over Modbus is allowed through the ops-to-control conduit; an office laptop to the PLC is denied and alerted; office to the DMZ replica over HTTPS is allowed; DMZ to an office file share is denied.*

> **key:** A conduit is a promise in two parts: only these services, between only these zones. Write it down as a table, enforce it with firewalls or gateways, and monitor it so that anything outside the table becomes an alert.

> **warn:** Zones are not VLANs. A VLAN (virtual LAN) is one way to separate traffic, but NIST lists VLANs as logical separation 'when physical separation may not be feasible'. A zone boundary needs an enforcement point, and a misconfigured switch trunk can quietly merge two zones.

**Quiz:** Two PLCs both sit at Purdue Level 1. One runs packaging; the other controls a chlorine dosing pump. How might ISA/IEC 62443 treat them?
A. They may be put in different zones because their risks and security requirements differ, each with its own target security level
B. They must share a zone because they are at the same Purdue level
C. Neither needs a zone because PLCs are below the DMZ
D. Only the packaging PLC needs a zone

*Answer:* A. They may be put in different zones because their risks and security requirements differ, each with its own target security level. Zones group assets with the same security requirements. A dosing controller with public-health consequences warrants a stricter zone and conduit than a packaging line, even at the same Purdue level.

**Quiz:** In the policy code, a new vendor tool needs to read PLC values from the DMZ. What is the 62443-style way to allow it?
A. Add the vendor laptop to the control zone
B. Turn off the firewall during the visit
C. After a risk review, add one narrowly defined, monitored conduit entry, ideally serving the values from the historian rather than the PLC
D. Let the enterprise zone reach the PLC directly

*Answer:* C. After a risk review, add one narrowly defined, monitored conduit entry, ideally serving the values from the historian rather than the PLC. Every cross-zone flow is a conduit entry with a justification. The change is reviewed, scoped to the single service, and watched, rather than merging zones or disabling enforcement.

## Lesson 6: Modbus/TCP byte by byte, and why it trusts everyone

**Modbus** is the simplest and most widespread industrial protocol. Modicon (now Schneider Electric) introduced it in 1979 and it remains a de facto standard: a request/reply protocol in which a client asks and a server (a PLC, drive or meter) answers. The Modbus Organization publishes the [application protocol specification](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf) and the [TCP/IP implementation guide](https://www.modbus.org/file/secure/messagingimplementationguide.pdf); on Ethernet it runs on TCP port 502, which IANA registers under the name `mbap`.

**The data model** has four tables, each up to 65,536 entries addressed 0 to 65535:
- **Discrete inputs**: single bits, read-only (a limit switch).
- **Coils**: single bits, read-write (a pump run command).
- **Input registers**: 16-bit words, read-only (a level reading).
- **Holding registers**: 16-bit words, read-write (a setpoint).

How these map onto the PLC's own memory "is totally vendor device specific". For our tank: input register 0 is the level, holding registers 0 and 1 are HIGH_SP and LOW_SP.

**The frame.** A Modbus/TCP message is an ADU (application data unit) made of a 7-byte **MBAP header** (Modbus Application Protocol header) and a **PDU** (protocol data unit): one function code byte plus data.
- Transaction id (2 bytes), protocol id (2, always 0), length (2, counts the bytes that follow), unit id (1, for a device behind a gateway).
- **Function codes** include 01 Read Coils, 02 Read Discrete Inputs, 03 Read Holding Registers, 04 Read Input Registers, 05 Write Single Coil, 06 Write Single Register, 15 (0x0F) Write Multiple Coils, 16 (0x10) Write Multiple Registers, 22 (0x16) Mask Write Register, 23 (0x17) Read/Write Multiple Registers.
- An **exception** reply sets the top bit: function code + 0x80 (so 0x86 for a failed 06), followed by an exception code.

**Animation: A captured Modbus/TCP request, 12 bytes**
1. Twelve bytes from a capture of the HMI talking to the tank PLC on TCP port 502. Every multi-byte field is big-endian: most significant byte first.
2. Transaction identifier 0x0002: the client picks it, the server copies it into the reply, so answers can be matched to questions.
3. Protocol identifier 0 means Modbus. Length 6 counts the bytes that follow: unit id plus PDU (1 + 5).
4. Unit identifier 1: which device behind a gateway should answer. These first 7 bytes are the MBAP header.
5. Function code 0x06, Write Single Register. This one byte is what a defender's rule keys on: is this a read or a write?
6. Register address 0 (the tank's HIGH_SP) and value 0x0140 = 320. Nothing in these 12 bytes says who sent them or proves they were allowed to.

```
import struct

WRITE_CODES = {0x05: "Write Single Coil", 0x06: "Write Single Register",
               0x0F: "Write Multiple Coils", 0x10: "Write Multiple Registers",
               0x15: "Write File Record", 0x16: "Mask Write Register",
               0x17: "Read/Write Multiple Registers"}

def parse_modbus_tcp(frame: bytes) -> dict:
    if len(frame) < 8:
        raise ValueError("too short: MBAP header is 7 bytes plus a function code")
    tid, pid, length, unit = struct.unpack(">HHHB", frame[:7])  # big-endian
    if pid != 0:
        raise ValueError(f"protocol id {pid}: not Modbus")
    if length != len(frame) - 6:            # length counts unit id + PDU
        raise ValueError(f"length field {length} != {len(frame) - 6} bytes present")
    fc, data = frame[7], frame[8:]
    out = {"tid": tid, "unit": unit, "fc": fc, "data": data.hex(" ")}
    if fc & 0x80:                           # exception response
        out["exception"] = data[0]
    elif fc in (0x05, 0x06):                # address + value, 2 bytes each
        out["address"], out["value"] = struct.unpack(">HH", data[:4])
    out["write"] = (fc & 0x7F) in WRITE_CODES
    return out

frames = [  # bytes we built by hand, as a sniffer would capture them
    bytes.fromhex("0001 0000 0006 01 04 0000 0001"),  # read input register 0
    bytes.fromhex("0001 0000 0005 01 04 02 00fa"),    # reply: value 250
    bytes.fromhex("0002 0000 0006 01 06 0000 0140"),  # write holding reg 0 = 320
]
for f in frames:
    r = parse_modbus_tcp(f)
    print(r, "WRITE" if r["write"] else "")
```
*Runnable Python, checked. Output: the read request and its reply decode with write=False; the third frame decodes as fc 6, address 0, value 320, and is flagged WRITE. The bytes were built by hand to match the spec's field layout.*

**Animation: Modbus request and response, then a write from the wrong host**
1. The HMI (client) polls: function 04, read 1 input register at address 0. NIST would call this the normal, repetitive traffic of an OT network.
2. The PLC (server) answers with the same transaction id: 2 data bytes, 0x00FA = 250 cm.
3. An operator raises the high setpoint: function 06 writes holding register 0 = 320. The normal reply is an echo of the request.
4. A different host sends the same kind of write with value 380. Modbus has no field for identity or a password, so the PLC accepts and echoes it.
5. Defence: a passive monitor on a SPAN port (a switch port that mirrors traffic) or a network tap sees every packet without sending any. A write (FC 05, 06, 15, 16...) from a host that never writes is an alert.

**Why it trusts everyone.** Look at the fields again: none carries a user, a key, a signature or a sequence that a stranger could not guess. Any host that can open a TCP connection to port 502 can read and write. The TCP guide's only security feature is an optional "Access Control Module" that keeps "a list of authorized remote IP addresses", and IP addresses are easy to borrow on a flat network. CISA's alert on CrashOverride (lesson 10) states the consequence plainly: the malware "exploits the lack of authentication and authorization in common ICS protocols to issue unauthorized commands to field devices".

**Defender view.**
- *Prevent*: make sure only the HMI and engineering hosts can reach port 502 (lesson 5's conduit), and use protocol-aware firewalls that can allow reads but block writes from everyone else.
- *Detect*: alert on write function codes from unexpected sources, on unusual function codes (diagnostics, programming), and on new hosts talking Modbus (lesson 14 writes the Zeek and Suricata rules).
- *Respond*: compare current setpoints with the approved values in the historian or engineering records, and restore.

> **warn:** Encryption alone would not fix this. If any host can still connect and is trusted once connected, encrypting the write just hides the attack from your monitor. What is missing is authentication and authorisation of the sender, which Modbus/TCP Security adds (lesson 7).

**Quiz:** Decode this request: `00 05 00 00 00 06 01 05 00 00 FF 00`. What does it ask for? (Function 05 uses 0xFF00 for ON and 0x0000 for OFF.)
A. Read coil 0
B. Write single coil 0 to ON
C. Write single register 0 to 65280
D. An exception reply

*Answer:* B. Write single coil 0 to ON. Function code 0x05 is Write Single Coil; address 0x0000; value 0xFF00 means ON. In the tank this could be the pump's run coil, which is why a monitor should flag any write from a host that is not the HMI.

**Quiz:** A server replies with function code 0x83 and one data byte 0x02. What happened?
A. A successful read of 2 registers
B. A new function code 0x83 the server supports
C. A write of value 2
D. An exception to a Read Holding Registers (03) request, with exception code 2

*Answer:* D. An exception to a Read Holding Registers (03) request, with exception code 2. Exception replies set the high bit: 0x80 + 0x03 = 0x83. Exception code 02 is 'illegal data address' in the spec. A burst of exceptions often means someone is probing addresses.

## Lesson 7: DNP3, S7comm and OPC UA: from no security to secure by design

Modbus is not alone. NIST SP 800-82r3 sums up the field: "Many OT protocols have no authentication at any level. Without authentication, there is the potential to replay, modify, or spoof data or devices." Three more protocols you will meet:

**DNP3 (Distributed Network Protocol 3)** runs between SCADA **masters** and **outstations** (RTUs and IEDs) in electric utilities, and also water, transport and oil and gas. The [DNP Users Group](https://www.dnp.org/About/Overview-of-DNP3-Protocol) says it was developed by Harris, Distributed Automation Products, handed to the users group in November 1993, and adopted as IEEE Std 1815 in 2010. IANA registers TCP port 20000 for it.

DNP3 later gained **Secure Authentication** (SAv5, based on IEC 62351-5, part of the IEC 62351 security series for power-system communication protocols). Its [specification](https://icscsi.org/library/Documents/ICS_Protocols/DNP3%20Secure%20Authentication%20v5%202011-11-08.pdf) lets an outstation "unambiguously determine it is communicating with a user who is authorized", using a challenge and a MAC (message authentication code, a keyed checksum), and is explicit: it "addresses authentication only, not encryption".

**Animation: DNP3 Secure Authentication: challenge before a critical command**
1. The master sends a critical request, such as an operate command to a breaker. The outstation does not act on it yet.
2. The outstation issues a challenge containing random data that changes every time, which defeats replay.
3. The master replies with a MAC computed over the challenge and the request using a shared secret key. The outstation recomputes it, finds a match, and executes.
4. A rogue sender can copy the request but not the key. Its reply fails the check and the command is refused; the failure is a security event to log.

**S7comm (S7 Communication)** is "a Siemens proprietary protocol" between PLCs of the S7-300/400 family, used "for PLC programming, exchanging data between PLCs, accessing PLC data from SCADA" and diagnostics ([Wireshark wiki](https://wiki.wireshark.org/S7comm)). It rides on ISO-on-TCP (RFC 1006) at TCP port 102. Stuxnet (lesson 9) attacked the Windows library that Siemens' Step 7 software uses to speak to these PLCs.

**OPC UA (OPC Unified Architecture)** is the modern, secure-by-design option. OPC first stood for "OLE for Process Control" (OLE: Object Linking and Embedding, a Microsoft technology for sharing objects between programs; ESET's Industroyer report still uses that expansion for OPC DA, Data Access); NIST now expands OPC as Open Platform Communications. The [OPC UA security model](https://reference.opcfoundation.org/Core/Part2/v105/docs/4) gives each application an **ApplicationInstanceCertificate**, opens a **SecureChannel** whose keys then "encrypt and sign all Messages", authenticates users separately, and offers roles such as Operator, Engineer and SecurityAdmin. Security modes are "None", "Sign" and "SignAndEncrypt"; the spec says Profile None "shall be disabled by default". IANA registers TCP 4840 for it.

**Modbus/TCP Security** (port 802) puts Modbus inside TLS with X.509 certificates (the standard certificate format TLS uses) that carry a role, so the server can authorise each request.

**Animation: What each protocol variant protects (1 = yes, 0 = no)**
1. Classic Modbus/TCP and plain DNP3: nothing. Any host that can reach the port can read, write, replay or spoof.
2. DNP3 Secure Authentication adds challenge and reply with a MAC: sender and message are verified, but by its own definition it does 'authentication only, not encryption'.
3. Modbus/TCP Security wraps Modbus in TLS with X.509 certificates and roles; OPC UA in SignAndEncrypt mode signs and encrypts every message. Both cover all three.
4. Simplified: the table shows what each design can do when enabled and configured. Old devices that cannot run it, or 'None' modes left on, fall back to the first row.

```
# Wireshark display filters a defender keeps at hand (field names from
# the Wireshark display filter reference). Use on captures from your own
# SPAN port or tap.

modbus.func_code in {5, 6, 15, 16, 21, 22, 23}  # every Modbus write
modbus.exception_code                          # any exception reply (probing?)
mbtcp && tcp.dstport == 502 && ip.src != 10.2.0.10   # requests not from the HMI
s7comm.param.func == 0xf0                       # S7comm 'setup communication'
s7comm && !(ip.addr == 10.2.0.30)               # S7 talk not involving the EWS
dnp3 && !(ip.addr == 10.2.0.11)                 # DNP3 not involving the master
opcua.security.spu contains "#None"            # OPC UA channel opened with policy None
```
*Display filters, not capture filters. The addresses are the toy plant's HMI (10.2.0.10), master (10.2.0.11) and engineering workstation (10.2.0.30). Exception replies are the ones where the server added 0x80 to the function code.*

> **warn:** Secure protocols only help when they are on. An OPC UA server left in mode None, a DNP3 outstation without SAv5 keys, or a Modbus/TCP Security device that also listens on plain port 502 gives the attacker the old, unauthenticated path.

> **key:** Ask two questions of any industrial protocol: does the receiver verify who sent this command, and can it tell if the command was changed or replayed? For classic Modbus and plain DNP3 the answer is no, so the network around them must do that job.

**Quiz:** A utility enables DNP3 Secure Authentication. An attacker can still sniff the link. What can they still do?
A. Read the measurements and commands in clear text, but not forge or replay critical commands without the key
B. Nothing: SAv5 encrypts all traffic
C. Forge operate commands because SAv5 only checks the master's IP
D. Change the MAC algorithm

*Answer:* A. Read the measurements and commands in clear text, but not forge or replay critical commands without the key. SAv5 authenticates critical messages with a challenge and MAC, defeating spoofing, modification and replay, but its spec says it addresses authentication only, not encryption. Confidentiality needs TLS or link encryptors.

**Quiz:** An OPC UA server supports SignAndEncrypt but also exposes an endpoint in mode None. What is the risk?
A. None: clients always pick the strongest mode
B. A client or attacker can connect without signatures or encryption, bypassing the protections
C. Mode None encrypts but does not sign
D. It only affects performance

*Answer:* B. A client or attacker can connect without signatures or encryption, bypassing the protections. Security modes are chosen per connection. Leaving None enabled leaves an unprotected door; the specification says the None profile is for testing and shall be disabled by default when secure profiles are available.

## Lesson 8: How attacks on physical processes work

An attack on a plant is only "industrial" when it changes the physical process. This lesson stays at concept level: what the attacker changes and what the defender sees. MITRE ATT&CK for ICS, the public knowledge base of adversary behaviour in industrial systems that lesson 16 tours, names the building blocks:
- **Modify Parameter**: "Adversaries may modify parameters used to instruct industrial control system devices", such as setpoints, limits and timers.
- **Manipulation of View**: "Adversaries may attempt to manipulate the information reported back to operators or controllers", so humans keep trusting a false picture.
- **Manipulation of Control**: "Adversaries may manipulate physical process control within the industrial environment."
- **Loss of Safety**: compromising the safety functions "designed to maintain safe operation of a process when unacceptable or dangerous conditions occur".

**The core trick is combining them.** Changing a setpoint alone is noisy: operators see the level climb and intervene. Changing it *while the HMI shows normal values* removes the human from the loop. Ralph Langner, an industrial control security researcher who analysed Stuxnet, describes exactly this in [To Kill a Centrifuge](https://web.archive.org/web/20201223151646/https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf): sensor values were "recorded for a period of 21 seconds", then "replayed in a constant loop", showing on SCADA screens and "suggesting normal operation to human operators and any software-implemented alarm routines".

The toy scenario below applies the same idea to our tank. The numbers are illustrative, computed from the 5 cm per minute net fill rate of lesson 1.

**Animation: Concept: a setpoint change hidden behind a replayed HMI view**
1. Normal operation: the level cycles between the setpoints, the HMI shows live values, the safety system watches its own level sensor (trip at 360 cm, a high-high level above the normal high setpoint).
2. Minute 10: an unauthorised write sets HIGH_SP to 380 (ATT&CK: Modify Parameter). At the same moment the HMI starts showing replayed, normal-looking values (Manipulation of View).
3. Minute 20: the pump never stops, so the real level climbs 5 cm per minute to 330 cm, while the operator sees about 270. The operator is calm because the screen is lying.
4. Minute 26: the independent safety system's own sensor reads 360 cm and trips, stopping the pump. Its logic and sensor were never on the path the attacker controlled, so it still works.

> **key:** Three layers stood between the change and an overflow: humans watching the HMI (defeated by the replay), network monitoring (raised an alert at minute 10), and an independent safety system with its own sensor (tripped at minute 26). Design so that the last layer does not share any path with the first two.

**Defender view.**
- *Prevent*: only the HMI may write setpoints (conduits, protocol-aware firewall); engineering limits in the PLC logic refuse out-of-range setpoints (a high setpoint above the tank's safe height should be rejected by the program itself).
- *Detect*: alert on writes from unexpected hosts; compare the HMI with an **independent** measurement (the SIS's own transmitter read one way, a local gauge, the historian fed by a separate path); check physics: a running pump must raise the level.
- *Respond*: treat the HMI as untrusted, check the process with local instruments and walk-downs, move to manual control if needed (lesson 15).

```
# Compare what the HMI shows with a second, independent level sensor
# (for example the safety system's own transmitter, read over a one-way link).
TOLERANCE = 15     # cm: normal disagreement between two healthy sensors
FILL_RATE = 5      # cm/min the level must rise when the pump runs

samples = [  # minute, HMI level, independent level, pump running?
    (8, 268, 270, True), (10, 271, 280, True), (12, 270, 290, True),
    (14, 268, 300, True), (16, 271, 310, True), (18, 270, 320, True),
]
prev = None
for t, hmi, indep, pump in samples:
    alerts = []
    if abs(hmi - indep) > TOLERANCE:
        alerts.append(f"sensors disagree by {abs(hmi - indep)} cm")
    if prev and pump:
        dt = t - prev[0]
        if hmi - prev[1] < FILL_RATE * dt / 2:  # far too flat for a running pump
            alerts.append("HMI level not rising while pump runs")
    print(t, hmi, indep, "; ".join(alerts) or "ok")
    prev = (t, hmi)
```
*Runnable Python, checked. Output: minute 8 ok; from minute 10 the HMI value stays flat while the pump runs, and from minute 12 the two sensors disagree by 20, 32, 39, then 50 cm. Either signal alone justifies a call to the control room.*

**Quiz:** Why did the replay in the scenario defeat the operator but not the safety system?
A. The safety system ignores sensors
B. Safety systems cannot be attacked
C. The replay was too slow
D. The SIS used its own sensor and logic, which were not on the path the attacker manipulated

*Answer:* D. The SIS used its own sensor and logic, which were not on the path the attacker manipulated. The replay changed what the HMI displayed. The SIS read the real level through its own transmitter and acted independently. Triton (lesson 11) shows attackers going after that last layer too, which is why its independence matters so much.

**Quiz:** Which single check would have caught the attack earliest in the scenario?
A. Waiting for the HMI high-level alarm
B. A monthly review of historian trends
C. A monitoring rule on Modbus writes from hosts other than the HMI
D. Rebooting the HMI

*Answer:* C. A monitoring rule on Modbus writes from hosts other than the HMI. The write happened at minute 10 and produced a network event at once. The HMI alarm would never fire because the HMI showed replayed data, and monthly reviews are far too slow.

## Lesson 9: Case: Stuxnet, the controller that lied

**Stuxnet** is the case that made ICS security a field. Symantec's analysts Nicolas Falliere, Liam O Murchu and Eric Chien reverse-engineered it in the [W32.Stuxnet Dossier](https://docs.broadcom.com/doc/security-response-w32-stuxnet-dossier-11-en) (version 1.4, February 2011). Its "final goal is to reprogram industrial control systems (ICS) by modifying code on programmable logic controllers (PLCs) to make them work in a manner the attacker intended and to hide those changes from the operator".

**What was found.** Stuxnet was discovered in July 2010 and existed at least a year earlier; the earliest sample in Symantec's 2011 dossier is from June 2009, and Symantec's 2013 report on an older version, Stuxnet 0.5, found it in the wild by 2007. Symantec's monitoring found about 60% of infected hosts in Iran. Ralph Langner's analysis, *To Kill a Centrifuge* (2013), ties the payloads to the uranium enrichment plant at Natanz, Iran.

**How it reached the controllers.** The key targets were *Field PGs*, which the dossier describes as Windows computers "used to program PLCs" and usually not networked. Stuxnet spread over the LAN and, for the last hop, by USB drive, using a Windows shortcut (LNK) flaw, CVE-2010-2568 (patched in Microsoft security bulletin MS10-046), and the Print Spooler flaw CVE-2010-2729 (MS10-061), among four then-unpatched Windows vulnerabilities. Its drivers were signed with certificates stolen from Realtek and JMicron so Windows would trust them.

**What it did to the plant** (Symantec, sequence A). On a Siemens S7-315-2 PLC with CP 342-5 communication modules for Profibus (a standard industrial network bus) driving banks of frequency converters (variable-speed motor drives from Vacon or Fararo Paya), Stuxnet injected its own code blocks into the PLC program, including the main cyclic block OB1, so its code ran at the start of every scan. It recorded normal operation, then rewrote drive parameters "remotely configured via Profibus" to swing the motor speed.

**How it hid.** The PLC rootkit lived in a fake copy of `s7otbxdx.dll`, the Windows library Step 7 uses to talk to PLCs. It intercepted requests to read program blocks and skipped its own, so "victims attempting to verify the issue would not see any rogue PLC code". Langner describes a second, earlier attack on S7-417 controllers of the centrifuge protection system that recorded 21 seconds of sensor values and replayed them to the screens during the attack (lesson 8).

**Animation: Stuxnet's drive-speed sequence on an S7-315 (Symantec dossier)**
1. First the infected PLC only watches. It counts records from the frequency converters and waits until about 13 days of operation between 807 and 1210 Hz have been seen.
2. Sequence 1 sets the drives' maximum frequency to 1410 Hz, above the normal range, then normal operation resumes. Short sequences are drawn wider than real time so they are visible.
3. About 27 days later, sequence 2 sets 2 Hz, then 1064 Hz: the motors are slowed almost to a stop and sped up again. The dossier: Stuxnet sabotages 'by slowing down or speeding up the motor'.
4. Then the cycle repeats, about every 27 days. All the while, an engineer reading the PLC through the infected Step 7 software sees the original program: the rootkit hides the added blocks.

> **key:** Stuxnet attacked at the two places defenders trusted most: the engineering software (so the program looked unchanged) and the operator's view (so the process looked normal). The defence is verification through a path the attacker does not control.

**Defender view.**
- *Prevent*: control removable media into the plant (scanning stations, allowlisting on engineering hosts); keep engineering workstations patched and isolated; lock PLC programming with key switches or passwords.
- *Detect*: compare PLC logic with an approved offline backup, read with a **clean** machine, not the plant's possibly infected workstation; watch for program downloads and new blocks outside change windows; cross-check process values against independent instruments.
- *Respond*: restore known-good logic from offline backups; rebuild engineering hosts.

MITRE ATT&CK for ICS lists Stuxnet under Replication Through Removable Media, Rootkit, Modify Program, Program Download, Modify Parameter and Manipulation of View.

```
import hashlib

def manifest(blocks: dict) -> dict:
    """Hash every program block exported from a PLC."""
    return {name: hashlib.sha256(code).hexdigest()[:12] for name, code in blocks.items()}

def compare(golden: dict, current: dict) -> list:
    findings = []
    for name in sorted(golden.keys() | current.keys()):
        if name not in current:
            findings.append(f"{name}: missing from PLC")
        elif name not in golden:
            findings.append(f"{name}: NEW block, not in approved backup")
        elif golden[name] != current[name]:
            findings.append(f"{name}: CHANGED since approved backup")
    return findings or ["matches approved backup"]

# Approved backup taken after the last authorised change (stored offline).
golden = manifest({"OB1": b"call FC1; call FC2", "FC1": b"rungs 1-2", "FC2": b"rung 3"})
# Today's export, read with a clean laptop, not the plant's workstation.
today = manifest({"OB1": b"call FC9; call FC1; call FC2", "FC1": b"rungs 1-2",
                  "FC2": b"rung 3", "FC9": b"unknown logic"})
for line in compare(golden, today):
    print(line)
```
*Runnable Python. Output: 'FC9: NEW block, not in approved backup' and 'OB1: CHANGED since approved backup'. Block names and contents are invented; real tools export project blocks for hashing in vendor-specific ways.*

**Quiz:** An engineer uploads the PLC program through the plant's engineering workstation and it matches the approved version exactly. Why might that not be enough after a Stuxnet-style infection?
A. The workstation's PLC communication library may be intercepted, so the tool shows a cleaned view while the PLC runs extra code
B. Uploads are always encrypted
C. PLCs cannot store more than one program
D. Hashes cannot be computed for PLC code

*Answer:* A. The workstation's PLC communication library may be intercepted, so the tool shows a cleaned view while the PLC runs extra code. Stuxnet's fake s7otbxdx.dll hid its blocks from Step 7 reads. Verification must use a trusted path: a clean machine, vendor integrity features, or physical inspection of behaviour.

**Quiz:** Why did Stuxnet need removable media at all?
A. USB is faster than Ethernet
B. Siemens PLCs only accept code from USB
C. The machines that program the PLCs were typically not connected to untrusted networks, so a USB drive could carry it the last hop
D. To avoid antivirus

*Answer:* C. The machines that program the PLCs were typically not connected to untrusted networks, so a USB drive could carry it the last hop. Symantec: propagation through removable drives covered 'the last and final hop to a Field PG that is never connected to an untrusted network'. An air gap without media controls is a speed bump, not a wall.

## Lesson 10: Case: Ukraine 2015 and Industroyer 2016

**Ukraine, 23 December 2015.** A US team from ICS-CERT (the Industrial Control Systems Cyber Emergency Response Team), US-CERT (the US Computer Emergency Readiness Team), the Department of Energy, the FBI and NERC (the North American Electric Reliability Corporation) interviewed staff at six Ukrainian organisations. Their [public alert](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01) reports outages "caused by remote cyber intrusions at three regional electric power distribution companies (Oblenergos) impacting approximately 225,000 customers". NIST calls it "the first known cyber attack on a power grid".

Notice what the attackers did *not* need to open the breakers: no ICS malware, no protocol tricks, just the operators' own tools over their own VPN with stolen credentials. (Custom firmware came only to disable converters.) The analysis by the SANS Institute (a security training organisation) and the E-ISAC (Electricity Information Sharing and Analysis Center) adds that the utilities restored service in hours by moving to manual operations.

**Animation: Ukraine, 23 December 2015: from phishing to dark substations**
1. Before the attack: spear-phishing emails with malicious Microsoft Office attachments delivered BlackEnergy 3 malware (a remote-access trojan family) to the companies' IT networks. Its exact role is unknown; investigators suspect credential theft.
2. With legitimate credentials acquired beforehand, the attackers entered the control networks through VPN connections.
3. Within 30 minutes at three distribution companies, people operated breakers remotely through existing admin tools or the ICS client software itself. About 225,000 customers lost power.
4. To slow recovery: KillDisk wiped systems including Windows HMIs embedded in RTUs, serial-to-Ethernet converters got corrupted firmware, and server UPS (uninterruptible power supply) units were scheduled to switch off.
5. A telephone flood kept customers from reporting outages. Operators restored power in hours by going to substations and running them manually.

**Industroyer, 17 December 2016.** A year later a substation near Kyiv lost power for about an hour (NIST). Anton Cherepanov of ESET, a security company, analysed the malware, named it **Industroyer** ([report](https://www.welivesecurity.com/wp-content/uploads/2017/06/Win32_Industroyer.pdf)); the ICS security firm Dragos named it **CrashOverride**. Unlike 2015, it spoke standard telecontrol and substation protocols itself: modules for IEC 60870-5-101, IEC 60870-5-104, IEC 61850 and OPC DA, so it could "directly control switches and circuit breakers". It also carried a data wiper, a denial-of-service tool against Siemens SIPROTEC protective relays, and an activation timestamp of 17 December 2016. ESET notes its backdoor could be set to talk to its controllers only at chosen hours, for example outside working hours.

CISA's [CrashOverride alert](https://www.cisa.gov/news-events/alerts/2017/06/12/crashoverride-malware): "This malware exploits the lack of authentication and authorization in common ICS protocols to issue unauthorized commands to field devices."

> **warn:** It is tempting to read 2015 as 'malware turned off the lights'. Investigators found BlackEnergy but could not show it played a role in the outage; people turned off the lights, through legitimate remote access. Monitoring that only looks for malware would have missed it.

**Defender view.** From the CISA alert and the SANS analysis:
- *Prevent*: limit remote access; CISA: remote access "should be operator controlled, time limited", no persistent vendor connections, strong multi-factor authentication; isolate ICS networks from untrusted networks, using a data diode where one-way flow suffices; application allowlisting on HMIs.
- *Detect*: VPN logins to OT outside approved work, operator accounts used remotely, breaker commands from unusual consoles; for Industroyer-style tools, IEC 104 or 61850 commands from hosts that never send them.
- *Respond*: plans that "include the assumption that the ICS is actively working counter to the safe operation of the process", and practised manual operation.

```
from datetime import datetime

# Approved remote sessions into the control network, from the change system.
APPROVED = {("vendor-ana", "2025-12-23")}           # (user, day)
OT_HOSTS = {"10.2.0.10", "10.2.0.11"}               # HMI and SCADA server

sessions = [  # from the VPN concentrator and the HMI's own login log
    {"user": "vendor-ana", "start": "2025-12-23 10:02", "target": "10.2.0.11"},
    {"user": "dispatch-3", "start": "2025-12-23 15:31", "target": "10.2.0.10"},
    {"user": "dispatch-3", "start": "2025-12-23 15:33", "target": "10.2.0.11"},
]

for s in sessions:
    t = datetime.strptime(s["start"], "%Y-%m-%d %H:%M")
    reasons = []
    if s["target"] in OT_HOSTS and (s["user"], t.strftime("%Y-%m-%d")) not in APPROVED:
        reasons.append("remote session to OT with no approved change")
    if s["user"].startswith("dispatch"):
        reasons.append("operator account used over VPN (operators work on site)")
    print(s["start"], s["user"], "->", s["target"], "|", "; ".join(reasons) or "ok")
```
*Runnable Python (toy data, invented names and a 2025 date). Output: the vendor's approved session is ok; both dispatcher sessions are flagged: no approved change, and an operator account in use over VPN.*

**Quiz:** In the 2015 attack, which control would most directly have blocked the breaker operations?
A. Antivirus signatures for BlackEnergy on substation RTUs
B. Requiring multi-factor authentication and operator-controlled, time-limited approval for any remote access into the control network
C. Encrypting the historian
D. Faster patching of office PCs

*Answer:* B. Requiring multi-factor authentication and operator-controlled, time-limited approval for any remote access into the control network. The breakers were opened by humans using stolen credentials over VPN and legitimate tools. Strong MFA plus approval-gated, time-limited remote access attacks that path directly; the investigators could not tie the outage to BlackEnergy's capabilities.

**Quiz:** Why did ESET judge Industroyer more dangerous than the 2015 toolset?
A. It encrypted files for ransom
B. It was signed with stolen certificates
C. It spread by USB
D. It implemented four industrial protocols itself, so it could command switches and breakers directly without the operators' software

*Answer:* D. It implemented four industrial protocols itself, so it could command switches and breakers directly without the operators' software. ESET: the authors 'went to great lengths to create malware capable of directly controlling switches and circuit breakers', speaking IEC 101, IEC 104, IEC 61850 and OPC DA. A tool like that can be reused at other utilities with the same protocols.

## Lesson 11: Case: Triton and the attack on a safety system

Lesson 8 ended with the safety system as the last line of defence. In 2017 someone went after that line. Mandiant, an incident response company then part of FireEye, responded to the incident and published [the first analysis](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton/) in December 2017: an attack framework "built to interact with Triconex Safety Instrumented System (SIS) controllers", made by Schneider Electric. The malware is known as **Triton** (named for the Triconex controllers it targeted, per MIT Technology Review), **Trisis**, and **HatMan** (CISA's name).

Mandiant explains why this matters: "If the SIS and DCS controls fail, the final line of defense is the design of the industrial facility", meaning rupture discs, physical alarms and emergency procedures. An attacker who can disable the SIS and then push the process into a hazard through the DCS could cause "the maximum amount of damage allowed by the physical and mechanical safeguards".

**Animation: Triton: why an integrated SIS and a PROGRAM key mattered**
1. Mandiant: the attacker first held a foothold on the plant's process control (DCS) network, which could have been used to shut the plant down, but went further.
2. They gained remote access to the SIS engineering workstation, a Windows machine that could reach the safety controllers over the network, and ran Triton disguised as Trilog, a legitimate log-viewing tool.
3. Triton spoke the proprietary TriStation protocol to add a program to the controllers' memory. It worked because the controllers would accept program changes: the physical key was in PROGRAM.
4. Redundant processors found mismatched code, failed a validation check and did their job: a safe shutdown. The first trip, in June 2017, was blamed on a mechanical fault; only after a second in August did the owners call in investigators.
5. Mandiant's fixes: keys in RUN except during approved work, no network path from DCS to the SIS workstation, and a one-way gateway for anything that needs SIS data.

**Where and who.** MIT Technology Review places the plant in Saudi Arabia, with a first shutdown in June 2017 and a second in August. CISA's [advisory AA22-083A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-083a) says actors tied to TsNIIKhM (Central Scientific Research Institute of Chemistry and Mechanics), a Russian government research institute, used Triton on "a foreign oil refinery's" safety controllers, which "resulted in the refinery shutting down for several days". An indictment unsealed by the US Department of Justice on 24 March 2022 charges Evgeny Gladkikh, a programmer at TsNIIKhM. The indictment does not name the victim, calling it "victim company 1"; [CSO Online reports](https://www.csoonline.com/article/3654833/u-s-charges-russian-government-agents-for-cyber-attacks-on-critical-infrastructure.html) that researchers believe it was Saudi Arabia's Petro Rabigh. Prosecutors allege the aim was physical damage, with the shutdowns an unintended giveaway.

**How it failed.** Mandiant: the SIS controllers "initiated a safe shutdown when application code between redundant processing units failed a validation check". NIST describes this as triple-redundant processors spotting mismatched code. MIT Technology Review adds that workers had left the physical keys in a position that allowed remote programming.

> **key:** The safety system worked as designed: it detected an inconsistency and failed safe. The lesson is not that safety systems are weak, but that their independence from the networks attackers can reach is the property to protect above all.

**Defender view** (Mandiant's recommendations):
- Where feasible, segregate safety system networks from process control and IT; SIS engineering workstations "should not be dual-homed" (connected to two networks at once).
- Use the physical key: "keys should not be left in the PROGRAM mode other than during scheduled programming events"; put key changes under change management and "audit current key state regularly".
- Use a unidirectional gateway for any application that needs SIS data.
- Apply strict access control and application allowlisting on every endpoint that can reach the SIS over TCP/IP.
- Detection: TriStation traffic from any host other than the approved workstation, controller mode changes, and unexplained SIS trips, which deserve a security look as well as a process one.

```
# Approved windows when a safety controller may be in PROGRAM mode.
WINDOWS = {"SIS-1": [("2026-03-02 08:00", "2026-03-02 12:00")]}

def in_window(ctrl, when):
    for start, end in WINDOWS.get(ctrl, []):
        if start <= when <= end:          # ISO strings sort like times
            return True
    return False

# Daily key-position readings: from a walk-down or the controller's diagnostics.
readings = [
    ("SIS-1", "2026-03-02 09:15", "PROGRAM"),
    ("SIS-1", "2026-03-03 09:00", "PROGRAM"),   # left in PROGRAM after the work
    ("SIS-2", "2026-03-03 09:00", "RUN"),
]
for ctrl, when, key in readings:
    if key == "RUN":
        status = "ok"
    elif in_window(ctrl, when):
        status = "ok (approved change in progress)"
    else:
        status = "ALERT: key in PROGRAM outside an approved window"
    print(ctrl, when, key, "|", status)
```
*Runnable Python. Output: SIS-1 in PROGRAM during its approved window is ok; SIS-1 still in PROGRAM the next morning raises an alert; SIS-2 in RUN is ok.*

**Quiz:** Mandiant notes the attacker already had a foothold on the DCS and could have shut the plant down from there. Why go after the SIS instead?
A. Compromising both control and safety could let them create a hazard while preventing the safety system from stopping it, causing physical damage
B. The SIS stores billing data
C. The SIS was easier to reach
D. To install ransomware

*Answer:* A. Compromising both control and safety could let them create a hazard while preventing the safety system from stopping it, causing physical damage. Mandiant judged the long-term goal was a physical consequence. Shutting a plant down costs money; disabling the SIS while the DCS drives the process into an unsafe state could destroy equipment or harm people.

**Quiz:** Which single change would have most directly prevented the program change on the Triconex controllers?
A. Faster internet at the plant
B. Keeping the controllers' key switch in RUN except during approved programming
C. A bigger historian
D. Disabling the HMI screensaver

*Answer:* B. Keeping the controllers' key switch in RUN except during approved programming. With the key in RUN the controller refuses program changes from the network, whatever the attacker controls upstream. Mandiant made this its second recommendation.

## Lesson 12: IT/OT convergence: Colonial, Oldsmar, Unitronics, Volt Typhoon

NIST describes how OT moved from isolated, proprietary systems to "industry standard computers, OSs, and network protocols" with "corporate connectivity and remote access capabilities". This **IT/OT convergence** brings data and convenience, and also brings IT's attackers. Four cases show four ways it goes wrong.

**1. Colonial Pipeline, May 2021: IT ransomware, OT shutdown.** Colonial carries refined fuel through about 5,500 miles of pipeline, nearly half the fuel used on the US East Coast, per CEO Joseph Blount's [Senate testimony](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf). The DarkSide ransomware gang encrypted IT systems; NIST says entry was through "a legacy VPN profile". The company stopped the pipeline itself to protect the OT network.

**Animation: Colonial Pipeline, May 2021: an IT incident that stopped the OT**
1. Friday 7 May, just before 5:00 AM EDT: an employee finds a ransom note on a system in the IT network and tells the control center's operations supervisor. Short events are drawn wider than real time.
2. From about 5:55 AM staff begin shutting down; by 6:10 AM all 5,500 miles of pipeline are stopped, to stop the malware reaching the OT network 'if it had not already'.
3. The company pays the DarkSide ransom to have every recovery tool available, while scanning systems and patrolling the pipeline by air and road because 'our OT was not visible'.
4. Wednesday evening, 12 May: restart begins. CISA and FBI had said there was no indication the OT was directly affected; the outage came from losing trust in IT systems it depended on.

**2. Oldsmar, Florida, February 2021: a remote-access screen, and a later doubt.** CISA's [advisory AA21-042A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-042a) reported that on 5 February "unidentified cyber actors obtained unauthorized access" to a water treatment plant's SCADA system and used it "to increase the amount of sodium hydroxide", a caustic chemical. Staff "immediately noticed the change in dosing amounts and corrected the issue". The advisory pointed to desktop sharing software (possibly TeamViewer), weak passwords and Windows 7.

In 2023, Al Braithwaite, the city manager at the time, called it a "nonevent" that may have been an employee's mistake, and the FBI said it "was not able to confirm that this incident was initiated by a targeted cyber intrusion" ([WUSF report](https://www.wusf.org/local-state/2023-04-13/official-hack-oldsmar-city-water-treatment-plant-2021)). The county sheriff's office said the case was still open. Treat Oldsmar as a lesson in exposure (remote desktop on a SCADA PC, shared weak passwords) and in caution: early claims of attack can be wrong.

**3. Unitronics PLCs, November 2023: the PLC on the internet.** CISA's [advisory AA23-335A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-335a): actors using the persona CyberAv3ngers, affiliated with Iran's IRGC (Islamic Revolutionary Guard Corps), compromised Israeli-made Unitronics Vision PLCs with built-in HMIs, including at US water facilities. The devices were "internet-facing, used Unitronics' default passwords or no password", on the default TCP port 20256. The attackers put a defacement image on the HMI screen, which hid the readings operators needed.

**4. Volt Typhoon, 2024: waiting inside.** [Microsoft names threat actors](https://learn.microsoft.com/en-us/unified-secops/microsoft-threat-actor-naming) after weather, and "Typhoon indicates origin or attribution to China". CISA, the NSA (National Security Agency) and the FBI's [advisory AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) assessed "with high confidence" that this actor was "pre-positioning themselves on IT networks to enable lateral movement to OT assets to disrupt functions", in communications, energy, transportation and water, holding some footholds "for at least five years". They lived off the land (used built-in admin tools instead of malware) and tested "default OT vendor credentials".

```
# Check YOUR OWN internet-facing addresses (from your authorised external scan
# or your provider's asset list) for industrial services that should never be public.
OT_PORTS = {502: "Modbus/TCP", 802: "Modbus/TCP Security", 102: "S7comm (ISO-TSAP)",
            20000: "DNP3", 4840: "OPC UA", 20256: "Unitronics default"}

scan = {  # public IP: open TCP ports seen from outside
    "203.0.113.10": [443],           # company website
    "203.0.113.25": [443, 4840],     # 'temporary' OPC UA for a vendor
    "203.0.113.40": [20256, 80],     # PLC/HMI behind a cellular modem
}
for ip, ports in scan.items():
    exposed = [f"{p} {OT_PORTS[p]}" for p in ports if p in OT_PORTS]
    if exposed:
        print(f"{ip}: EXPOSED {', '.join(exposed)} -> remove from internet, "
              "put behind VPN with MFA, change default passwords")
    else:
        print(f"{ip}: no industrial ports")
```
*Runnable Python: audit only addresses you own. Ports from IANA (502 mbap, 802 mbap-s, 102 iso-tsap, 20000 dnp, 4840 opcua-tcp) and AA23-335A (20256). Output: the website is clean; the OPC UA endpoint and the Unitronics device are flagged with CISA's fixes.*

> **key:** CISA's 2025 primary mitigations for OT read like a summary of these four cases: remove OT connections to the public internet, change default passwords, secure remote access, segment IT and OT, and practise operating manually.

**Quiz:** Colonial's OT was not shown to be infected, yet the pipeline stopped for five days. What design lesson does CISA's advisory AA21-131A draw?
A. OT should share IT's ransomware backups
B. Move OT to the cloud
C. Pay ransoms faster
D. Ensure the OT network can operate at necessary capacity even if the IT network is compromised, with robust IT/OT segmentation and tested manual controls

*Answer:* D. Ensure the OT network can operate at necessary capacity even if the IT network is compromised, with robust IT/OT segmentation and tested manual controls. CISA and FBI urged that OT be able to keep running when IT is compromised, plus segmentation, a DMZ and regularly tested manual controls. Dependence on IT systems, not OT damage, drove the outage.

**Quiz:** What made the Unitronics compromises possible, according to CISA?
A. A zero-day in Modbus
B. Stolen certificates
C. Internet-facing PLCs with default or no passwords on default ports
D. Insider sabotage

*Answer:* C. Internet-facing PLCs with default or no passwords on default ports. No advanced exploit was needed. Removing the devices from the internet and changing default passwords would have stopped this campaign; CISA's primary mitigations list exactly these.

## Lesson 13: Segmentation, DMZs, one-way gateways and allowlisting

Every case so far ended with the attacker reaching a controller over a network that should not have allowed it. The first family of defences shapes that network. CISA's 2025 [primary mitigations for OT](https://www.cisa.gov/resources-tools/resources/primary-mitigations-reduce-cyber-threats-operational-technology) put it simply: "Segment IT and OT networks", introducing "a demilitarized zone for passing control data to enterprise logistics".

**Segmentation and DMZ.** NIST SP 800-82r3: use firewalls (and unidirectional gateways) between levels or zones, permit only connections between adjacent ones, and make outbound rules as strict as inbound. The DMZ is where IT and OT meet without either connecting into the other: replica historian, patch server, and a jump host (a hardened server that remote users log in to first, the only one allowed to open sessions further in).

**Unidirectional gateways (data diodes).** NIST's glossary: "The hardware permits data to flow from one network to another but is physically unable to send any information at all back to the source network." Unlike a firewall, it "cannot be programmed to allow data to flow in both directions because the hardware is incapable". Software on each side replicates databases or emulates servers so that applications still work.

**Animation: Segmentation before and after**
1. Before: office PCs, the VPN, the HMI, the PLC and even the safety system share one flat network. It works, and it is how many plants grew.
2. The problem: any foothold anywhere reaches everything. A phished office PC or a stolen VPN password can reach the HMIs and talk Modbus straight to the PLC: the kind of path the Ukraine attackers used and Volt Typhoon prepared.
3. After: an IT/OT firewall and a DMZ separate the business from the plant. Office users read a replica historian in the DMZ; nothing in IT connects into OT.
4. Data leaves through a unidirectional gateway: hardware that can send out but is physically unable to send anything back, so nothing can ride the data path inward.
5. Remote support lands on a jump host in the DMZ after MFA, and reaches the engineering workstation only when an approved, time-limited session is opened.
6. Inside, a protocol-aware firewall lets only the HMI and the engineering workstation reach the PLC. The SIS has no routed path at all.

```
# OT boundary policy for the toy plant (first match wins, default deny)
#  #  from              to                service                  action  log
   1  HIST-1            DMZ replica       via one-way gateway      (hardware: no return path)
   2  Enterprise        DMZ replica       HTTPS 443                allow   yes
   3  Vendor (VPN+MFA)  DMZ jump host     RDP 3389                 allow   yes
   4  DMZ jump host     EWS-1             RDP 3389                 allow   yes  # only while a change ticket is open
   5  HMI-1             PLC-1             Modbus 502, reads        allow   no
   6  HMI-1             PLC-1             Modbus 502, writes       allow   yes
   7  EWS-1             PLC-1             vendor programming       allow   yes  # key switch to PROGRAM only for the change
   8  any               PLC-1             Modbus 502, writes       deny    alert
   9  any OT zone       internet          any                      deny    alert
  10  any               SIS zone          any                      deny    alert
  11  any               any               any                      deny    yes
```
*A zone policy table for the 'after' design, written as a reviewable document rather than vendor syntax. RDP is Microsoft's Remote Desktop Protocol. Rules 5 to 8 need a protocol-aware (deep packet inspection) firewall that can tell a Modbus read from a write.*

**Application allowlisting.** Only approved programs may run. NIST notes "the relatively static nature of OT environments" makes allowlisting practical, and the Ukraine alert calls HMI and database servers "ideal candidates". Ransomware and droppers fail to start even if they arrive.

**Secure remote access.** CISA: if remote access is essential, use a private connection with a VPN, a strong password and phishing-resistant multi-factor authentication (MFA). The Ukraine alert adds: remote access "should be operator controlled, time limited, and procedurally similar to 'lock out, tag out'", the physical-safety practice of locking and labelling equipment before work, and "remote persistent vendor connections should not be allowed into the control network".

**Safety system independence.** Mandiant after Triton: segregate safety networks, no dual-homed SIS workstations, one-way gateways for SIS data, keys in RUN.

> **warn:** A firewall rule that says 'allow 10.0.0.0/8 to OT, any port, temporary' is the most common way segmentation fails. Review the rule table regularly, expire temporary rules automatically, and alert on hits to rule 11: traffic nobody planned is either a misconfiguration or an intruder.

> **key:** Segment so that the office cannot reach the controllers, pass data out through a DMZ (one way where possible), let in remote support only through an approved, timed, MFA-protected door, and keep the safety system off every routed path.

**Quiz:** A plant wants dashboards in the head office showing live tank levels, and wants no possible inbound path. Which design fits?
A. A unidirectional gateway pushing historian data to a replica in the DMZ, read by the head office
B. A firewall rule allowing the head office to query the PLCs
C. A VPN from head office into the control zone
D. Putting the PLCs on the internet behind a password

*Answer:* A. A unidirectional gateway pushing historian data to a replica in the DMZ, read by the head office. A data diode is physically one-way, so the replica can be fed without any route back into OT. Firewalls and VPNs can be misconfigured to allow inbound traffic; a diode cannot.

**Quiz:** In the policy table, why is rule 8 (deny writes from any host) placed after rules 5 to 7?
A. Rule order does not matter
B. So that writes are logged twice
C. First match wins: the specific allows for the HMI and engineering workstation must come before the general deny, or they would be blocked too
D. Because deny rules must always be last-but-one

*Answer:* C. First match wins: the specific allows for the HMI and engineering workstation must come before the general deny, or they would be blocked too. With first-match evaluation, a broad deny placed earlier would shadow the narrow allows. The usual pattern is specific allows, then specific denies with alerts, then a final default deny.

## Lesson 14: Watching OT: asset inventory and passive monitoring

You cannot defend devices you do not know about. CISA's August 2025 [asset inventory guidance](https://www.cisa.gov/resources-tools/resources/foundations-ot-cybersecurity-asset-inventory-guidance-owners-and-operators) defines an **asset inventory** as "an organized, regularly updated list of an organization's systems, hardware, and software", supplemented by an **OT taxonomy** that classifies assets "based on function and criticality". NIST adds the attributes that matter for vulnerabilities: vendor, model, firmware, operating system and software versions (lesson 2 showed a toy inventory).

**How to build it without breaking things.** NIST SP 800-82r3 contrasts two methods:
- **Passive scanning** "inspects existing network traffic" from switch mirror ports or taps and "does not introduce any additional traffic", which is ideal because OT devices "may exhibit unexpected behavior when directly probed". It can reveal manufacturers, part numbers and firmware, but misses silent devices and can take days.
- **Active scanning** probes devices; NIST urges "extreme caution" because scans "may cause device instability", and suggests scheduling them in planned outages.

**Monitoring.** OT traffic is "more deterministic (i.e., repeatable, predictable, and designed) than IT network traffic", so NIST suggests learning the normal state first, in a passive "listen or learning" mode, then alerting on what is new. Sensors usually sit on SPAN (switched port analyzer) ports or passive taps at zone boundaries. Host monitoring on HMIs, SCADA servers and engineering workstations helps where it does not harm performance. NIST also warns that automatic blocking by an IPS (intrusion prevention system) can itself disrupt OT, and suggests considering placing it higher up, for example at the DMZ interfaces.

Two open-source tools understand Modbus out of the box:
- **Zeek**, a network analysis framework that turns traffic into logs. Its Modbus analyzer writes a `modbus.log` with the transaction id, unit, function name (for example `WRITE_SINGLE_REGISTER`), request or response, and exceptions ([docs](https://docs.zeek.org/en/master/scripts/base/protocols/modbus/main.zeek.html)).
- **Suricata**, an intrusion detection engine whose rules can match `modbus: access write` and more ([docs](https://docs.suricata.io/en/latest/rules/modbus-keyword.html)).

**Animation: Zeek handles three Modbus requests seen on the SPAN port**
1. Zeek's Modbus analyzer parses each message on port 502 and raises a modbus_message event with the parsed MBAP header and function code. The script keeps two sets: approved writers and write codes.
2. Request 1: HMI 10.2.0.10 reads input register 0 (function 4). It is a request, but 4 is not a write code, so the handler returns.
3. Request 2: the HMI writes HIGH_SP (function 6). It is a write, but the sender is in the writers set: an approved operator change.
4. Request 3: laptop 10.0.1.20 writes the same register. Every check passes through to NOTICE, which lands in notice.log for the SOC (security operations center).

```
# suricata.yaml: the Modbus parser is disabled by default
app-layer:
  protocols:
    modbus:
      enabled: yes
      detection-ports:
        dp: 502

# rules/ot-local.rules
alert modbus ![10.2.0.10,10.2.0.30] any -> 10.3.0.0/24 502 (msg:"OT Modbus write from unexpected host"; modbus: access write; classtype:policy-violation; sid:9000101; rev:1;)
alert modbus !10.2.0.0/24 any -> 10.3.0.0/24 502 (msg:"OT Modbus from outside the operations zone"; flow:to_server; classtype:policy-violation; sid:9000102; rev:1;)
alert modbus any any -> 10.3.0.0/24 502 (msg:"OT Modbus write to holding register 0 (tank HIGH_SP) above 350"; modbus: access write holding, address 1, value >350; classtype:policy-violation; sid:9000103; rev:1;)
```
*Rule 1 mirrors the Zeek script. Rule 3 watches the value itself: Suricata's Modbus addresses start at 1, so the docs say add 1 to a zero-based address (register 0 becomes address 1). The sid numbers are local placeholders.*

> **tip:** Start every OT monitoring project in learn mode: list every pair of hosts that speak each industrial protocol and every function code they use. That list becomes your allowlist, and the Zeek and Suricata rules above become one-line edits of it.

**Quiz:** A consultant proposes an aggressive network scan of all PLCs to build the inventory during production. What does NIST advise?
A. Go ahead: scans are harmless
B. Prefer passive discovery from SPAN ports or taps; schedule any active scanning during planned outages because probes may destabilise devices
C. Scan only at night while running
D. Unplug each PLC and inspect it

*Answer:* B. Prefer passive discovery from SPAN ports or taps; schedule any active scanning during planned outages because probes may destabilise devices. NIST: passive scans add no traffic; active scans 'may cause device instability or interfere with the device process state' and should be scheduled in planned outages.

**Quiz:** The Suricata Modbus rules never fire, even in a test with real write traffic. What is the most likely cause?
A. Modbus writes cannot be detected
B. Suricata needs encryption keys
C. The sid numbers are too high
D. The Modbus app-layer parser is disabled by default in suricata.yaml, so 'alert modbus' rules have nothing to match

*Answer:* D. The Modbus app-layer parser is disabled by default in suricata.yaml, so 'alert modbus' rules have nothing to match. Suricata ships with the Modbus parser disabled. Enable it and set detection port 502; its docs also advise unlimited stream reassembly depth for long-lived Modbus connections.

## Lesson 15: Incident response in OT: safety first, then manual

In IT, the textbook first move is often to pull the network cable. In OT that cable may carry the only view of a hazardous process. NIST SP 800-82r3 asks for "a focused risk assessment on the OT environment" before responding, because physically isolating a system "may not be possible without impacting operational performance or safety".

**Safety first.** The order is: people and the environment, then the equipment and process, then the investigation. The Ukraine alert told utilities to plan for "the assumption that the ICS is actively working counter to the safe operation of the process": the screens may lie (lesson 8), so verify with local gauges and walk-downs.

**Manual operation.** CISA lists "practice and maintain the ability to operate OT systems manually" among its five primary mitigations; NIST lists "transitioning to manual operations" and "manually validate data" among OT response steps, alongside isolating "enterprise from control or control from safety". The Ukrainian utilities restored power this way; Norsk Hydro, a Norwegian aluminium producer hit by LockerGoga ransomware in 2019, "transitioned to manual operations" too (NIST).

**Animation: A toy OT incident: what each team does in the first hours**
1. Hour 0: monitoring flags unexpected Modbus writes and an HMI that disagrees with local gauges. First question: is the process safe right now? Operators check with field instruments, not the HMI.
2. Hour 1: a focused risk assessment decides the response. Here the team moves the tank to manual control (local pump control, walk-downs) before isolating anything, so cutting the network cannot cause a hazard.
3. Hours 2 to 6: isolate the OT network from IT and, if needed, the control zone from the safety zone; preserve logs and images; compare PLC logic with the offline approved backup.
4. Hours 6 to 12: restore known-good logic and setpoints, rebuild suspect HMIs from images, return to automatic control step by step. Management notifies regulators and agencies as required.

**Backups that survive.** NIST: back up "operational data, program files, configuration files, system images, firewall rules, and access control lists", in a "backup-in-depth" design (local, facility and disaster copies, time-sequenced) and test restores. For PLCs, the approved logic and setpoints must be stored offline, because an attacker who changed the controller may also have changed the copy on the engineering workstation (lesson 9).

**Spares and priorities.** NIST suggests stocking hard-to-obtain critical components and prioritising recovery by start-up order: utilities before production.

**Who is in the room.** Control engineers and operators lead on process decisions; the security team leads on evidence and eradication. A plan that skips either fails.

```
# ot-incident-runbook.yaml (excerpt for the toy water plant)
trigger: [modbus_write_unexpected, hmi_sensor_mismatch, plc_block_changed]
step_1_safety:
  owner: shift supervisor
  do: confirm tank level with local gauge LG-101 and SIS transmitter LT-201
  if_unsafe: trip pump P-101 locally; call emergency procedure EP-3
step_2_decide:
  owner: control engineer + security lead
  do: focused risk assessment; can we isolate without losing safety or view?
step_3_manual:
  do: switch P-101 to local HAND control; operator stationed at tank
step_4_contain:
  do: [block IT-to-OT conduit, disable vendor VPN accounts, preserve firewall and Zeek logs]
step_5_verify_logic:
  do: export PLC-1 logic with clean laptop; compare with offline golden copy
step_6_restore:
  do: [restore approved logic and setpoints, rebuild HMI-1 from image, return to AUTO in stages]
notify: [management, regulator per sector rules, CISA]
```
*An illustrative runbook: tag names and procedure numbers are invented. The order mirrors NIST's OT response considerations: safety, decision, manual operation, containment, verification, recovery.*

> **warn:** Two IT reflexes can hurt in OT: rebooting or reimaging a running HMI or server (NIST: rebooting 'may not be acceptable'), and running active scans across the control network during an incident. Both can stop the process or the operators' only view of it.

> **key:** In OT incident response, first make the process safe (using instruments you trust), then keep it running by hand if needed, and only then contain, investigate and restore from offline backups.

**Quiz:** During an incident, the security lead wants to disconnect the control network immediately. What should happen first according to NIST's OT guidance?
A. A focused risk assessment with operations: confirm the process is safe and that operators can run it manually or without the network, then isolate
B. Disconnect immediately; safety is someone else's job
C. Wait until the next planned outage
D. Reboot every HMI to clear the infection

*Answer:* A. A focused risk assessment with operations: confirm the process is safe and that operators can run it manually or without the network, then isolate. NIST notes isolation may harm operational performance or safety and calls for a focused risk assessment to pick the response. Moving to manual operation first often makes isolation safe.

**Quiz:** Why must the 'golden' PLC logic backup be kept offline?
A. Offline storage is faster
B. An attacker who altered the PLC may also alter or hide changes in online copies and tools, so the reference must be out of reach
C. PLCs cannot read online backups
D. Regulators forbid online backups

*Answer:* B. An attacker who altered the PLC may also alter or hide changes in online copies and tools, so the reference must be out of reach. Stuxnet hid its blocks from the engineering software. A reference copy that the attacker cannot reach, compared using a clean machine, is the only trustworthy baseline.

## Lesson 16: Rules and maps: NERC CIP, IEC 62443, NIST, CISA and ATT&CK for ICS

**Regulations and frameworks** turn this course's practices into obligations or checklists:
- **NERC CIP** (North American Electric Reliability Corporation, Critical Infrastructure Protection): mandatory, auditable standards with penalties for the bulk electric system, which NIST describes as generation and high-voltage transmission "above 100 kV". The standards include CIP-002 (categorising systems), CIP-005 (electronic security perimeters), CIP-007 (system security management, including patching), CIP-008 (incident reporting and response), CIP-010 (change management), CIP-013 (supply chain) and the new CIP-015 (internal network security monitoring, not yet enforced). See [NERC's CIP standards](https://www.nerc.com/pa/Stand/Pages/CIPStandards.aspx).
- **ISA/IEC 62443** (lesson 5): voluntary international standards across the lifecycle, from 2-1 (asset owner programs) and 3-2 (risk assessment, zones and conduits) to 3-3 (system security requirements and security levels) and 4-1 and 4-2 (secure product development and component requirements).

- **NIST SP 800-82 Rev. 3** (September 2023): the US guide used throughout this course, with an OT overlay for the NIST SP 800-53 control catalogue.
- **CISA guidance**: ICS advisories and alerts, the 2025 primary mitigations and asset inventory guidance, and free training with Idaho National Laboratory.

**MITRE ATT&CK for ICS.** MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is "a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations". Its [ICS matrix](https://attack.mitre.org/matrices/ics/) has 12 tactics, the attacker's goals: Initial Access, Execution, Persistence, Privilege Escalation, Evasion, Discovery, Lateral Movement, Collection, Command and Control, Inhibit Response Function, Impair Process Control and Impact. Under them sit techniques such as Modify Parameter, Manipulation of View, Program Download, Change Operating Mode and Loss of Safety, each with real procedure examples and mitigations.

Defenders use it to tag alerts (so a report says "Modify Parameter" rather than "weird Modbus thing"), to check which techniques their monitoring covers, and to plan exercises. Technique identifiers do change between versions, so cite names along with IDs.

**Animation: Cases in this course mapped to ATT&CK for ICS tactics**
1. 1 means ATT&CK for ICS lists the case under at least one technique of that tactic among those we checked. Stuxnet touches every column: removable media in, program download, rootkit, modified parameters, manipulated view.
2. Two tactics exist only in the ICS matrix: Inhibit Response Function (stopping safety and protection from working) and Impair Process Control (changing what the process does).
3. Triton's row: in through remote services, program download to the SIS, a change of operating mode, modified controller firmware, unauthorized command messages, and the impact Loss of Safety.
4. Unitronics: Internet Accessible Device in, default credentials, denial of service, then loss of view and availability. Simple exposures still cause real outages. Simplified: absence of a 1 means not listed in our check, not proven absent.

```
# Tag each alert from this course's detectors with ATT&CK for ICS
# technique names (and tactic), so reports speak one language.
ATTACK = {
    "modbus_write_unexpected": ("Modify Parameter", "Impair Process Control"),
    "hmi_sensor_mismatch":     ("Manipulation of View", "Impact"),
    "plc_block_changed":       ("Modify Program", "Persistence"),
    "remote_vpn_unapproved":   ("External Remote Services", "Initial Access"),
    "sis_key_in_program":      ("Change Operating Mode", "Execution, Evasion"),
    "ot_port_on_internet":     ("Internet Accessible Device", "Initial Access"),
}
alerts = ["remote_vpn_unapproved", "modbus_write_unexpected", "hmi_sensor_mismatch"]

for a in alerts:
    technique, tactic = ATTACK[a]
    print(f"{a:26} {technique:26} [{tactic}]")
```
*Runnable Python. Output: the VPN alert maps to External Remote Services [Initial Access], the Modbus write to Modify Parameter [Impair Process Control], the sensor mismatch to Manipulation of View [Impact]. Tactics checked against each technique page.*

**Practise legally.** Industrial equipment is the one place where a careless test can hurt someone: never scan, probe or connect to equipment you do not own or have written permission to test.
- [CISA ICS training](https://www.cisa.gov/resources-tools/programs/ics-training-available-through-cisa) with Idaho National Laboratory: self-paced online courses through the [Virtual Learning Portal](https://ics-training.inl.gov/).
- Public ICS packet captures to analyse offline: the [4SICS ICS lab captures](https://www.netresec.com/?page=PCAP4SICS) from Netresec, and [Wireshark's sample captures](https://wiki.wireshark.org/SampleCaptures), which include Modbus. Run the parser from lesson 6 and the Zeek script from lesson 14 on them.
- [try.zeek.org](https://try.zeek.org/) to run Zeek scripts in the browser.

> **key:** Frameworks tell you what good looks like (62443, NIST), what is mandatory in your sector (NERC CIP for the bulk grid), and how attackers behave (ATT&CK for ICS). Use all three, but remember the cases: most real compromises came through remote access, default passwords and flat networks.

**Quiz:** A utility runs a 200 kV transmission substation in the United States. Which set of rules is mandatory for its cyber security, with audits and penalties?
A. ISA/IEC 62443, because it is international
B. NIST SP 800-82, because it is from the US government
C. MITRE ATT&CK for ICS
D. NERC CIP standards for the bulk electric system

*Answer:* D. NERC CIP standards for the bulk electric system. NERC CIP applies to bulk electric systems (NIST: above 100 kV) and includes audit measures and penalties. IEC 62443 and NIST SP 800-82 are guidance; ATT&CK is a knowledge base, not a rule set.

**Quiz:** An intruder raises the high-level alarm threshold on the HMI so operators are never warned. Which ATT&CK for ICS tactic is this?
A. Collection
B. Discovery
C. Inhibit Response Function
D. Command and Control

*Answer:* C. Inhibit Response Function. MITRE: in Inhibit Response Function 'the adversary is trying to prevent your safety, protection, quality assurance, and operator intervention functions from responding'. Modify Alarm Settings and Alarm Suppression are techniques under it. Changing a setpoint to drive the process (lesson 8's Modify Parameter) sits under Impair Process Control instead.

## Sources

- [NIST SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security (2023)](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [Modbus Organization: MODBUS Application Protocol Specification V1.1b3](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf)
- [Modbus Organization: MODBUS Messaging on TCP/IP Implementation Guide V1.0b](https://www.modbus.org/file/secure/messagingimplementationguide.pdf)
- [Modbus Organization: MODBUS/TCP Security Protocol Specification](https://www.modbus.org/file/secure/modbussecurityprotocol.pdf)
- [DNP Users Group: DNP3 Secure Authentication v5 specification (2011)](https://icscsi.org/library/Documents/ICS_Protocols/DNP3%20Secure%20Authentication%20v5%202011-11-08.pdf)
- [OPC Foundation: OPC UA Part 2, Security Model](https://reference.opcfoundation.org/Core/Part2/v105/docs/4)
- [MITRE ATT&CK for ICS matrix](https://attack.mitre.org/matrices/ics/)
- [Falliere, O Murchu, Chien (Symantec): W32.Stuxnet Dossier v1.4](https://docs.broadcom.com/doc/security-response-w32-stuxnet-dossier-11-en)
- [Ralph Langner: To Kill a Centrifuge (2013, archived)](https://web.archive.org/web/20201223151646/https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf)
- [ICS-CERT: Cyber-Attack Against Ukrainian Critical Infrastructure (IR-ALERT-H-16-056-01)](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01)
- [SANS ICS and E-ISAC: Analysis of the Cyber Attack on the Ukrainian Power Grid](https://nsarchive.gwu.edu/sites/default/files/documents/3891751/SANS-and-Electricity-Information-Sharing-and.pdf)
- [Anton Cherepanov (ESET): Win32/Industroyer, a new threat for industrial control systems](https://www.welivesecurity.com/wp-content/uploads/2017/06/Win32_Industroyer.pdf)
- [CISA: CrashOverride Malware (TA17-163A)](https://www.cisa.gov/news-events/alerts/2017/06/12/crashoverride-malware)
- [Mandiant: Attackers Deploy New ICS Attack Framework TRITON](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton/)
- [CISA AA22-083A: Historical Russian state-sponsored campaigns targeting the energy sector (TRITON)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-083a)
- [MIT Technology Review: Triton is the world's most murderous malware (2019)](https://www.technologyreview.com/2019/03/05/103328/cybersecurity-critical-infrastructure-triton-malware/)
- [Joseph Blount, Colonial Pipeline: Senate HSGAC testimony (2021)](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf)
- [CISA and FBI AA21-131A: DarkSide ransomware and IT/OT separation](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-131a)
- [CISA AA21-042A: Compromise of U.S. water treatment facility (Oldsmar)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-042a)
- [CISA AA23-335A: IRGC-affiliated actors exploit Unitronics PLCs](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-335a)
- [CISA, NSA, FBI AA24-038A: Volt Typhoon pre-positioning in critical infrastructure](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a)
- [CISA: Primary Mitigations to Reduce Cyber Threats to Operational Technology (2025)](https://www.cisa.gov/resources-tools/resources/primary-mitigations-reduce-cyber-threats-operational-technology)
- [Zeek documentation: Modbus analyzer (modbus.log)](https://docs.zeek.org/en/master/scripts/base/protocols/modbus/main.zeek.html)
- [Suricata documentation: Modbus keyword](https://docs.suricata.io/en/latest/rules/modbus-keyword.html)
