# Wireless and mobile security

Wi-Fi from WEP to WPA3, KRACK and evil twins, Bluetooth pairing and KNOB, then iOS and Android security models, mobile app storage and TLS bugs, MDM, and zero-click spyware.

Security · Core · 18 lessons · about 205 minutes · https://devdump.katkode.com/courses/wireless-mobile-security

Why it matters: Wi-Fi, Bluetooth and phone platform security, from KRACK and BlueBorne to zero-click spyware.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md), [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md)

## What you will learn

- Explain why WEP failed and walk through the WPA2 4-way handshake, from passphrase to PMK to PTK
- Compute WPA2's PMK and explain why a captured handshake allows offline guessing while WPA3-SAE does not
- Configure WPA2/WPA3-Enterprise clients to validate the RADIUS server, and detect rogue APs and evil twins
- Explain KRACK, FragAttacks, KNOB and BlueBorne at advisory level, with their fixes
- Describe the iOS and Android security models layer by layer, including permissions and least privilege
- Spot and fix insecure storage, hardcoded secrets and broken certificate validation in Kotlin and Swift apps
- Explain how zero-click chains work and how Lockdown Mode, MVT and tracker alerts help defenders

## Lesson 1: Why wireless is different: a medium anyone in range can hear

On a wired network an attacker has to get a cable into a port. On a wireless network the signal leaves the building by itself. Every frame your laptop sends is a radio transmission, and any receiver in range hears it, wanted or not. That one fact, a **shared medium**, explains most of this course: Wi-Fi security is mostly about making overheard frames useless and forged frames detectable.

A tiny example: Ana sits in a cafe and joins the network `CafeLab`. Bo sits in a car outside with a laptop. Bo does not need to join anything to receive Ana's frames; the radio waves reach the car anyway. Whether Bo can *read* them depends entirely on the encryption, which is what lessons 2 to 7 are about.

Some vocabulary first. **Wi-Fi** is the Wi-Fi Alliance's brand for products that implement **IEEE 802.11**, the wireless LAN standard from the IEEE (Institute of Electrical and Electronics Engineers). The pieces:

- An **access point** (AP) is the base station that bridges radio clients onto the wired network. A client device is called a **station** (STA) in the standard.
- The **SSID** (service set identifier) is the network's human-readable name, such as `CafeLab`. The **BSSID** (basic service set identifier) is the MAC address of one AP radio, so one SSID served by five APs has five BSSIDs.
- Frames come in three kinds: **data** frames carry your traffic, **management** frames run the network (beacons that announce an SSID, association, deauthentication), and **control** frames handle the radio channel.

**Monitor mode.** A normal Wi-Fi adapter filters what it hands to the operating system: frames addressed to that computer, plus broadcasts. The Wireshark project's [WLAN capture guide](https://wiki.wireshark.org/CaptureSetup/WLAN) explains that to see other stations' traffic, or management and control frames, the adapter must be put into **monitor mode** (also called rfmon mode), which switches that filter off and delivers every frame the radio receives. Defenders use the same mode in wireless sensors and site surveys.

The consequence for defence is stark. NIST SP 800-153 (the US National Institute of Standards and Technology's guide to securing wireless LANs) notes that **passive attacks** only listen and transmit nothing, so "there is nothing for an organization to monitor electronically". You cannot detect eavesdropping; you can only make it pointless.

**How far does the signal go?** Further than the walls suggest, and the listener decides. Radio engineers reason in **decibels** (dB, a logarithmic scale where each 10 dB is a factor of 10 in power). Power is given in **dBm** (decibels relative to one milliwatt, so 20 dBm is 100 mW) and antenna gain in **dBi** (decibels relative to an ideal antenna that radiates equally in every direction). The transmitter's power, plus antenna gains, minus the **path loss** along the way, gives the received power. In empty space the loss follows the free-space formula in ITU-R Recommendation [P.525](https://www.itu.int/rec/R-REC-P.525/en) (the International Telecommunication Union's radio standard): it grows by 6 dB every time the distance doubles. An attacker cannot change your transmitter, but they can add receive gain with a directional antenna, and every dB of gain buys distance.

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
*Run with Python 3. Assumptions stated in the code: 20 dBm transmitter on channel 6 (2437 MHz), a receiver that can decode down to -90 dBm. Free space is an upper bound; walls and bodies cut real range sharply, but the gain still adds directly.*

**Animation: Received signal vs distance, and what antenna gain buys**
1. With a laptop's ordinary antenna (0 dBi here) the free-space signal stays above the assumed -90 dBm decode limit out to about 3 km. Real buildings absorb much of that.
2. A 15 dBi directional antenna lifts the whole curve by 15 dB. The crossing point moves out by a factor of about 5.6 (10 to the power 15/20). The defender did nothing different.
3. Takeaway: your network's reach is set by the best receiver in the area, not by where your office walls are.

**Two things that are not security.** In 2001 William Arbaugh and colleagues at the University of Maryland showed, in [Your 802.11 Wireless Network has No Clothes](https://www.cs.umd.edu/~waa/wireless.pdf), that "closed" networks fail because management messages carry the SSID in the clear, and that MAC address allow-lists fail because MAC addresses "MUST appear in the clear even when WEP is enabled", so an attacker sniffs a permitted address and uses it. Hiding the SSID and filtering MACs are still common advice; neither survives a listener in monitor mode.

> **key:** Wireless security starts from one assumption: an attacker in radio range receives every frame, and can transmit frames of their own. Only cryptography (encryption plus authentication of every frame and of the network itself) changes what they can do with that position.

**Quiz:** Your office network hides its SSID and allows only a list of known MAC addresses. A visitor in the car park runs a laptop in monitor mode. What do these two controls stop?
A. Both stop the visitor from joining, because the SSID is secret
B. Neither: the SSID appears in management frames from legitimate clients and permitted MAC addresses travel in the clear, ready to be copied
C. MAC filtering stops them, hiding the SSID does not
D. They stop eavesdropping but not joining

*Answer:* B. Neither: the SSID appears in management frames from legitimate clients and permitted MAC addresses travel in the clear, ready to be copied. Arbaugh and colleagues showed both fail against a passive listener: clients reveal the SSID when they associate, and every frame carries source MAC addresses unencrypted. Use real authentication (WPA3 or 802.1X) instead.

**Quiz:** Why can't a wireless intrusion detection system alert on someone quietly recording your Wi-Fi traffic?
A. Because a passive receiver transmits nothing, so there is no signal to detect
B. It can: every receiver sends an acknowledgement
C. Because recording requires joining the network first
D. Because monitor mode is illegal

*Answer:* A. Because a passive receiver transmits nothing, so there is no signal to detect. NIST SP 800-153 makes this point: passive attacks only intercept radio transmissions, so there is nothing to monitor. Defences against eavesdropping are cryptographic, not detective.

## Lesson 2: WEP: how a 24-bit IV broke Wi-Fi's first encryption

The original 802.11 standard (1997) protected data with **WEP**, Wired Equivalent Privacy: the name states the goal, privacy equal to a cable. It failed so completely that its failure is the best introduction to why every later design looks the way it does.

WEP used **RC4**, a **stream cipher**: it turns a key into a long pseudorandom **keystream** and combines it with the plaintext using **XOR** (exclusive or: an output bit is 1 when the two input bits differ, so XORing the same keystream in a second time removes it again). Every station on the network shared one secret WEP key, 40 bits in the standard (104 bits in common vendor extensions). Because a stream cipher must never reuse a keystream, WEP added a per-frame **initialization vector** (IV): a 24-bit value sent in the clear and prepended to the secret key to form the RC4 key for that frame. NIST SP 800-97 sums it up: "a 104-bit WEP key with a 24-bit IV becomes a 128-bit RC4 key".

**Flaw 1: 24 bits are too few.** There are only $2^{24}$, about 16.8 million, IVs. Once an IV repeats, the keystream repeats, and (as with a reused one-time pad, the cipher that XORs a random key as long as the message and is unbreakable only if that key is never reused) XORing two ciphertexts cancels the keystream and leaves the XOR of the two plaintexts. Network traffic is full of predictable headers, so one known plaintext reveals the other. NIST SP 800-97 notes that a busy network exhausts a sequential IV space "in a few hours", and with random IVs the birthday paradox gives a 50% chance of a repeat after about $2^{12}$ frames.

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

**Flaw 2: the integrity check was not cryptographic.** WEP appended a CRC-32 checksum (cyclic redundancy check, an error-detecting code) and encrypted it. SP 800-97 explains why that fails: CRC-32 is linear, so an attacker knows which checksum bits flip when message bits flip, and "bit flipping survives the encryption process". Frames could be modified in flight without detection.

**Flaw 3: RC4's key schedule leaks the key.** In 2001 the cryptographers Scott Fluhrer, Itsik Mantin and Adi Shamir (the FMS attack) showed that with the public IV placed in front of the secret key, certain "weak" IVs make the first keystream byte leak key bytes. Adam Stubblefield, John Ioannidis and Aviel Rubin turned it into a [practical key recovery](https://www.ndss-symposium.org/ndss2002/using-fluhrer-mantin-and-shamir-attack-break-wep/) in 2002, and Erik Tews, Ralf-Philipp Weinmann and Andrei Pyshkin [recovered a 104-bit key](https://eprint.iacr.org/2007/120) from fewer than 40,000 frames in half of their runs, gathering the frames in under a minute.

> **warn:** A longer WEP key does not help. SP 800-97: the technique "has known flaws that are not mitigated by longer keys". The problems are the tiny IV, the linear checksum and RC4's key schedule, none of which depend on key length. If a device only supports WEP, treat its traffic as unencrypted and isolate it.

**Defender view.** Prevention is simple: no WEP and no TKIP (WEP's stopgap successor, lesson 3) anywhere. Detection: a wireless sensor or a site survey lists every BSSID and its security mode, and any WEP network is a finding. Response: replace or isolate the device on its own VLAN, behind a firewall, and run sensitive traffic over TLS or a VPN.

**Quiz:** Two WEP frames are sent with the same IV and the same shared key. What does an eavesdropper gain by XORing the two ciphertexts?
A. The CRC-32 values of both frames, but nothing else
B. The shared WEP key directly
C. The XOR of the two plaintexts, because the identical keystreams cancel
D. Nothing, because the IV is encrypted

*Answer:* C. The XOR of the two plaintexts, because the identical keystreams cancel. Same IV plus same key means the same RC4 keystream. XORing the ciphertexts removes it and leaves p1 XOR p2; one guessed plaintext then reveals the other and the keystream itself.

**Quiz:** A vendor offers 'WEP-256' with a 232-bit secret key. Does this fix WEP?
A. Partly: it fixes IV reuse but not bit flipping
B. No: the 24-bit IV still repeats, CRC-32 is still linear, and the key-schedule attacks still apply
C. Yes, as long as the IV is random
D. Yes, the key is now too long to brute force

*Answer:* B. No: the 24-bit IV still repeats, CRC-32 is still linear, and the key-schedule attacks still apply. None of WEP's three structural flaws depend on the key length. NIST SP 800-97 says exactly this about longer WEP keys.

## Lesson 3: WPA2: from passphrase to PMK to the 4-way handshake

While the IEEE wrote a proper fix (the **802.11i** amendment), the Wi-Fi Alliance, the industry group that certifies Wi-Fi products, published **WPA** (Wi-Fi Protected Access) in October 2002. Per NIST SP 800-97 it was a subset of the 802.11i draft designed to run on existing hardware; its cipher, **TKIP** (Temporal Key Integrity Protocol), still used RC4 but with per-packet keys and a real message integrity check. When 802.11i was ratified, the Alliance named compliant products **WPA2**. WPA2's cipher is **CCMP** (Counter Mode with CBC-MAC Protocol, CBC-MAC being an integrity tag computed with the cipher), built on **AES**, the Advanced Encryption Standard block cipher. CCMP is **authenticated encryption**: it hides each frame and attaches a tag that reveals any change to it.

WPA2 has two ways to get the shared starting secret. In **WPA2-Personal** (also called PSK, pre-shared key) everyone types the same passphrase. In **WPA2-Enterprise** each user logs in through 802.1X (lesson 5).

**Step 1: passphrase to PMK.** The root secret of a session is the **PMK** (Pairwise Master Key; pairwise because it belongs to one client and one AP). In PSK mode it comes straight from the passphrase. hostapd's configuration file (hostapd is the open-source AP software used by Linux and Android hotspots) says the passphrase is 8 to 63 characters and that "this conversion uses SSID so the PSK changes when ASCII passphrase is used and the SSID is changed". The mapping is **PBKDF2** (Password-Based Key Derivation Function 2, a deliberately slow function that turns a password into a key by repeating a keyed hash many times), with HMAC-SHA1 (a keyed hash built on SHA-1), the SSID as the **salt** (an extra input, so one password gives different keys on different networks) and 4,096 iterations.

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
*Real output (timing varies by machine). The first line matches the passphrase test vector in hostap's crypto module tests. Changing only the SSID gives a completely different PMK.*

**Step 2: PMK to session keys.** Every client already shares the PMK with the AP in PSK mode, so the PMK is not used to encrypt traffic directly. Instead, each time a client joins, the two sides run the **4-way handshake** to derive a fresh **PTK** (Pairwise Transient Key, transient because it lasts one session). Each side contributes a 32-byte random number: the AP's **ANonce** (authenticator nonce) and the client's **SNonce** (supplicant nonce; in 802.1X terms the AP is the authenticator and the client the supplicant). The derivation, as documented in wpa_supplicant's source (`wpa_pmk_to_ptk`), is:

$$
\begin{aligned}\text{PTK} = \text{PRF}\big(&\text{PMK},\ \text{``Pairwise key expansion''},\\ &\min(AA,SPA)\,\|\,\max(AA,SPA)\,\|\,\min(AN,SN)\,\|\,\max(AN,SN)\big)\end{aligned}
$$
*AA and SPA are the AP's and client's MAC addresses, AN and SN the two nonces. PRF is a pseudorandom function built on HMAC. Sorting with min and max makes both sides compute the same input.*

The PTK is then split three ways, per the KRACK paper by Mathy Vanhoef and Frank Piessens (KU Leuven): the **KCK** (Key Confirmation Key) computes a **MIC** (Message Integrity Check: a short tag computed from the message and a secret key, which nobody without the key can forge; cryptographers call it a message authentication code, a different MAC from a MAC address) on handshake messages; the **KEK** (Key Encryption Key) encrypts keys sent inside the handshake; the **TK** (Temporal Key) encrypts actual data frames with CCMP. Broadcast traffic uses a separate **GTK** (Group Temporal Key) that the AP hands to each client inside message 3. Every message carries a **replay counter** so old messages can be rejected.

**Animation: The WPA2 4-way handshake**
1. Both sides already hold the PMK (from the passphrase, or from 802.1X in Enterprise mode). The AP starts: message 1 carries its fresh ANonce and replay counter r. It is the only message with no MIC.
2. The client now has both nonces and both MAC addresses, so it derives the PTK. It sends its SNonce, protected by a MIC computed with the new KCK. This proves to the AP that the client knows the PMK.
3. The AP derives the same PTK and checks the MIC. Message 3 proves the AP also knows the PMK (its own MIC) and delivers the GTK encrypted under the KEK. Replay counter is now r+1.
4. The client acknowledges with message 4 and installs the keys; the AP installs the PTK when message 4 arrives. Data frames are now encrypted with the TK under CCMP.

> **key:** Messages 1 and 2 move the nonces; messages 3 and 4 deliver the group key and confirm the keys, which is also how the handshake protects against downgrades. The PMK itself never crosses the air, but everything else that goes into the PTK does.

**Predict:** Two people on the same WPA2-Personal network both know the passphrase. One of them records the other's 4-way handshake. Can they decrypt the other person's traffic?

*Answer:* Yes. The PMK depends only on the passphrase and SSID, which both know. The other inputs to the PTK (two nonces and two MAC addresses) were sent in the clear in messages 1 and 2. So anyone holding the passphrase who captured the handshake can compute that session's PTK.

The Wireshark project's [decryption guide](https://wiki.wireshark.org/HowToDecrypt802.11) relies on exactly this: give it the passphrase and SSID, and it decrypts any session whose four handshake messages are in the capture. A shared passphrase means shared confidentiality among everyone who knows it. WPA3 changes this (lesson 6).

**Quiz:** In WPA2-Personal, which inputs to a client's PTK travel over the air in the clear during the 4-way handshake?
A. Only the GTK
B. None; all are encrypted
C. Only the PMK
D. Both nonces and both MAC addresses

*Answer:* D. Both nonces and both MAC addresses. The ANonce and SNonce are in messages 1 and 2, and MAC addresses are in every frame header. Only the PMK stays secret, which is why the strength of the passphrase is everything in PSK mode.

**Quiz:** Why does the client's message 2 carry a MIC?
A. To prove to the AP that the client knows the PMK, using the KCK derived from it
B. To carry the GTK
C. To reset the replay counter
D. To encrypt the SNonce

*Answer:* A. To prove to the AP that the client knows the PMK, using the KCK derived from it. Only someone who knows the PMK can derive the right KCK and compute a MIC the AP will accept. That is the client's half of mutual authentication; message 3's MIC is the AP's half.

## Lesson 4: Why a captured handshake allows offline password guessing

Lesson 3 ended with a worrying fact: in WPA2-Personal every input to the PTK except the passphrase is sent in the clear. Now turn that around. Someone who does *not* know the passphrase records one client joining. They now hold the SSID, both MAC addresses, both nonces, and message 2 with its MIC. The MIC is a yes or no answer to the question "was this the passphrase?", and they can ask it as often as they like, on their own computers, without talking to the network again.

This is **offline guessing**: the attacker holds something that can check a guess (a verifier) and tests guesses on their own hardware as fast as it allows, with no lockout and no log entry on your side. Stolen password hashes are attacked the same way.

**Animation: One captured handshake becomes a guess-checking oracle**
1. Simplified concept view. One recorded join gives a listener the SSID, both MAC addresses, both nonces and message 2 with its MIC. Only the passphrase behind them is secret.
2. Each candidate passphrase must first pass through PBKDF2 with the SSID as salt and 4,096 iterations, the step from lesson 3 that is deliberately slow.
3. That candidate PMK, plus the recorded nonces and MAC addresses, gives a candidate PTK and its KCK, exactly as both real parties computed theirs.
4. The KCK recomputes message 2's MIC. A wrong passphrase gives a different MIC; the right one reproduces it. The recording answers yes or no to any guess.
5. The access point takes no part: no lockout, no log, no rate limit. Only the size of the passphrase space and the cost of each guess set how long this takes (next figure).

How long does that take? It depends on only two numbers: how many passphrases are possible, and how fast the attacker tests them. The size of the space is measured in **bits of entropy**: a passphrase chosen uniformly at random from $N$ possibilities has $\log_2 N$ bits. Eight random digits give $10^8$, about 26.6 bits; eight random lowercase letters give $26^8$, about 37.6 bits; four words picked at random from a 7,776-word list ($6^5$, one word per five dice rolls) give about 51.7 bits; ten random letters and digits give about 59.5 bits.

The attacker's speed is the assumption you must state. One CPU core managed about 1,900 guesses per second. A single modern graphics card running a cracking tool such as hashcat tests more than a million WPA2 guesses per second. Rented clusters do far more; the plot lets you slide that number.

**Animation: Days to try every passphrase, by entropy and attacker speed**
1. At 1,000 guesses per second (10^3, about one CPU core) 8 random digits fall in about 1.2 days and 8 random lowercase letters take about 6.6 years. Average time to success is half of these.
2. At an assumed 100,000 per second (10^5), 8 digits take 17 minutes and 8 lowercase letters 24 days. 4 random words still need over 1,000 years.
3. At an assumed 10 million per second (10^7) 8 lowercase letters fall in under 6 hours. 10 random letters and digits still need about 2,700 years. Each extra bit doubles the attacker's work.
4. Real passphrases are not random: people pick words, names and patterns, which attackers try first. A human-chosen 12-character phrase can sit far to the left of where its length suggests.

**Why the SSID salt only half helps.** A salt stops one precomputed table (passwords and their derived keys, computed once in advance and reused against every target) from working against every network. But the WPA2 salt is the SSID, not a random value. Two networks with the same name and the same passphrase have the same PMK, so a table computed once for a very common network name works against every network that kept that name. Renaming the network from the factory default costs nothing and removes that shortcut.

**What PBKDF2's 4,096 iterations buy.** Each guess costs 8,192 HMAC-SHA1 computations (4,096 for each of the two output blocks) instead of one. That is a constant factor fixed when the standard was written, while hardware keeps getting faster; it does not change the shape of the curve above.

**WPS skips the passphrase entirely.** Wi-Fi Protected Setup's PIN mode checks an 8-digit PIN in two halves and the last digit is a checksum, so [CERT/CC VU#723755](https://www.kb.cert.org/vuls/id/723755) counts at most 11,000 online tries, after which the AP hands over the network password. Turn WPS PIN off.

> **warn:** Changing the passphrase does not protect recordings already made: if an old passphrase is later guessed, every handshake recorded under it can be replayed into the PTK computation. With WPA2-Personal, the passphrase protects the past as well as the future.

**Defender view.**

- *Prevent:* use a long, randomly generated passphrase (NIST SP 800-97: it "must be a long and complex, possibly randomly generated" value), or better, move to WPA3-SAE (lesson 6), which removes the offline oracle, or to WPA2/WPA3-Enterprise (lesson 5), where each user has their own credentials and session keys.
- *Detect:* you cannot see the recording itself, and sometimes there is nothing else to see: the 2018 [PMKID technique](https://hashcat.net/forum/thread-7717.html) gets a guess-checking value from a single frame that many APs send to anyone who starts to join, with no client and no disconnection. When an attacker does need a client's handshake, watch for bursts of disconnections that force clients to rejoin, and for unknown radios advertising your SSID (lesson 8).
- *Respond:* if a passphrase may be known outside its intended group, rotate it, and treat past traffic on that network as readable.

**Quiz:** An attacker has recorded one WPA2-Personal handshake. Which defence actually slows their offline guessing?
A. Turning on the AP's lockout after 5 failed logins
B. Hiding the SSID
C. Having chosen a passphrase with many more bits of randomness
D. Rebooting the AP

*Answer:* C. Having chosen a passphrase with many more bits of randomness. Offline guessing never touches the AP, so lockouts and reboots do nothing, and the SSID is already in the recording. Only the size of the space the passphrase was drawn from, and the per-guess cost, set the attacker's time.

**Quiz:** Why is a network named after the router's factory default slightly easier to attack than a uniquely named one, even with the same passphrase strength?
A. Default names disable encryption
B. The SSID is the PBKDF2 salt, so work precomputed for that common name can be reused across all networks with that name
C. Default names use WEP
D. It is not; the SSID has no effect on the PMK

*Answer:* B. The SSID is the PBKDF2 salt, so work precomputed for that common name can be reused across all networks with that name. The PMK depends on both passphrase and SSID. A shared SSID across many networks lets an attacker amortise precomputation, the problem salts were meant to prevent.

## Lesson 5: WPA2-Enterprise: 802.1X, EAP and the certificate check that matters

Lesson 4's problem was one shared secret for everyone. **WPA2-Enterprise** (and WPA3-Enterprise) gives each user their own credentials and each session its own PMK. You met the machinery in network-attacks-defenses: **IEEE 802.1X** port-based access control, where the authenticator (here the AP) blocks a device until a **RADIUS** server says yes, and **EAP** (Extensible Authentication Protocol) carries the actual login method between the device and that server. On Wi-Fi, a successful EAP run produces key material that becomes the PMK, and then the same 4-way handshake from lesson 3 runs on top.

The EAP methods you will meet:

- **EAP-TLS**: both sides present certificates; no password at all.
- **PEAP** (Protected EAP) and **EAP-TTLS** (Tunneled TLS): the server presents a certificate, a TLS tunnel is built, and inside it the user sends a password-based login such as **MSCHAPv2** (Microsoft's challenge-response protocol, version 2).

**The pitfall: the client must check who it is talking to.** In PEAP and TTLS the *only* thing that authenticates the network to the user is the RADIUS server's certificate. A server proves who it is with a **certificate**: a signed statement binding its name to its public key. The signer is a **certification authority** (CA), an organisation the client already trusts to vouch for names, and operating systems ship with many CAs preinstalled. NIST SP 800-97 describes the trap: clients are commonly configured "to accept certificates signed by any certification authority" they trust, and many CAs are preinstalled. An attacker then sets up an AP with your SSID and a valid certificate from any of those CAs, and clients associate and hand over their login exchange. The wpa_supplicant documentation is blunter about the empty case: "If ca_cert and ca_path are not included, server certificate will not be verified. This is insecure".

The fix in SP 800-97 is two controls together: trust only the CA that signed your RADIUS certificate, and check the server's name.

**Animation: PEAP without a server name check: the user logs in to the wrong server**
1. Simplified. An attacker in the lobby broadcasts SSID CorpNet with an 802.1X configuration, using a certificate from a public CA for a domain they own. The laptop's profile trusts any public CA and checks no name.
2. The laptop starts PEAP. The fake server presents its certificate. It chains to a trusted public CA, so a misconfigured client accepts it.
3. Inside a tunnel that ends at the attacker, the laptop runs its MSCHAPv2 exchange. The attacker records the challenge and response. Known MSCHAPv2 weaknesses let them recover a password-equivalent hash of Ana's password from it, however strong the password is.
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
*wpa_supplicant.conf, the Linux and Android Wi-Fi client. ca_cert, domain_match (full-name match; domain_suffix_match allows subdomains) and ieee80211w are documented options. Laptops and phones expose the same two checks as 'CA certificate' and 'domain' fields, or through MDM profiles.*

**Why EAP-TLS is preferred.** With PEAP-MSCHAPv2 a misconfigured client hands the fake server its MSCHAPv2 exchange, and Microsoft's [2012 advisory](https://learn.microsoft.com/en-us/security-updates/securityadvisories/2012/2743314) warns that published tools turn captured MSCHAPv2 traffic into the user's credentials, so a strong password does not save it; with EAP-TLS the client proves itself with a private key that never leaves the device, so a fake server learns nothing reusable. Certificates need a PKI (public key infrastructure, the CA and the processes around it), which is why organisations usually issue them through device management (lesson 16).

**Defender view.** Push Wi-Fi profiles from MDM with the CA and server name pinned, so users never see a "trust this certificate?" prompt they could click through. On the RADIUS server, log every authentication with client MAC, user and AP; a user who authenticates successfully but whose laptop also appears in WIDS alerts near an unknown AP (lesson 8) is a lead worth following.

**Quiz:** A company uses PEAP-MSCHAPv2. Laptops trust the operating system's whole CA store and have no server name configured. What can an attacker with a public certificate for their own domain do?
A. Stand up an AP with the company SSID and receive users' MSCHAPv2 exchanges inside a tunnel that ends at the attacker
B. Decrypt the company's past traffic
C. Only cause a denial of service
D. Nothing; PEAP encrypts everything

*Answer:* A. Stand up an AP with the company SSID and receive users' MSCHAPv2 exchanges inside a tunnel that ends at the attacker. The client accepts any certificate chaining to a trusted CA, so the TLS tunnel happily terminates at the attacker. NIST SP 800-97 describes this exact scenario and its fix: a specific CA plus a server name check.

**Quiz:** Which two client settings together implement SP 800-97's advice for EAP server validation in wpa_supplicant?
A. identity and password
B. eap=MD5 and phase2
C. ssid and psk
D. ca_cert pointing to the company CA, and domain_match (or domain_suffix_match) naming the RADIUS server

*Answer:* D. ca_cert pointing to the company CA, and domain_match (or domain_suffix_match) naming the RADIUS server. ca_cert limits trust to your CA; domain_match checks the certificate's name. Either alone leaves a gap: a CA alone accepts any certificate that CA issued, a name alone accepts any CA.

## Lesson 6: WPA3: SAE, protected management frames and Enhanced Open

**WPA3** is the Wi-Fi Alliance's successor to WPA2 (a certification that, per the Dragonblood paper, mandates existing protocols rather than defining new ones). Its Personal mode replaces the PSK handshake's front end with **SAE**, Simultaneous Authentication of Equals: "equals" because there are no fixed client and server roles: RFC 7664 notes that either party may start the exchange and both may run it simultaneously. SAE is the Wi-Fi version of **Dragonfly**, a password-authenticated key exchange designed by Dan Harkins in 2008 and later published as RFC 7664.

The goal is in RFC 7664's definition of resistance to dictionary attack: "any advantage an adversary can gain must be directly related to the number of interactions she makes with an honest protocol participant and not through computation". In plain terms: a recording of an SAE exchange gives an eavesdropper nothing they can test guesses against. To try a password they must actually attempt a handshake with the AP, one guess per attempt, which the AP can see and rate-limit.

How, at concept level: each side mixes the password into a fresh elliptic-curve (computed with points on a mathematical curve, which allows short keys) **Diffie-Hellman** exchange ([named](https://www.rfc-editor.org/rfc/rfc2631) after Whitfield Diffie and Martin Hellman: each party picks a random secret, sends a public value derived from it, and both compute the same shared key, which a listener cannot). Each run picks new random secrets, sends a **commit** (values derived from the password and those secrets), then a **confirm** proving it computed the same key. What crosses the air depends on random secrets the eavesdropper never sees, so a wrong guess cannot be checked against it. The resulting PMK is different for every connection. The Wireshark guide notes the practical consequence: in WPA3 "a different PMK is used for each connection in order to achieve forward secrecy", so knowing the password and capturing a handshake is no longer enough to decrypt it, unlike lesson 3's predict question.

**Animation: What an eavesdropper can test: WPA2-PSK vs WPA3-SAE**
1. WPA2-PSK: the PMK is a fixed function of passphrase and SSID, and the MIC on the air is keyed from it. That makes the recording a verifier.
2. The eavesdropper takes the recording home and tests guesses at hardware speed, as in lesson 4.
3. WPA3-SAE: the password is folded into a Diffie-Hellman exchange with fresh secrets on both sides. The eavesdropper records the commit and confirm messages too.
4. But those messages cannot confirm or refute a guess without the secret random values. The only way to test a password is to run SAE with the real AP, one try at a time, visibly.

**Dragonblood: implementations and transitions matter.** In April 2019 Mathy Vanhoef (then at NYU Abu Dhabi) and Eyal Ronen (Tel Aviv University) published [Dragonblood](https://wpa3.mathyvanhoef.com/). Two classes of problem:

- **Downgrade.** In **transition mode** an AP accepts both WPA3-SAE and WPA2-PSK with the same password, so older clients still work. An attacker can set up a WPA2-only rogue copy; WPA3-capable clients connect to it and leave a WPA2 handshake, which is guessable offline exactly as in lesson 4.
- **Side channels.** The original way of turning a password into a curve point, called **hunting and pecking** in RFC 7664 (it keeps trying candidate values until one lands on the curve), loops a password-dependent number of times, so timing and cache behaviour leak information that narrows the password. The paper's proposed design changes went into a new draft of the protocols; hostapd now offers a replacement password-to-element method called **hash-to-element** (H2E), selected with `sae_pwe`.

**PMF (Protected Management Frames, IEEE 802.11w).** 802.11i encrypted data frames but, as NIST SP 800-97 notes, "does not offer protection to control or management frames", so anyone could forge a deauthentication frame and knock a client off (and make it rejoin, producing a fresh handshake to record). PMF protects disconnection frames and certain action frames: unicast ones against eavesdropping and forgery, broadcast ones against forgery. It does not cover beacons or the frames sent before keys exist, so it does not stop an evil twin. The Wi-Fi Alliance requires PMF on all WPA3 networks and for all new certified devices.

**OWE (Opportunistic Wireless Encryption, RFC 8110), marketed as Wi-Fi Enhanced Open.** For cafes and airports with no password at all: client and AP run a Diffie-Hellman exchange during association, so each client gets its own encryption keys and a passive listener sees only ciphertext. RFC 8110 is explicit that it "provides encryption of the wireless medium but no authentication": it stops eavesdropping, not an evil twin (lesson 8).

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
*Option names and meanings from hostapd's documented hostapd.conf. transition_disable bit 0 tells clients that have connected with SAE to disable WPA2-Personal for this network in future.*

> **key:** SAE moves password guessing from offline (unlimited, invisible) to online (one try per handshake, visible to the AP). PMF stops forged disconnections. OWE encrypts open networks but does not authenticate them. None of them makes a weak password strong against online guessing.

**Quiz:** A network runs WPA3 transition mode (SAE and WPA2-PSK with the same password). What is the main residual risk Dragonblood identified?
A. Transition mode leaks the password in beacons
B. SAE can be decrypted passively
C. An attacker can lure WPA3-capable clients to a WPA2-only rogue network and record a handshake that allows offline guessing
D. PMF is disabled by WPA3

*Answer:* C. An attacker can lure WPA3-capable clients to a WPA2-only rogue network and record a handshake that allows offline guessing. Transition mode exists for backwards compatibility, and that compatibility is the attack: the WPA2 half reintroduces lesson 4's offline oracle. Moving to WPA3-only, or using transition_disable once all clients support SAE, closes it.

**Quiz:** An airport switches its open Wi-Fi to OWE (Enhanced Open). Which threat does this remove?
A. Passive eavesdroppers reading other passengers' unencrypted traffic
B. Phishing pages on the captive portal
C. All man-in-the-middle attacks
D. An attacker running a fake 'Airport-Free' access point

*Answer:* A. Passive eavesdroppers reading other passengers' unencrypted traffic. OWE gives each client its own keys from an unauthenticated Diffie-Hellman exchange, which defeats passive listening. With no authentication, a client cannot tell the real AP from a fake one.

**Quiz:** Why did attackers like forged deauthentication frames on WPA2 networks without PMF?
A. They decrypt data frames
B. They disconnect clients, which then rejoin and run a new 4-way handshake that a listener can record
C. They change the passphrase
D. They disable CCMP

*Answer:* B. They disconnect clients, which then rejoin and run a new 4-way handshake that a listener can record. Without PMF, management frames are unauthenticated, so anyone can forge a disconnection. The rejoin produces a fresh handshake for offline guessing. PMF makes such forged frames detectable and ignored.

## Lesson 7: KRACK and FragAttacks: when the standard itself is wrong

Lessons 3 to 6 were about guessing passwords. **KRACK** (Key Reinstallation Attacks), published by Mathy Vanhoef and Frank Piessens in October 2017, needed no password at all. Its target was the 4-way handshake's state machine, and it affected, in Vanhoef's words, "all modern protected Wi-Fi networks", personal and enterprise, WPA and WPA2, every cipher. The handshake had formal security proofs; the proofs did not model when keys get installed.

Authenticated ciphers like AES-CCMP and GCMP (Galois/Counter Mode Protocol, another AES-based Wi-Fi cipher) need a **nonce** (number used once) per message. Inside, they run AES in counter mode, which turns key plus nonce into a keystream much like lesson 2's RC4, so reusing a nonce with the same key repeats the keystream. In WPA2 the nonce is a packet counter that starts at 1 when the TK is installed and increases with each frame.

**The bug.** Radio messages get lost, so the standard says the AP retransmits message 3 if it receives no message 4. The client, on receiving message 3, installs the PTK, and the CCS 2017 paper found that clients reinstall it each time message 3 arrives, which resets the incremental transmit packet number (the nonce) and the receive replay counter. An attacker who can delay frames (the paper uses a **channel-based man-in-the-middle**: they clone the AP on a different radio channel and relay frames between the two) blocks message 4, lets the AP retransmit message 3, and forwards it. The client reinstalls the same key with the counter back at 1, and starts reusing nonces.

wpa_supplicant 2.4 and later (and so Android 6.0 and later) had a worse variant: following a remark in the standard, it cleared the key from memory after installing it, so the reinstall installed an **all-zero key**.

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

What KRACK did and did not do, from the disclosure site: it did not reveal the Wi-Fi password or the PTK; it let the attacker decrypt (and with TKIP or GCMP, forge) frames, replay frames, and hijack unencrypted TCP connections. "Changing the password of your Wi-Fi network does not prevent (or mitigate) the attack." The fix was software: install a key only once. Clients needed the patch for attacks on clients; APs needed it mainly if they supported fast roaming (802.11r) or acted as clients themselves. The coordinated advisory is [CERT/CC VU#228519](https://www.kb.cert.org/vuls/id/228519), with ten CVEs.

**FragAttacks** (fragmentation and aggregation attacks, Vanhoef, May 2021) found three more design flaws dating back to 1997, plus widespread implementation bugs. The design flaws: the flag saying a frame contains several aggregated frames was not authenticated (CVE-2020-24588); receivers would reassemble fragments decrypted under different keys (CVE-2020-24587); and fragments were not cleared from memory on reconnect (CVE-2020-24586). The site judged the design flaws hard to abuse; the bigger practical risk was implementation bugs such as devices accepting plaintext frames on a protected network.

> **tip:** Both disclosures make the same point about layering. KRACK's and FragAttacks' demos stole data only from connections that were not otherwise encrypted; the FragAttacks site notes that sites using HSTS (always-HTTPS, lesson 9) were protected. Wi-Fi encryption protects the hop to the AP. TLS protects the whole path. Design as if the Wi-Fi layer can fail.

**Defender view.** Prevention is patching, and the hard part is inventory: the FragAttacks site points out that smart-home and other internet-of-things devices "are rarely updated", and for them Wi-Fi security is the last line of defence. Keep a list of every Wi-Fi device and its firmware status, put devices that cannot be patched on an isolated network, and require TLS for everything sensitive. Detection is limited: a channel-based man-in-the-middle shows up to wireless sensors as a cloned BSSID on a second channel, which is lesson 8's rogue-AP detection.

**Quiz:** After KRACK was announced, a home user changed their Wi-Fi password but did not update their phone. Are they protected?
A. No: KRACK never needed the password; the unpatched phone still reinstalls keys and reuses nonces
B. Yes, if the new password is long
C. Only if they also hid the SSID
D. Yes, the attacker now lacks the password

*Answer:* A. No: KRACK never needed the password; the unpatched phone still reinstalls keys and reuses nonces. The attack manipulates when an already-negotiated key gets installed. The password is irrelevant, as the KRACK FAQ says. Only patching the client's handshake logic fixes it.

**Quiz:** Why does reinstalling an in-use key break CCMP's security, even though the key itself stays secret?
A. It disables the MIC
B. The reinstall reveals the key on the air
C. It resets the packet counter used as the nonce, so frames are encrypted under the same key and nonce again, repeating keystream
D. It downgrades CCMP to WEP

*Answer:* C. It resets the packet counter used as the nonce, so frames are encrypted under the same key and nonce again, repeating keystream. CCMP (like any counter-mode scheme) is safe only while key and nonce pairs never repeat. Resetting the counter to 1 under the same key repeats them. It is the same keystream reuse that broke WEP in lesson 2.

## Lesson 8: Rogue access points, evil twins and how enterprises find them

Two different threats share the label "fake access point":

- A **rogue AP** is an unauthorised access point attached to *your* wired network: an employee's travel router plugged into a desk port, or a device planted by an attacker. NIST SP 800-153 warns it "can provide a backdoor into the wired network, bypassing perimeter security mechanisms, such as firewalls".
- An **evil twin** is an attacker's AP that *imitates* your network (same SSID, sometimes the same BSSID) so that clients connect to it instead. It sits between the clients and the internet: the on-path position from network-attacks-defenses.

How easily clients fall for a twin depends on the security mode. Devices remember networks by name. For an **open** network any twin works. For **WPA2/WPA3-Personal** the twin must know the passphrase to complete the handshake, so a shared passphrase that leaks (posted on a wall, say) is enough. For **Enterprise** networks it works only against clients that skip server certificate validation (lesson 5).

**Animation: Where fake access points sit, and where sensors see them**
1. Normal state: two inventoried APs serve CorpNet from the corporate LAN. Each radio has a known BSSID.
2. A rogue AP: someone plugs a travel router into a desk port. Anyone near it gets onto the LAN behind the firewall, whatever SSID it uses.
3. An evil twin outside the building advertises CorpNet with a stronger signal. A client that cannot tell them apart may roam to it.
4. Detection: a sensor in monitor mode hears every beacon and reports to the WIDS server. An unknown BSSID claiming CorpNet is an alert; so is a rogue device whose MAC shows up on a switch port.

**WIDS and WIPS.** A **wireless intrusion detection system** (WIDS; with active blocking, a WIPS, and NIST writes WIDPS for both) uses sensors placed around a site that listen on all channels. SP 800-153 lists what continuous monitoring should detect: unauthorised devices including rogue APs; misconfigured devices or weak protocols; unusual usage (many failed joins, huge client counts); active scanning tools; denial of service ("a large number of events involving the termination of WLAN sessions"); and impersonation, such as a device spoofing another's identity. Sensors can also locate a threat by comparing its signal strength at several sensors, so someone can walk over and find it.

The core logic is a comparison against an inventory, which you can write yourself.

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
*Run with Python 3 on made-up sensor data. The second alert is a twin that copied a real BSSID but advertises an open network: the security mode gives it away. Real WIDS products add signal-strength location and wired-side checks.*

**Detecting rogue APs from the wired side.** A rogue AP often uses its own SSID, so SSID matching misses it. Wired signals help: a new MAC address appearing on an access port, a device answering DHCP that should not, or the same vendor MAC prefix seen both on a switch port and as a BSSID in the air. 802.1X on wired ports (network-attacks-defenses) stops an unknown router from getting onto the LAN at all.

**Response.** Locate the device with signal strength, remove it, and find out how it got there. SP 800-153 cautions against active scans of devices that might belong to someone else: identify and locate rather than attack. Never send forged frames against neighbouring networks; interfering with other people's radio networks can break the law.

> **warn:** An evil twin of an *open* network is indistinguishable from the real one at the Wi-Fi layer: there is nothing to authenticate. Users on open or OWE networks must rely on TLS (lesson 9) for everything that matters.

**Quiz:** A sensor hears a BSSID that is in your inventory, but it now advertises CorpNet as an open network instead of WPA3-Enterprise. What is the most likely explanation?
A. The AP was upgraded
B. An attacker is spoofing that AP's BSSID to look legitimate, but cannot copy the Enterprise authentication
C. Normal roaming behaviour
D. A KRACK attack in progress

*Answer:* B. An attacker is spoofing that AP's BSSID to look legitimate, but cannot copy the Enterprise authentication. Copying a MAC address is trivial; copying the RADIUS server's certificate and keys is not. A security-mode mismatch on a known BSSID is a classic impersonation signal.

**Quiz:** An employee plugs a cheap travel router into their desk port to get better Wi-Fi, with its own SSID 'Jo-Hotspot' and WPA2-PSK. Which control would have stopped this from opening a path into the LAN?
A. Hiding the CorpNet SSID
B. OWE on the guest network
C. WPA3 on the corporate APs
D. 802.1X on the wired access port, so an unauthenticated device gets no network access

*Answer:* D. 802.1X on the wired access port, so an unauthenticated device gets no network access. The rogue AP's risk is on the wired side: it bridges radio clients onto your LAN. Port-based authentication blocks unknown devices at the switch. WIDS would detect it; 802.1X prevents it.

## Lesson 9: Public Wi-Fi and captive portals in the HTTPS era

"Never use public Wi-Fi" was sound advice when most sites used plain HTTP: anyone on the same open network could read and change pages. Today most traffic is HTTPS, which changes what a hostile hotspot can do. A precise picture of what remains is more useful than blanket fear.

First, the thing every hotel and airport network has: a **captive portal**, a network that, in RFC 8952's definition, limits access "until some requirements have been fulfilled", such as accepting terms or entering a room number, usually in a web page.

**How portals work, and why that is ugly.** RFC 8952 (Captive Portal Architecture, from the IETF, the Internet Engineering Task Force) states that current portals "typically implement some variations of forging DNS or HTTP responses", and some even attempt a man-in-the-middle proxy of HTTPS. In other words, the legitimate network behaves exactly like an attacker so it can show you its login page. Operating systems cope by fetching a known **canary URL** over plain HTTP when they join a network; if the answer is not the expected one, they assume a portal and open a mini browser.

RFC 8952 sets the requirement that new solutions "MUST NOT require the forging of responses", with the network instead advertising a portal API through DHCP or router advertisements ([RFC 8910](https://www.rfc-editor.org/rfc/rfc8910)) served over HTTPS. Until that is universal, the habit "a certificate warning on public Wi-Fi is normal" is exactly what an attacker exploits.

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
*An HTTPS response that sets HSTS (HTTP Strict Transport Security, RFC 6797). max-age is in seconds (one year here). RFC 6797 says browsers must ignore it if it arrives over plain HTTP, and should give users no option to click through certificate errors for such a host.*

**What a hostile hotspot can still do in the HTTPS era**, roughly in order of practical risk:

- Exploit the *first* plain-HTTP request to a site with no HSTS. RFC 6797 calls this the "Bootstrap MITM Vulnerability"; browsers mitigate it with built-in preload lists of HSTS sites.
- Phish through the portal page itself ("log in with your email account to get Wi-Fi").
- Attack apps that do not validate certificates properly (lesson 15). A browser warns; a buggy app may silently accept the attacker's certificate.
- See metadata: which IP addresses you contact, DNS queries unless encrypted DNS is used, and server names in TLS unless Encrypted Client Hello is used.
- Attack the device itself over the local network, for example through exposed services or wireless stack bugs (lessons 7 and 10).

**Defender view.** For users: prefer networks with real authentication; treat a certificate warning on public Wi-Fi as an attack, not a portal quirk; use a VPN where policy requires it. For organisations: HSTS with preload on every web property; managed devices that use encrypted DNS and an always-on VPN; and for the hotspot operator, OWE plus the RFC 8910 portal API.

> **key:** On public Wi-Fi, TLS with correct certificate validation is what protects you, not the Wi-Fi layer. The risks that remain are the places where TLS is missing (first HTTP request, portal page) or broken (apps that skip validation).

**Quiz:** A user on hotel Wi-Fi types `bank.example` (no https://) into a browser that has never visited it, and the site is not on the HSTS preload list. Where is the risk?
A. The first request goes out as plain HTTP, so a hostile network can answer it and keep the user on an attacker-controlled HTTP page
B. Only the DNS lookup is exposed
C. The bank's certificate will be stolen
D. None; the bank uses HTTPS

*Answer:* A. The first request goes out as plain HTTP, so a hostile network can answer it and keep the user on an attacker-controlled HTTP page. This is RFC 6797's bootstrap MITM problem: HSTS only helps after the browser has seen the header over HTTPS, or if the site is preloaded. Preloading moves the protection to the very first visit.

**Quiz:** Why do RFC 8952's authors want captive portals to stop forging DNS and HTTP responses?
A. Because portals need IPv6
B. It is slow
C. Because it makes the legitimate network indistinguishable from an attacker, breaks DNSSEC and non-browser apps, and trains users to accept interception
D. Because HTTP is deprecated

*Answer:* C. Because it makes the legitimate network indistinguishable from an attacker, breaks DNSSEC and non-browser apps, and trains users to accept interception. The architecture's first requirement is that solutions must not require forging responses, and should let clients detect TLS interception without human exceptions. Interception by design teaches the wrong habit.

## Lesson 10: Bluetooth and BLE: pairing, KNOB and BlueBorne

**Bluetooth** is named after Harald "Bluetooth" Gormsson, the tenth-century king who united Denmark and Norway; per the [Bluetooth SIG](https://www.bluetooth.com/about-us/bluetooth-origin/) (Special Interest Group, the body that runs the standard), Jim Kardach of Intel proposed it in 1996 as a placeholder code name because the project aimed to unite the PC and mobile industries, and the placeholder stuck. It is not an acronym.

There are two radio families. **BR/EDR** (Basic Rate / Enhanced Data Rate, often called Bluetooth Classic) carries headsets and car audio. **BLE** (Bluetooth Low Energy) carries fitness bands, locks, medical sensors and item trackers. Both are short range by design, but lesson 1's radio maths applies: a better antenna extends range.

Security starts with **pairing**: two devices that have never met create a shared long-term key. Everything later (encryption, reconnecting without asking) depends on how well pairing resisted eavesdroppers and men-in-the-middle.

NIST SP 800-121 (Guide to Bluetooth Security) describes the modern method, **Secure Simple Pairing** (SSP), which added elliptic-curve Diffie-Hellman (ECDH) so that a passive eavesdropper cannot compute the key. SSP chooses an **association model** from what each device can display or type:

- **Numeric Comparison**: both screens show a six-digit number and the user confirms they match. Protects against a man-in-the-middle (MITM).
- **Passkey Entry**: one device shows six digits, the user types them on the other. Protects against MITM.
- **Just Works**: for devices with no screen or keyboard (a headset). Same exchange, but nobody compares anything, so "Just Works provides no MITM protection".
- **Out of Band** (OOB): keys are exchanged over another channel such as NFC (near-field communication, the tap-to-pair radio).

BLE's older **LE Legacy Pairing** was weaker: in its Just Works mode the temporary key is all zeros, so an eavesdropper "does not need to guess" it. **LE Secure Connections** (Bluetooth 4.2) brought ECDH to BLE, and a **Secure Connections Only** mode refuses anything older.

**KNOB (Key Negotiation of Bluetooth), 2019.** Daniele Antonioli (Singapore University of Technology and Design), Nils Ole Tippenhauer (CISPA) and Kasper Rasmussen (University of Oxford) looked past pairing to the next step. After two BR/EDR devices authenticate, their Bluetooth chips negotiate how many bytes of entropy the encryption key will have: any value from 1 to 16, as the specification allowed. The negotiation runs over **LMP** (Link Manager Protocol, chip-to-chip control messages) and is "neither encrypted nor authenticated", and the operating system above the chip never sees it. An attacker in range rewrites the proposals so both sides agree on **one byte**, then tries all 256 keys. It worked even with Secure Connections, and every device they tested was vulnerable: the paper lists more than 14 chips across 21 devices, all accepting a 1-byte key except Apple's W1 chip, which still accepted 7 bytes.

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
*Python 3. The rate is an assumption to make the comparison concrete. The SIG's 7-byte minimum is a floor that blocks KNOB's instant break, not a recommended strength; full 16-byte keys are the norm.*

The SIG's [statement](https://www.bluetooth.com/security/statement-key-negotiation-of-bluetooth) updated the Core Specification "to recommend a minimum encryption key length of 7 octets for BR/EDR connections". The CERT/CC note is [VU#918987](https://www.kb.cert.org/vuls/id/918987) (CVE-2019-9506).

**BlueBorne, 2017.** Ben Seri and Gregory Vishnepolsky of the security firm Armis found eight vulnerabilities across the Bluetooth stacks of Android, Linux, Windows and iOS. Their white paper stresses two misconceptions: that Bluetooth connections need paired devices ("which they do not") and that a device's Bluetooth address is hidden when not discoverable ("which they are not"). The attack did not need the target to be discoverable or paired, or the user to approve anything. One example from CERT/CC's [VU#240311](https://www.kb.cert.org/vuls/id/240311): Linux's L2CAP configuration code (L2CAP, the Logical Link Control and Adaptation Protocol, is Bluetooth's packet multiplexing layer) did not check a length before unpacking, overflowing "a 64 byte buffer on the kernel stack" (CVE-2017-1000251). Bluetooth stacks run inside the kernel or as highly privileged processes, so a parser bug there is a remote path to full control.

> **key:** Bluetooth has two separate risk classes. Protocol design (pairing models, KNOB's unauthenticated negotiation) decides what a nearby listener or MITM can do to a correct implementation. Implementation bugs (BlueBorne) let a nearby attacker run code, with no pairing at all. Updates fix both; turning Bluetooth off removes the second.

**Defender view.** Prevent: patch phones, laptops and especially embedded devices; prefer devices that support Secure Connections and use Numeric Comparison or Passkey Entry; turn Bluetooth off on servers and kiosks that do not need it; for high-assurance environments, Secure Connections Only mode. Detect: Bluetooth is rarely monitored, so inventory what is enabled, and where policy requires, survey for unexpected devices. Respond: when a stack bug like BlueBorne is announced, the exposure is every device with the radio on, which makes radio inventory part of patch triage.

**Quiz:** A smart lock pairs with phones using BLE Legacy Pairing in Just Works mode. What can a passive eavesdropper who records the pairing do?
A. Nothing, BLE is always encrypted
B. Derive the keys, because Legacy Just Works uses an all-zero temporary key
C. Only learn the lock's name
D. Cause the lock to require Numeric Comparison

*Answer:* B. Derive the keys, because Legacy Just Works uses an all-zero temporary key. NIST SP 800-121: in LE Legacy Pairing Just Works, the temporary key is zero, so an eavesdropper does not need to guess it. LE Secure Connections uses ECDH, which defeats passive eavesdroppers.

**Quiz:** Why could the KNOB attack succeed even against devices using Bluetooth's strongest pairing mode?
A. Because the key-length negotiation happens later, between the chips, over unauthenticated LMP messages the OS never sees
B. Because the attacker knew the PIN
C. Because KNOB broke ECDH
D. Because Secure Connections uses short PINs

*Answer:* A. Because the key-length negotiation happens later, between the chips, over unauthenticated LMP messages the OS never sees. Pairing was fine; the attacker shrank the *derived* encryption key's entropy afterwards. The fix enforces a minimum key length so a downgraded negotiation is rejected.

## Lesson 11: iOS: code signing, sandbox, Secure Enclave and BlastDoor

The rest of the course moves from the radio to the device in your pocket. A phone holds more about a person than any laptop: messages, photos, location history, banking, health data, and the codes that unlock everything else. Its threat model is also unusual: it is always on, always connected, and constantly parsing data that strangers send it (messages, calls, images).

os-security-isolation already covered iOS sandboxing and entitlements at concept level. This lesson assembles the full iOS defence, using Apple's *Platform Security* guide, from the outside in.

**1. Only signed code runs.** iOS requires "that all executable code be signed using an Apple-issued certificate". Developers join the Apple Developer Program, Apple verifies their real-world identity, and App Store apps are reviewed. At launch, the system checks the signature of every dynamic library a process links against: an app may load only system libraries or libraries carrying its own 10-character **Team ID**. This stops an app from loading someone else's code into itself or modifying its own code at run time.

**2. Every app is sandboxed.** "All third-party apps are sandboxed": each gets a randomly assigned home directory, runs as the unprivileged user `mobile`, and reaches other apps' data only through services iOS provides. The operating system partition is mounted read-only. **Entitlements**, signed key-value pairs, grant specific capabilities, and because they are signed "they can't be changed".

**3. Memory protections.** Address Space Layout Randomization (ASLR) and ARM's Execute Never (XN) bit make memory-corruption bugs (code that reads or writes outside the memory it should, so crafted input can overwrite data the program relies on) harder to exploit; writable-and-executable memory requires an Apple-only entitlement (used by Safari's JavaScript compiler).

**4. The Secure Enclave.** A dedicated security subsystem inside Apple's chips, "isolated from the main processor" and "designed to keep sensitive user data secure even when the Application Processor kernel becomes compromised". It has its own processor (running an Apple-customised L4 microkernel), its own boot ROM, AES engine and random number generator, and encrypted, authenticated memory. Face ID and Touch ID data and the keys at the root of file encryption are protected there, not in iOS.

**5. Data Protection.** Every file gets its own 256-bit key, and each file belongs to a **protection class** that decides when its key is available: for example, only while unlocked, or after the first unlock since boot. In the strongest class, Complete Protection, the class key is protected by a key derived from the passcode and the device's hardware UID key, and the decrypted class key is discarded shortly after the device locks; a stolen, locked phone does not expose those files. Third-party apps "receive this protection automatically" (by default, files unlock after the first unlock since boot), and can choose Complete Protection.

```
import Foundation

// Write a file that is unreadable whenever the device is locked
// (Data Protection class "Complete")
func saveReport(_ data: Data, to url: URL) throws {
    try data.write(to: url, options: .completeFileProtection)
}
```
*Swift, type-checked with swiftc. .completeFileProtection maps to the NSFileProtectionComplete class from Apple's Data Protection table; lesson 14 does the same for secrets in the Keychain.*

**6. BlastDoor: armour for the zero-click path.** Since iOS 14, "BlastDoor isolates, parses, transcodes, and validates untrusted data arriving in Messages" and Apple's identity services, using sandbox restrictions and memory-safe validation, specifically against "0-click" attacks. Samuel Gross of Google Project Zero (Google's team that hunts for unknown vulnerabilities in widely used software), who reverse engineered it in [A Look at iMessage in iOS 14](https://googleprojectzero.blogspot.com/2021/01/a-look-at-imessage-in-ios-14.html), found three changes: the new service is written mostly in Swift (memory-safe) and is the most tightly sandboxed step in the pipeline; the shared library region is re-randomised when an attack that probes it by crashing processes is detected; and crashed BlastDoor and imagent processes restart with exponentially growing delays, up to an apparent 20 minutes, turning a minutes-long brute force into hours.

**Animation: The iMessage receive path after BlastDoor (simplified)**
1. A message from anyone who knows your number or Apple ID arrives through Apple's servers. Only a couple of processes in this chain (such as apsd) may use the network at all.
2. Complex, attacker-controlled content (serialized objects, link previews) is parsed in BlastDoor: memory-safe Swift, tight sandbox, crash throttling. A bug here should give the attacker very little.
3. Every extra parser outside BlastDoor is attack surface. In 2021 Project Zero found GIF handling went to IMTranscoderAgent, outside BlastDoor: the door FORCEDENTRY used (lesson 17). Apple later moved GIF decoding into BlastDoor.
4. Only validated, simplified results reach the user interface. The design goal: assume parsers have bugs, and make each bug worth as little as possible.

> **key:** iOS security is layered: signed code only, every app sandboxed, entitlements signed in, memory mitigations, keys in a separate Secure Enclave, files encrypted per class, and the riskiest parsers isolated in BlastDoor. Real attacks (lesson 17) need a chain of bugs to get through several layers.

**Quiz:** An attacker gains code execution inside the iOS kernel. According to Apple's design, what should still be protected?
A. Only App Store apps
B. Only files in the Documents folder
C. Nothing; the kernel controls everything
D. Keys held by the Secure Enclave, which is isolated from the application processor and designed for this case

*Answer:* D. Keys held by the Secure Enclave, which is isolated from the application processor and designed for this case. Apple's guide states the Secure Enclave is designed to keep sensitive data secure even when the Application Processor kernel is compromised. The attacker may use the device, but cannot extract keys that never leave the enclave.

**Quiz:** Why did Apple add exponential restart throttling to BlastDoor and imagent?
A. Because Swift crashes more often
B. To save battery
C. Because many zero-click exploits need to crash a service many times (for example to break ASLR); doubling the restart delay stretches minutes into hours
D. To stop spam

*Answer:* C. Because many zero-click exploits need to crash a service many times (for example to break ASLR); doubling the restart delay stretches minutes into hours. Project Zero's analysis: crash-oracle techniques learn memory layout by repeatedly crashing a service. With delays doubling up to about 20 minutes, such an exploit would need hours to roughly half a day.

## Lesson 12: Android: UID sandbox, SELinux, verified boot and Play Protect

Android builds its sandbox from the oldest Unix mechanism there is. The AOSP (Android Open Source Project) documentation: "Android assigns a unique user ID (UID) to each Android app and runs it in its own process", and the kernel then enforces separation with ordinary user and group permissions. If app A tries to read app B's files, it fails exactly as one Linux user reading another's home directory would. Because the boundary is in the kernel, native code is "as sandboxed as interpreted code".

A tiny example: a notes app runs as UID 10123 and a game as UID 10187. The notes app's files live in its private data directory, owned by 10123 with mode 700 (owner only; the default for apps targeting Android 7.0 and later). The game's process, running as 10187, gets "permission denied".

Over the years Android stacked further layers onto that base, per the same AOSP page:

- **SELinux** (Security-Enhanced Linux, the mandatory access control system from os-security-isolation) has been enforcing since Android 5.0, by default-deny policy. Since Android 9, each non-privileged app that targets API level 28 or higher (the API level is Android's version number for developers; 28 is Android 9) gets its own SELinux sandbox, so even an app that tries to make its files world-readable cannot. Denials are logged to `dmesg` and `logcat`.
- **seccomp-bpf** (a system-call filter) has applied to all apps since Android 8.0, shrinking the kernel attack surface.
- **Scoped storage** (Android 10): apps no longer get a raw view of shared storage such as `/sdcard/DCIM`.

To share data, apps use a **content provider** (a component that serves data to other apps with checks), not world-readable files.

**Animation: Layers between one Android app and another app's data**
1. The notes app reads its own private files freely: its process runs as their owner, UID 10123.
2. A compromised game (UID 10187) tries to open the notes file directly. The kernel's ordinary permission check fails first: wrong owner, mode 700.
3. Even if the file were made world-readable, SELinux would still deny it: each app has its own domain, and policy says no. The denial is logged.
4. To break out the attacker needs a kernel bug, reached through the system calls seccomp still allows. That is why real Android chains end with a kernel or driver exploit (lesson 17).
5. The legitimate path: ask a content provider, which checks the caller's permissions and shares only what it chooses.

**Verified Boot** ensures "all executed code comes from a trusted source", building a chain of trust from a hardware root through the bootloader to the boot, system and vendor partitions: each stage checks the next before running it. Since Android 7.0 it is strictly enforced, so a corrupted device will not boot, and **rollback protection** stops an attacker from installing an older, vulnerable version to make an exploit persistent.

**Google Play Protect** scans apps for PHAs (potentially harmful applications), on the device and in Google's cloud, including apps from outside Google Play, and works to prevent the installation of harmful apps. Enterprises can query a device's Play Protect status through the Play Integrity API.

**The Android update gap.** Unlike iOS, Android devices often get fixes through a chain: Google, component vendors (chips, codecs, drivers), then the phone maker. Since Android 10, Project Mainline lets Google update some core components, including parts of the media and network stacks, directly through Google Play, but kernels and drivers still come from the chain. Each phone reports a **security patch level**, a date, and that date (not the Android version number) tells you which published bulletins are fixed. Lesson 17's Pixel case shows how long that chain can be.

> **warn:** Rooting a phone (gaining root, Unix's all-powerful user) or unlocking its bootloader deliberately removes layers described here: verified boot no longer vouches for the system, and root can override the UID sandbox. Fine for a lab device, a serious risk on one that holds work data; device management and attestation checks such as the Play Integrity API (lesson 16) let organisations detect it.

**Quiz:** App A and app B on Android are both malicious and collude. App A makes its private files world-readable so B can read them. On an Android 13 device, where A targets API 33, what stops this?
A. The per-app SELinux sandbox for apps targeting API 28+, which prevents apps from making their data world-accessible
B. Play Protect deletes the files
C. Verified boot
D. Nothing; world-readable means everyone

*Answer:* A. The per-app SELinux sandbox for apps targeting API 28+, which prevents apps from making their data world-accessible. AOSP: since Android 9, non-privileged apps targeting API 28+ run in individual SELinux sandboxes, which 'prevents apps from making their data world accessible'. Mandatory access control overrides the owner's choice.

**Quiz:** Why does verified boot include rollback protection?
A. To make updates faster
B. So that an attacker cannot reinstall an older, signed but vulnerable system image to exploit a bug that has since been fixed
C. To roll back bad updates automatically
D. To protect the user's photos

*Answer:* B. So that an attacker cannot reinstall an older, signed but vulnerable system image to exploit a bug that has since been fixed. Old images were validly signed too. Without rollback protection, signing alone would let an attacker downgrade to a version with a known exploit and make it persistent.

## Lesson 13: App permissions and the principle of least privilege

The sandbox keeps apps apart. **Permissions** are how a sandboxed app is let back out, one capability at a time: the camera, the microphone, contacts, precise location. The principle behind good permission design is **least privilege** (from os-security-isolation: every component gets only the access it needs for its job, for as long as it needs it).

Apple's developer guidance puts it plainly: a navigation app needs location, but "doesn't need access to a person's health history, camera interface, or Bluetooth peripherals". iOS restricts protected resources by default; the first time an app touches one, the system shows a prompt with the app's **purpose string** (for the camera, the `NSCameraUsageDescription` key in Info.plist), and the user decides. For location, the user can choose "Allow Once".

Android sorts permissions by risk ([Permissions overview](https://developer.android.com/guide/topics/permissions/overview)):

- **Install-time** permissions, granted automatically: *normal* ones (little risk, such as internet access) and *signature* ones (granted only to apps signed with the same certificate as the app that defined them, used for privileged services).
- **Runtime** permissions, also called *dangerous*: access to private data such as location, contacts, microphone and camera. The app must ask, at runtime, and the user can refuse.
- **Special** permissions for powerful operations such as drawing over other apps, granted in a separate settings page.

Android's own best practices: request the minimum; "request permissions as late into the flow of your app's use cases as possible", tied to the action that needs them; remember that libraries you include bring their permission requirements with them.

**Animation: Asking for the microphone at the moment it is needed (Kotlin)**
1. The manifest declares the one runtime permission this feature needs. Declaring is not granting: for a dangerous permission, nothing is allowed until the user agrees.
2. The app registers a callback for the permission result when the screen is created, but asks nothing yet. No prompt at launch.
3. The user taps Record. Only now does the app check the permission, because this is the action that needs it.
4. Not yet granted, so the system dialog appears. The user understands why: they just pressed Record.
5. If granted, recording starts; if refused, the app explains and keeps working without the feature. Checking every time matters: users can revoke permissions in settings at any moment.

**Least privilege as a security control, not just privacy.** Every permission an app holds is something an attacker inherits if they compromise the app. A flashlight app with contacts and SMS access is a better target than one without. For defenders reviewing apps (in an enterprise app review, or a mobile assessment following the testing guide from OWASP, the Open Worldwide Application Security Project, in lessons 14 and 15) the questions are: does each requested permission match a visible feature? Are dangerous ones requested in context? Do third-party SDKs (software development kits: libraries for advertising, analytics) pull in permissions or data the app's own features do not need?

**Platform enforcement.** Both systems let users review and revoke access per app in settings; apps must handle refusal. Android's **signature** level and iOS's signed **entitlements** cover capabilities a user should never be asked about, such as acting as a VPN or reading another app's data.

> **tip:** Android's special permissions guard 'particularly powerful actions', such as drawing over other apps, and are granted on the Special app access settings page rather than through a prompt. When checking a phone you suspect is being monitored (lesson 18), review that page as well as ordinary permissions.

**Quiz:** A to-do list app requests location, contacts and microphone at first launch, before showing any screen. Which least-privilege principle does this violate most directly?
A. Request permissions late, tied to the specific user action that needs them, and only those a feature actually uses
B. All permissions must be install-time
C. Apps must use signature permissions
D. Apps must not use the internet

*Answer:* A. Request permissions late, tied to the specific user action that needs them, and only those a feature actually uses. Android's guidance is to request runtime permissions as late as possible, in context, and to request the minimum. A to-do list has no obvious need for any of these at launch, which is also a red flag in app review.

**Quiz:** Why does an app need to check a runtime permission each time before using it, even if the user granted it last week?
A. It does not; one check is enough
B. Permissions expire every day
C. Users can revoke permissions in settings at any time, so a past grant does not guarantee current access
D. The check unlocks the Secure Enclave

*Answer:* C. Users can revoke permissions in settings at any time, so a past grant does not guarantee current access. Android's documentation: don't assume permissions have been previously granted; check them before each access. Revocation is a user's control, and apps must handle it gracefully.

## Lesson 14: Mobile app storage: secrets on disk and in the package

Platform security protects apps from each other. It does not protect an app from its own mistakes. The **OWASP MASVS** (Mobile Application Security Verification Standard, from OWASP, the Open Worldwide Application Security Project) is the industry checklist for those mistakes, with the **MASTG** (Mobile Application Security Testing Guide) explaining how to test each one and **MASWE** (Mobile Application Security Weakness Enumeration) naming the weaknesses.

Its storage category starts from the fact that apps keep sensitive data ("personally identifiable information (PII), cryptographic material, secrets, and API keys") on the device, sometimes in places other apps or the user can reach, and sometimes by accident through "backups or logs". Two controls: MASVS-STORAGE-1, "The app securely stores sensitive data", and MASVS-STORAGE-2, "The app prevents leakage of sensitive data".

Who can read an app's "private" files? Not other apps (lessons 11 and 12). But: anyone with the unlocked device and the right tools, a device backup, forensic extraction of a seized or stolen device, malware that gains root, and the app's own logs. Private storage is a good place for data that is not secret; it is not a safe for secrets. MASWE names the common failures, among them **MASWE-0001** sensitive data stored unencrypted in private storage, **MASWE-0003** cryptographic keys stored outside the platform keystore, and **MASWE-0004** sensitive data hardcoded in the app package.

```
// Vulnerable (MASWE-0001): session token in plaintext XML in the app's
// private dir: shared_prefs/session.xml, readable from backups and on rooted devices
val prefs = context.getSharedPreferences("session", Context.MODE_PRIVATE)
prefs.edit().putString("auth_token", token).apply()

// Vulnerable (MASWE-0004): a secret compiled into the APK. An APK (Android package, the install file) is a ZIP file;
// anyone who downloads the app can unpack it and search for strings like this.
object Config { const val PAYMENTS_API_SECRET = "EXAMPLE-SECRET-1234" }
```
*Kotlin, Android. Both mistakes pass every functional test; only a security review or a MASTG-style test finds them.*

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
*Kotlin, Android Keystore APIs. The Jetpack EncryptedSharedPreferences library was deprecated in 2025 'in favour of existing platform APIs and direct use of Android Keystore', which is what this does. AES-GCM is authenticated encryption (lesson 3): it encrypts and adds a tag that detects tampering.*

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
*Swift, type-checked with swiftc. Per Apple's guide, keychain items are encrypted with keys protected by the Secure Enclave, and 'ThisDeviceOnly' items are bound to the device's UID key, so a backup restored elsewhere cannot use them.*

> **warn:** Obfuscating a hardcoded secret (splitting it, XORing it, hiding it in native code) only slows an analyst down; the app must reconstruct it to use it, so an attacker with the app can too. If a value must stay secret from users, it must not be in the app.

**Defender view.** Prevent: decide per data item whether it needs to be stored at all; keep tokens short-lived; keys in the Keystore or Keychain; no secrets in the package; exclude sensitive files from backups; never log tokens. Detect: MASTG-style testing of your own builds: inspect the app's data directory on a test device after login, unpack the release package and search it for keys and URLs, read the logs during a session. Respond: a leaked hardcoded secret is a credential incident; rotate it server-side, because every installed copy of the app still contains it.

**Quiz:** A banking app stores its refresh token in SharedPreferences with MODE_PRIVATE. The developer argues other apps cannot read it. Which threat does the argument miss?
A. Other apps on the same device
B. Backups, forensic extraction of a lost device, and malware with root, all of which can read the app's private files
C. The Play Store
D. Network attackers

*Answer:* B. Backups, forensic extraction of a lost device, and malware with root, all of which can read the app's private files. The UID sandbox does stop other apps. It does not stop someone who obtains the files by other routes. MASWE-0001 covers exactly this: sensitive data unencrypted in private storage.

**Quiz:** Why is the Keystore-based fix stronger than encrypting the token with an AES key stored in the same SharedPreferences file?
A. Because SharedPreferences cannot store keys
B. It is not stronger
C. AES in the Keystore is a different algorithm
D. Because the Keystore key never enters the app process and cannot be exported, so copying the app's files does not copy the key

*Answer:* D. Because the Keystore key never enters the app process and cannot be exported, so copying the app's files does not copy the key. Encrypting with a key stored next to the ciphertext only adds a step. The Android Keystore keeps key material outside the app's process (often in secure hardware) and enforces how it can be used, which is MASWE-0003's point.

## Lesson 15: Mobile app networking: cleartext, certificate checks and pinning

Lesson 9 concluded that on hostile Wi-Fi, TLS with correct certificate validation is what protects you. Browsers get that right and show a warning when it fails. Apps are different: the developer writes the networking code, and there is no warning page. MASVS puts it this way: developers "may accidentally disable the platform secure defaults or bypass them entirely". Its controls: MASVS-NETWORK-1, "The app secures all network traffic according to the current best practices", and MASVS-NETWORK-2, "The app performs identity pinning for all remote endpoints under the developer's control".

Both platforms now ship safe defaults and a declarative file to adjust them. Android has the **Network Security Configuration** (an XML file referenced from the manifest); iOS has **App Transport Security** (ATS, settings in Info.plist).

**Android defaults** (from the Network Security Configuration documentation): for apps targeting Android 9 (API 28) and higher, the base configuration is `cleartextTrafficPermitted="false"` and trusts only the **system** CA store. Apps targeting Android 6.0 and lower also trusted the **user** CA store, where anyone with brief access to the phone, or a confusing "install this profile" prompt, can add a certificate. The file can also pin keys, add a private CA for one domain, and allow extra CAs only in debug builds through `debug-overrides`, which apply only when the app is marked debuggable, something app stores do not accept.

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
*Both files validated with xmllint; the pin values are the documentation's examples. Android's docs advise always including a backup pin, and warn that a pin expiration date lets un-updated apps keep working but 'may enable attackers to bypass your pinned certificates'.*

The configuration file only governs the platform's own TLS stack. A developer can still override certificate checking in code, often to make a test server with a self-signed certificate work, and then ship it. This is the most common serious mobile networking bug: a **trust manager** (the Java object that decides whether a certificate chain is acceptable) that accepts everything.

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
*Kotlin. An empty checkServerTrusted never throws, so every chain 'passes'; the hostname verifier returning true accepts a valid certificate for any other site too. The fix is deleting code, not adding it.*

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
*Fragments of Info.plist, checked with plutil. Apple: ATS requires HTTPS with TLS 1.2 or later, forward secrecy and strong certificates, and setting NSAllowsArbitraryLoads to YES 'completely disable[s] ATS for all network connections'. Fix the server rather than add exceptions.*

On iOS the equivalent of the trust-all bug is a `URLSessionDelegate` that answers every server-trust challenge with `.useCredential` without evaluating the trust; the fix is again to delete the override and let the system evaluate. Apple notes that with ATS on you can no longer *loosen* trust evaluation that way, but you can tighten it, for example to pin.

**A platform bug, for contrast: goto fail (2014).** Sometimes the TLS library itself is wrong. Adam Langley of Google [explained](https://www.imperialviolet.org/2014/02/22/applebug.html) CVE-2014-1266 in Apple's SecureTransport: a duplicated `goto fail;` line skipped the check of the server's signature on the key exchange, so any server could present a valid certificate chain without proving it held the matching private key. Apple fixed it in iOS 7.0.6. App code could not fix that; only an OS update could, which is why device patch levels matter (lesson 16).

> **key:** Leave certificate validation to the platform. The bug is almost always code that disables it: an empty trust manager, an always-true hostname verifier, a delegate that trusts any server, or a blanket ATS or cleartext exception. Pin only endpoints you control, and always ship a backup pin. Pins outlive app releases: NIST IR 8547 deprecates RSA and elliptic-curve keys after 2030 and disallows them after 2035, so plan rotation to post-quantum keys.

**Quiz:** A tester installs a proxy's CA certificate in the phone's user certificate store, then sees an Android app's HTTPS traffic in clear. The app targets API 34 and has no network security config. What does that indicate?
A. The app's own code overrides validation (for example a trust-all trust manager or custom TLS stack), because the default config for API 28+ trusts only system CAs
B. The proxy broke TLS 1.3
C. The phone is rooted
D. Normal behaviour for all apps

*Answer:* A. The app's own code overrides validation (for example a trust-all trust manager or custom TLS stack), because the default config for API 28+ trusts only system CAs. Apps targeting Android 7.0 (API 24) or later do not trust user-added CAs by default, and for API 28+ the default base-config also forbids cleartext. If a user CA is accepted, something in the app changed the default.

**Quiz:** Why does Android's pinning documentation insist on a backup pin?
A. To allow user CAs
B. To double the encryption strength
C. Because if the pinned key must change (key rotation or a CA change), an app with only one pin cannot connect until users install an update
D. Because Android requires exactly two pins

*Answer:* C. Because if the pinned key must change (key rotation or a CA change), an app with only one pin cannot connect until users install an update. A pin is a hard rule in shipped code. If the server key changes and no other pinned key matches, every installed copy fails closed. A pre-generated backup key, pinned in advance, keeps you able to rotate.

## Lesson 16: Managing fleets: MDM, BYOD and SIM swap defences

An organisation with thousands of phones cannot configure each by hand. **MDM** (mobile device management) is the service that does it centrally: it pushes Wi-Fi and VPN profiles (lesson 5's CA and server-name settings), requires a passcode and encryption, installs and removes work apps, reports OS and patch versions, and can wipe a lost device. The harder question is ownership. On a company-owned phone the organisation can control a lot. On **BYOD** (bring your own device) the phone is the employee's, and both platforms now draw a line down the middle of it.

**Android work profile.** Since Android 5.0 a device can carry a **work profile**: in Android's documentation, a profile "controlled by an IT admin" whose functionality "is set separately from the functionality of the user's primary profile". The two profiles have separate storage, intents (Android's messages asking another app or component to do something, such as open a link) do not cross between them by default, and the admin chooses which apps exist in the work side.

**Apple User Enrollment.** Apple's account-driven **User Enrollment** is "designed for BYOD" where "the user, not the organization, owns the device". The organisation can apply "only a limited set of payloads and restrictions" and can manage "only an organization's accounts, settings, and information ... never a user's personal account". Organisations that need more control use Device Enrollment, and company-owned fleets use **Automated Device Enrollment**, set up through Apple Business or Apple School Manager.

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
*Kotlin, simplified. A real compliance agent also checks attestation (for example Play Integrity) so a tampered device cannot simply report a fake date. The 90-day figure is an example policy, not a standard.*

**MDM is also an attack surface.** A management profile can install CA certificates, VPNs and app restrictions, so a malicious or abusive enrollment is powerful. Apple's Lockdown Mode (lesson 18) blocks installing configuration profiles and enrolling in MDM while it is on, and Apple's Safety Check notes that some options may not be available when an MDM profile is installed; reviewing installed profiles is part of checking a phone you suspect.

**SIM swapping.** A **SIM swap** (persuading or bribing a mobile carrier to move a victim's number to a SIM, Subscriber Identity Module, that the attacker holds) defeats SMS codes: every code sent by text now reaches the attacker. The US Federal Bureau of Investigation's (FBI) 2022 [public service announcement](https://www.ic3.gov/PSA/2022/PSA220208) counted 1,611 SIM-swap complaints in 2021 with adjusted losses above USD 68 million, and lists the methods: social engineering, insider help, and phishing of carrier employees. The mobile-specific defences: a carrier account PIN or port-out lock; MDM-managed authenticator apps or passkeys instead of SMS for work accounts; and treating "my phone suddenly has no service" as a security alert.

> **tip:** Write down which corporate systems still accept SMS codes or SMS-based account recovery. Every one of them is reachable by a SIM swap that never touches the phone or your MDM.

**Quiz:** An employee enrolls a personal iPhone through account-driven User Enrollment. Which action is outside what the organisation can do?
A. Configure the corporate Wi-Fi with a pinned CA
B. Read the user's personal iCloud photos
C. Remove its managed data
D. Install a managed work app

*Answer:* B. Read the user's personal iCloud photos. Apple's design: with User Enrollment, IT can manage only the organisation's accounts, settings and information, never the user's personal account. Selective removal of managed data is in scope; personal content is not.

**Quiz:** A help-desk policy lets users reset their VPN password with a code sent by SMS. Which attack does this expose, regardless of how well the phone itself is managed?
A. A SIM swap that diverts the SMS code to the attacker's SIM
B. BlueBorne
C. An evil twin
D. KRACK

*Answer:* A. A SIM swap that diverts the SMS code to the attacker's SIM. The attacker attacks the carrier, not the device: once the number moves, codes go to them. The FBI PSA describes exactly this use against account recovery. Move recovery to non-SMS factors.

## Lesson 17: Zero-click attacks: from Trident to the Pixel 9 chain

Everything so far assumed the attacker needs something from the victim: proximity, a password, a click. **Mercenary spyware** (commercial surveillance tools sold to governments) aims higher. Apple's threat notification page describes such attacks as costing "millions of dollars", deployed against a very small number of people, "often journalists, activists, politicians, and diplomats". The technical goal is a **zero-click** exploit chain: code execution from data the phone processes automatically, with no tap. Advisory level here: what was attacked, why it worked, how it was found and fixed.

Two terms. An **exploit chain** links several bugs, each crossing one layer from lessons 11 and 12: first code execution in a parser, then a **sandbox escape**, then the **kernel**, then an **implant** (the spyware that is installed and runs on the phone). **Zero-day** means the vendor did not know about the bug when it was used.

**2016, Trident: one click.** Ahmed Mansoor, a UAE human rights defender, received SMS messages promising "new secrets" about detainees. Instead of clicking, they sent them to the **Citizen Lab** (a research lab at the University of Toronto that investigates targeted surveillance), whose [report](https://citizenlab.ca/2016/08/million-dollar-dissident-iphone-zero-day-nso-group-uae/) with the security firm Lookout found three iOS zero-days: a Safari (WebKit) bug for code execution from a web page, a bug that disclosed kernel memory, and a kernel bug for code execution, together a remote **jailbreak** (removing iOS's restrictions so the attacker's code runs with full control) that would have installed **Pegasus** spyware from NSO Group, an Israeli company that sells surveillance tools to governments.

**2019, WhatsApp: a missed call.** Meta's [advisory](https://www.facebook.com/security/advisories/cve-2019-3568) for CVE-2019-3568: a buffer overflow in WhatsApp's VoIP (voice over IP, internet calling) stack "allowed remote code execution via specially crafted series of RTCP packets sent to a target phone number". Citizen Lab, helping WhatsApp identify victims, [found](https://citizenlab.ca/2019/10/nso-q-cyber-technologies-100-new-abuse-cases/) over 100 cases of abusive targeting of human rights defenders and journalists in at least 20 countries. RTCP (the RTP Control Protocol) carries control messages alongside a call's audio, and call setup runs before anyone answers: parsing without a click.

**2021, FORCEDENTRY.** Citizen Lab found files named `.gif` in the iMessage attachments of a Saudi activist's phone; they were really Adobe PSD and PDF files, and the PDFs carried the exploit. Apple patched CVE-2021-30860 on 13 September 2021 (iOS 14.8). Ian Beer and Samuel Gross of Project Zero later explained the path: iMessage passed anything ending in `.gif` to IMTranscoderAgent, *outside* BlastDoor, where the image library guessed the real format from the content, putting "over 20 image codecs" in reach. NSO targeted an integer overflow in the **JBIG2** decoder (a 1990s compression format for black-and-white scans) and used JBIG2's bit operations, over 70,000 segment commands, to build a small computer inside the decoder that ran the next stage. Apple then restricted the formats reachable there and moved GIF decoding into BlastDoor.

**2023, Operation Triangulation.** [Kaspersky](https://securelist.com/operation-triangulation/109842/), a Russian security company, noticed suspicious traffic from staff iPhones on its own corporate Wi-Fi. A four-zero-day iMessage chain began with an attachment exploiting an undocumented TrueType font instruction (CVE-2023-41990) and ended by writing to unknown hardware registers, unused by Apple's own firmware, to bypass the kernel memory protection called PPL (Page Protection Layer, CVE-2023-38606). The implant deleted the original message and had no persistence: devices could be reinfected after reboot.

**Animation: Anatomy of a zero-click chain (concept level)**
1. Step 1: something arrives that the phone processes on its own: an iMessage attachment (FORCEDENTRY, Triangulation), call-setup packets (WhatsApp 2019), an audio message (Pixel 9).
2. Step 2: a memory-safety bug in that parser gives code execution, but only with the parser's privileges: a sandboxed, low-rights process if the platform is designed well.
3. Step 3: a second bug, often in the kernel or a driver the sandbox can still reach, escapes to full control. Fewer reachable drivers means fewer usable bugs.
4. Step 4: the implant reports to its C2 (command and control) server. Triangulation's implant cleared the original message and did not survive a reboot.
5. Every hop is a place to stop it: fewer auto-parsers, memory-safe parsing, tighter sandboxes, unreachable drivers, crash throttling, fast patches. Defenders raise the number of bugs a chain needs.

**2026, the Pixel 9 chain, from defenders.** In January 2026 Google Project Zero published a working zero-click chain against Google's own Pixel 9, partly to answer doubts about whether such bugs are exploitable. Natalie Silvanovich, a Project Zero researcher, explained the entry point: Google Messages now decodes incoming SMS and RCS (Rich Communication Services, the successor to SMS) audio attachments for AI transcription "with no user interaction", so audio decoders became zero-click surface. A bug in the Dolby Unified Decoder (CVE-2025-54957) gave code execution in the `mediacodec` sandbox; a bug in the BigWave driver, reachable from that sandbox (CVE-2025-36934), gave the kernel. Two bugs were enough. Project Zero's lessons: the decoder process on the Pixel 9 lacked the seccomp policy AOSP specifies; they could not exploit the same Dolby bug on iPhone or Mac, where it was compiled with a bounds-checking compiler flag; and the fix took long to arrive. Reported to Dolby on 26 June 2025, it reached Pixel users on 5 January 2026.

**Basebands.** The **baseband** is the separate processor running the cellular modem's own firmware. In 2023 Project Zero [reported](https://googleprojectzero.blogspot.com/2023/03/multiple-internet-to-baseband-remote-rce.html) four Samsung Exynos modem bugs allowing "Internet-to-baseband remote code execution" needing only the victim's phone number; until patched, turning off Wi-Fi calling and VoLTE (Voice over LTE) removed the exposure.

> **key:** Zero-click attack surface is every parser that runs on attacker-supplied data before the user acts. New convenience features (previews, transcription, search) add parsers. Defence is architectural: fewer and memory-safe parsers, tight sandboxes, unreachable drivers, and short patch times.

**Detection and response.** Kaspersky found Triangulation through network monitoring of its mobile Wi-Fi and then analysed device backups with **MVT**, the [Mobile Verification Toolkit](https://docs.mvt.re/en/latest/), released by Amnesty International's Security Lab in July 2021 alongside its Pegasus forensic methodology. MVT parses iOS backups and Android data for known indicators of compromise; its own documentation warns that public indicators "are insufficient to determine that a device is clean". Practical steps for people at risk: update immediately (most of these chains were fixed in emergency updates); reboot regularly (Triangulation's implant did not survive one); take Apple's [threat notifications](https://support.apple.com/en-us/102174) seriously; get expert help; consider Lockdown Mode (lesson 18).

**Quiz:** Why did the Pixel 9 chain need only two bugs while iPhone zero-click chains like Triangulation needed four or more?
A. Two-bug chains are impossible on iOS
B. The Pixel used WEP
C. Android has no sandbox
D. On the Pixel 9 the decoder's sandbox could reach a vulnerable driver directly and lacked the AOSP seccomp policy, so one escape bug reached the kernel

*Answer:* D. On the Pixel 9 the decoder's sandbox could reach a vulnerable driver directly and lacked the AOSP seccomp policy, so one escape bug reached the kernel. Project Zero's part 3: few bugs were needed because the mediacodec context could reach the BigWave driver and the expected seccomp policy was missing. Longer chains are a sign of effective sandboxing; their recommendation was to reduce what media processes can reach.

**Quiz:** A journalist's iPhone gets an Apple threat notification. Which first response best matches the guidance in this lesson's sources?
A. Install an antivirus app from the App Store
B. Ignore it; zero-click attacks leave no traces
C. Update the OS, seek expert forensic help (MVT-based analysis by Amnesty's Security Lab or a similar helpline), consider Lockdown Mode, and do not rely on a public-indicator scan alone
D. Factory reset immediately and discard all backups

*Answer:* C. Update the OS, seek expert forensic help (MVT-based analysis by Amnesty's Security Lab or a similar helpline), consider Lockdown Mode, and do not rely on a public-indicator scan alone. Apple says its notifications are high-confidence alerts to take very seriously. MVT's maintainers warn public indicators alone cannot show a device is clean and point to expert help. Wiping first would destroy the evidence analysts need.

## Lesson 18: Lockdown Mode, stalkerware and tracker abuse

Lesson 17 ended with a choice for people at the highest risk: give up features to cut attack surface. Apple's **Lockdown Mode** (iOS 16 and later, macOS Ventura and later) is that trade made into a switch, "an optional, extreme protection" for "the very few individuals" personally targeted by sophisticated threats. With it on, per Apple's support page:

- **Messages**: most attachment types are blocked except certain images, video and audio; links and link previews are unavailable.
- **Web browsing**: certain complex web technologies are blocked.
- **FaceTime**: incoming calls from people you have not called in the last 30 days are blocked.
- **Wireless**: the device will not automatically join non-secure Wi-Fi networks, and 2G and 3G cellular support is turned off.
- **Device connections**: accessories and computers need the device unlocked.
- **Configuration profiles** cannot be installed and the device cannot be enrolled in MDM.

Read the list against lesson 17: it removes exactly the automatic parsers (attachments, previews, fonts, web features) and unsolicited channels that zero-click chains enter through. Android has an opt-in **Advanced Protection** mode too; Project Zero's Pixel post notes that on Pixel 8 and later, hardware memory tagging (MTE, Arm's Memory Tagging Extension, which catches many memory-safety bugs) is enabled only for users who opt into it.

**Stalkerware: the attacker close to home.** The opposite end of the threat spectrum is not a government but someone close to the victim. The Coalition Against Stalkerware (founded in November 2019) defines **stalkerware** as tools ("software programs, apps and devices") that "enable someone to secretly spy on another person's private life via their mobile device", monitoring messages, location, photos and calls while running hidden. The Coalition describes it as facilitating abuse such as partner surveillance and domestic violence: the attacker is usually someone close to the victim, not a remote hacker. The defences are the ones in this course, used deliberately: a passcode no one else knows, reviewing installed apps, special app access (lesson 13), configuration profiles and MDM enrollment (lesson 16), and account sessions.

Apple's **Safety Check** (Settings, Privacy and Security, Safety Check, iOS 16 and later) lets a person review and stop sharing with people and apps, reset system privacy permissions and review devices on their account; its Emergency Reset stops all sharing at once. Apple's guide puts safety planning first: "Before making changes or deleting information, consider potential impacts to your safety and privacy", because an abuser may notice that monitoring stopped.

**Item trackers.** Bluetooth trackers such as AirTag (lesson 10's BLE at work) let owners find keys and bags by having nearby phones relay the tracker's location. Slipped into someone's bag, the same device tracks a person. The defence is detection by the victim's own phone. In May 2024 Apple and Google shipped cross-platform alerts based on a joint specification, **Detecting Unwanted Location Trackers** (DULT), now being standardised at the IETF: iOS 17.5 and Android 6.0+ devices alert when an unknown compatible tracker "is seen moving with them over time".

The IETF accessory draft describes the mechanics a tracker must follow:

- It advertises a **near-owner** state when its owner's device is close by, and must switch to **separated** after it has been away from the owner for more than 30 minutes; alerts are suppressed only in near-owner mode.
- It advertises at least every 4 seconds, so detection works.
- Its Bluetooth address rotates and looks random, so passers-by cannot track the *owner*; the victim's phone therefore watches for a separated tracker that keeps reappearing near them.

**Animation: How a planted tracker becomes an alert (simplified)**
1. Minutes 0 to 20: the tracker is with its owner, advertising near-owner mode. Phones that hear it do not alert.
2. Minute 20: the tracker is slipped into the victim's bag and the owner leaves. The draft requires a switch to separated mode after more than 30 minutes apart.
3. From minute 50 the tracker advertises separated mode. The victim's phone keeps hearing the same separated tracker as they move between places.
4. After the tracker has been seen moving with the victim over time, the phone alerts: '[Item] Found Moving With You'. The exact timing is set by each platform, so this point is illustrative.

**After an alert**, Apple's [support page](https://support.apple.com/en-us/119874) describes the options: play a sound on the tracker; use Precision Finding where supported; hold an NFC-capable phone to an AirTag to see its serial number and the last four digits of the registered owner's phone number (screenshot it as evidence); and follow the instructions to disable it, after which the owner stops receiving its location. Turning off Bluetooth or Location Services on your own phone "does not prevent the owner" from seeing the tracker's location; disabling the tracker does. If you feel unsafe, Apple advises going to a safe public place and contacting law enforcement, who can request owner information from Apple.

> **warn:** For someone being monitored by an abuser, every defensive step can also alert the abuser: monitoring stopping, a tracker going silent. Technical help here should follow the person's own safety plan, ideally with a domestic violence support service, not just maximise security.

**Practise legally.** Only on your own devices, your own networks, and platforms built for it:

- Decrypt the Wireshark project's sample WPA capture with its published passphrase, following [HowToDecrypt802.11](https://wiki.wireshark.org/HowToDecrypt802.11) and the [sample captures](https://wiki.wireshark.org/SampleCaptures) page, and find the four EAPOL handshake frames. It shows lesson 3's point: passphrase plus handshake equals plaintext.
- Audit your own home network: list your BSSIDs and their security modes, turn on WPA3 or WPA3 transition with PMF where your devices support it, and check router firmware.
- Work through the OWASP [MASTG](https://mas.owasp.org/MASTG/) and its deliberately vulnerable [crackme apps](https://mas.owasp.org/crackmes/) to find insecure storage and broken certificate checks.
- Run MVT on a backup of your own phone using its [documentation](https://docs.mvt.re/en/latest/), and read the indicator lists it uses.
- Try the mobile and network forensics challenges on [Blue Team Labs Online](https://blueteamlabs.online/).

**Quiz:** Which Lockdown Mode restriction most directly targets the zero-click entry points from lesson 17?
A. Most message attachment types are blocked and link previews are off, removing automatic parsing of attacker-sent content
B. Game Center is disabled
C. Location is removed from shared photos
D. Shared albums are removed

*Answer:* A. Most message attachment types are blocked and link previews are off, removing automatic parsing of attacker-sent content. FORCEDENTRY and Triangulation both entered through iMessage attachments parsed automatically. Blocking most attachment types and previews removes those parsers from the attack surface; the other restrictions serve privacy or other channels.

**Quiz:** Why must a DULT-compatible tracker rotate its Bluetooth address, and how can detection still work?
A. Rotation saves battery; detection uses GPS
B. A fixed address would let strangers track the owner; the victim's phone instead watches for a tracker in separated mode that keeps appearing near it over time
C. Rotation hides the tracker from its owner
D. Detection requires the owner's permission

*Answer:* B. A fixed address would let strangers track the owner; the victim's phone instead watches for a tracker in separated mode that keeps appearing near it over time. The IETF draft requires a random-looking, rotating address to protect the legitimate owner's privacy. Unwanted-tracking detection relies on the separated-mode signal and on seeing it move with the person over time.

**Quiz:** A person finds an unknown AirTag in their bag and turns off Bluetooth on their iPhone. Does that stop the AirTag's owner from seeing where it is?
A. No: other phones nearby still relay its location; Apple's guidance is to disable the tracker itself, with personal safety in mind
B. Yes, if Location Services is also off
C. Only on Android
D. Yes, AirTags need the victim's Bluetooth

*Answer:* A. No: other phones nearby still relay its location; Apple's guidance is to disable the tracker itself, with personal safety in mind. Apple's support page says turning off Bluetooth or Location Services does not prevent the owner from seeing the location. The tracker must be disabled following the onscreen instructions, considering the safety implications.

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
