# IoT and embedded device security

How connected devices are built and secured: threat models, default passwords and the laws against them, debug locks, secure boot, signed A/B updates, per-device keys, Ripple20, Verkada and medical devices.

Security · Core · 16 lessons · about 195 minutes · https://devdump.katkode.com/courses/iot-embedded-security

Why it matters: CyBOK CPS KA, IoT security roles; draft course kept, medical devices folded in.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md), [Memory safety bugs: overflows, use-after-free and friends](https://devdump.katkode.com/courses/memory-safety-bugs.md)

## What you will learn

- Threat-model a connected device across internet, local, radio, physical, supply-chain and cloud positions
- Explain why shared default passwords and fleet-wide keys fail, and what ETSI EN 303 645, UK PSTI and SB-327 require instead
- Describe how debug ports are locked and why fault injection means no unit may hold fleet-wide secrets
- Trace a secure boot chain from ROM and OTP fingerprint to application, and spot hash-only and unpinned-key mistakes
- Design a signed, A/B update path with trial boots and an anti-rollback floor that cannot brick devices
- Explain Ripple20's length bugs, the fix, and how SBOMs and network filtering help while patches are pending
- Apply segmentation, egress allowlists and scoped cloud support access, using the Jeep and Verkada cases
- Summarise CRA reporting clocks and FDA section 524B duties, and apply anti-replay to medical device commands

## Lesson 1: Inside a connected device: microcontrollers, flash and the boot ROM

Ana buys a doorbell camera. It has a lens, a button, a Wi-Fi radio and no keyboard or screen. Ana sets it up with a phone app, and from then on it streams video to the maker's servers, which forward it to the app. Inside is a small computer that nobody will ever log in to on purpose.

An **embedded system** is a computer built into a larger product to do one job: a camera, a thermostat, a router, an insulin pump, a car's radio. **IoT** (Internet of Things) is the name for embedded devices that are connected to a network, usually the internet, and usually to a cloud service run by the maker. **Firmware** is the software built into such a device, stored in its non-volatile memory and changed only by a deliberate update.

Two kinds of hardware cover most devices:

- A **microcontroller** (MCU, microcontroller unit) is one chip holding a CPU, a small RAM, flash storage and peripherals (radios, timers, serial ports). It runs a single program, sometimes on a small **RTOS** (real-time operating system) such as FreeRTOS or Zephyr, usually with no separate user accounts or processes. Raspberry Pi's [RP2350](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf), for example, has 520 kB of on-chip SRAM and 8 kB of one-time-programmable storage, and runs code from an external flash chip of up to 16 MB.
- A **SoC** (system on chip) running **embedded Linux**: a bigger chip with a memory management unit, megabytes to gigabytes of RAM, and a full Linux kernel with a root filesystem. Routers, IP cameras and video recorders are often built this way.

The security ideas in this course apply to both; where they differ, lessons say so.

Three kinds of memory decide what can and cannot be changed later:

- **Boot ROM** (read-only memory, sometimes *mask ROM* because its contents are fixed by the masks used to make the chip): the first code the CPU runs. It cannot be changed after manufacture. CERT/CC (the CERT Coordination Center at Carnegie Mellon University, which coordinates vulnerability disclosure) says of Apple's boot ROM bug in [VU#941987](https://www.kb.cert.org/vuls/id/941987): "Because SecureROM is read-only, it cannot be patched with a firmware update."
- **OTP** (one-time programmable) memory, called **eFuses** (electronic fuses) on Espressif chips: bits that can be set once and never cleared. The RP2350 datasheet explains it uses this property for counters that can be incremented but not decremented. Keys, key fingerprints and lock flags live here.
- **Flash**: rewritable storage, often a separate chip on the board, holding the bootloader, the application and its data. Anything in flash can be updated, and anything in an external flash chip can be read by someone holding the board unless it is encrypted.

**Animation: A connected camera: the chip, its memories and its ecosystem**
1. Inside the chip: the CPU first runs code from the boot ROM, which nobody can change after manufacture. OTP bits hold settings and key fingerprints that can be set once.
2. The boot ROM loads the next stage from flash. Flash is rewritable, which is what makes updates possible and what an attacker with the board in hand would like to change.
3. Debug pins let the factory test and program the chip. Left open, they give the same power to anyone holding the device (lesson 5).
4. The device is one part of a system: a phone app, the maker's cloud and an update server. A flaw in any of them can reach every device at once (lessons 9 and 13).

How a flash chip is divided is written down in a **partition table**. Below is a real one: the built-in "Factory app, two OTA definitions" table from Espressif's ESP-IDF (the official development framework for Espressif's ESP32 chips), as its [documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/partition-tables.html) prints it. OTA means over the air: an update that arrives over the network.

```
# ESP-IDF Partition Table
# Name, Type, SubType, Offset, Size, Flags
nvs, data, nvs, 0x9000, 0x4000,
otadata, data, ota, 0xd000, 0x2000,
phy_init, data, phy, 0xf000, 0x1000,
factory, app, factory, 0x10000, 1M,
ota_0, app, ota_0, 0x110000, 1M,
ota_1, app, ota_1, 0x210000, 1M,
```
*nvs holds settings such as Wi-Fi credentials; otadata records which app slot to boot; factory, ota_0 and ota_1 are three places an application can live. Lesson 10 uses the two OTA slots.*

Embedded devices differ from laptops in ways that shape every defence in this course:

- **Identical units by the thousand.** A secret or a bug in one unit is in all of them, so one discovery scales to the whole product line.
- **Unattended and headless.** No one watches a log or answers a prompt, so the device must refuse bad input and bad code on its own.
- **Long service lives and awkward updates.** That is why the UK and EU rules (lessons 4 and 14) require makers to state how long security updates will last.
- **Physically reachable.** An attacker can buy one, open it and probe the board, so the design must assume that one unit will be taken apart.

> **key:** Every protection in a device rests on something that cannot change: code in boot ROM and bits in OTP. Everything in flash can be updated, by the maker or by an attacker who gets write access. Good design decides early which checks and secrets go where.

**Quiz:** A researcher finds a bug in a camera. Which location of the buggy code means the maker can never fix it in units already sold?
A. The application in flash
B. The second-stage bootloader in flash
C. The boot ROM
D. The phone app

*Answer:* C. The boot ROM. Boot ROM is fixed when the chip is made, so its bugs stay for the life of the device (CERT/CC's note on Apple's SecureROM says exactly this). Code in flash and the phone app can be replaced by an update; a second-stage bootloader in flash is harder to update safely but still possible.

**Quiz:** Why are lock flags such as 'debugging disabled' stored in OTP bits rather than in flash?
A. An OTP bit, once set, cannot be cleared by software that later gains control
B. OTP is faster to read at boot
C. Flash cannot store single bits
D. OTP is encrypted automatically

*Answer:* A. An OTP bit, once set, cannot be cleared by software that later gains control. The point of a lock is that nobody can undo it later, including malicious code. OTP bits only change one way. A flag in flash could be rewritten by anyone who can write flash. Speed and encryption are not the reason.

## Lesson 2: Threat modelling a device: who can reach it, and how

Before choosing defences, write down what you protect and who can reach it. That is a **threat model**: a list of assets, the attackers who want them, and the paths (attack surface) by which each attacker can reach them. The US FDA's premarket cybersecurity guidance for medical devices, for example, asks makers to submit one (section V.A.1, "Threat modeling").

Tiny example, Ana's doorbell camera. Assets: live and stored video; Ana's Wi-Fi password, which the camera stores; Ana's account at the maker; the camera's ability to send traffic, which a botnet would like to borrow; and, at the maker, the firmware signing key that every camera trusts.

Then list **attacker positions**, the places from which someone can interact with the device. For embedded devices there are more than for a web app:

1. **Internet**: anyone who can send packets to a port the device exposes, or to the maker's cloud.
2. **Local network**: a compromised laptop or another device on the same Wi-Fi.
3. **Radio range**: someone within Bluetooth or Wi-Fi range during setup or use.
4. **Physical**: someone who holds a unit, opens it and connects to its debug pins or flash chip. They may own the unit, have bought one to study, or have taken one from a wall.
5. **Supply chain**: the factory, the code a vendor bought (lesson 11), and the build and signing systems.
6. **The maker's cloud and staff**: support tools that can reach every customer (lesson 13).

**Animation: Six attacker positions around one camera**
1. Start with the device and the assets it holds: video, the Wi-Fi password, the owner's account and the device's own network access.
2. Remote positions first: the internet and the local network can reach whatever ports the camera leaves open. Mirai needed nothing more (lesson 3).
3. Proximity: during setup the camera often listens over Bluetooth Low Energy or a temporary Wi-Fi network. Anyone in range is a possible attacker.
4. Physical: anyone can buy one unit. If that unit gives up a secret shared by the whole fleet, the attack scales to every camera (lessons 5, 7 and 8).
5. Upstream: what the factory and suppliers put in, and what the maker's cloud can command. These reach every unit at once, so they carry the most weight.

For each position ask the STRIDE questions (named for its six threat types: Spoofing identity, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege), and rate each threat by how many units one success affects. That last question is specific to devices: a bug that needs a screwdriver and one hour per unit is a different risk from one that works over the internet against the whole fleet, and different again from a secret extracted once by a screwdriver that then opens every unit remotely.

A threat model is most useful written as data that lives next to the code, so it is reviewed when the design changes:

```
# threat-model.yaml (excerpt) for the doorbell camera
- id: T1
  position: internet
  threat: log in with a guessed or default password
  scale: every unit with the port open
  controls: [unique password at setup, no telnet, login rate limit]   # lesson 3
- id: T2
  position: physical
  threat: read the Wi-Fi password from the external flash chip
  scale: one unit (the owner's network)
  controls: [flash encryption with a per-device key]                  # lesson 8
- id: T3
  position: physical
  threat: extract a key shared by all units from one unit
  scale: whole fleet
  controls: [no shared secrets; per-device keys]                      # lesson 8
- id: T4
  position: supply chain
  threat: malicious firmware pushed through the update path
  scale: whole fleet
  controls: [signed images, key in a hardware security module (HSM), anti-rollback]  # lessons 6, 9
```
*A threat model as reviewable data. The scale column is the device-specific question: how many units does one success affect?*

> **warn:** A common mistake is to skip the physical position because "attackers would need the device". Attackers can buy the device. The right question is what one opened unit gives them: its owner's data (acceptable for many products) or a key to all units (never acceptable).

**Predict:** Threat T3 needs a lab and hours of work on one unit. Threat T1 needs only a script. Which deserves more engineering effort?

*Answer:* Both, and T3 may be worse. T1 scales to every exposed unit cheaply. T3 is expensive once, but if the extracted secret is shared, the result also scales to every unit, remotely. The fix for T3 is design, not effort: make sure no secret on a device is worth more than that device (lesson 8).

**Quiz:** Which attacker position can reach a firmware signing key that all cameras trust?
A. Someone in Bluetooth range of one camera
B. Someone on the owner's Wi-Fi
C. Someone holding one camera, if the design is correct
D. An intruder in the maker's build and signing systems

*Answer:* D. An intruder in the maker's build and signing systems. In a correct design the signing key never leaves the maker (ideally it sits in a hardware security module); cameras hold only a fingerprint of the public key. So the supply-chain position, the maker's own build and signing systems, is the one that can reach it. Radio, LAN and physical attackers can reach only what is on a unit.

## Lesson 3: Default passwords: Mirai from the maker's side

You met Mirai in the prerequisites: in 2016 it scanned the internet for devices answering on Telnet ports 23 and 2323 and logged in with factory defaults. The [USENIX Security 2017 study](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/antonakakis) by Manos Antonakakis and colleagues found a list of 62 credentials, of which each bot tried 10 at random, and measured a peak of about 600,000 infected devices. This lesson looks at it from the side that could have prevented it: the manufacturer.

The authors call randomized default passwords "a first step" and say IoT security must evolve "away from default-open ports to default-closed".

A **universal default password** is the same on every unit of a model, set at the factory and printed in the manual. One guess opens every unit whose owner did not change it. ETSI EN 303 645 (the European consumer IoT baseline from ETSI, the European Telecommunications Standards Institute; lesson 4) says in provision 5.1-1 that in any state other than factory default, passwords "shall be unique per device or defined by the user".

Being unique is not enough. Provision 5.1-2 requires a generation method that resists automated attacks, and the standard gives counter-examples: incremental counters ("password1", "password2"), and passwords derived from public information "such as MAC address or Wi-Fi SSID". A MAC address (media access control address, the hardware address in every network frame) is broadcast to anyone in radio range, and so is the Wi-Fi SSID (service set identifier, the network name).

```
import hashlib, hmac, math, secrets

ALPHABET = "23456789abcdefghjkmnpqrstuvwxyz"   # 31 symbols, no 0/o/1/l/i
mac = "a4:cf:12:3b:9e:07"                     # sent in clear on every Wi-Fi frame

# 1. universal default: one guess opens every unit of the model
universal = "admin"
# 2. "unique" but derived from public data: last 3 MAC bytes
from_mac = mac.replace(":", "")[-6:]
# 3. unique and random, printed on the label at the factory
label_pw = "".join(secrets.choice(ALPHABET) for _ in range(12))

print("derived from MAC:", from_mac, "(anyone nearby can compute it)")
print("random label pw :", len(label_pw), "chars, about",
      round(12 * math.log2(len(ALPHABET))), "bits of guessing work")

# The device stores only a salted slow hash, never the password itself
salt = secrets.token_bytes(16)
stored = hashlib.scrypt(label_pw.encode(), salt=salt, n=2**14, r=8, p=1)
def check(pw):
    cand = hashlib.scrypt(pw.encode(), salt=salt, n=2**14, r=8, p=1)
    return hmac.compare_digest(cand, stored)
print("check(label_pw):", check(label_pw), " check('admin'):", check("admin"))
```
*Three provisioning schemes. Output: derived from MAC: 3b9e07 (anyone nearby can compute it) / random label pw : 12 chars, about 59 bits of guessing work / check(label_pw): True  check('admin'): False*

What the script shows:

- The MAC-derived password is unique per unit and still worthless: the input is public, so an attacker computes it instead of guessing it.
- A random 12-character password from a 31-symbol alphabet has $31^{12}$ possibilities, about $2^{59}$. Printed on a label inside the box, it is unique, unpredictable and usable.
- The device stores only a salted, deliberately slow hash (scrypt) and compares in constant time, so reading the flash chip does not reveal the password directly.

The other route ETSI allows is to have no factory password at all: the user must choose one during setup, before any remote access works. California's law (lesson 4) accepts the same two options.

**Rate limiting.** Provision 5.1-5 asks for a mechanism that makes brute-force guessing over the network "impracticable", for example limiting attempts per time interval with increasing delays. The script below models a login that allows 5 quick attempts, then doubles a lockout delay after each further failure, capped at one hour. It counts how many guesses an attacker gets.

```
# Online guessing against a device that allows 5 free tries, then doubles
# a lockout delay (1 s, 2 s, 4 s ... capped at 1 hour) after each failure.
def guesses_in(seconds, free=5, cap=3600):
    t, n, delay = 0.0, 0, 1.0
    while True:
        cost = 0.1 if n < free else delay      # 100 ms per normal attempt
        if t + cost > seconds:
            return n
        t += cost; n += 1
        if n > free:
            delay = min(delay * 2, cap)
day, year = 86400, 365 * 86400
print("no limit, 1 day :", int(day / 0.1))
print("backoff, 1 day  :", guesses_in(day))
print("backoff, 1 year :", guesses_in(year))
```
*Output: no limit, 1 day : 864000 / backoff, 1 day  : 39 / backoff, 1 year : 8775*

**Animation: Online guesses an attacker gets (modelled, 100 ms per attempt)**
1. Without a limit, one attacker gets 864,000 guesses a day against one device at 100 ms per try.
2. With doubling delays capped at an hour, the same attacker gets 39 guesses in a day. The bar is too small to see at this scale: that is the point.
3. Even a full year yields only 8,775 guesses, against a 59-bit label password. Simplified: a real attacker spreads guesses over many devices, so unique passwords still matter most.

> **warn:** Lockouts can become a denial-of-service tool: an attacker can lock the real owner out by failing on purpose. ETSI notes this tension. Prefer increasing delays per source over hard account lockouts, and never lock out local recovery (a reset button that requires physical presence).

**Defender view.**
- *Prevent*: unique random credentials or user-chosen ones at setup, Telnet and other unused services off by default (ETSI 5.6-1), rate limiting.
- *Detect*: device or firewall logs showing many failed logins, inbound connections to 23 or 2323, and devices that start scanning outward. The US CISA (Cybersecurity and Infrastructure Security Agency) [Mirai alert](https://www.cisa.gov/news-events/alerts/2016/10/14/heightened-ddos-threat-posed-mirai-and-other-botnets) also lists outbound traffic to port 48101 as a sign of infection.
- *Respond*: CISA's advice for an infected device was to disconnect, reboot (Mirai lived only in memory, so a reboot cleared it), change the password, and only then reconnect, or it could be reinfected quickly.

**Quiz:** A maker sets each camera's password to the last six hex digits of its serial number, which is printed on the box and also sent in the camera's network discovery replies. Does this meet ETSI provision 5.1?
A. Yes, because the password is unique per device
B. No: it is derived from information an attacker can obtain, so it can be computed
C. Yes, if the user is told to change it
D. No, because passwords must be at least 16 characters

*Answer:* B. No: it is derived from information an attacker can obtain, so it can be computed. Uniqueness is necessary but not sufficient. ETSI 5.1-2 requires generation that resists automated attacks and names passwords derived from public information as a counter-example. A serial number sent in discovery replies is public. ETSI sets no fixed minimum length; 'tell the user' does not fix a guessable default.

**Quiz:** Mirai bots did not survive a reboot. Why was rebooting alone still a poor fix?
A. The default password was unchanged, so scanning bots could log in and reinfect it soon after
B. Rebooting erased the device's firmware
C. Mirai rewrote the boot ROM
D. Rebooting re-enabled UPnP

*Answer:* A. The default password was unchanged, so scanning bots could log in and reinfect it soon after. CISA warned that reconnecting before changing the password could lead to quick reinfection. The vulnerability was the default credential, not the malware's persistence. Mirai lived in memory and did not touch firmware or ROM.

## Lesson 4: The rules catch up: SB-327, ETSI EN 303 645, UK PSTI and labels

For years nothing obliged a manufacturer to avoid default passwords. That changed between 2020 and 2024, and several rules now say much the same things. This lesson covers the consumer device rules; lesson 14 covers the EU Cyber Resilience Act and lesson 15 medical devices. Until the CRA applies, wireless devices sold in the EU already face cybersecurity rules under the [Radio Equipment Directive](https://single-market-economy.ec.europa.eu/sectors/electrical-and-electronic-engineering-industries-eei/radio-equipment-directive-red_en) (Delegated Regulation 2022/30, applied from August 2025); the CRA replaces them on 11 December 2027.

Tiny example: a company wants to sell the doorbell camera in California, the UK and the EU. Three rule sets apply, and one design, unique passwords, a published way to report bugs and a stated update period, satisfies the core of all three.

**California SB-327** (a Senate Bill that became Civil Code sections 1798.91.04 to 1798.91.06), operative 1 January 2020. [Section 1798.91.04](https://california.public.law/codes/civil_code_section_1798.91.04) requires a "reasonable security feature" for connected devices, and says that a device with a means of authentication from outside a local network meets it if either "the preprogrammed password is unique to each device manufactured" or the device "requires a user to generate a new means of authentication before access is granted to the device for the first time." [Section 1798.91.06](https://california.public.law/codes/civil_code_section_1798.91.06) states there is no private right of action: the Attorney General, city attorneys, county counsel and district attorneys enforce it. It also does not apply to devices whose functionality is already subject to security requirements under federal law, regulations or agency guidance.

**ETSI EN 303 645**, *Cyber Security for Consumer Internet of Things: Baseline Requirements* (EN means European Norm; current version [V3.1.3, 2024-09](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/03.01.03_60/en_303645v030103p.pdf)). Its 13 provision groups read like a design checklist:

1. No universal default passwords
2. Implement a means to manage reports of vulnerabilities
3. Keep software updated
4. Securely store sensitive security parameters
5. Communicate securely
6. Minimize exposed attack surfaces
7. Ensure software integrity
8. Ensure that personal data is secure
9. Make systems resilient to outages
10. Examine system telemetry data
11. Make it easy for users to delete user data
12. Make installation and maintenance of devices easy
13. Validate input data

**UK PSTI** (the Product Security and Telecommunications Infrastructure Act 2022 and its 2023 Regulations) came into effect on **29 April 2024**. [GOV.UK's guidance](https://www.gov.uk/government/publications/the-uk-product-security-and-telecommunications-infrastructure-product-security-regime) lists three requirements:

1. **Passwords** must be unique per product or defined by the user. Unique ones must not be based on incremental counters, publicly available information, or unique product identifiers such as a serial number (unless derived with an encryption method or keyed hash accepted as good industry practice), and must not be "otherwise easily guessable".
2. **How to report security issues**: the manufacturer must publish a contact and say when a reporter can expect an acknowledgement and status updates.
3. **Minimum security update period**: published, with an end date, understandable without technical knowledge.

The Office for Product Safety and Standards (OPSS) enforces it. These three map directly onto ETSI provisions 5.1, 5.2 and 5.3.

**Animation: When the consumer and device rules arrived**
1. January 2020: California SB-327 becomes operative, the first US state law against shared default passwords. Axis: years from the start of 2020.
2. 29 March 2023: the FDA's section 524B authority for 'cyber devices' takes effect (lesson 15).
3. 29 April 2024: UK PSTI applies: unique passwords, a reporting contact and a stated update period.
4. EU Cyber Resilience Act: in force 10 December 2024, vulnerability reporting from 11 September 2026, fully applicable 11 December 2027 (lesson 14).

**Labels.** The US is building a voluntary label, the **U.S. Cyber Trust Mark**, run by the FCC (Federal Communications Commission) and likened to the Energy Star label: a mark plus a QR code leading to security information such as the maker's support period. As [Nextgov reported in October 2026](https://www.nextgov.com/cybersecurity/2026/10/fcc-commissioner-hopes-cyber-trust-mark-products-reach-shoppers-within-year/416878/), the FCC chose the ioXt Alliance (an industry group that certifies IoT device security) as lead administrator in April 2026 after UL Solutions, a testing and certification company, withdrew following an FCC national security review, and labelled products had not yet reached shelves. Treat its details as still settling.

```
# A release gate a maker might run before shipping to the UK (toy)
product = {
    "password_scheme": "random-per-unit",     # or "user-set-at-setup"
    "report_contact": "https://cam.example/security",
    "ack_promise_days": 5,
    "support_end": "2031-12-31",
}
checks = {
    "PSTI 1 passwords": product["password_scheme"] in
        {"random-per-unit", "user-set-at-setup"},
    "PSTI 2 reporting": bool(product["report_contact"])
        and product["ack_promise_days"] is not None,
    "PSTI 3 update period": bool(product["support_end"]),
}
for name, ok in checks.items():
    print(f"{name:22} {'PASS' if ok else 'FAIL'}")
```
*Output: three PASS lines. A real gate would also check the published support date is visible at the point of sale.*

**Quiz:** A maker sells a smart plug in California whose app-based setup forces the owner to choose a password before the plug accepts any remote command. There is no factory password. Under SB-327's safe harbour, is that enough on passwords?
A. No, the password must also be printed on the box
B. No, SB-327 requires two-factor authentication
C. Yes: requiring the user to set a new means of authentication before first access is one of the two listed options
D. Only if the plug has no local network interface

*Answer:* C. Yes: requiring the user to set a new means of authentication before first access is one of the two listed options. Section 1798.91.04(b) lists two ways to meet the reasonable-security test for remote authentication: a unique preprogrammed password, or a feature requiring the user to generate a new means of authentication before first access. The plug uses the second. Neither MFA nor printed passwords are required by the statute.

**Quiz:** Which of these is NOT one of the three UK PSTI requirements?
A. Unique or user-defined passwords
B. Mandatory third-party penetration testing
C. Published information on how to report security issues
D. A published minimum period of security updates

*Answer:* B. Mandatory third-party penetration testing. GOV.UK's guidance lists passwords, how to report security issues, and the minimum security update period. PSTI does not require third-party testing; it requires a statement of compliance to accompany the product.

## Lesson 5: Debug ports: UART, JTAG and SWD, and how makers lock them

Open almost any device and you find small unlabelled pads or pin headers. Many are **debug interfaces**: the doors the factory uses to program the chip, test the board and diagnose faults. They are useful for exactly the reason they are dangerous: they give whoever is connected deep control of the chip.

Tiny example: during development, the doorbell camera prints its boot log on a serial port and offers a shell prompt there. If that prompt ships in the product, anyone who opens the case and attaches a cheap USB-to-serial adapter gets a shell, usually as root.

The three you will meet most:

- **UART** (universal asynchronous receiver-transmitter): a simple two-wire serial port (transmit and receive) that carries text, such as a boot log or a console. "Asynchronous" because no shared clock wire is used.
- **JTAG**: named after the Joint Test Action Group, a group of European and North American companies that formed in 1985 to solve the problem of testing crowded circuit boards, as a [Texas Instruments paper](https://www.ti.com/lit/an/scta028/scta028.pdf) recounts. Their work became the standard IEEE 1149.1, *Test Access Port and Boundary-Scan Architecture*. Chips reuse the same port for debugging: halting the CPU, reading and writing memory and registers, and programming flash.
- **SWD** (Serial Wire Debug): Arm's two-pin alternative, a clock (SWCLK) and one bidirectional data pin (SWDIO), which, as [SEGGER's reference](https://kb.segger.com/SWD) puts it, provides "all the normal JTAG debug and test functionality".

Why makers leave them: the factory needs them to program and test each unit, and repair centres need them for returned devices. Why it matters: a working debug port gives the holder the same power as the factory, and if the chip's protections allow it, can read out firmware and any secrets stored with it.

ETSI EN 303 645 addresses this directly:

- Provision 5.6-4A: "Debug interfaces shall be disabled or protected via a best practice authentication or access control mechanism." Its example: a UART "is disabled through the bootloader software", with "no logon prompt and no interactive menu".
- Provision 5.6-4B: debug ports should be physically protected, for example by a case that cannot be opened without tools or breaking it.
- Provision 5.6-3: hardware should not unnecessarily expose physical interfaces, for example a micro-USB port meant only for power should not also allow debug commands.

How chips lock debug, from two vendors' documentation:

- **Espressif ESP32**: the [ESP-IDF security guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/security.html) says the JTAG interface "stays disabled if any of the security features are enabled" (secure boot or flash encryption), and can also be disabled by an eFuse on its own. The ROM's UART download mode, used to flash the chip over serial, stays disabled in release configurations or can be disabled at runtime.
- **Raspberry Pi RP2350**: the [datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) offers OTP flags DEBUG_DISABLE and SECURE_DEBUG_DISABLE, or a 128-bit **debug key** installed in OTP that keeps debug locked until the key is presented: an authenticated way back in for repair, instead of all or nothing.

The OTP bits are one-way, so no software can clear them. On the RP2350, though, Secure software can re-enable debug through the DEBUGEN register unless DEBUGEN_LOCK is set, so set that lock as well.

**Animation: One chip through its life: open, locked, and service mode**
1. On the line the port is open: the factory station programs flash and runs board tests over JTAG or SWD.
2. Danger: if the unit ships like this, anyone who opens the case can do what the factory did, including reading the firmware out.
3. The last factory step burns an OTP lock. The debug logic refuses connections, and no later software can clear the bit.
4. Authenticated debug: on chips that support it, a repair centre presents a per-device key and gets access; everyone else still sees a locked port.

The UART console is software, so it is locked in the bootloader or application. Below, a toy bootloader decides what the serial port offers. Engineering builds get a shell; production builds get a read-only boot log unless the debug fuse is unburned or a signed, per-device unlock token is presented.

```
#include <stdbool.h>
#include <stdio.h>

/* Toy device: what the bootloader does with the UART console. */
static bool fuse_debug_disabled = true;    /* burned at end of line */
static bool unlock_token_valid(void) { return false; } /* signed, per device */

static void start_root_shell(void) { puts("uart: root shell"); }
static void log_only(void)         { puts("uart: boot log, no input"); }

static void uart_console(void) {
#ifdef DEV_BUILD
    start_root_shell();                     /* engineering builds only */
#else
    if (!fuse_debug_disabled || unlock_token_valid())
        start_root_shell();                 /* authenticated service mode */
    else
        log_only();                         /* production default */
#endif
}

int main(void) { uart_console(); return 0; }
```
*Production build output: uart: boot log, no input. Built with -DDEV_BUILD it prints uart: root shell, which is why release builds must never be compiled with that flag.*

> **warn:** Do not rely on hiding the pads (no labels, pins removed, epoxy). Those slow a curious owner and stop nobody determined. Treat physical obscurity as a delay, and make the chip itself refuse: burned debug fuses, disabled ROM download modes, no console login.

**Defender view.** Before release, check on a production unit (your own) that the console gives no prompt, that the debug port refuses a connection, and that the ROM's serial download mode is off; record the fuse state in the factory log for every unit. Locked debug is necessary but not sufficient: lesson 7 shows how physical attackers try to get around it, and why no unit should hold secrets that matter beyond itself. Reading firmware images you are authorised to analyse is covered in *Binary reverse engineering in depth* (lessons "Firmware images" and "Inside extracted firmware").

**Quiz:** A camera's release firmware prints its boot log on UART and stops at a login prompt protected by a password that is the same on every unit. Does it meet ETSI 5.6-4A?
A. Yes, because the interface is protected by a password
B. Yes, because UART is not a debug interface
C. No, because boot logs must never be printed
D. No: a universal password is not a best-practice access control, and ETSI's example is no prompt at all

*Answer:* D. No: a universal password is not a best-practice access control, and ETSI's example is no prompt at all. 5.6-4A requires debug interfaces to be disabled or protected by best-practice authentication. A password shared by every unit fails that and also breaks provision 5.1. A read-only boot log is not forbidden by itself; the interactive login is the problem.

**Quiz:** Why does an RP2350 debug key (rather than a plain DEBUG_DISABLE fuse) suit a medical device maker that repairs returned units?
A. It keeps debug locked for everyone except a holder of the key, so authorised repair is still possible
B. It makes the debug port faster
C. It lets the owner reset the fuse
D. It encrypts the firmware

*Answer:* A. It keeps debug locked for everyone except a holder of the key, so authorised repair is still possible. A plain disable flag is permanent for everyone, including the maker. A debug key installed in OTP keeps debug locked until the key is presented, giving an authenticated service path. It does not change speed, fuses cannot be reset, and encryption is a separate feature.

## Lesson 6: Secure boot: a chain of trust that starts in ROM

A **digital signature** is a value computed over data with a private key that only its owner holds; anyone with the matching public key can check it, and any change to the data makes the check fail. **Secure boot** means a device runs only code its maker signed. Each stage checks the signature of the next before running it, so trust passes link by link from code nobody can change. That sequence is the **chain of trust**, and its first link is the **root of trust**: the boot ROM plus a key fingerprint in OTP.

Tiny example: an attacker on the camera's network finds a way to write flash. Without secure boot, they write their own firmware and it runs on every boot, invisibly and permanently. With secure boot, the modified image fails its check and the camera refuses to run it.

What a real chip does. Espressif's [Secure Boot v2 documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html) for the ESP32:

1. The ROM checks a secure boot bit in eFuse. If set, it verifies the second-stage bootloader's RSA-PSS signature (RSA is a widely used public-key algorithm; RSA-PSS is an RSA signature scheme with a probabilistic padding, PSS meaning probabilistic signature scheme), "If this fails, the boot process will be aborted."
2. The bootloader then verifies the application image the same way.
3. The public key travels inside each image's signature block; only "a digest of the RSA-3072 public key is stored in the eFuse". The ROM compares the image's key against that digest first.

The RP2350 does the same with ECDSA (Elliptic Curve Digital Signature Algorithm) on the secp256k1 curve, a standard elliptic curve: hash the image with SHA-256, verify the signature with the public key carried in the image, and check that key's SHA-256 fingerprint against OTP.

**Animation: The chain of trust, link by link**
1. The root of trust: ROM code that cannot change and a key fingerprint in OTP that cannot change. Everything else is judged against these two.
2. The ROM verifies the bootloader's signature and that the signing key matches the fingerprint. Only then does it jump to it.
3. The bootloader repeats the check for the application. A failure at any link stops the boot, so trust is never extended to unverified code.
4. The private key never touches a device. It lives at the maker, ideally in a hardware security module (HSM). Its leak would break every link at once.

The script below builds a toy version so you can see each check fire. Our firmware image is the code bytes, then the 32-byte public key, then a 64-byte signature. We use Ed25519 signatures (a modern elliptic-curve signature scheme with 32-byte keys and 64-byte signatures) for brevity; the ESP32 uses RSA-PSS and the RP2350 ECDSA, but the logic is the same. It runs three images: a good one, the good one with one bit flipped, and one properly signed by a different key.

```
import hashlib
from cryptography.hazmat.primitives.asymmetric.ed25519 import (
    Ed25519PrivateKey, Ed25519PublicKey)
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat
from cryptography.exceptions import InvalidSignature

def raw(pub): return pub.public_bytes(Encoding.Raw, PublicFormat.Raw)

vendor = Ed25519PrivateKey.from_private_bytes(bytes(range(32)))  # toy key
OTP_FINGERPRINT = hashlib.sha256(raw(vendor.public_key())).digest()

def sign(fw, key):        # build server: image = code + public key + signature
    return fw + raw(key.public_key()) + key.sign(fw)

def rom_boot(image):      # boot ROM: fixed code, trusts only the fingerprint
    fw, pub, sig = image[:-96], image[-96:-64], image[-64:]
    if hashlib.sha256(pub).digest() != OTP_FINGERPRINT:
        return "REFUSE: key not ours"
    try:
        Ed25519PublicKey.from_public_bytes(pub).verify(sig, fw)
    except InvalidSignature:
        return "REFUSE: bad signature"
    return "BOOT " + fw.decode()

good = sign(b"camera-fw v1.4", vendor)
print(rom_boot(good))
bad = bytearray(good); bad[0] ^= 0x01           # flip one bit of the code
print(rom_boot(bytes(bad)))
attacker = Ed25519PrivateKey.from_private_bytes(bytes(32))
print(rom_boot(sign(b"evil-fw v9.9", attacker)))  # signed, but by the wrong key
print("OTP fingerprint", OTP_FINGERPRINT.hex()[:16], "...")
```
*Output: BOOT camera-fw v1.4 / REFUSE: bad signature / REFUSE: key not ours / OTP fingerprint 56475aa75463474c ...*

**Animation: Tracing rom_boot on the three images**
1. Good image: split into code, key and signature.
2. The key's hash matches the OTP fingerprint, so the ROM accepts this key as the maker's.
3. The signature verifies over the code, so the image boots.
4. Tampered image: one bit of the code flipped. The key still matches, but the signature no longer covers these bytes.
5. Attacker's image: a valid signature, made with the attacker's own key. The fingerprint check stops it before signature checking matters.

> **warn:** Two classic mistakes. First, checking a hash without a signature: a hash (or CRC) catches corruption but anyone can recompute it for their own image. Second, trusting the public key inside the image without comparing it to the fingerprint in OTP: then any key the attacker generates is "valid". The fingerprint check is what binds the image to the maker.

**When the root itself is flawed.** In 2019 a researcher known as axi0mX published checkm8, an exploit for a use-after-free bug in the boot ROM ("SecureROM") of Apple chips A5 to A11. CERT/CC's [VU#941987](https://www.kb.cert.org/vuls/id/941987) explains why it mattered: the ROM "cannot be patched with a firmware update", so the only fix that guarantees immunity is new hardware. It also records the limits: it needs physical access with the device in DFU (Device Firmware Update) mode, it does not persist across reboot, and data protected by the Secure Enclave stays protected without the passcode. Lesson: keep the ROM small and simple, because its bugs are forever, and design so that a ROM bypass on one unit does not unlock others.

**Key choices last as long as the silicon.** The algorithm and key fingerprint in OTP stay for the device's life. NIST IR 8547 ([final, October 2026](https://csrc.nist.gov/pubs/ir/8547/final)) deprecates RSA and elliptic-curve signatures after 2030 and disallows them after 2035, because a large quantum computer could forge them. For a device designed now, plan for post-quantum signatures: NIST standardised the stateful hash-based schemes LMS and XMSS in [SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final) (2020) and the lattice-based ML-DSA in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (2024), and some chips let you register several key slots so a key can later be revoked (the RP2350 has KEY_INVALID bits for this).

**Quiz:** A bootloader computes SHA-256 of the application and compares it with a hash stored next to the application in flash. What does this protect against?
A. An attacker who can write flash replacing the application
B. Accidental corruption of the application, but not deliberate replacement
C. Both corruption and replacement
D. Neither

*Answer:* B. Accidental corruption of the application, but not deliberate replacement. Whoever can write the new application can also write its new hash, so a bare hash only detects accidents. A signature checked against a key fingerprint the attacker cannot change (in OTP) is what stops deliberate replacement.

**Quiz:** Why does the ROM compare the hash of the image's public key with OTP, instead of storing the whole public key in OTP?
A. Hashes are more secure than keys
B. The ROM cannot read OTP
C. OTP space is small: a 32-byte fingerprint pins a much larger key (an RSA-3072 key is hundreds of bytes)
D. So that anyone can change the key later

*Answer:* C. OTP space is small: a 32-byte fingerprint pins a much larger key (an RSA-3072 key is hundreds of bytes). OTP is tiny (8 kB on the RP2350) and costly per bit. A SHA-256 fingerprint fixes exactly one key, as securely as storing it, in 32 bytes. ESP32 stores the digest of its RSA-3072 key the same way. It does not make the key changeable; that is the point of OTP.

## Lesson 7: Hands on the chip: fault injection, and code that resists it

Locked debug and secure boot assume the chip executes its instructions correctly. A physical attacker can try to make it misbehave on purpose: **fault injection** disturbs a chip for a moment so that an instruction is skipped or a value is read wrongly. A **glitch** is the brief disturbance itself: a dip in the supply voltage, a distorted clock, an electromagnetic pulse, or a focused laser pulse.

Tiny example: boot code computes "signature valid?" and then branches on the answer. If one disturbance makes the CPU skip the branch at the right moment, a bad image boots. This lesson explains the mechanism at the design level and shows how code and hardware are hardened; it does not teach how to glitch any product.

**A real, public test.** In 2024 Raspberry Pi offered a prize to anyone who could read a secret from the OTP of a locked RP2350. Several attacks succeeded, and Raspberry Pi recorded each one as an **erratum** (a documented flaw in a chip, with its workaround if there is one) in appendix D of the [RP2350 datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf).

The RP2350 also has **glitch detectors**: circuits that notice a disturbed clock or core supply voltage and reset the chip rather than let software run on in an undefined state. They are off by default and are armed by an OTP flag.

Four findings, each credited in the datasheet errata:

- **E16** (Aedan Cullen): disturbing the OTP memory's supply voltage while security settings were read at reset could make a guarded read pass with the wrong data, enabling debug and undoing the secure boot and debug-disable flags.
- **E20** (Marius Muench): a precisely timed glitch during a legitimate call to the boot ROM's reboot function could send it down a path that later runs attacker-chosen code as Secure.
- **E21** (Thomas Roth): two precisely timed glitches on entry to BOOTSEL mode (the USB and serial bootloader) could leave a page of OTP unlocked.
- **E24** (Kévin Courdesses): swapping the flash contents at the right moment, combined with a glitch, made the boot ROM check the signature of different data from the code it then ran. Its workaround reads "None"; only a new chip revision (A4) fixed it.

All four need the chip in hand, special equipment and precise timing. None scales over a network.

Three lessons for designers follow from those errata:

1. **Physical attacks on one unit are a matter of effort and equipment, not of possibility.** Plan as if a determined lab can get one unit's secrets out.
2. **Every unused path is attack surface**: boot modes, bootloader commands and reboot types you do not need should be turned off in OTP (RP2350 offers flags to disable the USB bootloader interfaces and reboots to a chosen code address).
3. **Code can raise the cost**: redundant checks, values that are hard to produce by accident, and a default of "refuse".

MCUboot (an open-source secure bootloader for microcontrollers) ships a "Fault Injection Hardening" option, and its [design notes](https://docs.mcuboot.com/design.html) describe testing it by scripted instruction skips in an emulator.

Our own simulator below models boot code as a list of steps and tries skipping each single step on a bad image. The naive version has two flaws: its flag starts as "ok" and it checks once. The hardened version starts from "refuse", verifies twice into unlikely constants (0x3CA5965A instead of 1, so a corrupted or skipped write cannot accidentally produce it) and rechecks before booting.

```
# Toy model of a boot check, one "instruction" per list entry. A fault that
# skips exactly one instruction is tried at every position; we count how
# often a BAD image still boots. Our own simulator, not any real chip.
GOOD = 0x3CA5965A                       # unlikely constant, not 1

def naive(s):
    return [lambda: s.update(ok=s["verify"]()),
            lambda: s.update(halt=not s["ok"]),        # if (!ok) halt
            lambda: s.update(boot=not s["halt"])]

def hardened(s):
    return [lambda: s.update(r1=GOOD if s["verify"]() else 0),
            lambda: s.update(r2=GOOD if s["verify"]() else 0),
            lambda: s.update(halt=s["r1"] != GOOD),
            lambda: s.update(halt=s["halt"] or s["r2"] != GOOD),
            lambda: s.update(boot=(not s["halt"]) and s["r1"] == GOOD
                                  and s["r2"] == GOOD)]

def run(prog, skip):
    s = {"verify": lambda: False,          # the image is BAD
         "ok": True, "r1": 0, "r2": 0, "halt": False, "boot": False}
    steps = prog(s)
    for i, step in enumerate(steps):
        if i != skip:
            step()
    return s["boot"], len(steps)

for name, prog in [("naive", naive), ("hardened", hardened)]:
    n = run(prog, None)[1]
    wins = [i for i in range(n) if run(prog, i)[0]]
    print(f"{name:8}: {n} steps, single skips that boot a bad image: {wins}")
```
*Output: naive   : 3 steps, single skips that boot a bad image: [0, 1] / hardened: 5 steps, single skips that boot a bad image: []*

**Animation: Which single skipped step lets a bad image boot?**
1. Each cell is one step. The image being booted is bad, so every correct run must end in a halt.
2. Naive, skip step 0: verify never runs, the flag keeps its initial value 'ok', and the bad image boots. The flaw is a default of allow.
3. Naive, skip step 1: the halt decision is never made, so the boot step runs. One branch was the only guard.
4. Hardened: skipping any one of the five steps still ends in a halt, because two results must both equal the unlikely constant and boot rechecks them.

> **warn:** Hardening raises cost; it does not make a chip invulnerable. The RP2350 errata show two glitches defeating an OTP lock-down (E21) and a glitch that changed which data was signature-checked (E24), both on a chip designed with fault attacks in mind. The original ESP32 shows the same thing: in 2019 the researcher LimitedResults used voltage glitches to bypass its secure boot and to read its flash-encryption key out of eFuse, and Espressif added countermeasures only in a later chip revision (v3). That is why lesson 8 insists that no unit holds a secret whose loss affects other units.

**Defender view.** Choose chips with documented fault countermeasures and published errata, enable glitch detectors and turn off unused boot paths during provisioning, use the bootloader's hardening options, and keep fleet-wide secrets off the device. For devices in public places, add tamper detection (case switches, enclosures) that wipes keys. Read vendor errata as part of vulnerability management, as you would CVEs.

**Quiz:** In the naive simulator, why does skipping the very first step let a bad image boot?
A. Because the result flag was initialised to 'ok', so never computing it left it saying ok
B. Because verify() returns True for bad images
C. Because the CPU jumps to the application directly
D. Because the image is signed

*Answer:* A. Because the result flag was initialised to 'ok', so never computing it left it saying ok. verify() would have returned False, but it never ran. The flag kept its initial value, which was 'ok'. Initialising security decisions to 'refuse' (default deny) removes that path.

**Quiz:** Raspberry Pi's mitigation for the reboot-path attack was an OTP flag that disables rebooting to a chosen code address when the application does not need it. What general principle is this?
A. Security through obscurity
B. Defence by encryption
C. Rate limiting
D. Reduce attack surface: turn off features you do not use

*Answer:* D. Reduce attack surface: turn off features you do not use. The attack used a reboot feature most products never need. Disabling it removes the path entirely, the same principle as turning off Telnet or unused interfaces (ETSI 5.6). Nothing was hidden, encrypted or rate limited.

## Lesson 8: Device secrets: per-device keys, secure elements and House of Keys

A device holds secrets: the owner's Wi-Fi password, a key to authenticate to the maker's cloud, perhaps keys to decrypt stored video. The design question from lesson 2 is: what does one opened unit give an attacker? The answer should be "that unit's secrets", never "every unit's".

Tiny example: if every camera of a model authenticates to the cloud with the same API key baked into firmware, then reading one flash chip, or one public firmware download, lets an attacker pose as any camera.

**Case: House of Keys (2015).** Stefan Viehböck of the security consultancy SEC Consult [analysed firmware images](https://sec-consult.com/blog/detail/house-of-keys-industry-wide-https) for more than 4,000 embedded devices from over 70 vendors and found more than 580 unique private keys for HTTPS certificates and SSH host keys, shared across units and sometimes across vendors. Matching them against internet scans showed at least 230 in active use: keys for more than 9 percent of HTTPS hosts on the web (3.2 million hosts) and more than 6 percent of SSH hosts. CERT/CC's [VU#566724](https://www.kb.cert.org/vuls/id/566724) explains the consequence, impersonation, man-in-the-middle and passive decryption, and the root cause: common SDKs (software development kits) and ISP-provided firmware. Nine months later SEC Consult reported that the number of devices using known HTTPS keys had grown by 40 percent (3.2 million to 4.5 million).

ETSI EN 303 645 turns this into rules:

- 5.4-3: hard-coded critical security parameters in software source code "shall not be used", and the standard warns that simple obfuscation "can be trivially broken".
- 5.4-4: keys used to protect communication with the maker's services "shall be unique per device".
- 5.4-1: secrets in persistent storage shall be stored securely; it names a TEE (trusted execution environment, an isolated mode of the main processor), a secure element and hardware-backed encrypted storage.

Note what ETSI says does *not* need to be unique: the maker's public key used to verify updates (lessons 6 and 9). Public keys are not secrets.

**Animation: Shared key versus per-device keys**
1. Shared design: every unit carries the same key and the cloud accepts it. It works fine until anyone reads it out of one unit or one firmware file.
2. One opened unit yields the key, and the attacker can now pose as any camera, or decrypt traffic of all of them. The whole fleet fails together.
3. Per-device design: each unit has its own key, generated inside a secure element. The cloud keeps only public keys, so one extracted key is one revoked unit.

Where per-device secrets live, from weakest to strongest:

- **Plain flash**: readable by anyone with the chip. Never for anything that matters.
- **Encrypted flash**: on the ESP32, [flash encryption](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/flash-encryption.html) encrypts the off-chip flash with an AES (Advanced Encryption Standard, the standard symmetric cipher) key held in eFuses that software cannot read, so "physical readout of flash will not be sufficient to recover most flash contents". Espressif recommends a unique key per device and release mode, which stops the ROM serial loader from decrypting. It stops someone reading the chip on a bench, not code running on the device: the chip decrypts for any code it runs.

Stronger places for per-device secrets:

- **TEE**: Arm TrustZone splits a chip into a secure and a non-secure world; [Trusted Firmware-M](https://trustedfirmware-m.readthedocs.io/en/latest/introduction/readme.html) is a reference secure-world firmware for Cortex-M chips.
- **Secure element**: a separate tamper-resistant chip that generates a key inside, never exports it, and only performs operations with it (sign this, decrypt that).

AWS's IoT documentation recommends [a unique certificate per device](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html), noting that private keys can be burned into secure storage so that "sensitive cryptographic material never leaves the device".

```
import os
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.exceptions import InvalidSignature

class SecureElement:
    """Toy model: the key is generated inside and has no export call."""
    def __init__(self):
        self.__key = Ed25519PrivateKey.generate()   # born on-chip
    def public_key(self):
        return self.__key.public_key()
    def sign(self, challenge):
        return self.__key.sign(challenge)

# Factory: each unit makes its own key; the cloud records only public keys
fleet = {f"cam-{i:04d}": SecureElement() for i in range(3)}
registry = {sn: se.public_key() for sn, se in fleet.items()}

def cloud_login(serial, device):
    challenge = os.urandom(32)                       # fresh every time
    sig = device.sign(challenge)
    try:
        registry[serial].verify(sig, challenge)
        return "accepted"
    except InvalidSignature:
        return "rejected"

print("cam-0001 as itself  :", cloud_login("cam-0001", fleet["cam-0001"]))
print("cam-0002 posing as 1:", cloud_login("cam-0001", fleet["cam-0002"]))
print("revoke cam-0001 only:", registry.pop("cam-0001") is not None,
      "| fleet still trusted:", sorted(registry))
```
*A toy secure element and challenge-response login. Output: cam-0001 as itself  : accepted / cam-0002 posing as 1: rejected / revoke cam-0001 only: True | fleet still trusted: ['cam-0000', 'cam-0002']*

The toy shows three properties of per-device identity. The cloud sends a fresh random challenge each time, so a recorded answer is useless later. A device cannot pose as another, because it holds only its own key. And a compromised unit is revoked alone by deleting one registry entry, while the rest of the fleet keeps working. Python's double-underscore attribute is only a stand-in for "no export function"; real protection comes from hardware.

> **key:** Design rule: the worst outcome of fully compromising one unit should be the loss of that unit. Achieve it with per-device keys generated on the device, public keys in the cloud, and no shared secrets in firmware.

**Quiz:** Which of these does ETSI EN 303 645 say need NOT be unique per device?
A. The key a device uses to authenticate to the maker's cloud
B. A pre-installed login password
C. The maker's public key used to verify update signatures
D. The key protecting stored Wi-Fi credentials

*Answer:* C. The maker's public key used to verify update signatures. A public key is not secret, so sharing it across devices leaks nothing; ETSI's example 6 under provision 5.4-4 says so. Cloud authentication keys and passwords must be unique (5.4-4, 5.1-1), and stored secrets must be protected (5.4-1).

**Quiz:** House of Keys traced some shared keys to chipset vendors' SDKs that many device makers built on. Who is best placed to fix this for future devices?
A. Each device owner, by rotating keys manually
B. The SDK and firmware makers, by generating a unique key on each device at first boot or in the factory
C. Browser vendors, by blocking the certificate
D. ISPs, by filtering HTTPS

*Answer:* B. The SDK and firmware makers, by generating a unique key on each device at first boot or in the factory. CERT/CC notes owners can sometimes replace keys but often cannot. The root cause is a key baked into shared firmware, so the fix belongs upstream: generate a key per unit. Blocking a certificate or filtering traffic treats symptoms and breaks legitimate use.

## Lesson 9: Signed updates and anti-rollback: what a device must check

A device that cannot be updated keeps every bug it shipped with. A device that accepts any update can be given anyone's firmware. Secure updating sits between: the device accepts new firmware only from its maker, only for itself, and never older than what it already trusts.

Tiny example: version 1.1 of the camera firmware has a remote bug, fixed in 2.0. An attacker who cannot sign firmware takes the genuine, correctly signed 1.1 image from the maker's website and offers it to cameras as an "update". Every signature check passes. Only a version rule stops this **downgrade** (or **rollback**) attack.

ETSI EN 303 645 provision 5.3-10 says that where updates arrive over a network, the device "shall verify the authenticity and integrity of each update via a trust relationship", and lists a digital signature as one valid trust relationship. A TLS connection to the update server is another, but it only protects the download: it does not prove who built the image, it fails if the server itself is compromised, and it does nothing for updates arriving by USB stick. Signing the image itself protects it wherever it travels.

The IETF (Internet Engineering Task Force) working group SUIT (Software Updates for Internet of Things) wrote the questions an update must answer into [RFC 9019](https://www.rfc-editor.org/rfc/rfc9019.html) (April 2021), and answers them with a signed **manifest**: a small metadata document that travels with the image.

**Animation: RFC 9019: what the manifest lets the device check**
1. The image alone says nothing about itself. The manifest carries the facts the device needs, and is signed so they cannot be altered.
2. First: is the signer one of my trust anchors? Second: does the image's digest match the one in the manifest? Together these give authenticity and integrity.
3. Third: is it for this device? Conditions on vendor, class and device identifiers stop a valid image for another model being installed here.
4. Fourth: is it older than what I run? RFC 9019 notes that a device presented with an old but valid manifest must reject it; a sequence number makes that check possible.

**Anti-rollback** means the device refuses images older than a floor it remembers, even when they are correctly signed. The floor must be stored somewhere an attacker cannot lower it. Two real implementations:

- **MCUboot** compares each image's *security counter* (a field inside the signed area) with a value kept in "a non-volatile and trusted component of the device", per its [design document](https://docs.mcuboot.com/design.html). The counter is separate from the version number, so ordinary releases need not bump it, and a downgrade to an image with the same counter remains possible.
- **RP2350** stores the minimum rollback version in OTP as a **thermometer code**: a unary number whose value is one plus the index of the highest set bit. OTP bits can only be set, so the counter "allows OTP rows containing counters to be incremented" but "does not allow them to be decremented". A newer image, once confirmed, burns the next bit.

```
# OTP bits can go from 0 to 1 but never back, so a "thermometer" counter
# can only rise: its value is the number of the highest set bit.
otp = [0] * 8                     # 8 fuse bits, all unburned

def otp_value():
    return max((i + 1 for i, b in enumerate(otp) if b), default=0)

def burn_up_to(v):                # raising the floor = burning more bits
    for i in range(v):
        otp[i] = 1

def try_boot(name, rollback_ver, signed_ok=True):
    if not signed_ok:
        return f"{name}: REFUSE (signature)"
    if rollback_ver < otp_value():
        return f"{name}: REFUSE (rollback {rollback_ver} < floor {otp_value()})"
    if rollback_ver > otp_value():
        burn_up_to(rollback_ver)  # simplified: a real device burns after confirming the image (lesson 10)
    return f"{name}: BOOT, fuses now {''.join(map(str, otp))}"

print(try_boot("fw 1.0 (rb 1)", 1))
print(try_boot("fw 1.1 (rb 1)", 1))
print(try_boot("fw 2.0 (rb 2, fixes CVE)", 2))
print(try_boot("fw 1.1 (rb 1, old, signed)", 1))
```
*A thermometer counter in fuses. Output: fw 1.0 (rb 1): BOOT, fuses now 10000000 / fw 1.1 (rb 1): BOOT, fuses now 10000000 / fw 2.0 (rb 2, fixes CVE): BOOT, fuses now 11000000 / fw 1.1 (rb 1, old, signed): REFUSE (rollback 1 < floor 2)*

**Animation: The rollback floor in eight fuse bits**
1. A new chip: no bits burned, floor 0.
2. Firmware 1.0 carries rollback version 1. Once it is confirmed, bit 0 is burned: floor 1. Firmware 1.1 keeps rollback version 1, so nothing changes.
3. Firmware 2.0 fixes a security bug and carries rollback version 2. Once it is confirmed, bit 1 is burned: floor 2. No software can unburn it.
4. The attacker offers genuine, signed 1.1 (rollback 1). Signature fine, version 1 below floor 2: refused. Eight bits allow eight such security bumps over the life of the chip.

> **warn:** Fuses are a scarce, permanent budget. Bump the rollback version only when an old image has a security bug worth blocking, as MCUboot's separate security counter allows. Burn the bit only after the new image has proved it works (lesson 10), or a bad update could leave the device unable to boot anything.

**Defender view.** Sign every image with a key kept in an HSM, with two people needed to sign a release; verify on the device, not only on the server; carry a version and a rollback counter inside the signed data; and log update attempts, including refused ones, to the cloud. A spike of refused updates across a fleet is worth investigating. ETSI 5.3-13 and UK PSTI also require you to publish how long updates will come.

**Quiz:** An attacker who controls the camera's network serves the genuine, signed firmware 1.1 as an update. The camera checks the signature and the device class but has no version floor. What happens?
A. It installs 1.1, bringing back the bug fixed in 2.0
B. It refuses, because the signature is from last year
C. It refuses, because TLS detects the attacker
D. It installs it but the bug cannot be reached

*Answer:* A. It installs 1.1, bringing back the bug fixed in 2.0. Nothing in a signature says 'too old'. Without a sequence number or rollback counter checked against a stored floor, a validly signed old image is accepted, reopening fixed bugs. TLS would not help if the attacker offers the file another way or controls the server path.

**Quiz:** Why does MCUboot keep a security counter separate from the version number?
A. Version numbers cannot be signed
B. Because the counter is encrypted
C. So that only security-relevant releases raise the floor, saving permanent counter space and still allowing downgrades between equally safe releases
D. So the counter can be decreased

*Answer:* C. So that only security-relevant releases raise the floor, saving permanent counter space and still allowing downgrades between equally safe releases. Its design notes say the counter need not increase with each release, and that an older image with the same counter value is still accepted. Counters in fuses are a scarce one-way budget, so raising them only for security fixes makes sense. They can never decrease.

## Lesson 10: A/B slots, trial boots and recovery from a bad update

Updating a device in the field is risky in a way updating a laptop is not: power can fail halfway, the new image can crash on some hardware revision, and nobody is there to fix it. A device that bricks (becomes unusable) after an update becomes a recall. Worse, a fragile update path makes makers reluctant to ship security fixes at all.

Tiny example: 50,000 thermostats download version 3.2. One in a hundred has a sensor variant that makes 3.2 crash at start-up. Without a fallback, 500 homes lose heating until a technician visits.

The standard answer is **A/B** (dual-slot) updating. Flash holds two application slots; the device runs from one while the new image is written to the other, so a failed download changes nothing. ESP-IDF requires "at least two OTA app slot partitions (i.e., ota_0 and ota_1) and an OTA Data Partition", and writes the new image "to whichever OTA app slot that is currently not selected for booting", per its [OTA documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html). The small otadata partition from lesson 1 records which slot to boot.

The second idea is the **trial boot**. The new image boots once in a pending state and must prove itself (self-test, reach the cloud) before it is marked good. If it crashes or the power fails first, the bootloader goes back to the old slot. A hang neither crashes nor reboots, so arm a hardware watchdog before the self-test: it turns a hang into a reboot the bootloader can roll back from.

**Animation: An A/B update with a trial boot (ESP-IDF states)**
1. Running 3.1 from ota_0. The download of 3.2 goes to the idle slot ota_1; if it fails midway, the device is unaffected.
2. Reboot into 3.2. The bootloader marks it PENDING_VERIFY: on trial.
3. Good path: diagnostics pass, the app calls esp_ota_mark_app_valid_cancel_rollback() and 3.2 becomes VALID. Only now is it safe to raise the anti-rollback floor.
4. Bad path: 3.2 crashes before confirming. On the next boot the bootloader marks it ABORTED and boots 3.1 again. The thermostat keeps heating.

The application's part, adapted from Espressif's example: on its first boot it checks whether it is on trial, runs its own diagnostics, and either confirms itself or asks to be rolled back. Espressif adds that if the application cannot even reach this code, "due to an abort/reboot/power loss error", the bootloader rolls back on the next boot anyway.

**Animation: First boot of a new image (ESP-IDF API)**
1. Which slot am I running from, and what is its state?
2. It is on trial, because this is the first boot after the update.
3. Self-test. Our diagnostic also checks that the update server can be reached, so a build that cannot fetch the next fix is never confirmed.
4. Pass: confirm. The image is VALID and will boot normally from now on.
5. Fail instead: mark invalid and reboot. The bootloader picks the previous slot.

MCUboot offers the same ideas under different names: an update is first swapped in as a **test** swap, and "Unless the swap is made permanent, revert back on the next boot". Its swap algorithms exchange the two slots sector by sector with progress recorded in flash, so a power cut mid-swap can resume. Flash wear limits how often this can happen: MCUboot's design notes estimate that a 4 KB scratch area with 10,000 erase cycles supports about 267 upgrades of a 150 KB image.

> **warn:** Two different things are both called rollback. **App rollback** (this lesson) is a safety feature: go back to the last image that worked. **Anti-rollback** (lesson 9) is a security feature: never go back below a floor. They interact: ESP-IDF updates its eFuse security version only after the new app is marked valid, so a bad update can still fall back to the previous good one.

Updating a device that keeps someone alive is the extreme case. When Abbott (formerly St. Jude Medical) released a pacemaker firmware fix in 2017, CISA's [advisory ICSMA-17-241-01](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-17-241-01) repeated the maker's warning that "firmware updates can cause devices to malfunction", listing "reloading of the previous firmware due to a failed upgrade" among the risks, and advised updating pacing-dependent patients where temporary pacing was available. Lesson 15 returns to this case.

**Quiz:** A camera is on trial with firmware 4.0 (PENDING_VERIFY) when the power fails. What does ESP-IDF's bootloader do on the next start, with rollback enabled?
A. Boots 4.0 again and waits for confirmation
B. Erases both slots
C. Boots the factory image and burns the anti-rollback fuse
D. Marks 4.0 ABORTED and boots the previous valid image

*Answer:* D. Marks 4.0 ABORTED and boots the previous valid image. An image that reboots while still PENDING_VERIFY was never confirmed. ESP-IDF marks it aborted and returns to the last valid application. Nothing is erased, and the security version is only raised after a successful confirmation.

**Quiz:** Why should the anti-rollback floor be raised only after the new image confirms itself?
A. Because fuses are slow to write
B. Because if the new image is faulty, the device must still be allowed to boot the previous image, which a raised floor would forbid
C. Because the floor is stored in the image
D. It should be raised before downloading

*Answer:* B. Because if the new image is faulty, the device must still be allowed to boot the previous image, which a raised floor would forbid. If the floor rose at download time and the new image crashed, the only working image would now be below the floor: the device would brick. Raising it after confirmation keeps the safety fallback and the security floor compatible.

## Lesson 11: Ripple20: one TCP/IP stack inside hundreds of products

Embedded makers rarely write their own TCP/IP stack (the code that parses IP, TCP, UDP, DNS and DHCP packets). They license one, compile it in, and often stop tracking it. When that stack has a bug, every product built on it shares the bug, and many makers do not know they ship it.

Tiny example: a printer, an infusion pump and a factory controller from three different companies all answer pings using the same licensed library. One malformed packet affects all three.

**Case: Ripple20 (June 2020).** Moshe Kol and Shlomi Oberman of JSOF, a security research firm, reported 19 vulnerabilities in the Treck TCP/IP stack, an embedded network stack, to CERT/CC. CISA's advisory [ICSA-20-168-01](https://www.cisa.gov/news-events/ics-advisories/icsa-20-168-01) lists them as CVE-2020-11896 to CVE-2020-11914. Four were rated critical:

- CVE-2020-11896 (CVSS 10.0): improper handling of a length parameter inconsistency in the IPv4/UDP component, which "may result in remote code execution".
- CVE-2020-11897 (10.0): the same bug class in IPv6, a possible out-of-bounds write.
- CVE-2020-11898 (9.1): length inconsistency in IPv4/ICMPv4, an out-of-bounds read.
- CVE-2020-11901 (9.0): improper input validation in the DNS resolver, possible remote code execution.

CERT/CC's [VU#257161](https://www.kb.cert.org/vuls/id/257161) says most were "caused by memory management bugs".

The supply chain made it hard. CISA notes the stack "may be known by other names such as Kasago TCP/IP, ELMIC, Net+ OS, Quadnet, GHNET v2, Kwiknet, or AMX", and CERT/CC says that because it was licensed as source, modified, or linked statically, "the lack of supply chain visibility has exasperated the problem". The fix was Treck version 6.0.1.67, but each device maker had to ship its own update; CISA's advisory lists separate advisories from medical, industrial and building-automation vendors.

The core bug class, **length parameter inconsistency** (CWE-130), is one you know from the prerequisites: a header field says how long the data is, the code trusts it, and it disagrees with how many bytes actually arrived. The toy below is our own protocol, not Treck's code: two length bytes, then a payload. The vulnerable handler copies `claimed - 2` bytes into a 16-byte buffer. The fixed one checks the claim against the bytes received and the buffer size.

```
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* Toy protocol: [len_hi][len_lo][payload...]; len = total bytes claimed. */
static int handle_vuln(const uint8_t *pkt, size_t rx_len) {
    uint8_t buf[16];
    size_t claimed = (pkt[0] << 8) | pkt[1];
    memcpy(buf, pkt + 2, claimed - 2);           /* trusts the header */
    return (int)(claimed - 2);
}

static int handle_fixed(const uint8_t *pkt, size_t rx_len) {
    uint8_t buf[16];
    if (rx_len < 2) return -1;
    size_t claimed = (pkt[0] << 8) | pkt[1];
    if (claimed < 2 || claimed > rx_len) return -1;    /* header vs wire */
    if (claimed - 2 > sizeof buf) return -1;           /* fits the buffer */
    memcpy(buf, pkt + 2, claimed - 2);
    return (int)(claimed - 2);
}

int main(int argc, char **argv) {
    uint8_t ok[]  = {0x00, 0x06, 'p', 'i', 'n', 'g'};
    uint8_t lie[] = {0x00, 0x40, 'p', 'i', 'n', 'g'};  /* claims 64, sends 6 */
    printf("fixed ok:  %d\n", handle_fixed(ok, sizeof ok));
    printf("fixed lie: %d\n", handle_fixed(lie, sizeof lie));
    printf("vuln ok:   %d\n", handle_vuln(ok, sizeof ok));
    if (argc > 1) printf("vuln lie:  %d\n", handle_vuln(lie, sizeof lie));
    return 0;
}
```
*Compiled with -fsanitize=address. Output: fixed ok: 4 / fixed lie: -1 / vuln ok: 4. With an argument the vulnerable handler is called on the lying packet.*

What AddressSanitizer reports when the vulnerable handler meets the lying packet (claims 64 bytes, sends 6):

```
ERROR: AddressSanitizer: stack-buffer-overflow
READ of size 62 at 0x00016f48e2a6 thread T0
    #1 0x00010097102c in handle_vuln lenbug.c:9
SUMMARY: AddressSanitizer: stack-buffer-overflow lenbug.c:9 in handle_vuln
```

The copy starts at byte 2, so it reads 58 bytes beyond the end of the 6-byte packet; the same `memcpy` would also write 62 bytes into a 16-byte buffer. The fix works because both lengths are checked before any copy: the claim must not exceed what arrived (no over-read) and the payload must fit the buffer (no overflow).

**Animation: A packet that lies about its length**
1. Six bytes arrived. The first two say the packet is 0x0040 = 64 bytes long. Cells marked ? are memory beyond the packet.
2. Vulnerable: memcpy copies 62 bytes. After the four real payload bytes it keeps reading whatever lies beyond the packet.
3. And it writes all 62 into a 16-byte buffer (simplified: only its first 10 cells are drawn), so 46 bytes land past its end on the stack: the start of remote code execution in a real stack.
4. Fixed: claimed (64) is greater than received (6), so the handler returns -1 before copying anything.

Microcontrollers make such bugs worse. Many have no memory management unit, so no ASLR (address space layout randomisation) and often no non-executable memory unless the maker configures the optional MPU (memory protection unit). The Mirai study's authors urged IoT developers to apply "ASLR, isolation boundaries, and principles of least privilege". Long term, writing parsers in memory-safe languages removes the bug class (the last lesson of *Memory safety bugs*). In the meantime, fuzz every parser (the FDA's guidance asks medical device makers for fuzz testing evidence).

**Defender view.** CERT/CC's note lists network mitigations for devices you cannot patch yet: normalise or reject IP fragments (pieces of one packet split to fit the link) if unused, block IP-in-IP and IPv6-in-IPv4 tunnelling (one packet carried inside another, which several Ripple20 bugs parse), reject malformed TCP, use DHCP snooping, and route DNS through a secure recursive resolver. It also published Suricata (open-source intrusion detection) rules, such as one that alerts on fragments inside an IP-in-IP tunnel:

```
alert ip any any -> any any (msg:"VU#257161:CVE-2020-11896, CVE-2020-11900 Fragments inside IP-in-IP tunnel https://kb.cert.org/vuls/id/257161"; ip_proto:4; fragbits:M; sid:1367257161; rev:1;)
```

`ip_proto:4` matches IP-in-IP; `fragbits:M` matches packets with the more-fragments flag. The real fix is still the vendor update, which depends on knowing you ship the stack (lesson 14).

**Quiz:** A hospital runs infusion pumps from a vendor that has not yet shipped a Ripple20 fix. Which response matches CERT/CC's guidance?
A. Block IP-in-IP tunnelling and unneeded fragments at the network edge of the pumps' segment, monitor with the published IDS rules, and press the vendor for the update
B. Wait for the update and change nothing
C. Disable the pumps' network entirely forever
D. Replace the hospital's firewall with a newer model

*Answer:* A. Block IP-in-IP tunnelling and unneeded fragments at the network edge of the pumps' segment, monitor with the published IDS rules, and press the vendor for the update. CERT/CC lists filtering of tunnelling, fragments and malformed traffic plus detection rules as interim measures while the vendor's patch is pending. Doing nothing leaves the risk; permanently disconnecting may stop clinical workflows; a new firewall without the specific rules changes nothing.

**Quiz:** In the toy handler, which check prevents the over-read of the received packet?
A. claimed - 2 > sizeof buf
B. claimed > rx_len
C. rx_len < 2
D. claimed < 2

*Answer:* B. claimed > rx_len. claimed > rx_len rejects packets whose header promises more bytes than arrived, which is exactly the inconsistency. The buffer-size check stops the overflow of buf; rx_len < 2 and claimed < 2 handle truncated headers and underflow of claimed - 2.

## Lesson 12: Network exposure: closed by default, segmented, and the Jeep case

Every listening port on a device is code that strangers can talk to before logging in. The Mirai authors' advice was for IoT to move "away from default-open ports to default-closed". ETSI EN 303 645 provision 5.6-1 says all unused network and logical interfaces "shall be disabled", with the example that an admin interface meant for the LAN "is not accessible from the WAN by default". Provision 5.6-2 adds that a device should not volunteer security-relevant details, such as its software version, to unauthenticated callers, because scanners use that to find vulnerable units.

Tiny example: a camera ships with its web admin page, Telnet and a debug service all listening on every interface. Turning off the two it does not need removes two pre-login attack surfaces from every unit sold.

Exposure also happens without anyone opening a port by hand. **UPnP** (Universal Plug and Play) lets a device ask the home router to open a port to the internet for it, without the owner seeing. CISA's Mirai alert advised to "Disable Universal Plug and Play (UPnP) on routers unless absolutely necessary." The better design is for devices to make only outbound connections to the maker's cloud and accept commands over that connection, so nothing listens on the internet at all.

**Case: Jeep Cherokee, 2015.** Researchers Charlie Miller and Chris Valasek showed they could reach a Uconnect infotainment unit, made by Harman for Fiat Chrysler (FCA), over the Sprint cellular network. CISA's advisory [ICSA-15-260-01](https://www.cisa.gov/news-events/ics-advisories/icsa-15-260-01) describes the flaw as missing authorization (CVE-2015-5611): the unit "allowed an unauthenticated connection from other access points on the Sprint Network", and from it commands could reach other control units in the vehicle. They had coordinated with FCA for nearly nine months before going public.

The fix came in two layers. NHTSA's (the US National Highway Traffic Safety Administration) [recall query summary](https://static.nhtsa.gov/odi/inv/2015/INCLA-RQ15004-9129.PDF) records that FCA and Sprint "conducted a nationwide campaign to block access to a radio communications port that was unintentionally left open", and that FCA launched recall 15V-461 on 23 July 2015 for about 1.4 million vehicles, mailing owners a USB drive with updated software. Network blocking stopped remote exploitation at once; the software update fixed the units themselves.

**Animation: Uconnect 2015: the open port and the two-layer fix**
1. Before the fix: a device on the carrier's network could open a connection to the head unit's service. No authentication was required.
2. From the head unit, messages could reach other control units, which is why NHTSA treated it as a safety recall.
3. Fix 1, network: the carrier blocked traffic to the port across its network. Exploitation from outside stopped immediately for every vehicle.
4. Fix 2, device: recall 15V-461 updated the head unit software from a USB stick mailed to owners or at a dealer, not over the carrier network, so the unit itself no longer trusted strangers.

**Segmentation** limits what a compromised device can reach, and what can reach it. You met VLANs and firewalls in the prerequisites. For devices the useful rule is an **egress allowlist**: a camera needs its cloud, its update server and a time server, nothing else. [RFC 8520](https://www.rfc-editor.org/rfc/rfc8520.html) (March 2019) defines **MUD** (Manufacturer Usage Description): a file published by the maker, located through a URL the device announces (for example in DHCP), stating what network access the device needs, so the network can enforce it. Its stated aim is to "substantially reduce the threat surface on a device to those communications intended by the manufacturer."

```
# Toy egress policy for an IoT VLAN, in the spirit of a MUD file (RFC 8520):
# the maker declares what the camera needs; everything else is dropped.
POLICY = {
    "camera": [("tcp", "api.cam.example", 443),   # cloud upload
               ("tcp", "fw.cam.example", 443),    # signed updates
               ("udp", "ntp.example", 123)],      # time
}

def decide(kind, proto, host, port):
    allowed = (proto, host, port) in POLICY.get(kind, [])
    return "ALLOW" if allowed else "DROP + log"

flows = [("tcp", "api.cam.example", 443),
         ("udp", "ntp.example", 123),
         ("tcp", "203.0.113.50", 23),       # Telnet to a random address
         ("tcp", "198.51.100.7", 2323),     # the other Mirai port
         ("tcp", "nas.home.lan", 445)]      # sideways into the LAN
for f in flows:
    print(f"{f[0]}/{f[2]:<5} {f[1]:<16} -> {decide('camera', *f)}")
```
*A toy MUD-style policy enforced at the IoT VLAN. Output: the cloud (tcp/443) and time (udp/123) flows print ALLOW; Telnet to 203.0.113.50:23, port 2323 and the LAN file server on 445 print DROP + log.*

The dropped lines are the interesting ones: an infected camera scanning for Telnet (exactly Mirai's behaviour) and a camera trying to reach a file server on the LAN. With an allowlist, both fail and both leave a log line a defender can alert on.

End-of-life devices are the hardest case. The KV botnet that CISA's advisory [AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) links to Volt Typhoon, a state-sponsored hacking group from the People's Republic of China, was built from end-of-life Cisco and NETGEAR small office routers that no longer received updates; the only real fix is replacement, as ETSI 5.3-15A/B anticipates by asking that unupdatable devices be isolable and replaceable.

**Quiz:** A smart TV maker wants its app to work when the owner is away. Which design exposes the least attack surface?
A. Ask the home router via UPnP to forward a port to the TV
B. Tell owners to put the TV in the router's DMZ
C. Listen on a high, unusual port number
D. Have the TV hold an outbound, authenticated connection to the maker's cloud and receive commands over it

*Answer:* D. Have the TV hold an outbound, authenticated connection to the maker's cloud and receive commands over it. An outbound connection means nothing on the TV listens on the internet. UPnP and DMZ (a router setting that forwards all unsolicited inbound traffic to one device) both publish the TV's services to everyone, and an unusual port number is found by scanners anyway.

**Quiz:** Within days of the Jeep disclosure, remote exploitation was blocked for all affected vehicles, before most had their software updated. How?
A. Every car downloaded an over-the-air update
B. NHTSA disabled the vehicles
C. The cellular carrier blocked traffic to the vulnerable port on its network
D. Owners turned off their radios

*Answer:* C. The cellular carrier blocked traffic to the vulnerable port on its network. NHTSA and CISA both record that Sprint blocked access to the port across its network. The software fix followed by USB stick and dealers under recall 15V-461. Network-level blocking is a fast, fleet-wide stopgap when the network path is shared.

## Lesson 13: The cloud is part of the device: the Verkada case

Most connected devices are controlled through the maker's cloud: the phone app talks to the cloud, the cloud talks to the device. That makes the cloud, and every employee tool attached to it, part of each device's attack surface. A flaw there reaches every customer at once, with no need to touch a single unit.

Tiny example: support staff need to see a customer's camera to fix a problem. If the support tool can open any camera of any customer, then whoever takes over one support account can too.

**Case: Verkada, 2020 to 2021.** Verkada sells cloud-managed security cameras to businesses. In August 2024 the US Department of Justice filed a complaint on behalf of the FTC (Federal Trade Commission), and the company settled. The complaint (case 3:24-cv-06153, N.D. Cal.) alleges, among other things, two incidents.

What the complaint alleges happened:

- **December 2020**: an intruder used a flaw in a legacy *firmware build server* whose security settings an employee had not restored, installed Mirai and launched denial-of-service attacks from it. Verkada noticed only when AWS (Amazon Web Services) flagged the activity over two weeks later; logging gaps meant nobody could tell whether data was taken.
- **March 2021**: another intruder exploited a vulnerability in the *customer support server* to gain a support account with "Super Admin" privileges, reaching over 150,000 live customer cameras, including in psychiatric hospitals and clinics. The company learned of it from the media.

These are the government's allegations, taken from the complaint. A Verkada spokesperson [told The Register](https://theregister.com/2024/09/05/verkada_ftc_settlement/) there was "no evidence that the hacker accessed more than a subset of the cameras owned by 97 customers", out of about 6,000. [The Record](https://therecord.media/verkada-security-camera-fined-3-million-ftc) summarises the settlement.

**Animation: How one support account reached every customer's camera**
1. Allegation, step 1: an intruder exploits a vulnerability in the support server, which the complaint ties to a scheduled server update done without proper precautions.
2. Step 2: the server gives access to a support account with Super Admin rights, a single identity trusted across all customers.
3. Step 3: through the customer platform, that account can open live feeds of over 150,000 cameras. Blast radius: every customer at once.
4. Missing piece: no centralised alerting noticed hours of unusual access. The company heard about it from a reporter.

The complaint also lists the measures that, in the government's view, would have prevented or limited the breach: training engineers on configuration updates, scanning code repositories for unsecured credentials, least privilege so that few accounts hold privileged access, alerts when files are created, deleted or taken from high-priority servers, and centralised logging and alerting. The order requires a comprehensive information security program with regular independent assessments; the USD 2.95 million civil penalty itself was for violations of the CAN-SPAM Act (a US law on commercial email), not for the breach.

Two device lessons sit inside this case. First, a **firmware build server** is a crown jewel: whoever controls it may control what every device runs, so it deserves the same protection as the signing key (lesson 6). Second, **support access** should be scoped, time-limited and granted by the customer, so that no single staff account can see everyone. A toy version:

```
import time
# Support staff reach a customer's cameras only through a grant the
# customer issued: scoped to one site, time-limited, and logged.
grants = {}
audit = []

def customer_grants(site, engineer, minutes):
    grants[(site, engineer)] = time.time() + minutes * 60

def view_camera(engineer, site, cam, now=None):
    now = now or time.time()
    exp = grants.get((site, engineer))
    ok = exp is not None and now < exp
    audit.append((engineer, site, cam, "ok" if ok else "denied"))
    return "stream" if ok else "DENIED"

customer_grants("clinic-12", "eng-ana", minutes=30)
print(view_camera("eng-ana", "clinic-12", "cam-3"))
print(view_camera("eng-ana", "school-4", "cam-1"))        # no grant there
print(view_camera("eng-ana", "clinic-12", "cam-3", now=time.time() + 3600))
print(audit)
```
*Output: stream / DENIED / DENIED, then the audit list with one ok and two denied entries. The third call is an hour later, after the 30-minute grant expired.*

**Defender view.**
- *Prevent*: MFA (multi-factor authentication) and least privilege for every staff tool; customer-approved, expiring support grants; build and signing systems on their own hardened network; secret scanning in repositories.
- *Detect*: centralised logs for the support platform with alerts on one account opening many customers' devices, unusual hours, and bulk downloads. Treat outbound attack traffic from your own servers (as in December 2020) as a sign of compromise, not just of abuse.
- *Respond*: revoke sessions and tokens, rotate credentials the server held, and rebuild compromised servers from scratch, which is what the forensic firm in the complaint recommended for the build server.

**Quiz:** Which change most reduces the blast radius of a stolen support account in a camera cloud?
A. Support access that requires a time-limited grant from each customer and covers only that customer's devices
B. Longer passwords for support staff
C. Encrypting video at rest
D. Moving the support server to a different cloud provider

*Answer:* A. Support access that requires a time-limited grant from each customer and covers only that customer's devices. Blast radius is how much one compromised identity can reach. Per-customer, expiring grants mean a stolen account sees only what is currently granted. Longer passwords make theft harder but do not limit reach; encryption at rest does not stop a privileged user viewing live feeds.

**Quiz:** Why does the complaint's December 2020 incident, a botnet on a build server, matter for device security even if no camera was touched?
A. Build servers have no security relevance
B. Mirai can infect cameras through the cloud
C. Whoever controls the build path may be able to put code into the firmware that every device runs
D. Because AWS charges for outbound traffic

*Answer:* C. Whoever controls the build path may be able to put code into the firmware that every device runs. A build server sits on the path from source to signed firmware. An intruder there could alter what is built, which secure boot would then accept if it gets signed. That is why build and signing systems are part of the supply chain position in the threat model.

## Lesson 14: Device vulnerability handling: disclosure, SBOMs and the CRA

Devices will ship with bugs. What separates a responsible maker is what happens next: can a researcher report a bug, can the maker find which products contain an affected component, can it ship a fix, and for how long will it keep doing so? This lesson covers the machinery for each, and the EU law that now makes it mandatory.

Tiny example: on the day Ripple20 was published, a maker of infusion pumps had to answer one question fast: do any of our products contain the Treck stack, and which versions? Without a component list, that takes weeks of digging through vendors' code.

**Receiving reports.** ETSI EN 303 645 provision 5.2-1 requires a public vulnerability disclosure policy, and UK PSTI requires a contact plus the timescales for acknowledgement and status updates (lesson 4). A simple way to publish the contact is `security.txt`, defined in [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116.html) (April 2022): a text file at `/.well-known/security.txt` on your website. Two fields are required: `Contact` (how to report, "MUST always be present") and `Expires` (when the file becomes stale; RFC 9116 recommends less than a year ahead).

```
# https://cam.example/.well-known/security.txt
Contact: mailto:security@cam.example
Contact: https://cam.example/security/report
Expires: 2027-10-31T23:59:00z
Encryption: https://cam.example/security/pgp-key.txt
Policy: https://cam.example/security/disclosure-policy
Preferred-Languages: en, de
```
*A security.txt for the doorbell camera's maker. The policy page should state the acknowledgement and update timescales PSTI asks for.*

**Knowing what you ship.** An **SBOM** (software bill of materials) is a machine-readable list of the components inside a product, like the ingredients list on food. The US NTIA's (National Telecommunications and Information Administration, part of the Department of Commerce) 2021 [minimum elements report](https://www.ntia.gov/sites/default/files/publications/sbom_minimum_elements_report_0.pdf) lists the fields every entry needs (CISA published an updated draft of these minimum elements for comment in 2025): supplier name, component name, version, other unique identifiers, dependency relationship, author of the SBOM data, and a timestamp. CycloneDX, an OWASP standard (now also [Ecma standard ECMA-424](https://cyclonedx.org/specification/overview/)), is a common format. The FDA requires an SBOM for medical "cyber devices" (lesson 15). General SBOM practice is covered in *Software supply chain security*; for firmware, two problems stand out: vendor libraries delivered as binaries without versions, and the same code under different names, as Ripple20's aliases showed.

```
{"bomFormat": "CycloneDX", "specVersion": "1.6",
 "metadata": {"component": {"type": "firmware", "name": "infusion-hub-fw", "version": "3.2.0"}},
 "components": [
  {"type": "library", "supplier": {"name": "Treck Inc."}, "name": "Treck TCP/IP", "version": "6.0.1.28"},
  {"type": "library", "name": "mbedtls", "version": "3.6.2"},
  {"type": "library", "name": "vendor-radio-blob"}]}
```
*A toy firmware SBOM. The third entry has no version: a typical gap in binary-only vendor code.*

```
import json, sys

# Advisory ICSA-20-168-01: Treck TCP/IP fixed in 6.0.1.67 and later.
FIXED_IN = {"treck tcp/ip": (6, 0, 1, 67)}

def ver(s): return tuple(int(p) for p in s.split("."))

bom = json.load(open(sys.argv[1]))
top = bom["metadata"]["component"]
print("firmware:", top["name"], top["version"])
for c in bom["components"]:
    name, v = c["name"], c.get("version")
    fixed = FIXED_IN.get(name.lower())
    if v is None:
        print(f"  UNKNOWN   {name}: no version, ask the supplier")
    elif fixed and ver(v) < fixed:
        print(f"  AFFECTED  {name} {v} (fixed in {'.'.join(map(str, fixed))})")
    else:
        print(f"  ok        {name} {v}")
```
*Matching the SBOM against the Ripple20 advisory. Output: firmware: infusion-hub-fw 3.2.0 / AFFECTED Treck TCP/IP 6.0.1.28 (fixed in 6.0.1.67) / ok mbedtls 3.6.2 / UNKNOWN vendor-radio-blob: no version, ask the supplier*

**The EU Cyber Resilience Act (CRA)** applies to "products with digital elements" sold in the EU, connected devices included. Per the [Commission's summary](https://digital-strategy.ec.europa.eu/en/policies/cra-summary), it entered into force on 10 December 2024 and is fully applicable from 11 December 2027. Manufacturers must meet the essential requirements of Annex I, which has a part on product security and a part on vulnerability handling, perform a cybersecurity risk assessment, and set a **support period** whose end date (month and year) is stated at the time of purchase.

The reporting duty started earlier, on **11 September 2026**, and covers products already on the market. When a manufacturer becomes aware of an actively exploited vulnerability or a severe incident, it notifies its national CSIRT (computer security incident response team) and ENISA (the EU Agency for Cybersecurity) through ENISA's single reporting platform.

**Animation: CRA clocks after learning of an exploited vulnerability**
1. Day 0: the manufacturer becomes aware that a vulnerability in its product is being actively exploited.
2. Within 24 hours: an early warning notification, through ENISA's single reporting platform to the national CSIRT.
3. Within 72 hours: the main notification with more detail.
4. The manufacturer ships a fix (here on day 7). A final report is due no later than 14 days after a corrective or mitigating measure is available.

Coordinated disclosure for embedded bugs usually takes longer than for web software, because every downstream maker must build, test and ship. Ripple20 is the pattern: researchers reported to CERT/CC, which coordinated with Treck and downstream vendors before publication, and CISA kept updating its advisory for months as vendors published their own (updates A to G in 2020 alone). ETSI 5.2-3 asks manufacturers to keep monitoring for and fixing vulnerabilities in the products they sell, and lesson 9's update machinery is what lets them deliver the fixes.

> **key:** Vulnerability handling is a pipeline: a published way to receive reports, an SBOM to find affected products, a signed update path to fix them, a stated support period, and (in the EU) 24-hour, 72-hour and final reports for exploited bugs. Missing any stage breaks the rest.

**Quiz:** A maker's SBOM lists 'vendor-radio-blob' with no version. A new advisory affects some versions of a radio driver. What is the right next step?
A. Assume it is not affected because the SBOM shows no matching version
B. Treat it as unknown: ask the supplier for the exact component and version, and track it as a possible exposure until answered
C. Delete the entry from the SBOM
D. Mark the product as affected and recall it at once

*Answer:* B. Treat it as unknown: ask the supplier for the exact component and version, and track it as a possible exposure until answered. An entry without a version cannot be matched, so the honest status is unknown. The fix is to get the data from the supplier (and require it in contracts). Assuming 'not affected' hides risk; deleting the entry loses information; an immediate recall is premature.

**Quiz:** Under the CRA, which deadline applies to a manufacturer's first notification of an actively exploited vulnerability?
A. 24 hours for an early warning
B. 72 hours
C. 14 days
D. One month

*Answer:* A. 24 hours for an early warning. The early warning is due within 24 hours, the main notification within 72 hours, and the final report no later than 14 days after a fix or mitigation is available. One month is the final-report deadline for severe incidents.

## Lesson 15: Medical devices: FDA section 524B, pacemakers and insulin pumps

In a medical device, a security bug can become a safety problem: a wrong dose, a stopped heartbeat, a drained battery in an implant. And the usual remedies are harder: an implant cannot be swapped like a router, and an update itself carries clinical risk.

Tiny example: an insulin pump accepts radio commands from a remote control. If the pump checks only that a command is well formed, anyone nearby who records "deliver 2 units" can play it back, or change the number.

**Case: Medtronic MiniMed pumps (2019).** CISA's advisory [ICSMA-19-178-01](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-19-178-01) (CVE-2019-10964, CVSS 7.1) states that the radio protocol between certain MiniMed insulin pumps and their accessories "does not properly implement authentication or authorization", so an attacker with adjacent access "can inject, replay, modify, and/or intercept data" and could "change pump settings and control insulin delivery". The FDA said Medtronic was unable to adequately update the affected models with any software or patch. Medtronic advised US patients to talk to their doctors about switching to newer pumps, and listed precautions: keep the pump physically controlled, do not share its serial number, watch alerts and cancel unintended boluses (a bolus is a single dose given all at once).

**Animation: Replay against a toy pump, and the fix**
1. The patient's remote sends 'bolus 2.0u'. The attacker's radio records the frame.
2. Vulnerable pump: the replayed frame is well formed, so the pump delivers a second, unintended dose.
3. Fixed pump: each frame carries a counter and a MAC (message authentication code, a keyed checksum; not the MAC address of lesson 3) under a key set at pairing. The original frame, counter 41, is accepted.
4. The replay repeats counter 41, which is not newer than the last accepted one: rejected. A modified dose breaks the MAC: rejected.

```
import hmac, hashlib

# Vulnerable toy pump: acts on any well-formed radio frame
def pump_v1(frame):
    return "DELIVER " + frame.decode()

# Fixed toy pump: frames carry a counter and a MAC under a paired key
KEY = bytes.fromhex("8f" * 16)          # set during pairing, per device
last_seen = 0
def make_frame(counter, cmd):
    body = counter.to_bytes(4, "big") + cmd
    return body + hmac.new(KEY, body, hashlib.sha256).digest()[:8]

def pump_v2(frame):
    global last_seen
    body, tag = frame[:-8], frame[-8:]
    good = hmac.new(KEY, body, hashlib.sha256).digest()[:8]
    if not hmac.compare_digest(tag, good):
        return "REJECT: bad MAC"
    counter = int.from_bytes(body[:4], "big")
    if counter <= last_seen:
        return "REJECT: replay"
    last_seen = counter
    return "DELIVER " + body[4:].decode()

sniffed = b"bolus 2.0u"
print("v1 original:", pump_v1(sniffed))
print("v1 replay  :", pump_v1(sniffed))             # recorded and resent
f = make_frame(41, b"bolus 2.0u")
print("v2 original:", pump_v2(f))
print("v2 replay  :", pump_v2(f))
forged = f[:4] + b"bolus 9.0u" + f[-8:]
print("v2 modified:", pump_v2(forged))
```
*Toy model of the fix. Output: v1 original: DELIVER bolus 2.0u / v1 replay  : DELIVER bolus 2.0u / v2 original: DELIVER bolus 2.0u / v2 replay  : REJECT: replay / v2 modified: REJECT: bad MAC*

Why the fix works: the MAC (message authentication code: a checksum computed with a secret key, here HMAC-SHA-256, the standard keyed-hash MAC built on SHA-256, so only a key holder can produce a valid one) proves the frame came from a paired device and was not altered, and the counter proves it is new. Both are needed: a MAC alone happily verifies a replayed frame. The FDA's guidance recommends exactly this, "anti-replay measures in critical communications such as potentially harmful commands", using for example cryptographic nonces (random values used only once, so a recorded message cannot be accepted twice).

**Case: Abbott (St. Jude Medical) pacemakers (2017).** CISA's advisory [ICSMA-17-241-01](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-17-241-01), based on findings by the firm MedSec, lists three issues in radio-enabled pacemakers: an authentication algorithm that "can be compromised or bypassed" by a nearby attacker (CVE-2017-12712), no limit on "RF wake-up" commands so an attacker could drain the battery (CVE-2017-12714), and unencrypted patient data (CVE-2017-12716). Abbott's firmware update, applied in a clinic with a programmer, added wake-up protections and limited the commands accepted over radio; pacemakers built from 28 August 2017 shipped with it. Because updating carried its own risk, the advisory left the decision to each patient and physician, and suggested pacing-dependent patients be updated where temporary pacing was available.

**The law: section 524B.** In 2022 Congress added section 524B to the US Federal Food, Drug, and Cosmetic (FD&C) Act; it took effect on **29 March 2023**. Per the FDA's [FAQ](https://www.fda.gov/medical-devices/digital-health-center-excellence/cybersecurity-medical-devices-frequently-asked-questions-faqs), a **cyber device** is one that includes software, can connect to the internet, and has characteristics that could be vulnerable to cybersecurity threats. The FDA reads "connect" broadly: Wi-Fi, cellular, Bluetooth, other radio, inductive links, and even USB or serial ports count. Premarket submissions for cyber devices must include:

1. a plan to monitor, identify and address postmarket vulnerabilities, including coordinated disclosure;
2. processes giving reasonable assurance the device is cybersecure, and postmarket updates and patches;
3. an SBOM, including commercial, open-source and off-the-shelf components.

The FDA's premarket guidance, [Cybersecurity in Medical Devices: Quality Management System Considerations and Content of Premarket Submissions](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/cybersecurity-medical-devices-quality-system-considerations-and-content-premarket-submissions) (February 2026, superseding the June 2025 version), sets security objectives (authenticity including integrity, authorization, availability, confidentiality, and secure and timely updatability) and asks for a threat model, security architecture views, an SBOM in machine-readable form with each component's support status, and testing evidence including fuzz testing and checks for hard-coded, default or easily guessed credentials. It is the most complete public checklist for any device, medical or not.

> **warn:** A medical maker cannot ship fixes as casually as a phone maker: each change may need risk review, and an implant update happens in a clinic. That is why FDA expects the update path and the postmarket plan to be designed before approval, not invented after a disclosure.

**Quiz:** A toy pump adds a MAC to each command frame but no counter or nonce. Which attack still works?
A. Changing the dose in a recorded frame
B. Sending a command without the key
C. None
D. Replaying a recorded frame unchanged

*Answer:* D. Replaying a recorded frame unchanged. A MAC detects changes and forgery, so altering the dose or sending without the key both fail. But a recorded frame is unchanged, so its MAC still verifies: without a counter, nonce or timestamp the pump cannot tell new from old. That is why the FDA lists anti-replay separately.

**Quiz:** A wearable heart monitor syncs to a phone only over Bluetooth and never directly to the internet. Under FDA's reading of section 524B, could it be a cyber device?
A. No, it has no internet connection
B. Yes: FDA treats Bluetooth and other radio links as an ability to connect to the internet
C. Only if it stores data in the cloud
D. Only if it has a USB port

*Answer:* B. Yes: FDA treats Bluetooth and other radio links as an ability to connect to the internet. The FDA FAQ lists Bluetooth and BLE among the features it considers to give the ability to connect to the internet, since the phone relays the data. So the device can meet the definition, along with having software and characteristics that could be vulnerable.

## Lesson 16: A secure device end to end, and where to practise

You now have every piece. This last lesson puts them in the order a product team meets them, from chip choice to end of life, and points you to legal places to practise.

Tiny example: the doorbell camera, designed again with this course in hand. Each line below names the lesson that justifies it.

**Animation: The doorbell camera, secured from factory to retirement**
1. Choose a chip with secure boot, OTP for keys and locks, debug lockdown and fault countermeasures (lessons 1, 5 to 7).
2. At the factory: per-device keys born in a secure element, a random label password or forced setup, debug and download modes locked, fuse state logged (lessons 3, 5, 8).
3. In the home: nothing unneeded listening, every parser bounds-checked and fuzzed, outbound-only to the cloud behind an allowlist (lessons 11, 12).
4. In the cloud: scoped, logged support access with MFA (lesson 13).
5. Over its life: reports come in, the SBOM finds affected units, signed A/B updates fix them, and the published support date tells owners when to replace it (lessons 9, 10, 14).

A compact cross-check is NIST IR 8259A ([May 2020](https://nvlpubs.nist.gov/nistpubs/ir/2020/NIST.IR.8259A.pdf)), the US National Institute of Standards and Technology's core baseline of device capabilities: device identification, device configuration, data protection, logical access to interfaces, software update and cybersecurity state awareness. Each maps onto lessons here: identity (8), configuration and access (3, 5, 12), data protection (8), update (9, 10), and state awareness, meaning the device can report its own security state (not covered in depth here).

```
# release-review.yaml: questions to answer before shipping a device
passwords:   unique per unit or set at setup? rate limited?        # L3, L4
debug:       UART prompt off? JTAG/SWD locked in OTP? download off? # L5
boot:        ROM verifies bootloader and app? key fingerprint set?  # L6
physical:    unused boot paths off? glitch detector on?            # L7
secrets:     any secret shared across units? per-device identity?  # L8
updates:     signed manifest? anti-rollback floor? trial boot?     # L9, L10
parsers:     every length checked? fuzzed? stack version known?    # L11
network:     ports closed by default? outbound only? MUD/allowlist? # L12
cloud:       support access scoped and logged? MFA?                # L13
handling:    security.txt? SBOM? support end date? CRA reporting?  # L14
medical:     524B plan, SBOM, anti-replay on harmful commands?     # L15
```
*A one-page release review. Each 'no' is a design decision to make explicitly, not a box to tick later.*

**The legal line.** Test only devices you own or have written permission to test. Buying a device usually lets you examine it (in the US, breaking its locks relies on the Digital Millennium Copyright Act's security research exemption), but its maker's cloud and other people's units are not yours; probing those needs authorisation. Report what you find through the maker's published channel, or through CERT/CC if there is none.

**Where to practise**, all on targets built for learning:
- [OWASP IoTGoat](https://github.com/OWASP/IoTGoat/releases): "a deliberately insecure firmware" based on OpenWrt, to run in an emulator and audit.
- The [OWASP IoT Top 10 (2018)](https://wiki.owasp.org/images/1/1c/OWASP-IoT-Top-10-2018-final.pdf), a one-page list of the most common device weaknesses, to check your own designs against.
- [CyLab Security Academy](https://cylabacademy.org/), Carnegie Mellon's free practice platform, for the general skills underneath.
- Your own development board (an ESP32 or RP2350 board costs little): enable secure boot and flash encryption on it, and confirm each lock with the vendor's tools.

> **key:** Secure devices come from a few decisions made early and kept: nothing shared across units, nothing runs unless signed, nothing listens unless needed, every unit can be updated and the update cannot go backwards, and someone is responsible for bugs until a published end date.

**Quiz:** Which single design choice most limits the damage when one unit is fully reverse engineered in a lab?
A. Obfuscating the firmware
B. Removing the labels from the debug pads
C. Making sure every key and password on the unit is unique to it, with no fleet-wide secrets
D. Using a less common chip

*Answer:* C. Making sure every key and password on the unit is unique to it, with no fleet-wide secrets. With per-unit secrets, a fully compromised unit gives the attacker only that unit. Obfuscation, hidden pads and unusual chips slow analysis but do not change what is gained once it succeeds.

**Quiz:** A device's support period ends next month and the maker will publish no more updates. What does ETSI EN 303 645 suggest for devices that cannot be updated?
A. That they be isolable and their hardware replaceable, with the replacement plan communicated
B. Nothing: support simply ends
C. That owners disable the firewall
D. That the maker publish the signing key

*Answer:* A. That they be isolable and their hardware replaceable, with the replacement plan communicated. Provisions 5.3-14 and 5.3-15A/B ask makers to publish the rationale and replacement support, and say such devices should be isolable and replaceable. Publishing the signing key would let anyone push firmware; disabling firewalls increases exposure.

## Sources

- [ETSI EN 303 645 V3.1.3 (2024-09): Cyber Security for Consumer IoT: Baseline Requirements](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/03.01.03_60/en_303645v030103p.pdf)
- [GOV.UK: The UK product security regime (PSTI)](https://www.gov.uk/government/publications/the-uk-product-security-and-telecommunications-infrastructure-product-security-regime)
- [California Civil Code section 1798.91.04 (SB-327)](https://california.public.law/codes/civil_code_section_1798.91.04)
- [European Commission: Cyber Resilience Act summary](https://digital-strategy.ec.europa.eu/en/policies/cra-summary)
- [FDA: Cybersecurity in Medical Devices premarket guidance (February 2026)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/cybersecurity-medical-devices-quality-system-considerations-and-content-premarket-submissions)
- [FDA: Cybersecurity in Medical Devices FAQs (section 524B)](https://www.fda.gov/medical-devices/digital-health-center-excellence/cybersecurity-medical-devices-frequently-asked-questions-faqs)
- [Antonakakis et al., Understanding the Mirai Botnet (USENIX Security 2017)](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf)
- [CISA: Heightened DDoS Threat Posed by Mirai and Other Botnets (2016)](https://www.cisa.gov/news-events/alerts/2016/10/14/heightened-ddos-threat-posed-mirai-and-other-botnets)
- [CISA ICSA-20-168-01: Treck TCP/IP Stack (Ripple20)](https://www.cisa.gov/news-events/ics-advisories/icsa-20-168-01)
- [CERT/CC VU#257161: Treck IP stacks contain multiple vulnerabilities](https://www.kb.cert.org/vuls/id/257161)
- [CISA ICSMA-17-241-01: Abbott (St. Jude) pacemaker vulnerabilities](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-17-241-01)
- [CISA ICSMA-19-178-01: Medtronic MiniMed 508 and Paradigm insulin pumps](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-19-178-01)
- [CISA ICSA-15-260-01: Harman-Kardon Uconnect vulnerability](https://www.cisa.gov/news-events/ics-advisories/icsa-15-260-01)
- [NHTSA RQ15-004 closing resume: Uconnect recall 15V-461](https://static.nhtsa.gov/odi/inv/2015/INCLA-RQ15004-9129.PDF)
- [The Record: FTC fines security camera firm Verkada (September 2024)](https://therecord.media/verkada-security-camera-fined-3-million-ftc)
- [SEC Consult: House of Keys (2015)](https://sec-consult.com/blog/detail/house-of-keys-industry-wide-https)
- [CERT/CC VU#566724: embedded devices use non-unique certificates and SSH keys](https://www.kb.cert.org/vuls/id/566724)
- [CERT/CC VU#941987: Apple SecureROM (checkm8)](https://www.kb.cert.org/vuls/id/941987)
- [Espressif ESP-IDF: Secure Boot v2](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html)
- [Espressif ESP-IDF: Over The Air Updates (app rollback, anti-rollback)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html)
- [Raspberry Pi RP2350 datasheet (security chapter)](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)
- [European Commission: Radio Equipment Directive (RED) and its cybersecurity delegated act](https://single-market-economy.ec.europa.eu/sectors/electrical-and-electronic-engineering-industries-eei/radio-equipment-directive-red_en)
- [MCUboot design document](https://docs.mcuboot.com/design.html)
- [RFC 9019: A Firmware Update Architecture for Internet of Things](https://www.rfc-editor.org/rfc/rfc9019.html)
