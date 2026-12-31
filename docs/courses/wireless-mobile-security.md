# Wireless and mobile security

Wi-Fi from WEP to WPA3, KRACK and evil twins, and Bluetooth pairing and KNOB. Then the iOS and Android security models, storage and TLS bugs in mobile apps, MDM, and zero-click spyware.

Security · Core · 18 lessons · about 205 minutes · https://devdump.katkode.com/courses/wireless-mobile-security

Why it matters: Wi-Fi, Bluetooth and phone platform security, from KRACK and BlueBorne to zero-click spyware.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md), [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md)

## What you will learn

- Explain why WEP failed, and walk through the WPA2 4-way handshake from passphrase to PMK to PTK
- Compute WPA2's PMK, and explain why a captured handshake allows offline guessing but WPA3-SAE does not
- Configure WPA2/WPA3-Enterprise clients to check the RADIUS server, and detect rogue APs and evil twins
- Explain KRACK, FragAttacks, KNOB and BlueBorne at the level of the advisories, with their fixes
- Describe the iOS and Android security models layer by layer, including permissions and least privilege
- Find and fix insecure storage, hardcoded secrets and broken certificate validation in Kotlin and Swift apps
- Explain how zero-click chains work, and how Lockdown Mode, MVT and tracker alerts help defenders

## Lesson 1: Why wireless is different: a medium anyone in range can hear

On a wired network, an attacker has to get a cable into a port. On a wireless network, the signal leaves the building by itself. Every frame your laptop sends is a radio transmission. Any receiver in range hears it, wanted or not. That one fact, a **shared medium**, explains most of this course. Wi-Fi security is mostly about two goals: make overheard frames useless, and make forged frames detectable.

A small example: Ana sits in a cafe and joins the network `CafeLab`. Bo sits in a car outside with a laptop. Bo does not need to join anything to receive Ana's frames, because the radio waves reach the car anyway. Can Bo *read* those frames? That depends entirely on the encryption, which is the topic of lessons 2 to 7.

First, some vocabulary. **Wi-Fi** is the Wi-Fi Alliance's brand for products that implement **IEEE 802.11**. IEEE 802.11 is the wireless LAN standard from the IEEE (Institute of Electrical and Electronics Engineers). The parts:

- An **access point** (AP) is the base station that bridges radio clients onto the wired network. The standard calls a client device a **station** (STA).
- The **SSID** (service set identifier) is the network's human-readable name, such as `CafeLab`. The **BSSID** (basic service set identifier) is the MAC address of one AP radio. So one SSID served by five APs has five BSSIDs.
- Frames come in three kinds. **Data** frames carry your traffic. **Management** frames run the network: beacons that announce an SSID, association and deauthentication. **Control** frames handle the radio channel.

**Monitor mode.** A normal Wi-Fi adapter filters what it gives to the operating system: only frames addressed to this machine, plus broadcasts. The Wireshark project's [WLAN capture guide](https://wiki.wireshark.org/CaptureSetup/WLAN) explains how to see more. To see other stations' traffic, or management and control frames, you must put the adapter into **monitor mode** (also called rfmon mode). Monitor mode switches that filter off and delivers every frame the radio receives. Defenders use the same mode in wireless sensors and site surveys.

The consequence for defence is stark. NIST SP 800-153 is the US National Institute of Standards and Technology's guide to securing wireless LANs. It notes that **passive attacks** only listen and transmit nothing, so "there is nothing for an organization to monitor electronically". You cannot detect eavesdropping. You can only make eavesdropping pointless.

**How far does the signal go?** Further than the walls suggest, and the listener decides how far. Radio engineers reason in **decibels** (dB). The decibel is a logarithmic scale where each 10 dB is a factor of 10 in power. Engineers give power in **dBm** (decibels relative to one milliwatt, so 20 dBm is 100 mW). They give antenna gain in **dBi** (decibels relative to an ideal antenna that radiates equally in every direction).

To get the received power, start with the transmitter's power. Add the antenna gains, then subtract the **path loss** along the way. In empty space, the loss follows the free-space formula in ITU-R Recommendation [P.525](https://www.itu.int/rec/R-REC-P.525/en), the radio standard of the International Telecommunication Union. The loss grows by 6 dB every time the distance doubles. An attacker cannot change your transmitter. But they can add receive gain with a directional antenna, and every dB of gain adds distance.

$$
L_{\text{fs}} = 32.4 + 20\log_{10} f_{\text{MHz}} + 20\log_{10} d_{\text{km}} \quad \text{dB}
$$
*Free-space path loss from ITU-R P.525. Received power in dBm = transmit power + antenna gains - loss.*

```
import math

def fspl_db(f_mhz, d_km):
    # Free-space path loss, ITU-R P.525: 32.4 + 20 log10(f) + 20 log10(d)
    return 32.4 + 20 * math.log10(f_mhz) + 20 * math.log10(d_km)

def max_range_km(tx_dbm, rx_gain_dbi, sensitivity_dbm, f_mhz=2437):
    budget = tx_dbm + rx_gain_dbi - sensitivity_dbm   # loss we can afford
    return 10 ** ((budget - 32.4 - 20 * math.log10(f_mhz)) / 20)

print(f"loss at 100 m: {fspl_db(2437, 0.1):.1f} dB")
for gain in (0, 15):   # laptop antenna vs a directional antenna
    print(f"gain {gain:2d} dBi: {max_range_km(20, gain, -90):.1f} km in free space")

# loss at 100 m: 80.1 dB
# gain  0 dBi: 3.1 km in free space
# gain 15 dBi: 17.5 km in free space
```
*Run with Python 3. The code states its assumptions: a 20 dBm transmitter on channel 6 (2437 MHz), and a receiver that can decode down to -90 dBm. Free space is an upper bound. Walls and bodies cut real range sharply, but the gain still adds directly.*

**Animation: Received signal vs distance, and what antenna gain buys**
1. With a laptop's ordinary antenna (0 dBi here) the free-space signal stays above the assumed -90 dBm decode limit out to about 3 km. Real buildings absorb much of that.
2. A 15 dBi directional antenna lifts the whole curve by 15 dB. The crossing point moves out by a factor of about 5.6 (10 to the power 15/20). The defender did nothing different.
3. Takeaway: your network's reach is set by the best receiver in the area, not by where your office walls are.

**Two things that are not security.** In 2001, William Arbaugh and colleagues at the University of Maryland published [Your 802.11 Wireless Network has No Clothes](https://www.cs.umd.edu/~waa/wireless.pdf). They showed two failures:

- "Closed" networks fail, because management messages carry the SSID in the clear.
- MAC address allow-lists fail, because MAC addresses "MUST appear in the clear even when WEP is enabled". An attacker sniffs a permitted address and uses it.

Hiding the SSID and filtering MACs are still common advice. Neither control survives a listener in monitor mode.

> **key:** Wireless security starts from one assumption. An attacker in radio range receives every frame, and can transmit frames of their own. Only cryptography changes what they can do from that position: encryption, plus authentication of every frame and of the network itself.

**Quiz:** Your office network hides its SSID and allows only a list of known MAC addresses. A visitor in the car park runs a laptop in monitor mode. What do these two controls stop?
A. Both stop the visitor from joining, because the SSID is secret
B. Neither: legitimate clients send the SSID in management frames, and permitted MAC addresses travel in the clear, ready to copy
C. MAC filtering stops them, hiding the SSID does not
D. They stop eavesdropping but not joining

*Answer:* B. Neither: legitimate clients send the SSID in management frames, and permitted MAC addresses travel in the clear, ready to copy. Arbaugh and colleagues showed that both controls fail against a passive listener. Clients reveal the SSID when they associate. Every frame carries source MAC addresses unencrypted. Use real authentication (WPA3 or 802.1X) instead.

**Quiz:** Why can a wireless intrusion detection system not alert on someone who quietly records your Wi-Fi traffic?
A. Because a passive receiver transmits nothing, so there is no signal to detect
B. It can: every receiver sends an acknowledgement
C. Because recording requires joining the network first
D. Because monitor mode is illegal

*Answer:* A. Because a passive receiver transmits nothing, so there is no signal to detect. NIST SP 800-153 makes this point. Passive attacks only intercept radio transmissions, so there is nothing to monitor. Defences against eavesdropping are cryptographic, not detective.

## Lesson 2: WEP: how a 24-bit IV broke Wi-Fi's first encryption

The original 802.11 standard (1997) protected data with **WEP**, Wired Equivalent Privacy. The name states the goal: privacy equal to a cable. WEP failed so completely that its failure is the best introduction to this topic. The failure explains why every later design looks the way it does.

WEP used **RC4**, a **stream cipher**. A stream cipher turns a key into a long pseudorandom **keystream**. It then combines the keystream with the plaintext using **XOR** (exclusive or). In XOR, an output bit is 1 when the two input bits differ. So if you XOR the same keystream in a second time, you remove it again.

Every station on the network shared one secret WEP key: 40 bits in the standard, and 104 bits in common vendor extensions. A stream cipher must never reuse a keystream, so WEP added a per-frame **initialization vector** (IV): a 24-bit value sent in the clear. WEP prepended the IV to the secret key to form the RC4 key for that frame. NIST SP 800-97 sums it up: "a 104-bit WEP key with a 24-bit IV becomes a 128-bit RC4 key".

**Flaw 1: 24 bits are too few.** There are only $2^{24}$ IVs, about 16.8 million. Once an IV repeats, the keystream repeats, as with a reused one-time pad. A one-time pad XORs a random key as long as the message. It is unbreakable only if that key is never reused.

If you XOR two ciphertexts made with the same keystream, the keystream cancels. The result is the XOR of the two plaintexts. Network traffic is full of predictable headers, so one known plaintext reveals the other. NIST SP 800-97 notes that a busy network exhausts a sequential IV space "in a few hours". With random IVs, the birthday paradox gives a 50% chance of a repeat after about $2^{12}$ frames.

```
import math

IVS = 2 ** 24                      # WEP's IV is 24 bits

def p_repeat(frames):
    # birthday bound: chance that at least two random IVs are equal
    return 1 - math.exp(-frames * (frames - 1) / (2 * IVS))

for n in (1_000, 5_000, 10_000, 20_000):
    print(f"{n:>6} frames: {p_repeat(n):.3f}")
print("50% point:", round(math.sqrt(2 * math.log(2) * IVS)), "frames")
print("counter wraps after", round(IVS / 1000 / 3600, 1), "hours at 1,000 frames/s")

#   1000 frames: 0.029
#   5000 frames: 0.525
#  10000 frames: 0.949
#  20000 frames: 1.000
# 50% point: 4823 frames
# counter wraps after 4.7 hours at 1,000 frames/s
```
*Computed with Python 3. 4,823 frames is a few seconds of traffic on a busy network.*

**Animation: Same IV, same keystream: the XOR cancels it**
1. Toy bytes computed with Python (the keystream is made up, not real RC4 output). Frame 1 encrypts the ASCII text 'GET ' and frame 2 encrypts 'PUT ', both with the keystream for IV 7.
2. The listener never sees the keystream, but XORs the two ciphertexts it did capture. Because both used the same keystream, it cancels out: 7d XOR 6a = 17, and so on.
3. c1 XOR c2 equals p1 XOR p2, and zeros show where the plaintexts match. Guess p1 = 'GET ' (a common header) and XOR it in: out comes 'PUT ', plus the keystream for IV 7, enough to forge frames with that IV.

**Flaw 2: the integrity check was not cryptographic.** WEP appended a CRC-32 checksum (cyclic redundancy check, an error-detecting code) and encrypted it. SP 800-97 explains why this design fails. CRC-32 is linear, so an attacker knows which checksum bits flip when message bits flip. In the words of SP 800-97, "bit flipping survives the encryption process". An attacker could modify frames in flight, and nobody would detect the change.

**Flaw 3: RC4's key schedule leaks the key.** In 2001, the cryptographers Scott Fluhrer, Itsik Mantin and Adi Shamir published the FMS attack. WEP placed the public IV in front of the secret key. They showed that with this layout, certain "weak" IVs make the first keystream byte leak key bytes.

In 2002, Adam Stubblefield, John Ioannidis and Aviel Rubin turned the attack into a [practical key recovery](https://www.ndss-symposium.org/ndss2002/using-fluhrer-mantin-and-shamir-attack-break-wep/). Later, Erik Tews, Ralf-Philipp Weinmann and Andrei Pyshkin [recovered a 104-bit key](https://eprint.iacr.org/2007/120) from fewer than 40,000 frames. They succeeded in half of their runs, and gathered the frames in under a minute.

> **warn:** A longer WEP key does not help. SP 800-97 says the technique "has known flaws that are not mitigated by longer keys". The problems are the tiny IV, the linear checksum and RC4's key schedule. None of them depend on key length. If a device only supports WEP, treat its traffic as unencrypted and isolate the device.

**Defender view.**

- Prevention is simple: allow no WEP and no TKIP anywhere. (TKIP is WEP's stopgap successor, covered in lesson 3.)
- Detection: a wireless sensor or a site survey lists every BSSID and its security mode. Any WEP network is a finding.
- Response: replace the device, or isolate it on its own VLAN behind a firewall. Run sensitive traffic over TLS or a VPN.

**Quiz:** Two WEP frames use the same IV and the same shared key. What does an eavesdropper gain if they XOR the two ciphertexts?
A. The CRC-32 values of both frames, but nothing else
B. The shared WEP key directly
C. The XOR of the two plaintexts, because the identical keystreams cancel
D. Nothing, because the IV is encrypted

*Answer:* C. The XOR of the two plaintexts, because the identical keystreams cancel. The same IV plus the same key gives the same RC4 keystream. XORing the ciphertexts removes the keystream and leaves p1 XOR p2. One guessed plaintext then reveals the other plaintext and the keystream itself.

**Quiz:** A vendor offers 'WEP-256' with a 232-bit secret key. Does this fix WEP?
A. Partly: it fixes IV reuse but not bit flipping
B. No: the 24-bit IV still repeats, CRC-32 is still linear, and the key-schedule attacks still apply
C. Yes, as long as the IV is random
D. Yes, the key is now too long to brute force

*Answer:* B. No: the 24-bit IV still repeats, CRC-32 is still linear, and the key-schedule attacks still apply. None of WEP's three structural flaws depend on the key length. NIST SP 800-97 says exactly this about longer WEP keys.

## Lesson 3: WPA2: from passphrase to PMK to the 4-way handshake

The IEEE wrote a proper fix: the **802.11i** amendment. While that work went on, the Wi-Fi Alliance published **WPA** (Wi-Fi Protected Access) in October 2002. The Wi-Fi Alliance is the industry group that certifies Wi-Fi products. Per NIST SP 800-97, WPA was a subset of the 802.11i draft, designed to run on existing hardware. Its cipher, **TKIP** (Temporal Key Integrity Protocol), still used RC4. But TKIP added per-packet keys and a real message integrity check.

When the IEEE ratified 802.11i, the Alliance named compliant products **WPA2**. WPA2's cipher is **CCMP** (Counter Mode with CBC-MAC Protocol). CBC-MAC is an integrity tag computed with the cipher. CCMP uses **AES**, the Advanced Encryption Standard block cipher. CCMP is **authenticated encryption**: it hides each frame and attaches a tag that reveals any change to the frame.

WPA2 has two ways to get the shared starting secret. In **WPA2-Personal** (also called PSK, pre-shared key), everyone types the same passphrase. In **WPA2-Enterprise**, each user logs in through 802.1X (lesson 5).

**Step 1: passphrase to PMK.** The root secret of a session is the **PMK** (Pairwise Master Key: pairwise because it belongs to one client and one AP). In PSK mode, the PMK comes straight from the passphrase. hostapd is the open-source AP software used by Linux and Android hotspots. Its configuration file says the passphrase is 8 to 63 characters. It also says that "this conversion uses SSID so the PSK changes when ASCII passphrase is used and the SSID is changed".

The mapping is **PBKDF2** (Password-Based Key Derivation Function 2). PBKDF2 is a deliberately slow function that turns a password into a key by repeating a keyed hash many times. WPA2 runs PBKDF2 with these settings:

- HMAC-SHA1 (a keyed hash built on SHA-1) as the hash.
- The SSID as the **salt**: an extra input, so one password gives different keys on different networks.
- 4,096 iterations.

```
import hashlib, time

def wpa2_pmk(passphrase: str, ssid: str) -> bytes:
    # IEEE 802.11 passphrase-to-PSK mapping (same call as wpa_passphrase.c):
    # PBKDF2 with HMAC-SHA1, the SSID as salt, 4096 iterations, 32 bytes out
    return hashlib.pbkdf2_hmac("sha1", passphrase.encode(), ssid.encode(), 4096, 32)

print(wpa2_pmk("password", "IEEE").hex())        # test vector in hostap's self-tests
print(wpa2_pmk("sunshine1", "CafeLab").hex())     # toy home network
print(wpa2_pmk("sunshine1", "CafeLab2").hex())    # same password, other SSID

n = 200
t = time.perf_counter()
for i in range(n):
    wpa2_pmk(f"guess{i}", "CafeLab")
per = (time.perf_counter() - t) / n
print(f"{per * 1000:.2f} ms per passphrase on one CPU core, about {1 / per:,.0f} per second")

# f42c6fc52df0ebef9ebb4b90b38a5f902e83fe1b135a70e23aed762e9710a12e
# 3d523aabde1cbd76bb2b378edc2e225464cf0db18ade2ac17d59be8d412b4c9b
# 882f0ba34935af1a3208a25260ca51aff9f6124e17e8f557107d6100dc628a99
# 0.54 ms per passphrase on one CPU core, about 1,867 per second
```
*Real output on the author's laptop (timing varies by machine). The first line matches the passphrase test vector in hostap's crypto module tests. A change to only the SSID gives a completely different PMK.*

**Step 2: PMK to session keys.** In PSK mode, every client already shares the PMK with the AP, so the PMK does not encrypt traffic directly. Instead, the two sides run the **4-way handshake** each time a client joins. The handshake derives a fresh **PTK** (Pairwise Transient Key: transient because it lasts one session). Each side contributes a 32-byte random number:

- the AP's **ANonce** (authenticator nonce)
- the client's **SNonce** (supplicant nonce)

In 802.1X terms, the AP is the authenticator and the client is the supplicant. wpa_supplicant's source documents the derivation in `wpa_pmk_to_ptk`:

$$
\text{PTK} = \text{PRF}\big(\text{PMK},\ \text{``Pairwise key expansion''},\ \min(AA,SPA)\,\|\,\max(AA,SPA)\,\|\,\min(AN,SN)\,\|\,\max(AN,SN)\big)
$$
*AA and SPA are the AP's and client's MAC addresses. AN and SN are the two nonces. PRF is a pseudorandom function built on HMAC. Both sides sort with min and max, so they compute the same input.*

Each side then splits the PTK into three keys. The KRACK paper by Mathy Vanhoef and Frank Piessens (KU Leuven) describes them:

- The **KCK** (Key Confirmation Key) computes a **MIC** on handshake messages.
- The **KEK** (Key Encryption Key) encrypts keys sent inside the handshake.
- The **TK** (Temporal Key) encrypts actual data frames with CCMP.

A **MIC** (Message Integrity Check) is a short tag computed from the message and a secret key. Nobody without the key can forge a MIC. Cryptographers call it a message authentication code, which is a different MAC from a MAC address.

Broadcast traffic uses a separate **GTK** (Group Temporal Key). The AP hands the GTK to each client inside message 3. Every message carries a **replay counter**, so the receiver can reject old messages.

**Animation: The WPA2 4-way handshake**
1. Both sides already hold the PMK (from the passphrase, or from 802.1X in Enterprise mode). The AP starts: message 1 carries its fresh ANonce and replay counter r. It is the only message with no MIC.
2. The client now has both nonces and both MAC addresses, so it derives the PTK. It sends its SNonce, protected by a MIC computed with the new KCK. This proves to the AP that the client knows the PMK.
3. The AP derives the same PTK and checks the MIC. Message 3 proves the AP also knows the PMK (its own MIC) and delivers the GTK encrypted under the KEK. Replay counter is now r+1.
4. The client acknowledges with message 4 and installs the keys; the AP installs the PTK when message 4 arrives. Data frames are now encrypted with the TK under CCMP.

> **key:** Messages 1 and 2 move the nonces. Messages 3 and 4 deliver the group key and confirm the keys. That confirmation is also how the handshake protects against downgrades. The PMK itself never crosses the air, but everything else that goes into the PTK does.

**Predict:** Two people on the same WPA2-Personal network both know the passphrase. One of them records the other's 4-way handshake. Can they decrypt the other person's traffic?

*Answer:* Yes. The PMK depends only on the passphrase and SSID, and both people know them. The other inputs to the PTK are two nonces and two MAC addresses. Messages 1 and 2 sent those inputs in the clear. So anyone who holds the passphrase and captured the handshake can compute that session's PTK.

The Wireshark project's [decryption guide](https://wiki.wireshark.org/HowToDecrypt802.11) relies on exactly this. Give Wireshark the passphrase and SSID, and it decrypts any session whose four handshake messages are in the capture. A shared passphrase means shared confidentiality among everyone who knows it. WPA3 changes this (lesson 6).

**Quiz:** In WPA2-Personal, which inputs to a client's PTK travel over the air in the clear during the 4-way handshake?
A. Only the GTK
B. None; all are encrypted
C. Only the PMK
D. Both nonces and both MAC addresses

*Answer:* D. Both nonces and both MAC addresses. The ANonce and SNonce are in messages 1 and 2. MAC addresses are in every frame header. Only the PMK stays secret. That is why the strength of the passphrase is everything in PSK mode.

**Quiz:** Why does the client's message 2 carry a MIC?
A. To prove to the AP that the client knows the PMK, using the KCK derived from it
B. To carry the GTK
C. To reset the replay counter
D. To encrypt the SNonce

*Answer:* A. To prove to the AP that the client knows the PMK, using the KCK derived from it. Only someone who knows the PMK can derive the right KCK and compute a MIC that the AP accepts. That MIC is the client's half of mutual authentication. Message 3's MIC is the AP's half.

## Lesson 4: Why a captured handshake allows offline password guessing

Lesson 3 ended with a worrying fact. In WPA2-Personal, every input to the PTK except the passphrase travels in the clear. Now turn that fact around. Someone who does *not* know the passphrase records one client joining. They now hold the SSID, both MAC addresses, both nonces, and message 2 with its MIC.

The MIC is a yes or no answer to the question "was this the passphrase?". The attacker can ask that question as often as they like. They ask on their own computers, and they never talk to the network again.

This attack is **offline guessing**. The attacker holds something that can check a guess (a **verifier**). They test guesses on their own hardware as fast as the hardware allows. Your side sees no lockout and no log entry. Stolen password hashes face the same attack.

**Animation: One captured handshake becomes a guess-checking oracle**
1. Simplified concept view. One recorded join gives a listener the SSID, both MAC addresses, both nonces and message 2 with its MIC. Only the passphrase behind them is secret.
2. Each candidate passphrase must first pass through PBKDF2 with the SSID as salt and 4,096 iterations, the step from lesson 3 that is deliberately slow.
3. That candidate PMK, plus the recorded nonces and MAC addresses, gives a candidate PTK and its KCK, exactly as both real parties computed theirs.
4. The KCK recomputes message 2's MIC. A wrong passphrase gives a different MIC; the right one reproduces it. The recording answers yes or no to any guess.
5. The access point takes no part: no lockout, no log, no rate limit. Only the size of the passphrase space and the cost of each guess set how long this takes (next figure).

How long does offline guessing take? The time depends on only two numbers: how many passphrases are possible, and how fast the attacker tests them. We measure the size of the space in **bits of entropy**. A passphrase chosen uniformly at random from $N$ possibilities has $\log_2 N$ bits. Some examples:

- Eight random digits give $10^8$, about 26.6 bits.
- Eight random lowercase letters give $26^8$, about 37.6 bits.
- Four words picked at random from a 7,776-word list give about 51.7 bits. The list has $6^5$ words, so five dice rolls pick one word.
- Ten random letters and digits give about 59.5 bits.

The attacker's speed is the assumption you must state. Our one CPU core managed about 1,900 guesses per second. Graphics cards and rented clusters do far more. The plot lets you slide that number.

**Animation: Days to try every passphrase, by entropy and attacker speed**
1. At 1,000 guesses per second (10^3, about one CPU core) 8 random digits fall in about 1.2 days and 8 random lowercase letters take about 6.6 years. Average time to success is half of these.
2. At an assumed 100,000 per second (10^5), 8 digits take 17 minutes and 8 lowercase letters 24 days. 4 random words still need over 1,000 years.
3. At an assumed 10 million per second (10^7) 8 lowercase letters fall in under 6 hours. 10 random letters and digits still need about 2,700 years. Each extra bit doubles the attacker's work.
4. Real passphrases are not random: people pick words, names and patterns, which attackers try first. A human-chosen 12-character phrase can sit far to the left of where its length suggests.

**Why the SSID salt only half helps.** A salt stops one precomputed table from working against every network. A precomputed table lists passwords and their derived keys. An attacker computes the table once in advance and reuses it against every target.

But the WPA2 salt is the SSID, not a random value. Two networks with the same name and the same passphrase have the same PMK. So a table computed once for a very common network name works against every network that kept that name. A new name, instead of the factory default, costs nothing and removes that shortcut.

**What PBKDF2's 4,096 iterations add.** Each guess costs 4,096 HMAC computations instead of one. That factor is a constant, fixed when the standard was written, while hardware keeps getting faster. A constant factor does not change the shape of the curve above.

**WPS skips the passphrase entirely.** WPS (Wi-Fi Protected Setup) has a PIN mode. It checks an 8-digit PIN in two halves, and the last digit is a checksum. So [CERT/CC VU#723755](https://www.kb.cert.org/vuls/id/723755) counts at most 11,000 online tries. After those tries, the AP hands over the network password. Turn WPS PIN off.

> **warn:** A new passphrase does not protect recordings already made. Suppose someone later guesses an old passphrase. They can replay every handshake recorded under that passphrase into the PTK computation. With WPA2-Personal, the passphrase protects the past as well as the future.

**Defender view.**

*Prevent:* use a long, randomly generated passphrase. NIST SP 800-97 says the passphrase "must be a long and complex, possibly randomly generated" value. Better, move to WPA3-SAE (lesson 6), which removes the offline oracle. Or move to WPA2/WPA3-Enterprise (lesson 5), where each user has their own credentials and session keys.

*Detect:* you cannot see the recording itself, and sometimes there is nothing else to see. The 2018 [PMKID technique](https://hashcat.net/forum/thread-7717.html) gets a guess-checking value from a single frame. Many APs send that frame to anyone who starts to join. The technique needs no client and no disconnection.

An attacker sometimes does need a client's handshake. In that case, watch for bursts of disconnections that force clients to rejoin. Also watch for unknown radios that advertise your SSID (lesson 8).

*Respond:* if people outside the intended group may know a passphrase, rotate the passphrase. Treat past traffic on that network as readable.

**Quiz:** An attacker has recorded one WPA2-Personal handshake. Which defence slows their offline guessing?
A. Turning on the AP's lockout after 5 failed logins
B. Hiding the SSID
C. Having chosen a passphrase with many more bits of randomness
D. Rebooting the AP

*Answer:* C. Having chosen a passphrase with many more bits of randomness. Offline guessing never touches the AP. So lockouts and reboots do nothing, and the SSID is already in the recording. Only two things set the attacker's time: the size of the space the passphrase was drawn from, and the cost of each guess.

**Quiz:** Why is a network with the router's factory default name slightly easier to attack than a uniquely named one, even with the same passphrase strength?
A. Default names disable encryption
B. The SSID is the PBKDF2 salt, so work precomputed for that common name can be reused across all networks with that name
C. Default names use WEP
D. It is not; the SSID has no effect on the PMK

*Answer:* B. The SSID is the PBKDF2 salt, so work precomputed for that common name can be reused across all networks with that name. The PMK depends on both the passphrase and the SSID. When many networks share an SSID, an attacker can spread the cost of precomputation across all of them. Salts were meant to prevent exactly that problem.

## Lesson 5: WPA2-Enterprise: 802.1X, EAP and the certificate check that matters

Lesson 4's problem was one shared secret for everyone. **WPA2-Enterprise** (and WPA3-Enterprise) gives each user their own credentials and each session its own PMK. You met the machinery in network-attacks-defenses:

- **IEEE 802.1X** is port-based access control. The authenticator (here the AP) blocks a device until a **RADIUS** server says yes.
- **EAP** (Extensible Authentication Protocol) carries the actual login method between the device and that server.

On Wi-Fi, a successful EAP run produces key material that becomes the PMK. Then the same 4-way handshake from lesson 3 runs on top.

The EAP methods you will meet:

- **EAP-TLS**: both sides present certificates. There is no password at all.
- **PEAP** (Protected EAP) and **EAP-TTLS** (Tunneled TLS): the server presents a certificate, and the two sides build a TLS tunnel. Inside the tunnel, the user sends a password-based login such as **MSCHAPv2** (Microsoft's challenge-response protocol, version 2).

**The pitfall: the client must check who it is talking to.** In PEAP and TTLS, the *only* thing that authenticates the network to the user is the RADIUS server's certificate. A server proves who it is with a **certificate**: a signed statement that binds its name to its public key. The signer is a **certification authority** (CA). A CA is an organisation that the client already trusts to vouch for names. Operating systems ship with many CAs preinstalled.

NIST SP 800-97 describes the trap. Clients are commonly configured "to accept certificates signed by any certification authority" they trust, and many CAs come preinstalled. An attacker then sets up an AP with your SSID and a valid certificate from any of those CAs. Clients associate and hand over their login exchange.

The wpa_supplicant documentation is blunter about the empty case: "If ca_cert and ca_path are not included, server certificate will not be verified. This is insecure".

The fix in SP 800-97 is two controls together:

- Trust only the CA that signed your RADIUS certificate.
- Check the server's name.

**Animation: PEAP without a server name check: the user logs in to the wrong server**
1. Simplified. An attacker in the lobby broadcasts SSID CorpNet with an 802.1X configuration, using a certificate from a public CA for a domain they own. The laptop's profile trusts any public CA and checks no name.
2. The laptop starts PEAP. The fake server presents its certificate. It chains to a trusted public CA, so a misconfigured client accepts it.
3. Inside a tunnel that ends at the attacker, the laptop runs its MSCHAPv2 exchange. The attacker records the challenge and response. Known MSCHAPv2 weaknesses let them recover Ana's credentials from it, however strong the password is.
4. Correct profile: trust only the company CA and require the name radius.corp.example. The fake certificate fails both checks and the laptop aborts before sending any credential.
5. At work, the real server presents radius.corp.example signed by the company CA. Checks pass, the login runs inside a tunnel to the right server, and a per-user PMK results.

```
# Vulnerable: no CA and no server name, so the server certificate is not verified
network={
    ssid="CorpNet"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="ana@corp.example"
    password="correct horse battery staple"
    phase2="auth=MSCHAPV2"
}

# Fixed: certificates instead of a password, our CA only, exact server name,
# and protected management frames required
network={
    ssid="CorpNet"
    key_mgmt=WPA-EAP-SHA256
    ieee80211w=2
    eap=TLS
    identity="ana@corp.example"
    ca_cert="/etc/cert/corp-root-ca.pem"
    domain_match="radius.corp.example"
    client_cert="/etc/cert/ana.pem"
    private_key="/etc/cert/ana.key"
}
```
*`wpa_supplicant.conf`, the Linux and Android Wi-Fi client. `ca_cert`, `domain_match` (full-name match; `domain_suffix_match` allows subdomains) and `ieee80211w` are documented options. Laptops and phones expose the same two checks as 'CA certificate' and 'domain' fields, or through MDM profiles.*

**Why EAP-TLS is the better choice.** Consider a misconfigured client that uses PEAP-MSCHAPv2. The client hands the fake server its MSCHAPv2 exchange. Microsoft's [2012 advisory](https://learn.microsoft.com/en-us/security-updates/securityadvisories/2012/2743314) warns that published tools turn captured MSCHAPv2 traffic into the user's credentials. So a strong password does not help.

With EAP-TLS, the client proves itself with a private key that never leaves the device. So a fake server learns nothing reusable. Certificates need a PKI (public key infrastructure: the CA and the processes around it). That is why organisations usually issue certificates through device management (lesson 16).

**Defender view.** Push Wi-Fi profiles from MDM (mobile device management) with the CA and server name pinned. Then users never see a "trust this certificate?" prompt that they could click through. On the RADIUS server, log every authentication with the client MAC, the user and the AP.

Suppose a user authenticates successfully, but their laptop also appears in WIDS (wireless intrusion detection system) alerts near an unknown AP (lesson 8). That pattern is a lead worth following.

**Quiz:** A company uses PEAP-MSCHAPv2. Laptops trust the operating system's whole CA store and have no server name configured. An attacker has a public certificate for their own domain. What can the attacker do?
A. Set up an AP with the company SSID and receive users' MSCHAPv2 exchanges inside a tunnel that ends at the attacker
B. Decrypt the company's past traffic
C. Only cause a denial of service
D. Nothing; PEAP encrypts everything

*Answer:* A. Set up an AP with the company SSID and receive users' MSCHAPv2 exchanges inside a tunnel that ends at the attacker. The client accepts any certificate that chains to a trusted CA. So the client happily completes the TLS tunnel to the attacker. NIST SP 800-97 describes this exact scenario and its fix: a specific CA plus a server name check.

**Quiz:** Which two client settings together implement SP 800-97's advice for EAP server validation in wpa_supplicant?
A. identity and password
B. eap=MD5 and phase2
C. ssid and psk
D. ca_cert pointing to the company CA, and domain_match (or domain_suffix_match) naming the RADIUS server

*Answer:* D. ca_cert pointing to the company CA, and domain_match (or domain_suffix_match) naming the RADIUS server. ca_cert limits trust to your CA. domain_match checks the certificate's name. Either setting alone leaves a gap. A CA alone accepts any certificate that CA issued. A name alone accepts any CA.

## Lesson 6: WPA3: SAE, protected management frames and Enhanced Open

**WPA3** is the Wi-Fi Alliance's successor to WPA2. Per the Dragonblood paper, WPA3 is a certification that mandates existing protocols instead of defining new ones. Its Personal mode replaces the front end of the PSK handshake with **SAE**, Simultaneous Authentication of Equals.

The name says "equals" because there are no fixed client and server roles. RFC 7664 notes that either party may start the exchange, and both may run it simultaneously. SAE is the Wi-Fi version of **Dragonfly**. Dragonfly is a password-authenticated key exchange that Dan Harkins designed in 2008. It was later published as RFC 7664.

The goal of SAE is in RFC 7664's definition of resistance to dictionary attack: "any advantage an adversary can gain must be directly related to the number of interactions she makes with an honest protocol participant and not through computation".

In plain terms, a recording of an SAE exchange gives an eavesdropper nothing to test guesses against. To try a password, the eavesdropper must attempt a real handshake with the AP. Each attempt tests one guess. The AP can see these attempts and rate-limit them.

Here is how SAE works, at concept level. Each side mixes the password into a fresh elliptic-curve **Diffie-Hellman** exchange. "Elliptic-curve" means that the maths uses points on a mathematical curve, which allows short keys.

Diffie-Hellman is [named](https://www.rfc-editor.org/rfc/rfc2631) after Whitfield Diffie and Martin Hellman. Each party picks a random secret and sends a public value derived from that secret. Both parties compute the same shared key, but a listener cannot.

In each SAE run, a side picks new random secrets. It sends a **commit**: values derived from the password and those secrets. Then it sends a **confirm**, which proves that it computed the same key.

The messages on the air depend on random secrets that the eavesdropper never sees. So the eavesdropper cannot check a wrong guess against them. The resulting PMK is different for every connection.

The Wireshark guide notes the practical result: in WPA3 "a different PMK is used for each connection in order to achieve forward secrecy". So a person who knows the password and captures a handshake can no longer decrypt the traffic. In lesson 3's predict question, those two things were enough.

**Animation: What an eavesdropper can test: WPA2-PSK vs WPA3-SAE**
1. WPA2-PSK: the PMK is a fixed function of passphrase and SSID, and the MIC on the air is keyed from it. That makes the recording a verifier.
2. The eavesdropper takes the recording home and tests guesses at hardware speed, as in lesson 4.
3. WPA3-SAE: the password is folded into a Diffie-Hellman exchange with fresh secrets on both sides. The eavesdropper records the commit and confirm messages too.
4. But those messages cannot confirm or refute a guess without the secret random values. The only way to test a password is to run SAE with the real AP, one try at a time, visibly.

**Dragonblood: implementations and transitions matter.** In April 2019, Mathy Vanhoef (then at NYU Abu Dhabi) and Eyal Ronen (Tel Aviv University) published [Dragonblood](https://wpa3.mathyvanhoef.com/). The paper found two classes of problem:
- **Downgrade.** In **transition mode**, an AP accepts both WPA3-SAE and WPA2-PSK with the same password, so older clients still work. An attacker can set up a rogue copy that offers only WPA2. WPA3-capable clients connect to the copy and leave a WPA2 handshake. The attacker can guess the password from that handshake offline, exactly as in lesson 4.
- **Side channels.** RFC 7664 calls the original way of turning a password into a curve point **hunting and pecking**. The method keeps trying candidate values until one lands on the curve. The number of loops depends on the password. So timing and cache behaviour leak information that narrows the password.

The paper's proposed design changes went into a new draft of the protocols. hostapd now offers a replacement password-to-element method called **hash-to-element** (H2E), selected with `sae_pwe`.

**PMF (Protected Management Frames, IEEE 802.11w).** 802.11i encrypted data frames. But as NIST SP 800-97 notes, 802.11i "does not offer protection to control or management frames". So anyone could forge a deauthentication frame to disconnect a client. The client then rejoined and produced a fresh handshake for the attacker to record.

PMF protects unicast management frames against eavesdropping and forgery. It protects broadcast management frames against forgery. PMF does not cover beacons or the frames sent before keys exist. So PMF does not stop an evil twin (an attacker's AP that imitates a real network). The Wi-Fi Alliance requires PMF on all WPA3 networks and for all new certified devices.

**OWE (Opportunistic Wireless Encryption, RFC 8110)** is marketed as Wi-Fi Enhanced Open. OWE is for cafes and airports with no password at all. The client and the AP run a Diffie-Hellman exchange during association. So each client gets its own encryption keys, and a passive listener sees only ciphertext.

RFC 8110 is explicit that it "provides encryption of the wireless medium but no authentication". OWE stops eavesdropping, but it does not stop an evil twin (lesson 8).

```
# hostapd.conf, WPA3 transition mode: old WPA2 clients still work, but a
# WPA2-only rogue copy can downgrade WPA3 clients (Dragonblood)
wpa=2
wpa_key_mgmt=WPA-PSK SAE
rsn_pairwise=CCMP
ieee80211w=1                # PMF optional
wpa_passphrase=use-a-long-random-passphrase

# WPA3-Personal only: SAE, PMF required, hash-to-element allowed
wpa=2
wpa_key_mgmt=SAE
rsn_pairwise=CCMP
ieee80211w=2                # PMF required
sae_pwe=2                   # 2 = both hunting-and-pecking and hash-to-element
sae_password=use-a-long-random-passphrase
transition_disable=0x01     # tell clients: stop accepting WPA2-PSK here
```
*Option names and meanings come from the documented hostapd.conf file of hostapd. Bit 0 of transition_disable tells clients that connected with SAE to disable WPA2-Personal for this network in future.*

> **key:** SAE moves password guessing from offline to online. Offline guessing is unlimited and invisible. Online guessing allows one try per handshake, and the AP can see each try. PMF stops forged disconnections. OWE encrypts open networks but does not authenticate them. None of them makes a weak password strong against online guessing.

**Quiz:** A network runs WPA3 transition mode: SAE and WPA2-PSK with the same password. What main residual risk did Dragonblood identify?
A. Transition mode leaks the password in beacons
B. A passive listener can decrypt SAE
C. An attacker can lure WPA3-capable clients to a WPA2-only rogue network and record a handshake for offline guessing
D. WPA3 disables PMF

*Answer:* C. An attacker can lure WPA3-capable clients to a WPA2-only rogue network and record a handshake for offline guessing. Transition mode exists for backward compatibility, and that compatibility is the attack. The WPA2 half brings back the offline oracle of lesson 4: a recording that confirms or rejects each guess. Two steps close the gap: move to WPA3-only, or use transition_disable once all clients support SAE.

**Quiz:** An airport switches its open Wi-Fi to OWE (Enhanced Open). Which threat does this remove?
A. Passive eavesdroppers reading other passengers' unencrypted traffic
B. Phishing pages on the captive portal
C. All man-in-the-middle attacks
D. An attacker running a fake 'Airport-Free' access point

*Answer:* A. Passive eavesdroppers reading other passengers' unencrypted traffic. OWE gives each client its own keys from an unauthenticated Diffie-Hellman exchange. These keys defeat passive listening. But OWE has no authentication, so a client cannot tell the real AP from a fake one.

**Quiz:** Why did attackers like forged deauthentication frames on WPA2 networks without PMF?
A. They decrypt data frames
B. They disconnect clients, which rejoin and run a new 4-way handshake that a listener can record
C. They change the passphrase
D. They disable CCMP

*Answer:* B. They disconnect clients, which rejoin and run a new 4-way handshake that a listener can record. Without PMF, management frames are unauthenticated, so anyone can forge a disconnection. The rejoin produces a fresh handshake for offline guessing. With PMF, devices detect such forged frames and ignore them.

## Lesson 7: KRACK and FragAttacks: when the standard itself is wrong

Lessons 3 to 6 were about guessing passwords. **KRACK** (Key Reinstallation Attacks) needed no password at all. Mathy Vanhoef and Frank Piessens published KRACK in October 2017. Its target was the state machine of the 4-way handshake. In Vanhoef's words, KRACK affected "all modern protected Wi-Fi networks": personal and enterprise, WPA and WPA2, every cipher. The handshake had formal security proofs, but the proofs did not model when keys get installed.

Authenticated ciphers like AES-CCMP and GCMP need a **nonce** (number used once) per message. GCMP (Galois/Counter Mode Protocol) is another AES-based Wi-Fi cipher. Inside, these ciphers run AES in counter mode. Counter mode turns the key plus the nonce into a keystream, much like RC4 in lesson 2. So a reused nonce with the same key repeats the keystream. In WPA2, the nonce is a packet counter that starts at 1 when the device installs the TK and increases with each frame.

**The bug.** Radio messages get lost. So the standard says that the AP retransmits message 3 if it receives no message 4. When the client receives message 3, it installs the PTK. The CCS 2017 paper found that clients reinstall the PTK each time message 3 arrives. The reinstall "reset[s] the incremental transmit packet number (nonce) and receive replay counter".

The attack needs an attacker who can delay frames. The paper uses a **channel-based man-in-the-middle**: the attacker clones the AP on a different radio channel and relays frames between the two. The attacker then does these steps:
1. Block message 4.
2. Let the AP retransmit message 3.
3. Forward the retransmitted message 3 to the client.

The client reinstalls the same key with the counter back at 1. Then the client starts to reuse nonces.

wpa_supplicant 2.4 and later (and so Android 6.0 and later) had a worse variant. Following a remark in the standard, wpa_supplicant cleared the key from memory after installing it. So the reinstall installed an **all-zero key**.

**Animation: KRACK against the 4-way handshake (simplified)**
1. The attacker relays the handshake between client and AP from a cloned AP on another channel, so they can choose which frames arrive. Messages 1 to 3 pass normally.
2. The client sends message 4 and installs the key. The attacker blocks message 4. The client starts sending encrypted data with nonces 1, 2, 3.
3. Having heard no message 4, the AP retransmits message 3 with a new replay counter, exactly as the standard says. The attacker forwards it.
4. The client reinstalls the same key and resets its packet counter to 1. Its next frames reuse nonces 1, 2, 3 with the same key: repeated keystream.
5. Patched clients refuse to reinstall a key that is already in use, so the counter keeps rising. The patch is backward compatible: messages and timing are unchanged.

**Animation: The client's transmit nonce before and after reinstallation**
1. Frames A, B, C go out after the first install with nonces 1, 2, 3.
2. After the forced reinstall, frames D, E, F are encrypted under the same key with nonces 1, 2, 3 again.
3. A and D share a keystream, as do B and E. If A's content is known or guessable (many frames have predictable headers), D can be decrypted, just like WEP's IV reuse in lesson 2.

The disclosure site lists what KRACK did and did not do. KRACK did not reveal the Wi-Fi password or the PTK. It let the attacker decrypt frames, and with TKIP or GCMP also forge them. It also let the attacker replay frames and hijack unencrypted TCP connections. "Changing the password of your Wi-Fi network does not prevent (or mitigate) the attack."

The fix was in software: install a key only once. Clients needed the patch against attacks on clients. APs needed it mainly if they supported fast roaming (802.11r) or acted as clients themselves. The coordinated advisory is [CERT/CC VU#228519](https://www.kb.cert.org/vuls/id/228519), with ten CVEs.

**FragAttacks** (fragmentation and aggregation attacks, Vanhoef, May 2021) found three more design flaws, dating back to 1997. It also found widespread implementation bugs. The three design flaws were:
- The flag that says a frame contains several aggregated frames was not authenticated (CVE-2020-24588).
- Receivers would reassemble fragments decrypted under different keys (CVE-2020-24587).
- Receivers did not clear fragments from memory on reconnect (CVE-2020-24586).

The site judged the design flaws hard to abuse. The bigger practical risk was implementation bugs, such as devices that accept plaintext frames on a protected network.

> **tip:** Both disclosures make the same point about layering. The KRACK and FragAttacks demos stole data only from connections that had no other encryption. The FragAttacks site notes that sites using HSTS (always-HTTPS, lesson 9) were protected. Wi-Fi encryption protects the hop to the AP. TLS protects the whole path. Design as if the Wi-Fi layer can fail.

**Defender view.** Prevention means patching, and the hard part is inventory. The FragAttacks site points out that smart-home and other internet-of-things devices "are rarely updated". For those devices, Wi-Fi security is the last line of defence. Take these steps:
- Keep a list of every Wi-Fi device and its firmware status.
- Put devices that cannot be patched on an isolated network.
- Require TLS for everything sensitive.

Detection is limited. Wireless sensors see a channel-based man-in-the-middle as a cloned BSSID on a second channel. That signal is the rogue-AP detection of lesson 8.

**Quiz:** After KRACK was announced, a home user changed their Wi-Fi password but did not update their phone. Are they protected?
A. No: KRACK never needed the password, and the unpatched phone still reinstalls keys and reuses nonces
B. Yes, if the new password is long
C. Only if they also hid the SSID
D. Yes, the attacker now lacks the password

*Answer:* A. No: KRACK never needed the password, and the unpatched phone still reinstalls keys and reuses nonces. The attack manipulates when an already-negotiated key gets installed. The password is irrelevant, as the KRACK FAQ says. Only a patch to the handshake logic of the client fixes the attack.

**Quiz:** Why does reinstalling an in-use key break CCMP's security, even though the key itself stays secret?
A. It disables the MIC
B. The reinstall reveals the key on the air
C. It resets the packet counter used as the nonce, so frames reuse the same key and nonce, which repeats keystream
D. It downgrades CCMP to WEP

*Answer:* C. It resets the packet counter used as the nonce, so frames reuse the same key and nonce, which repeats keystream. CCMP, like any counter-mode scheme, is safe only while key and nonce pairs never repeat. A reset of the counter to 1 under the same key repeats those pairs. That is the same keystream reuse that broke WEP in lesson 2.

## Lesson 8: Rogue access points, evil twins and how enterprises find them

Two different threats share the label "fake access point":

- A **rogue AP** is an unauthorised access point attached to *your* wired network. One example is an employee's travel router plugged into a desk port. Another is a device that an attacker planted. NIST SP 800-153 warns that a rogue AP "can provide a backdoor into the wired network, bypassing perimeter security mechanisms, such as firewalls".
- An **evil twin** is an attacker's AP that *imitates* your network, with the same SSID and sometimes the same BSSID. Clients then connect to the twin instead of your network. The twin sits between the clients and the internet: the on-path position from network-attacks-defenses.

The security mode decides how easily clients fall for a twin. Devices remember networks by name.
- For an **open** network, any twin works.
- For **WPA2/WPA3-Personal**, the twin must know the passphrase to complete the handshake. So a shared passphrase that leaks (posted on a wall, say) is enough.
- For **Enterprise** networks, a twin works only against clients that skip server certificate validation (lesson 5).

**Animation: Where fake access points sit, and where sensors see them**
1. Normal state: two inventoried APs serve CorpNet from the corporate LAN. Each radio has a known BSSID.
2. A rogue AP: someone plugs a travel router into a desk port. Anyone near it gets onto the LAN behind the firewall, whatever SSID it uses.
3. An evil twin outside the building advertises CorpNet with a stronger signal. A client that cannot tell them apart may roam to it.
4. Detection: a sensor in monitor mode hears every beacon and reports to the WIDS server. An unknown BSSID claiming CorpNet is an alert; so is a rogue device whose MAC shows up on a switch port.

**WIDS and WIPS.** A **wireless intrusion detection system** (WIDS) uses sensors placed around a site that listen on all channels. A system that also blocks threats actively is a WIPS, and NIST writes WIDPS for both. SP 800-153 lists what continuous monitoring should detect:
- unauthorised devices, including rogue APs
- misconfigured devices or weak protocols
- unusual usage (many failed joins, huge client counts)
- active scanning tools
- denial of service ("a large number of events involving the termination of WLAN sessions")
- impersonation, such as a device that spoofs the identity of another device

Sensors can also locate a threat. They compare its signal strength at several sensors, so a person can go there and find it.

The core logic is a comparison against an inventory, and you can write it yourself.

```
# Inventory of the APs we own: BSSID (radio MAC) -> SSID and security
AUTHORIZED = {
    "a4:3e:51:10:00:01": ("CorpNet", "WPA3-Enterprise"),
    "a4:3e:51:10:00:02": ("CorpNet", "WPA3-Enterprise"),
    "a4:3e:51:10:00:09": ("CorpGuest", "OWE"),
}
OUR_SSIDS = {ssid for ssid, _ in AUTHORIZED.values()}

# Beacons heard by a sensor in the last minute (BSSID, SSID, security, dBm)
observed = [
    ("a4:3e:51:10:00:01", "CorpNet", "WPA3-Enterprise", -48),
    ("a4:3e:51:10:00:09", "CorpGuest", "OWE", -61),
    ("02:1f:9c:77:aa:10", "CorpNet", "WPA2-Enterprise", -39),
    ("a4:3e:51:10:00:02", "CorpNet", "Open", -55),
    ("6c:5a:b0:22:31:7e", "CoffeeShop", "Open", -80),
]

for bssid, ssid, sec, rssi in observed:
    if bssid in AUTHORIZED:
        if (ssid, sec) != AUTHORIZED[bssid]:
            print(f"ALERT spoofed BSSID {bssid}: {ssid}/{sec}, expected {AUTHORIZED[bssid][1]}")
    elif ssid in OUR_SSIDS:
        print(f"ALERT unknown radio {bssid} claims {ssid} ({sec}) at {rssi} dBm")
    else:
        print(f"info  neighbour {ssid} {bssid}")

# ALERT unknown radio 02:1f:9c:77:aa:10 claims CorpNet (WPA2-Enterprise) at -39 dBm
# ALERT spoofed BSSID a4:3e:51:10:00:02: CorpNet/Open, expected WPA3-Enterprise
# info  neighbour CoffeeShop 6c:5a:b0:22:31:7e
```
*Run with Python 3 on made-up sensor data. The second alert is a twin that copied a real BSSID but advertises an open network: the security mode reveals the twin. Real WIDS products add signal-strength location and wired-side checks.*

**Rogue AP detection from the wired side.** A rogue AP often uses its own SSID, so SSID matching misses it. Wired signals help:
- A new MAC address appears on an access port.
- A device answers DHCP when it should not.
- The same vendor MAC prefix appears both on a switch port and as a BSSID in the air.

802.1X on wired ports (network-attacks-defenses) stops an unknown router from joining the LAN at all.

**Response.**
1. Locate the device by its signal strength.
2. Remove the device.
3. Investigate how it got there.

SP 800-153 cautions against active scans of devices that might belong to someone else. Identify and locate such devices, but do not attack them. Never send forged frames against neighbouring networks. Interference with other people's radio networks can break the law.

> **warn:** At the Wi-Fi layer, a client cannot tell an evil twin of an *open* network from the real one: there is nothing to authenticate. Users on open or OWE networks must rely on TLS (lesson 9) for everything that matters.

**Quiz:** A sensor hears a BSSID from your inventory. But the BSSID now advertises CorpNet as an open network, not WPA3-Enterprise. What is the most likely explanation?
A. The AP was upgraded
B. An attacker spoofs that BSSID to look legitimate but cannot copy the Enterprise authentication
C. Normal roaming behaviour
D. A KRACK attack in progress

*Answer:* B. An attacker spoofs that BSSID to look legitimate but cannot copy the Enterprise authentication. A MAC address is trivial to copy. The certificate and keys of the RADIUS server are not. A security-mode mismatch on a known BSSID is a classic sign of impersonation.

**Quiz:** An employee plugs a cheap travel router into their desk port to get better Wi-Fi. The router has its own SSID 'Jo-Hotspot' and uses WPA2-PSK. Which control would have stopped the router from opening a path into the LAN?
A. Hiding the CorpNet SSID
B. OWE on the guest network
C. WPA3 on the corporate APs
D. 802.1X on the wired access port, so an unauthenticated device gets no network access

*Answer:* D. 802.1X on the wired access port, so an unauthenticated device gets no network access. The risk of a rogue AP is on the wired side: it bridges radio clients onto your LAN. Port-based authentication blocks unknown devices at the switch. WIDS would detect the router, but 802.1X prevents the problem.

## Lesson 9: Public Wi-Fi and captive portals in the HTTPS era

"Never use public Wi-Fi" was sound advice when most sites used plain HTTP. Back then, anyone on the same open network could read and change pages. Today most traffic is HTTPS, and HTTPS changes what a hostile hotspot can do. A precise picture of what remains is more useful than blanket fear.

First, look at the thing that every hotel and airport network has: a **captive portal**. In RFC 8952's definition, a captive portal is a network that limits access "until some requirements have been fulfilled". Examples are accepting terms or entering a room number, usually in a web page.

**How portals work, and why that is ugly.** RFC 8952 (Captive Portal Architecture) comes from the IETF, the Internet Engineering Task Force. It states that current portals "typically implement some variations of forging DNS or HTTP responses". Some portals even attempt a man-in-the-middle proxy of HTTPS. In other words, the legitimate network behaves exactly like an attacker so that it can show you its login page.

Operating systems cope with portals in a simple way. When they join a network, they fetch a known **canary URL** over plain HTTP. If the answer is not the expected one, they assume a portal and open a mini browser.

RFC 8952 sets a requirement: new solutions "MUST NOT require the forging of responses". Instead, the network advertises a portal API through DHCP or router advertisements ([RFC 8910](https://www.rfc-editor.org/rfc/rfc8910)), served over HTTPS. Until that approach is universal, the habit "a certificate warning on public Wi-Fi is normal" is exactly what an attacker exploits.

**Animation: Joining a hotspot: the portal, then HTTPS with HSTS**
1. The phone joins the open network and fetches the operating system's canary URL over plain HTTP to test for a portal.
2. The portal intercepts and answers with a redirect to its login page. The phone sees an unexpected answer and opens the portal window. This interception is the legitimate network behaving like an attacker.
3. The user accepts the terms and the hotspot lets traffic through. A hostile hotspot is now on-path for everything the phone sends.
4. The bank's site was visited before, so the browser remembers its HSTS policy and goes straight to HTTPS. The hotspot sees the server name and sizes, not the content, and cannot forge a valid certificate.
5. The remaining gap: a first visit typed as http://shop.example with no HSTS. That first request is plain HTTP, and a hostile hotspot can answer it with anything. HSTS preloading closes this for listed sites.

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Strict-Transport-Security: max-age=31536000; includeSubDomains

<!-- for one year, the browser will only ever contact this host,
     and all its subdomains, over HTTPS -->
```
*An HTTPS response that sets HSTS (HTTP Strict Transport Security, RFC 6797). max-age is in seconds (one year here). RFC 6797 says browsers must ignore the header if it arrives over plain HTTP. It also says browsers should give users no option to click through certificate errors for such a host.*

**What a hostile hotspot can still do in the HTTPS era**, roughly in order of practical risk:
- Exploit the *first* plain-HTTP request to a site with no HSTS. RFC 6797 calls this weakness the "Bootstrap MITM Vulnerability". Browsers mitigate it with built-in preload lists of HSTS sites.
- Phish through the portal page itself ("log in with your email account to get Wi-Fi").
- Attack apps that do not validate certificates properly (lesson 15). A browser warns, but a buggy app may silently accept the attacker's certificate.
- See metadata: which IP addresses you contact, DNS queries unless you use encrypted DNS, and server names in TLS unless you use Encrypted Client Hello.
- Attack the device itself over the local network, for example through exposed services or wireless stack bugs (lessons 7 and 10).

**Defender view.** For users:
- Prefer networks with real authentication.
- Treat a certificate warning on public Wi-Fi as an attack, not a portal quirk.
- Use a VPN where policy requires it.

For organisations:
- Put HSTS with preload on every web property.
- Use managed devices with encrypted DNS and an always-on VPN.
- For the hotspot operator, use OWE plus the RFC 8910 portal API.

> **key:** On public Wi-Fi, TLS with correct certificate validation protects you, not the Wi-Fi layer. The remaining risks are the places where TLS is missing (first HTTP request, portal page) or broken (apps that skip validation).

**Quiz:** A user on hotel Wi-Fi types `bank.example` (no https://) into a browser that has never visited it. The site is not on the HSTS preload list. Where is the risk?
A. The first request goes out as plain HTTP, so a hostile network can answer it and keep the user on an attacker-controlled HTTP page
B. Only the DNS lookup is exposed
C. The bank's certificate will be stolen
D. None, because the bank uses HTTPS

*Answer:* A. The first request goes out as plain HTTP, so a hostile network can answer it and keep the user on an attacker-controlled HTTP page. This is the bootstrap MITM problem of RFC 6797. HSTS helps only after the browser has seen the header over HTTPS, or if the site is preloaded. Preloading moves the protection to the very first visit.

**Quiz:** Why do RFC 8952's authors want captive portals to stop forging DNS and HTTP responses?
A. Because portals need IPv6
B. Because forged responses are slow
C. Because forged responses make the legitimate network impossible to tell apart from an attacker, break DNSSEC and non-browser apps, and train users to accept interception
D. Because HTTP is deprecated

*Answer:* C. Because forged responses make the legitimate network impossible to tell apart from an attacker, break DNSSEC and non-browser apps, and train users to accept interception. The first requirement of the architecture is that solutions must not require forged responses. Solutions should also let clients detect TLS interception without human exceptions. Interception by design teaches the wrong habit.

## Lesson 10: Bluetooth and BLE: pairing, KNOB and BlueBorne

**Bluetooth** takes its name from Harald "Bluetooth" Gormsson, the tenth-century king who united Denmark and Norway. The [Bluetooth SIG](https://www.bluetooth.com/about-us/bluetooth-origin/) (Special Interest Group) is the body that runs the standard. Per the SIG, Jim Kardach of Intel proposed the name in 1996 as a placeholder code name. Kardach chose it because the project aimed to unite the PC and mobile industries. The placeholder name stayed. Bluetooth is not an acronym.

There are two radio families. **BR/EDR** (Basic Rate / Enhanced Data Rate, often called Bluetooth Classic) carries headsets and car audio. **BLE** (Bluetooth Low Energy) carries fitness bands, locks, medical sensors and item trackers. Both are short range by design. But the radio maths of lesson 1 applies: a better antenna extends range.

Security starts with **pairing**: two devices that have never met create a shared long-term key. Everything later (encryption, reconnecting without asking) depends on how well pairing resisted eavesdroppers and men-in-the-middle.

NIST SP 800-121 (Guide to Bluetooth Security) describes the modern method, **Secure Simple Pairing** (SSP). SSP added elliptic-curve Diffie-Hellman (ECDH), so a passive eavesdropper cannot compute the key. SSP chooses an **association model** from what each device can display or type:
- **Numeric Comparison**: both screens show a six-digit number, and the user confirms that the numbers match. This model protects against a man-in-the-middle (MITM).
- **Passkey Entry**: one device shows six digits, and the user types them on the other. This model protects against MITM.
- **Just Works**: for devices with no screen or keyboard (a headset). The exchange is the same, but nobody compares anything. So "Just Works provides no MITM protection".
- **Out of Band** (OOB): the devices exchange keys over another channel, such as NFC (near-field communication, the tap-to-pair radio).

BLE's older **LE Legacy Pairing** was weaker. In its Just Works mode, the temporary key is all zeros, so an eavesdropper "does not need to guess" it. **LE Secure Connections** (Bluetooth 4.2) brought ECDH to BLE. A **Secure Connections Only** mode refuses anything older.

**KNOB (Key Negotiation of Bluetooth), 2019.** Three researchers looked past pairing to the next step: Daniele Antonioli (Singapore University of Technology and Design), Nils Ole Tippenhauer (CISPA) and Kasper Rasmussen (University of Oxford). After two BR/EDR devices authenticate, their Bluetooth chips negotiate how many bytes of entropy the encryption key will have. The specification allowed any value from 1 to 16.

The negotiation runs over **LMP** (Link Manager Protocol, chip-to-chip control messages). The negotiation is "neither encrypted nor authenticated", and the operating system above the chip never sees it. An attacker in range rewrites the proposals so that both sides agree on **one byte**. Then the attacker tries all 256 keys.

KNOB worked even with Secure Connections, and every device the researchers tested was vulnerable. The paper lists more than 14 chips across 21 devices. All of them accepted a 1-byte key, except Apple's W1 chip, which still accepted 7 bytes.

**Animation: KNOB: rewriting the key-length negotiation**
1. Simplified. After pairing and authentication, the phone's Bluetooth chip proposes a 16-byte encryption key. LMP messages carry no integrity protection.
2. The attacker changes the proposal to 1 byte before it reaches the headset. 1 is within the specification's range, so the headset accepts.
3. Toward the phone, the attacker presents a counter-proposal of 1 byte, which looks like a limited headset. The phone accepts.
4. Both report 'encryption on' to their operating systems. The key has 256 possibilities; the attacker tries them all and decrypts or injects traffic.
5. The fix: the Bluetooth SIG now recommends, and tests for, a minimum of 7 bytes, and patched hosts reject anything shorter.

```
def keyspace(entropy_bytes):
    return 2 ** (8 * entropy_bytes)

rate = 10 ** 9                       # assumed guesses per second
for n in (1, 7, 16):
    keys = keyspace(n)
    years = keys / rate / (3600 * 24 * 365)
    print(f"{n:2d} bytes: {keys:.3g} keys, {years:.3g} years to try all")

#  1 bytes: 256 keys, 8.12e-15 years to try all
#  7 bytes: 7.21e+16 keys, 2.28 years to try all
# 16 bytes: 3.4e+38 keys, 1.08e+22 years to try all
```
*Python 3. The rate is an assumption that makes the comparison concrete. The SIG's 7-byte minimum is a floor that blocks KNOB's instant break, not a recommended strength. Full 16-byte keys are the norm.*

The SIG's [statement](https://www.bluetooth.com/security/statement-key-negotiation-of-bluetooth) updated the Core Specification "to recommend a minimum encryption key length of 7 octets for BR/EDR connections". The CERT/CC note is [VU#918987](https://www.kb.cert.org/vuls/id/918987) (CVE-2019-9506).

**BlueBorne, 2017.** Ben Seri and Gregory Vishnepolsky of the security firm Armis found eight vulnerabilities across the Bluetooth stacks of Android, Linux, Windows and iOS. Their white paper stresses two misconceptions:
- that Bluetooth connections need paired devices ("which they do not")
- that a device's Bluetooth address is hidden when not discoverable ("which they are not")

The attack did not need the target to be discoverable or paired. It did not need the user to approve anything.

One example comes from CERT/CC's [VU#240311](https://www.kb.cert.org/vuls/id/240311). It involves L2CAP, the Logical Link Control and Adaptation Protocol, which is Bluetooth's packet multiplexing layer. The L2CAP configuration code in Linux did not check a length before unpacking. So the code overflowed "a 64 byte buffer on the kernel stack" (CVE-2017-1000251).

Bluetooth stacks run inside the kernel or as highly privileged processes. So a parser bug there is a remote path to full control.

> **key:** Bluetooth has two separate risk classes. Protocol design (pairing models, KNOB's unauthenticated negotiation) decides what a nearby listener or MITM can do to a correct implementation. Implementation bugs (BlueBorne) let a nearby attacker run code, with no pairing at all. Updates fix both classes. With Bluetooth turned off, the second class is gone.

**Defender view.** To prevent attacks:
- Patch phones, laptops and especially embedded devices.
- Prefer devices that support Secure Connections and use Numeric Comparison or Passkey Entry.
- Turn Bluetooth off on servers and kiosks that do not need it.
- For high-assurance environments, use Secure Connections Only mode.

To detect attacks: Bluetooth is rarely monitored. So inventory what is enabled, and where policy requires it, survey for unexpected devices.

To respond: when a stack bug like BlueBorne is announced, the exposure is every device with the radio on. So radio inventory becomes part of patch triage.

**Quiz:** A smart lock pairs with phones using BLE Legacy Pairing in Just Works mode. What can a passive eavesdropper who records the pairing do?
A. Nothing, because BLE is always encrypted
B. Derive the keys, because Legacy Just Works uses an all-zero temporary key
C. Only learn the lock's name
D. Cause the lock to require Numeric Comparison

*Answer:* B. Derive the keys, because Legacy Just Works uses an all-zero temporary key. NIST SP 800-121 says that in LE Legacy Pairing Just Works, the temporary key is zero. So an eavesdropper does not need to guess it. LE Secure Connections uses ECDH, which defeats passive eavesdroppers.

**Quiz:** Why could the KNOB attack succeed even against devices using Bluetooth's strongest pairing mode?
A. Because the key-length negotiation happens later, between the chips, over unauthenticated LMP messages that the OS never sees
B. Because the attacker knew the PIN
C. Because KNOB broke ECDH
D. Because Secure Connections uses short PINs

*Answer:* A. Because the key-length negotiation happens later, between the chips, over unauthenticated LMP messages that the OS never sees. Pairing was fine. The attacker shrank the entropy of the *derived* encryption key afterwards. The fix enforces a minimum key length, so devices reject a downgraded negotiation.

## Lesson 11: iOS: code signing, sandbox, Secure Enclave and BlastDoor

The rest of the course moves from the radio to the device in your pocket. A phone holds more about a person than any laptop. It holds messages, photos, location history, banking, health data, and the codes that unlock everything else. A phone also has an unusual threat model. It is always on and always connected. It constantly parses data that strangers send it (messages, calls, images).

The os-security-isolation course already covered iOS sandboxing and entitlements at concept level. This lesson builds the full iOS defence from the outside in, using Apple's *Platform Security* guide.

**1. Only signed code runs.** iOS requires "that all executable code be signed using an Apple-issued certificate". Developers join the Apple Developer Program, and Apple verifies their real-world identity. Apple also reviews App Store apps.

At launch, the system checks the signature of every dynamic library that a process links against. An app may load only system libraries or libraries that carry its own 10-character **Team ID**. This rule stops an app from loading someone else's code into itself. It also stops an app from changing its own code at run time.

**2. iOS sandboxes every app.** "All third-party apps are sandboxed". Each app gets a randomly assigned home directory and runs as the unprivileged user `mobile`. An app reaches other apps' data only through services that iOS provides. iOS mounts the operating system partition read-only. **Entitlements** are signed key-value pairs that grant specific capabilities. Because entitlements are signed, "they can't be changed".

**3. Memory protections.** A memory-corruption bug is code that reads or writes outside the memory it should. With such a bug, crafted input can overwrite data that the program relies on. Address Space Layout Randomization (ASLR) and ARM's Execute Never (XN) bit make these bugs harder to exploit. Memory that is both writable and executable requires an Apple-only entitlement. Safari's JavaScript compiler uses that entitlement.

**4. The Secure Enclave.** The Secure Enclave is a dedicated security subsystem inside Apple's chips. It is "isolated from the main processor". It is also "designed to keep sensitive user data secure even when the Application Processor kernel becomes compromised".

The Secure Enclave has its own processor, which runs an Apple-customised L4 microkernel. It also has its own boot ROM, AES engine and random number generator, and encrypted, authenticated memory. The Secure Enclave, not iOS, protects Face ID and Touch ID data. It also protects the keys at the root of file encryption.

**5. Data Protection.** Every file gets its own 256-bit key. Each file also belongs to a **protection class**, which decides when its key is available. For example, a key may be available only while the device is unlocked, or only after the first unlock since boot.

The strongest class is Complete Protection. A key derived from the passcode and the device's hardware UID key protects its class key. The device discards the decrypted class key shortly after the device locks. So a stolen, locked phone does not expose those files. Third-party apps "receive this protection automatically", and they can choose a stricter class.

```
import Foundation

// Write a file that is unreadable whenever the device is locked
// (Data Protection class "Complete")
func saveReport(_ data: Data, to url: URL) throws {
    try data.write(to: url, options: .completeFileProtection)
}
```
*Swift, type-checked with swiftc. .completeFileProtection maps to the NSFileProtectionComplete class from Apple's Data Protection table. Lesson 14 does the same for secrets in the Keychain.*

**6. BlastDoor: protection for the zero-click path.** A zero-click attack needs no action from the victim. Since iOS 14, "BlastDoor isolates, parses, transcodes, and validates untrusted data arriving in Messages" and Apple's identity services. BlastDoor uses sandbox restrictions and memory-safe validation, specifically against "0-click" attacks.

Samuel Gross of Google Project Zero reverse engineered BlastDoor in [A Look at iMessage in iOS 14](https://googleprojectzero.blogspot.com/2021/01/a-look-at-imessage-in-ios-14.html). Project Zero is Google's team that hunts for unknown vulnerabilities in widely used software. Gross found three changes:
- Apple wrote the new service mostly in Swift, which is memory-safe. The service is the most tightly sandboxed step in the pipeline.
- iOS re-randomises the shared library region when it detects an attack that probes the region by crashing processes.
- Crashed BlastDoor and imagent processes restart with exponentially growing delays, up to an apparent 20 minutes. The delays turn a minutes-long brute force into hours.

**Animation: The iMessage receive path after BlastDoor (simplified)**
1. A message from anyone who knows your number or Apple ID arrives through Apple's servers. Only a couple of processes in this chain (such as apsd) may use the network at all.
2. Complex, attacker-controlled content (serialized objects, link previews) is parsed in BlastDoor: memory-safe Swift, tight sandbox, crash throttling. A bug here should give the attacker very little.
3. Every extra parser outside BlastDoor is attack surface. In 2021 Project Zero found GIF handling went to IMTranscoderAgent, outside BlastDoor: the door FORCEDENTRY used (lesson 17). Apple later moved GIF decoding into BlastDoor.
4. Only validated, simplified results reach the user interface. The design goal: assume parsers have bugs, and make each bug worth as little as possible.

> **key:** iOS security has layers:
> - only signed code runs
> - every app is sandboxed
> - entitlements are signed
> - memory mitigations make bugs harder to exploit
> - keys stay in a separate Secure Enclave
> - files are encrypted per protection class
> - BlastDoor isolates the riskiest parsers
> 
> Real attacks (lesson 17) need a chain of bugs to get through several layers.

**Quiz:** An attacker gains code execution inside the iOS kernel. In Apple's design, what should still be protected?
A. Only App Store apps
B. Only files in the Documents folder
C. Nothing; the kernel controls everything
D. Keys held by the Secure Enclave, which is isolated from the application processor and designed for this case

*Answer:* D. Keys held by the Secure Enclave, which is isolated from the application processor and designed for this case. Apple's guide states that the Secure Enclave is designed to keep sensitive data secure even when the Application Processor kernel is compromised. The attacker may use the device. But the attacker cannot extract keys that never leave the enclave.

**Quiz:** Why did Apple add exponential restart throttling to BlastDoor and imagent?
A. Because Swift crashes more often
B. To save battery
C. Because many zero-click exploits need to crash a service many times (for example to break ASLR); doubling the restart delay stretches minutes into hours
D. To stop spam

*Answer:* C. Because many zero-click exploits need to crash a service many times (for example to break ASLR); doubling the restart delay stretches minutes into hours. Project Zero's analysis: crash-oracle techniques learn the memory layout by crashing a service again and again. With delays that double up to about 20 minutes, such an exploit would need hours to roughly half a day.

## Lesson 12: Android: UID sandbox, SELinux, verified boot and Play Protect

Android builds its sandbox from the oldest Unix mechanism there is. The AOSP (Android Open Source Project) documentation says: "Android assigns a unique user ID (UID) to each Android app and runs it in its own process". The kernel then enforces separation with ordinary user and group permissions. If app A tries to read app B's files, the read fails exactly as one Linux user fails to read another user's home directory. Because the boundary is in the kernel, native code is "as sandboxed as interpreted code".

Here is a tiny example. A notes app runs as UID 10123, and a game runs as UID 10187. The notes app keeps its files in its private data directory. UID 10123 owns that directory, with mode 700 (owner only; the default for apps targeting Android 7.0 and later). The game's process runs as 10187, so the game gets "permission denied".

Over the years, Android stacked more layers onto that base, as the same AOSP page describes:
- **SELinux** (Security-Enhanced Linux, the mandatory access control system from os-security-isolation) has enforced a default-deny policy since Android 5.0. Since Android 9, each non-privileged app that targets API level 28 or higher gets its own SELinux sandbox. The API level is Android's version number for developers; 28 is Android 9. With its own sandbox, even an app that tries to make its files world-readable cannot. Denials go to the `dmesg` and `logcat` logs.
- **seccomp-bpf** (a system-call filter) has applied to all apps since Android 8.0. It shrinks the kernel attack surface.
- **Scoped storage** (Android 10) means that apps no longer get a raw view of shared storage such as `/sdcard/DCIM`.

To share data, apps use a **content provider**, not world-readable files. A content provider is a component that serves data to other apps, with checks.

**Animation: Layers between one Android app and another app's data**
1. The notes app reads its own private files freely: its process runs as their owner, UID 10123.
2. A compromised game (UID 10187) tries to open the notes file directly. The kernel's ordinary permission check fails first: wrong owner, mode 700.
3. Even if the file were made world-readable, SELinux would still deny it: each app has its own domain, and policy says no. The denial is logged.
4. To break out the attacker needs a kernel bug, reached through the system calls seccomp still allows. That is why real Android chains end with a kernel or driver exploit (lesson 17).
5. The legitimate path: ask a content provider, which checks the caller's permissions and shares only what it chooses.

**Verified Boot** ensures that "all executed code comes from a trusted source". It builds a chain of trust from a hardware root, through the bootloader, to the boot, system and vendor partitions. Each stage checks the next stage before running it. Since Android 7.0, Android strictly enforces Verified Boot, so a corrupted device will not boot. **Rollback protection** stops an attacker from installing an older, vulnerable version to make an exploit persistent.

**Google Play Protect** scans apps for PHAs (potentially harmful applications). It scans on the device and in Google's cloud, and it includes apps from outside Google Play. It also works to prevent the installation of harmful apps. Enterprises can query a device's Play Protect status through the Play Integrity API.

**The Android update gap.** Unlike iOS devices, Android devices often get fixes through a chain. The chain goes from Google, to component vendors (chips, codecs, drivers), then to the phone maker. Each phone reports a **security patch level**, which is a date. That date, not the Android version number, tells you which published bulletins are fixed. Lesson 17's Pixel case shows how long that chain can be.

> **warn:** Rooting a phone means gaining root, Unix's all-powerful user. Rooting a phone or unlocking its bootloader deliberately removes layers described here. Verified boot no longer vouches for the system, and root can override the UID sandbox. A rooted or unlocked phone is fine for a lab device, but a serious risk on a phone that holds work data. Organisations can detect such phones with device management and attestation checks such as the Play Integrity API (lesson 16).

**Quiz:** Android apps A and B are both malicious and work together. App A makes its private files world-readable so that B can read them. The device runs Android 13, and A targets API 33. What stops the plan?
A. The per-app SELinux sandbox for apps targeting API 28+, which prevents apps from making their data world-accessible
B. Play Protect deletes the files
C. Verified boot
D. Nothing; world-readable means everyone

*Answer:* A. The per-app SELinux sandbox for apps targeting API 28+, which prevents apps from making their data world-accessible. AOSP says that since Android 9, non-privileged apps targeting API 28+ run in individual SELinux sandboxes. This sandbox 'prevents apps from making their data world accessible'. Mandatory access control overrides the owner's choice.

**Quiz:** Why does verified boot include rollback protection?
A. To make updates faster
B. So that an attacker cannot reinstall an older, signed but vulnerable system image to exploit a bug that has since been fixed
C. To roll back bad updates automatically
D. To protect the user's photos

*Answer:* B. So that an attacker cannot reinstall an older, signed but vulnerable system image to exploit a bug that has since been fixed. Old images were validly signed too. Without rollback protection, signing alone would let an attacker downgrade to a version with a known exploit and make it persistent.

## Lesson 13: App permissions and the principle of least privilege

The sandbox keeps apps apart. **Permissions** let a sandboxed app back out, one capability at a time: the camera, the microphone, contacts, precise location. Good permission design follows the principle of **least privilege**. Least privilege means that every component gets only the access it needs for its job, for as long as it needs it (see os-security-isolation).

Apple's developer guidance says it plainly. A navigation app needs location, but "doesn't need access to a person's health history, camera interface, or Bluetooth peripherals". iOS restricts protected resources by default. The first time an app touches one, the system shows a prompt with the app's **purpose string**. For the camera, the purpose string is the `NSCameraUsageDescription` key in Info.plist. The user then decides, and for location the user can choose "Allow Once".

Android sorts permissions by risk ([Permissions overview](https://developer.android.com/guide/topics/permissions/overview)):
- **Install-time** permissions are granted automatically. They include *normal* ones (little risk, such as internet access) and *signature* ones. The system grants a signature permission only to apps signed with the same certificate as the app that defined it. Privileged services use signature permissions.
- **Runtime** permissions, also called *dangerous*, give access to private data such as location, contacts, microphone and camera. The app must ask at runtime, and the user can refuse.
- **Special** permissions cover powerful operations such as drawing over other apps. The user grants them in a separate settings page.

Android's own best practices:
- Request the minimum.
- "request permissions as late into the flow of your app's use cases as possible", tied to the action that needs them.
- Remember that libraries you include bring their permission requirements with them.

**Animation: Asking for the microphone at the moment it is needed (Kotlin)**
1. The manifest declares the one runtime permission this feature needs. Declaring is not granting: for a dangerous permission, nothing is allowed until the user agrees.
2. The app registers a callback for the permission result when the screen is created, but asks nothing yet. No prompt at launch.
3. The user taps Record. Only now does the app check the permission, because this is the action that needs it.
4. Not yet granted, so the system dialog appears. The user understands why: they just pressed Record.
5. If granted, recording starts; if refused, the app explains and keeps working without the feature. Checking every time matters: users can revoke permissions in settings at any moment.

**Least privilege is a security control, not only privacy.** An attacker who compromises an app inherits every permission the app holds. A flashlight app with contacts and SMS access is a better target than one without.

Defenders review apps in an enterprise app review, or in a mobile assessment. A mobile assessment follows the testing guide from OWASP, the Open Worldwide Application Security Project (lessons 14 and 15). The reviewer asks these questions:
- Does each requested permission match a visible feature?
- Does the app request dangerous permissions in context?
- Do third-party SDKs (software development kits: libraries for advertising, analytics) pull in permissions or data that the app's own features do not need?

**Platform enforcement.** Both systems let users review and revoke access per app in settings. Apps must handle refusal. Android's **signature** level and iOS's signed **entitlements** cover capabilities that a user should never be asked about. Examples are acting as a VPN or reading another app's data.

> **tip:** Android's special permissions guard 'particularly powerful actions', such as drawing over other apps. The user grants them on the Special app access settings page, not through a prompt. When you check a phone that you suspect is being monitored (lesson 18), review that page as well as ordinary permissions.

**Quiz:** A to-do list app requests location, contacts and microphone at first launch, before it shows any screen. Which least-privilege principle does the app break most directly?
A. Request permissions late, tied to the specific user action that needs them, and only those a feature actually uses
B. All permissions must be install-time
C. Apps must use signature permissions
D. Apps must not use the internet

*Answer:* A. Request permissions late, tied to the specific user action that needs them, and only those a feature actually uses. Android's guidance is to request runtime permissions as late as possible, in context, and to request the minimum. A to-do list has no obvious need for any of these permissions at launch. Such requests are also a warning sign in app review.

**Quiz:** Why does an app need to check a runtime permission each time before using it, even if the user granted it last week?
A. It does not; one check is enough
B. Permissions expire every day
C. Users can revoke permissions in settings at any time, so a past grant does not guarantee current access
D. The check unlocks the Secure Enclave

*Answer:* C. Users can revoke permissions in settings at any time, so a past grant does not guarantee current access. Android's documentation says: do not assume that permissions have been previously granted; check them before each access. Revocation is a user's control, and apps must handle it gracefully.

## Lesson 14: Mobile app storage: secrets on disk and in the package

Platform security protects apps from each other. It does not protect an app from its own mistakes. The **OWASP MASVS** (Mobile Application Security Verification Standard, from OWASP, the Open Worldwide Application Security Project) is the industry checklist for those mistakes. The **MASTG** (Mobile Application Security Testing Guide) explains how to test each one. **MASWE** (Mobile Application Security Weakness Enumeration) names the weaknesses.

The MASVS storage category starts from the fact that apps keep sensitive data on the device: "personally identifiable information (PII), cryptographic material, secrets, and API keys". Sometimes they keep it in places that other apps or the user can reach. Sometimes the data leaks by accident through "backups or logs". The category has two controls: MASVS-STORAGE-1, "The app securely stores sensitive data", and MASVS-STORAGE-2, "The app prevents leakage of sensitive data".

Who can read an app's "private" files? Other apps cannot (lessons 11 and 12). But these can:
- anyone with the unlocked device and the right tools
- a device backup
- forensic extraction of a seized or stolen device
- malware that gains root
- the app's own logs

Private storage is a good place for data that is not secret. It is not a safe for secrets. MASWE names the common failures, among them:
- **MASWE-0001**: sensitive data stored unencrypted in private storage
- **MASWE-0003**: cryptographic keys stored outside the platform keystore
- **MASWE-0004**: sensitive data hardcoded in the app package

```
// Vulnerable (MASWE-0001): session token in plaintext XML in the app's
// private dir: shared_prefs/session.xml, readable from backups and on rooted devices
val prefs = context.getSharedPreferences("session", Context.MODE_PRIVATE)
prefs.edit().putString("auth_token", token).apply()

// Vulnerable (MASWE-0004): a secret compiled into the APK. An APK (Android package, the install file) is a ZIP file;
// anyone who downloads the app can unpack it and search for strings like this.
object Config { const val PAYMENTS_API_SECRET = "EXAMPLE-SECRET-1234" }
```
*Kotlin, Android. Both mistakes pass every functional test. Only a security review or a MASTG-style test finds them.*

```
// Fixed: encrypt with an AES key that lives in the Android Keystore.
// The key material never enters the app's process and cannot be exported.
private const val ALIAS = "session_key"

private fun key(): SecretKey {
    val ks = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
    (ks.getKey(ALIAS, null) as? SecretKey)?.let { return it }
    val gen = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
    gen.init(
        KeyGenParameterSpec.Builder(ALIAS,
            KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
            .build())
    return gen.generateKey()
}

fun saveToken(prefs: SharedPreferences, token: String) {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
    cipher.init(Cipher.ENCRYPT_MODE, key())     // Keystore chooses a fresh IV
    val ct = cipher.doFinal(token.toByteArray())
    prefs.edit()
        .putString("iv", Base64.encodeToString(cipher.iv, Base64.NO_WRAP))
        .putString("token", Base64.encodeToString(ct, Base64.NO_WRAP))
        .apply()
}

// Fixed (secrets): ship no long-lived secret at all. The app signs the user in
// and receives a short-lived, user-scoped token from your server.
```
*Kotlin, Android Keystore APIs. The Jetpack EncryptedSharedPreferences library was deprecated in 2025 'in favour of existing platform APIs and direct use of Android Keystore'. This code uses those APIs. AES-GCM is authenticated encryption (lesson 3): it encrypts and adds a tag that detects tampering.*

**Animation: What a backup or a rooted attacker finds in shared_prefs**
1. Vulnerable version: the token sits in readable XML. Anyone who gets the file (backup, rooted phone, forensic copy) can replay it as the user.
2. Fixed version: the file holds an IV and ciphertext. Without the key they are useless.
3. The key is in the Android Keystore, outside the app process and, on most devices, in secure hardware (TEE, trusted execution environment: an isolated part of the processor). Copying the app's files to another device copies nothing that decrypts them.

```
import Foundation
import Security

// Vulnerable: the token lands in a plist in the app container
func saveTokenInsecure(_ token: String) {
    UserDefaults.standard.set(token, forKey: "authToken")
}

// Fixed: the Keychain, readable only while unlocked, never migrated to another device
func saveToken(_ token: String) -> Bool {
    let base: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "com.example.app",
        kSecAttrAccount as String: "authToken",
    ]
    SecItemDelete(base as CFDictionary)
    var item = base
    item[kSecValueData as String] = Data(token.utf8)
    item[kSecAttrAccessible as String] = kSecAttrAccessibleWhenUnlockedThisDeviceOnly
    return SecItemAdd(item as CFDictionary, nil) == errSecSuccess
}
```
*Swift, type-checked with swiftc. Per Apple's guide, keys that the Secure Enclave protects encrypt keychain items. The device's UID key binds 'ThisDeviceOnly' items, so a backup restored elsewhere cannot use them.*

> **warn:** If you obfuscate a hardcoded secret (split it, XOR it, hide it in native code), you only slow an analyst down. The app must rebuild the secret to use it, so an attacker with the app can rebuild it too. If a value must stay secret from users, the value must not be in the app.

**Defender view.**
- **Prevent:** decide per data item whether the app needs to store it at all. Keep tokens short-lived. Keep keys in the Keystore or Keychain. Put no secrets in the package. Exclude sensitive files from backups. Never log tokens.
- **Detect:** test your own builds in the MASTG style. Inspect the app's data directory on a test device after login. Unpack the release package and search it for keys and URLs. Read the logs during a session.
- **Respond:** treat a leaked hardcoded secret as a credential incident. Rotate the secret server-side, because every installed copy of the app still contains it.

**Quiz:** A banking app stores its refresh token in SharedPreferences with MODE_PRIVATE. The developer argues that other apps cannot read the token. Which threat does the argument miss?
A. Other apps on the same device
B. Backups, forensic extraction of a lost device, and malware with root, all of which can read the app's private files
C. The Play Store
D. Network attackers

*Answer:* B. Backups, forensic extraction of a lost device, and malware with root, all of which can read the app's private files. The UID sandbox does stop other apps. It does not stop someone who gets the files by other routes. MASWE-0001 covers exactly this case: sensitive data unencrypted in private storage.

**Quiz:** Why is the Keystore-based fix stronger than encryption with an AES key stored in the same SharedPreferences file?
A. Because SharedPreferences cannot store keys
B. It is not stronger
C. AES in the Keystore is a different algorithm
D. Because the Keystore key never enters the app process and cannot be exported, so copying the app's files does not copy the key

*Answer:* D. Because the Keystore key never enters the app process and cannot be exported, so copying the app's files does not copy the key. A key stored next to the ciphertext makes encryption only an extra step. The Android Keystore keeps key material outside the app's process (often in secure hardware). It also enforces how the key can be used. That is MASWE-0003's point.

## Lesson 15: Mobile app networking: cleartext, certificate checks and pinning

Lesson 9 concluded that on hostile Wi-Fi, TLS with correct certificate validation is what protects you. Browsers get validation right and show a warning when it fails. Apps are different. The developer writes the networking code, and there is no warning page. MASVS puts it this way: developers "may accidentally disable the platform secure defaults or bypass them entirely".

MASVS has two network controls. MASVS-NETWORK-1 says "The app secures all network traffic according to the current best practices". MASVS-NETWORK-2 says "The app performs identity pinning for all remote endpoints under the developer's control". Pinning means that the app accepts a server only if it presents a key or certificate that the app already expects.

Both platforms now ship safe defaults and a declarative file to adjust them. Android has the **Network Security Configuration**, an XML file that the manifest references. iOS has **App Transport Security** (ATS, settings in Info.plist).

**Android defaults** come from the Network Security Configuration documentation. For apps targeting Android 9 (API 28) and higher, the base configuration is `cleartextTrafficPermitted="false"`, and it trusts only the **system** CA store. Apps targeting Android 6.0 and lower also trusted the **user** CA store. Anyone with brief access to the phone can add a certificate to the user store, and so can a confusing "install this profile" prompt.

The file can also pin keys and add a private CA for one domain. It can allow extra CAs only in debug builds through `debug-overrides`. These overrides apply only when the app is marked debuggable, and app stores do not accept debuggable apps.

```
<!-- Vulnerable: res/xml/network_security_config.xml in a release build -->
<network-security-config>
    <base-config cleartextTrafficPermitted="true">      <!-- plain HTTP allowed -->
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />                   <!-- user-added CAs trusted -->
        </trust-anchors>
    </base-config>
</network-security-config>

<!-- Fixed: HTTPS only, system CAs only, pinned API keys with a backup pin,
     and the user store trusted only in debuggable builds -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
    <domain-config>
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2027-06-01">
            <pin digest="SHA-256">7HIpactkIAq2Y49orFOOQKurWxmmSFZhBCoQYcRhJ3Y=</pin>
            <pin digest="SHA-256">fwza0LRMXouZHRC8Ei+4PyuldPDcf3UKgO/04cDM1oE=</pin>
        </pin-set>
    </domain-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```
*We validated both files with xmllint; the pin values are the documentation's examples. Android's docs advise you to always include a backup pin. They warn that a pin expiration date lets un-updated apps keep working but 'may enable attackers to bypass your pinned certificates'.*

The configuration file governs only the platform's own TLS stack. A developer can still override certificate checks in code, and then ship that code. Developers often do so to make a test server with a self-signed certificate work. The result is the most common serious mobile networking bug: a **trust manager** that accepts everything. A trust manager is the Java object that decides whether a certificate chain is acceptable.

**Animation: A trust-all app on hostile Wi-Fi, before and after the fix**
1. Simplified. The phone is on a hostile hotspot (lesson 9). The app opens a TLS connection to its API; the hotspot intercepts it and answers itself.
2. The proxy presents a certificate it made itself for api.example.com. No trusted CA signed it.
3. The trust-all code accepts it. The app sends the user's credentials into a TLS session that ends at the attacker, who relays them to the real API and reads everything.
4. Fixed app: default validation (and, here, a pin). The self-made certificate fails the chain check, the connection is refused, and nothing is sent.
5. On a trustworthy network the real server's certificate validates and the session is end to end.

```
// Vulnerable: accept every certificate and every host name, process-wide
val trustAll = object : X509TrustManager {
    override fun checkClientTrusted(chain: Array<X509Certificate>, authType: String) {}
    override fun checkServerTrusted(chain: Array<X509Certificate>, authType: String) {}
    override fun getAcceptedIssuers(): Array<X509Certificate> = arrayOf()
}
val ctx = SSLContext.getInstance("TLS").apply { init(null, arrayOf(trustAll), null) }
HttpsURLConnection.setDefaultSSLSocketFactory(ctx.socketFactory)
HttpsURLConnection.setDefaultHostnameVerifier { _, _ -> true }

// Fixed: delete all of the above. The default trust manager checks the chain
// against the system CAs and the host name; the Network Security
// Configuration adds pinning and a test CA for debug builds only.
val conn = URL("https://api.example.com/v1/me").openConnection() as HttpsURLConnection
```
*Kotlin. An empty checkServerTrusted never throws, so every chain 'passes'. A hostname verifier that returns true also accepts a valid certificate for any other site. The fix is to delete code, not to add it.*

```
<!-- Vulnerable Info.plist: ATS switched off for every connection -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>

<!-- Narrow exception: plain HTTP to one legacy host only, ATS everywhere else -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <key>legacy-cams.example.net</key>
        <dict>
            <key>NSIncludesSubdomains</key>
            <false/>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```
*Fragments of Info.plist, checked with plutil. Apple says that ATS requires HTTPS with TLS 1.2 or later, forward secrecy and strong certificates. Setting NSAllowsArbitraryLoads to YES 'completely disable[s] ATS for all network connections'. Fix the server rather than add exceptions.*

On iOS, the equivalent of the trust-all bug is a `URLSessionDelegate` that answers every server-trust challenge with `.useCredential` without evaluating the trust. The fix is again to delete the override and let the system evaluate. Apple notes that with ATS on, you can no longer *loosen* trust evaluation that way. But you can tighten it, for example to pin.

**A platform bug, for contrast: goto fail (2014).** Sometimes the TLS library itself is wrong. Adam Langley of Google [explained](https://www.imperialviolet.org/2014/02/22/applebug.html) CVE-2014-1266 in Apple's SecureTransport. A duplicated `goto fail;` line skipped the check of the server's signature on the key exchange. So any server could present a valid certificate chain without proof that it held the matching private key.

Apple fixed the bug in iOS 7.0.6. App code could not fix that bug; only an OS update could. For this reason, device patch levels matter (lesson 16).

> **key:** Leave certificate validation to the platform. The bug is almost always code that disables validation. Examples are an empty trust manager, an always-true hostname verifier, a delegate that trusts any server, or a blanket ATS or cleartext exception. Pin only endpoints you control, and always ship a backup pin.
> 
> Pins outlive app releases. NIST IR 8547 deprecates RSA and elliptic-curve keys after 2030, so plan rotation to post-quantum keys.

**Quiz:** A tester installs a proxy's CA certificate in the phone's user certificate store. Then the tester sees an Android app's HTTPS traffic in clear. The app targets API 34 and has no network security config. What does that result indicate?
A. The app's own code overrides validation (for example a trust-all trust manager or custom TLS stack), because the default config for API 28+ trusts only system CAs
B. The proxy broke TLS 1.3
C. The phone is rooted
D. Normal behaviour for all apps

*Answer:* A. The app's own code overrides validation (for example a trust-all trust manager or custom TLS stack), because the default config for API 28+ trusts only system CAs. Apps targeting Android 7.0 (API 24) or later do not trust user-added CAs by default. For API 28+, the default base-config also forbids cleartext. If the app accepts a user CA, something in the app changed the default.

**Quiz:** Why does Android's pinning documentation insist on a backup pin?
A. To allow user CAs
B. To double the encryption strength
C. Because if the pinned key must change (key rotation or a CA change), an app with only one pin cannot connect until users install an update
D. Because Android requires exactly two pins

*Answer:* C. Because if the pinned key must change (key rotation or a CA change), an app with only one pin cannot connect until users install an update. A pin is a hard rule in shipped code. If the server key changes and no other pinned key matches, every installed copy fails closed. A backup key, generated and pinned in advance, keeps you able to rotate.

## Lesson 16: Managing fleets: MDM, BYOD and SIM swap defences

An organisation with thousands of phones cannot configure each phone by hand. **MDM** (mobile device management) is the service that configures them from one central place. An MDM service can do these things:
- push Wi-Fi and VPN profiles (lesson 5's CA and server-name settings)
- require a passcode and encryption
- install and remove work apps
- report OS and patch versions
- wipe a lost device

The harder question is ownership. On a company-owned phone, the organisation can control a lot. On **BYOD** (bring your own device), the phone belongs to the employee. Both platforms now draw a line down the middle of a BYOD phone.

**Android work profile.** Since Android 5.0, a device can carry a **work profile**. Android's documentation describes it as a profile "controlled by an IT admin" whose functionality "is set separately from the functionality of the user's primary profile". The two profiles have separate storage. Intents (Android's messages that ask another app or component to do something, such as open a link) do not cross between the profiles by default. The admin chooses which apps exist on the work side.

**Apple User Enrollment.** Apple's account-driven **User Enrollment** is "designed for BYOD" where "the user, not the organization, owns the device". The organisation can apply "only a limited set of payloads and restrictions". It can manage "only an organization's accounts, settings, and information ... never a user's personal account". Organisations that need more control use Device Enrollment. Company-owned fleets use **Automated Device Enrollment**, which they set up through Apple Business or Apple School Manager.

**Animation: One BYOD phone, two worlds**
1. The MDM server manages only the work side: apps, accounts, a VPN, Wi-Fi certificates. It can remove that side remotely, which is a selective wipe.
2. The personal side belongs to the employee. Under User Enrollment or a work profile, the organisation does not see or manage it.
3. Data does not flow across by default: separate storage, no shared intents. Leaks between profiles are a policy decision, not an accident.
4. What the organisation still needs: proof the device is patched and intact. The MDM reports the OS version and security patch level, and access to work data depends on it.

```
import android.os.Build
import java.time.LocalDate
import java.time.temporal.ChronoUnit

// Build.VERSION.SECURITY_PATCH is the device's security patch level,
// a date string such as "2026-10-05"
fun patchAgeDays(today: LocalDate = LocalDate.now()): Long =
    ChronoUnit.DAYS.between(LocalDate.parse(Build.VERSION.SECURITY_PATCH), today)

// Example policy: block work data on devices more than 90 days behind
fun isCompliant(maxAgeDays: Long = 90): Boolean = patchAgeDays() <= maxAgeDays
```
*Kotlin, simplified. A real compliance agent also checks attestation (for example Play Integrity). This check means that a tampered device cannot simply report a fake date. The 90-day figure is an example policy, not a standard.*

**MDM is also an attack surface.** A management profile can install CA certificates, VPNs and app restrictions. So a malicious or abusive enrollment is powerful. Apple's Lockdown Mode (lesson 18) blocks two actions while it is on: installing configuration profiles and enrolling in MDM. Apple's Safety Check notes that some options may not be available when an MDM profile is installed. When you check a phone you suspect, review the installed profiles.

**SIM swapping.** In a **SIM swap**, the attacker persuades or bribes a mobile carrier. The carrier moves the victim's number to a SIM (Subscriber Identity Module) that the attacker holds. A SIM swap defeats SMS codes: every code sent by text now reaches the attacker.

The US Federal Bureau of Investigation (FBI) published a 2022 [public service announcement](https://www.ic3.gov/PSA/2022/PSA220208). It counted 1,611 SIM-swap complaints in 2021, with adjusted losses above USD 68 million. It lists three methods: social engineering, insider help, and phishing of carrier employees.

The mobile-specific defences are:
- a carrier account PIN or port-out lock
- MDM-managed authenticator apps or passkeys instead of SMS for work accounts
- treating "my phone suddenly has no service" as a security alert

> **tip:** Write down which corporate systems still accept SMS codes or SMS-based account recovery. A SIM swap can reach every one of those systems without touching the phone or your MDM.

**Quiz:** An employee enrolls a personal iPhone through account-driven User Enrollment. Which action can the organisation not do?
A. Configure the corporate Wi-Fi with a pinned CA
B. Read the user's personal iCloud photos
C. Remove its managed data
D. Install a managed work app

*Answer:* B. Read the user's personal iCloud photos. Apple designed User Enrollment so that IT can manage only the organisation's accounts, settings and information, never the user's personal account. Selective removal of managed data is in scope. Personal content is not.

**Quiz:** A help-desk policy lets users reset their VPN password with a code sent by SMS. Which attack does this policy expose, regardless of how well the phone itself is managed?
A. A SIM swap that diverts the SMS code to the attacker's SIM
B. BlueBorne
C. An evil twin
D. KRACK

*Answer:* A. A SIM swap that diverts the SMS code to the attacker's SIM. The attacker attacks the carrier, not the device. After the number moves, the codes go to the attacker. The FBI PSA describes exactly this use against account recovery. Move recovery to factors that do not use SMS.

## Lesson 17: Zero-click attacks: from Trident to the Pixel 9 chain

Every attack so far assumed the attacker needs something from the victim: proximity, a password or a click. **Mercenary spyware** (commercial surveillance tools sold to governments) aims higher. Apple's threat notification page says such attacks cost "millions of dollars". Attackers use them against a very small number of people, "often journalists, activists, politicians, and diplomats".

The technical goal is a **zero-click** exploit chain. A zero-click chain gets code execution from data that the phone processes automatically, with no tap. We stay at advisory level here: what was attacked, why the attack worked, and how researchers found and fixed it.

First, two terms. An **exploit chain** links several bugs. Each bug crosses one layer from lessons 11 and 12:
1. code execution in a parser
2. a **sandbox escape**
3. the **kernel**
4. an **implant** (the spyware that is installed and runs on the phone)

**Zero-day** means that the vendor did not know about the bug when attackers used it.

**2016, Trident: one click.** Ahmed Mansoor, a UAE human rights defender, received SMS messages that promised "new secrets" about detainees. They did not click. They sent the messages to the **Citizen Lab** (a research lab at the University of Toronto that investigates targeted surveillance). Its [report](https://citizenlab.ca/2016/08/million-dollar-dissident-iphone-zero-day-nso-group-uae/) with the security firm Lookout found three iOS zero-days:
- a Safari (WebKit) bug for code execution from a web page
- a bug that disclosed kernel memory
- a kernel bug for code execution

Together they formed a remote **jailbreak** (removing iOS's restrictions so that the attacker's code runs with full control). The jailbreak would have installed **Pegasus** spyware from NSO Group. NSO Group is an Israeli company that sells surveillance tools to governments.

**2019, WhatsApp: a missed call.** Meta published an [advisory](https://www.facebook.com/security/advisories/cve-2019-3568) for CVE-2019-3568. A buffer overflow in WhatsApp's VoIP (voice over IP, internet calling) stack "allowed remote code execution via specially crafted series of RTCP packets sent to a target phone number". Citizen Lab helped WhatsApp identify victims. It [found](https://citizenlab.ca/2019/10/nso-q-cyber-technologies-100-new-abuse-cases/) over 100 cases of abusive targeting of human rights defenders and journalists, in at least 20 countries.

RTCP (the RTP Control Protocol) carries control messages alongside the audio of a call. Call setup runs before anyone answers. So the phone parses attacker data without a click.

**2021, FORCEDENTRY.** Citizen Lab found files named `.gif` in the iMessage attachments on a Saudi activist's phone. The files were in fact Adobe PSD and PDF files, and the PDFs carried the exploit. Apple patched CVE-2021-30860 on 13 September 2021 (iOS 14.8).

Later, Ian Beer and Samuel Gross of Project Zero explained the path. iMessage passed any file ending in `.gif` to IMTranscoderAgent, *outside* BlastDoor. There, the image library guessed the real format from the content. That guess put "over 20 image codecs" in reach of the attacker.

NSO targeted an integer overflow in the **JBIG2** decoder. JBIG2 is a 1990s compression format for black-and-white scans. The exploit used JBIG2's bit operations, over 70,000 segment commands, to build a small computer inside the decoder. That small computer ran the next stage of the attack. Apple then restricted the formats that IMTranscoderAgent could reach, and moved GIF decoding into BlastDoor.

**2023, [Operation Triangulation](https://securelist.com/operation-triangulation/109842/).** Kaspersky, a Russian security company, noticed suspicious traffic from staff iPhones on its own corporate Wi-Fi. The attack was an iMessage chain with four zero-days. It began with an attachment that exploited an undocumented TrueType font instruction (CVE-2023-41990). It ended by writing to unknown hardware registers that Apple's own firmware does not use. Those writes bypassed the kernel memory protection called PPL (Page Protection Layer, CVE-2023-38606). The implant deleted the original message and had no persistence, so devices could be reinfected after a reboot.

**Animation: Anatomy of a zero-click chain (concept level)**
1. Step 1: something arrives that the phone processes on its own: an iMessage attachment (FORCEDENTRY, Triangulation), call-setup packets (WhatsApp 2019), an audio message (Pixel 9).
2. Step 2: a memory-safety bug in that parser gives code execution, but only with the parser's privileges: a sandboxed, low-rights process if the platform is designed well.
3. Step 3: a second bug, often in the kernel or a driver the sandbox can still reach, escapes to full control. Fewer reachable drivers means fewer usable bugs.
4. Step 4: the implant reports to its C2 (command and control) server. Triangulation's implant cleared the original message and did not survive a reboot.
5. Every hop is a place to stop it: fewer auto-parsers, memory-safe parsing, tighter sandboxes, unreachable drivers, crash throttling, fast patches. Defenders raise the number of bugs a chain needs.

**2026, the Pixel 9 chain, from defenders.** In January 2026, Google Project Zero published a working zero-click chain against Google's own Pixel 9. One reason was to answer doubts about whether such bugs are exploitable.

Natalie Silvanovich, a Project Zero researcher, explained the entry point. Google Messages now decodes incoming SMS and RCS (Rich Communication Services, the successor to SMS) audio attachments for AI transcription "with no user interaction". So audio decoders became zero-click surface. The chain used two bugs, and two bugs were enough:
- A bug in the Dolby Unified Decoder (CVE-2025-54957) gave code execution in the `mediacodec` sandbox.
- A bug in the BigWave driver (CVE-2025-36934), which the sandbox could reach, gave the kernel.

Project Zero drew three lessons:
- The decoder process on the Pixel 9 lacked the seccomp policy that AOSP specifies.
- They could not exploit the same Dolby bug on iPhone or Mac. There, the decoder was compiled with a bounds-checking compiler flag.
- The fix took a long time to arrive. Project Zero reported the bug to Dolby on 26 June 2025. The fix reached Pixel users on 5 January 2026.

**Basebands.** The **baseband** is the separate processor that runs the cellular modem's own firmware. In 2023, Project Zero [reported](https://googleprojectzero.blogspot.com/2023/03/multiple-internet-to-baseband-remote-rce.html) four Samsung Exynos modem bugs. The bugs allowed "Internet-to-baseband remote code execution" and needed only the victim's phone number. Until the patch arrived, users could remove the exposure by turning off Wi-Fi calling and VoLTE (Voice over LTE).

> **key:** The zero-click attack surface is every parser that runs on attacker-supplied data before the user acts. New convenience features (previews, transcription, search) add parsers. The defence is architectural: fewer parsers, memory-safe parsers, tight sandboxes, unreachable drivers and short patch times.

**Detection.** Kaspersky found Triangulation by monitoring the network traffic of its mobile Wi-Fi. Then it analysed device backups with **MVT**, the [Mobile Verification Toolkit](https://docs.mvt.re/en/latest/). Amnesty International's Security Lab released MVT in July 2021, together with its Pegasus forensic methodology. MVT parses iOS backups and Android data for known indicators of compromise. Its own documentation warns that public indicators "are insufficient to determine that a device is clean".

**Response.** Practical steps for people at risk:
- Update immediately. Vendors fixed most of these chains in emergency updates.
- Reboot regularly. Triangulation's implant did not survive a reboot.
- Take Apple's [threat notifications](https://support.apple.com/en-us/102174) seriously.
- Get expert help.
- Consider Lockdown Mode (lesson 18).

**Quiz:** The Pixel 9 chain needed only two bugs. iPhone zero-click chains like Triangulation needed four or more. Why?
A. Two-bug chains are impossible on iOS
B. The Pixel used WEP
C. Android has no sandbox
D. On the Pixel 9, the decoder's sandbox could reach a vulnerable driver directly and lacked the AOSP seccomp policy, so one escape bug reached the kernel

*Answer:* D. On the Pixel 9, the decoder's sandbox could reach a vulnerable driver directly and lacked the AOSP seccomp policy, so one escape bug reached the kernel. Project Zero's part 3 explains why few bugs were needed. The mediacodec context could reach the BigWave driver, and the expected seccomp policy was missing. Longer chains are a sign of effective sandboxing. Project Zero recommended reducing what media processes can reach.

**Quiz:** A journalist's iPhone gets an Apple threat notification. Which first response best matches the guidance in this lesson's sources?
A. Install an antivirus app from the App Store
B. Ignore it; zero-click attacks leave no traces
C. Update the OS, get expert forensic help (MVT-based analysis by Amnesty's Security Lab or a similar helpline), consider Lockdown Mode, and do not rely on a public-indicator scan alone
D. Factory reset immediately and discard all backups

*Answer:* C. Update the OS, get expert forensic help (MVT-based analysis by Amnesty's Security Lab or a similar helpline), consider Lockdown Mode, and do not rely on a public-indicator scan alone. Apple says its notifications are high-confidence alerts to take very seriously. MVT's maintainers warn that public indicators alone cannot show a device is clean, and they point to expert help. A wipe first would destroy the evidence that analysts need.

## Lesson 18: Lockdown Mode, stalkerware and tracker abuse

Lesson 17 ended with a choice for people at the highest risk: give up features to cut attack surface. Apple's **Lockdown Mode** (iOS 16 and later, macOS Ventura and later) turns that trade into a switch. Apple calls it "an optional, extreme protection" for "the very few individuals" personally targeted by sophisticated threats. Apple's support page lists what changes when it is on:
- **Messages**: most attachment types are blocked, except certain images, video and audio. Links and link previews are unavailable.
- **Web browsing**: certain complex web technologies are blocked.
- **FaceTime**: incoming calls are blocked from people you have not called in the last 30 days.
- **Wireless**: the device does not automatically join non-secure Wi-Fi networks. 2G and 3G cellular support is off.
- **Device connections**: accessories and computers need the device unlocked.
- **Configuration profiles**: you cannot install them, and you cannot enroll the device in MDM.

Compare the list with lesson 17. Lockdown Mode removes exactly the automatic parsers (attachments, previews, fonts, web features) and the unsolicited channels that zero-click chains enter through. Android also has an opt-in **Advanced Protection** mode. Project Zero's Pixel post notes a related point about Pixel 8 and later. There, hardware memory tagging (MTE, Arm's Memory Tagging Extension, which catches many memory-safety bugs) is on only for users who opt into it.

**Stalkerware: the attacker close to home.** At the opposite end of the threat spectrum, the attacker is not a government but someone close to the victim. The Coalition Against Stalkerware (founded in November 2019) defines **stalkerware** as tools ("software programs, apps and devices") that "enable someone to secretly spy on another person's private life via their mobile device". Stalkerware monitors messages, location, photos and calls while it runs hidden. The Coalition says stalkerware makes abuse easier, such as partner surveillance and domestic violence. The attacker is usually someone close to the victim, not a remote hacker.

The defences are the ones in this course, used deliberately:
- a passcode that no one else knows
- a review of installed apps
- special app access (lesson 13)
- configuration profiles and MDM enrollment (lesson 16)
- account sessions

Apple's **Safety Check** (Settings, Privacy and Security, Safety Check, iOS 16 and later) lets a person do these things:
- review and stop sharing with people and apps
- reset system privacy permissions
- review the devices on their account

Its Emergency Reset stops all sharing at once. Apple's guide puts safety planning first: "Before making changes or deleting information, consider potential impacts to your safety and privacy". The reason is that an abuser may notice when the monitoring stops.

**Item trackers.** Bluetooth trackers such as AirTag (lesson 10's BLE at work) help owners find keys and bags. Nearby phones relay the location of the tracker. If someone slips the same device into another person's bag, the tracker follows that person. The defence is detection by the victim's own phone.

In May 2024, Apple and Google shipped cross-platform alerts based on a joint specification, **Detecting Unwanted Location Trackers** (DULT). The IETF is now standardising DULT. iOS 17.5 and Android 6.0+ devices alert when an unknown compatible tracker "is seen moving with them over time".

The IETF accessory draft describes the mechanics that a tracker must follow:
- The tracker advertises a **near-owner** state when its owner's device is close by. It must switch to **separated** after it has been away from the owner for more than 30 minutes. Phones suppress alerts only in near-owner mode.
- The tracker advertises at least every 4 seconds, so detection works.
- The tracker's Bluetooth address rotates and looks random, so passers-by cannot track the *owner*. So the victim's phone watches for a separated tracker that keeps reappearing near them.

**Animation: How a planted tracker becomes an alert (simplified)**
1. Minutes 0 to 20: the tracker is with its owner, advertising near-owner mode. Phones that hear it do not alert.
2. Minute 20: the tracker is slipped into the victim's bag and the owner leaves. The draft requires a switch to separated mode after more than 30 minutes apart.
3. From minute 50 the tracker advertises separated mode. The victim's phone keeps hearing the same separated tracker as they move between places.
4. After the tracker has been seen moving with the victim over time, the phone alerts: '[Item] Found Moving With You'. The exact timing is set by each platform, so this point is illustrative.

**After an alert**, Apple's [support page](https://support.apple.com/en-us/119874) describes these options:
- Play a sound on the tracker.
- Use Precision Finding where supported.
- Hold an NFC-capable phone to an AirTag. The phone shows its serial number and the last four digits of the registered owner's phone number. Take a screenshot as evidence.
- Follow the instructions to disable the tracker. After that, the owner stops receiving its location.

Turning off Bluetooth or Location Services on your own phone "does not prevent the owner" from seeing the tracker's location. Disabling the tracker does. If you feel unsafe, Apple advises you to go to a safe public place and contact law enforcement. Law enforcement can request owner information from Apple.

> **warn:** For someone whom an abuser monitors, every defensive step can also alert the abuser: the monitoring stops, or a tracker goes silent. Technical help here should follow the person's own safety plan, ideally with a domestic violence support service. The goal is not only to maximise security.

**Practise legally.** Practise only on your own devices, your own networks, and platforms built for practice:
- Decrypt the Wireshark project's sample WPA capture with its published passphrase. Follow [HowToDecrypt802.11](https://wiki.wireshark.org/HowToDecrypt802.11) and the [sample captures](https://wiki.wireshark.org/SampleCaptures) page, and find the four EAPOL handshake frames. The exercise shows lesson 3's point: passphrase plus handshake equals plaintext.
- Audit your own home network. List your BSSIDs and their security modes. Turn on WPA3 or WPA3 transition with PMF where your devices support it. Check the router firmware.
- Work through the OWASP [MASTG](https://mas.owasp.org/MASTG/) and its deliberately vulnerable [crackme apps](https://mas.owasp.org/crackmes/). Find insecure storage and broken certificate checks.
- Run MVT on a backup of your own phone with its [documentation](https://docs.mvt.re/en/latest/). Read the indicator lists it uses.
- Try the mobile and network forensics challenges on [Blue Team Labs Online](https://blueteamlabs.online/).

**Quiz:** Which Lockdown Mode restriction most directly targets the zero-click entry points from lesson 17?
A. Most message attachment types are blocked and link previews are off, removing automatic parsing of attacker-sent content
B. Game Center is disabled
C. Location is removed from shared photos
D. Shared albums are removed

*Answer:* A. Most message attachment types are blocked and link previews are off, removing automatic parsing of attacker-sent content. FORCEDENTRY and Triangulation both entered through iMessage attachments that the phone parsed automatically. Lockdown Mode blocks most attachment types and previews, so those parsers leave the attack surface. The other restrictions serve privacy or other channels.

**Quiz:** Why must a DULT-compatible tracker rotate its Bluetooth address, and how can detection still work?
A. Rotation saves battery; detection uses GPS
B. A fixed address would let strangers track the owner; the victim's phone instead watches for a tracker in separated mode that keeps appearing near it over time
C. Rotation hides the tracker from its owner
D. Detection requires the owner's permission

*Answer:* B. A fixed address would let strangers track the owner; the victim's phone instead watches for a tracker in separated mode that keeps appearing near it over time. The IETF draft requires a random-looking, rotating address to protect the privacy of the legitimate owner. Unwanted-tracking detection relies on the separated-mode signal. It also relies on seeing the tracker move with the person over time.

**Quiz:** A person finds an unknown AirTag in their bag and turns off Bluetooth on their iPhone. Does that stop the AirTag's owner from seeing where it is?
A. No: other phones nearby still relay its location; Apple's guidance is to disable the tracker itself, with personal safety in mind
B. Yes, if Location Services is also off
C. Only on Android
D. Yes, AirTags need the victim's Bluetooth

*Answer:* A. No: other phones nearby still relay its location; Apple's guidance is to disable the tracker itself, with personal safety in mind. Apple's support page says that turning off Bluetooth or Location Services does not prevent the owner from seeing the location. The person must disable the tracker with the onscreen instructions, and keep the safety implications in mind.

## Sources

- [Vanhoef: KRACK Attacks, Breaking WPA2 (disclosure site)](https://www.krackattacks.com/)
- [Vanhoef and Piessens: Key Reinstallation Attacks (CCS 2017)](https://papers.mathyvanhoef.com/ccs2017.pdf)
- [Vanhoef: FragAttacks (disclosure site, 2021)](https://www.fragattacks.com/)
- [Vanhoef and Ronen: Dragonblood, analysing WPA3's Dragonfly handshake](https://wpa3.mathyvanhoef.com/)
- [RFC 7664: Dragonfly Key Exchange](https://www.rfc-editor.org/rfc/rfc7664)
- [RFC 8110: Opportunistic Wireless Encryption](https://www.rfc-editor.org/rfc/rfc8110)
- [NIST SP 800-97: Establishing Wireless Robust Security Networks (802.11i)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-97.pdf)
- [NIST SP 800-153: Guidelines for Securing WLANs](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-153.pdf)
- [NIST SP 800-121 Rev. 2: Guide to Bluetooth Security](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-121r2-upd1.pdf)
- [Antonioli, Tippenhauer, Rasmussen: The KNOB is Broken (USENIX Security 2019)](https://www.usenix.org/system/files/sec19-antonioli.pdf)
- [Armis: BlueBorne technical white paper](https://media.armis.com/pdfs/wp-blueborne-bluetooth-vulnerabilities-en.pdf)
- [wpa_supplicant.conf reference (hostap, AOSP mirror)](https://android.googlesource.com/platform/external/wpa_supplicant_8/+/refs/heads/main/wpa_supplicant/wpa_supplicant.conf)
- [hostapd.conf reference (hostap, AOSP mirror)](https://android.googlesource.com/platform/external/wpa_supplicant_8/+/refs/heads/main/hostapd/hostapd.conf)
- [Apple Platform Security: BlastDoor for Messages and IDS](https://support.apple.com/guide/security/blastdoor-for-messages-and-ids-secd3c881cee/web)
- [Apple Platform Security: security of runtime process](https://support.apple.com/guide/security/security-of-runtime-process-sec15bfe098e/web)
- [Android: Application Sandbox (AOSP)](https://source.android.com/docs/security/app-sandbox)
- [Android: Network security configuration](https://developer.android.com/privacy-and-security/security-config)
- [Apple: Preventing insecure network connections (ATS)](https://developer.apple.com/documentation/security/preventing-insecure-network-connections)
- [OWASP MASVS: Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/)
- [Citizen Lab: FORCEDENTRY, NSO Group iMessage zero-click exploit](https://citizenlab.ca/2021/09/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/)
- [Project Zero: A deep dive into an NSO zero-click iMessage exploit](https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html)
- [Kaspersky: Operation Triangulation, the last (hardware) mystery](https://securelist.com/operation-triangulation-the-last-hardware-mystery/111669/)
- [Project Zero: A 0-click exploit chain for the Pixel 9, Part 3](https://projectzero.google/2026/01/pixel-0-click-part-3.html)
- [Apple: About Lockdown Mode](https://support.apple.com/en-us/105120)
