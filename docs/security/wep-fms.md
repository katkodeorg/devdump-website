# WEP key recovery (Fluhrer, Mantin and Shamir attack)

WEP built each packet's RC4 key by putting a public 24-bit IV in front of the shared secret. Fluhrer, Mantin and Shamir showed that some IVs make the first keystream byte leak key bytes, so a passive listener can recover the whole key.

## Affected

802.11 Wi-Fi networks protected with WEP, with 40-bit or 104-bit secret keys (64-bit and 128-bit packet keys including the 24-bit IV), on any vendor's hardware.

## Story

WEP (Wired Equivalent Privacy) was the security layer in the original IEEE 802.11 standard. One shared key was configured on the access point and every client, and each frame was encrypted with the RC4 stream cipher. By early 2001 researchers had already shown that the rest of 802.11 security was weak: Arbaugh, Shankar and Wan at the University of Maryland argued in March 2001 that all the access-control mechanisms in deployed access points were ineffective, and Borisov, Goldberg and Wagner showed keystream reuse and broken message authentication in WEP.

In August 2001 Scott Fluhrer (Cisco), Itsik Mantin and Adi Shamir (Weizmann Institute) presented *Weaknesses in the Key Scheduling Algorithm of RC4* at SAC 2001. Its final section showed that RC4 is completely insecure in the mode WEP uses, where a fixed secret key is joined to a known, changing IV. The authors were careful to say they had not attacked a real WEP network.

Adam Stubblefield (then a summer intern at AT&T Labs), John Ioannidis and Aviel Rubin did exactly that. With the network administrator's permission and a roughly USD 100 consumer wireless card, they passively recovered the 128-bit key of a production network. Their NDSS 2002 paper concluded that "802.11 WEP is totally insecure". Free tools such as AirSnort and WEPCrack followed, so key recovery no longer needed any cryptographic skill.

## How it worked

WEP encrypts a frame by appending a checksum, building a per-packet RC4 key from a 24-bit **initialisation vector (IV)** followed by the shared secret key, and XORing the RC4 output (the keystream) with the frame. The IV is sent in the clear with every frame so the receiver can rebuild the same key.

RC4 has two parts: a **key scheduling algorithm (KSA)** that shuffles a 256-byte permutation using the key, and an output generator. Fluhrer, Mantin and Shamir found that the KSA mixes poorly at the start. For certain IVs, which they call **resolved** cases, the first output byte depends on a small part of the state that is strongly tied to one particular byte of the secret key. Each such packet points to the right key byte only a little more than 5% of the time, but over many resolved packets the true value stands out from the noise.

The attacker also needs the first keystream byte, which means knowing the first plaintext byte. In 802.11 that is easy: Stubblefield and colleagues found that IP and ARP frames all start with the same 802.2 SNAP header byte (`0xAA`), so the first ciphertext byte reveals the first keystream byte.

Two design choices made it fatal. The key bytes fall one after another, so the work grows **linearly** with key length and longer keys do not help. And the 802.11 standard did not say how to choose IVs; common counters walk through the resolved values quickly. The paper estimated about 4,000,000 packets for a little-endian counter; the NDSS team needed 5 to 6 million for their key, collected in a few hours. In 2007 Tews, Weinmann and Pyshkin showed an improved active attack that needs fewer than 40,000 frames in half of cases.

## Timeline

- 1999: The IEEE 802.11 standard (1999 edition) specifies WEP with a 40-bit secret key and a per-packet IV, but does not say how IVs should be chosen.
- 2001-03-30: Arbaugh, Shankar and Wan publish *Your 802.11 Wireless Network has No Clothes*, arguing that access-point security mechanisms are all ineffective.
- 2001-07: Borisov, Goldberg and Wagner present keystream reuse and authentication flaws in WEP at MOBICOM 2001.
- 2001-08: Fluhrer, Mantin and Shamir present the RC4 key scheduling weaknesses and the related-IV attack at SAC 2001 in Toronto.
- 2002-02-06: Stubblefield, Ioannidis and Rubin's NDSS 2002 paper reports passive recovery of a 128-bit WEP key from a production network.
- 2007-04-03: Tews, Weinmann and Pyshkin post the PTW attack: a 104-bit key from fewer than 40,000 frames in half of cases, under a minute on 802.11g.

## Impact

WEP was the only encryption built into 802.11 at the time, and the attack broke it completely: recovering the key gives an attacker both the ability to read all traffic and to join the network as a valid user. Because the key was shared by every device, one recovered key exposed everyone on the network.

The NDSS 2002 team showed the practical cost was small: off-the-shelf hardware, a few days to pick tools, and a few hours of capture on a partly loaded network. Longer keys did not help, since the attack recovers one byte at a time. Once AirSnort and WEPCrack were public, anyone could do it. Later work kept lowering the bar: the 2007 PTW attack turned hours of listening into about a minute of injected traffic.

## Fix

There was no patch for WEP itself, because the flaw is in how the protocol combines the IV and the key. The NDSS authors noted that common workarounds (avoiding certain IVs, hashing passwords into keys, Cisco LEAP's per-session WEP keys) only made the attack slower.

The real fix was a new protocol. The IEEE **802.11i** amendment defined the 4-way handshake and two new data protocols, TKIP (designed as a short-term repair for the broken WEP) and AES-CCMP. The Wi-Fi Alliance certified products as **WPA** (based on a draft of 802.11i) and **WPA2** (the ratified version, which mandates CCMP). TKIP is now deprecated as well, which leaves AES-CCMP as the baseline, with no WEP or TKIP fallback.

In the meantime the NDSS paper advised treating Wi-Fi as an untrusted network: place access points outside the firewall and use IPsec or SSH on top.

## Detection

The FMS attack is passive, so it leaves no trace on the network: the attacker only listens. Defenders could not see it happen; the practical response was to find every access point still configured for WEP and retire it.

The NDSS authors pointed to one weak signal in their setup: their card still registered with the access point while monitoring, which an access point can log and an IDS could correlate with users who never authenticate at the network layer. The 2007 PTW attack is active: it gathers frames by re-injecting traffic, so unlike FMS it does put extra frames on the air. By then the only sound answer was to stop using WEP.

## Lessons

- A cipher that is safe with random keys can break when keys are related. Never build per-message keys by gluing a public counter to a secret; derive them with a proper key derivation function.
- A 24-bit IV is far too small. Nonce and IV space must be large enough that values never repeat over the key's lifetime.
- If an attack recovers a key piece by piece, a longer key adds only linear work and buys almost nothing.
- Leaving important choices (like IV generation) to implementers lets each vendor pick a different weak option.
- Protocol design needs cryptographers in the room: the NDSS authors traced WEP's failure to designers unaware of RC4's caveats.
- When a link layer is broken beyond repair, protect the data end to end (TLS, SSH, IPsec) and plan the protocol replacement.

## Sources

- [Fluhrer, Mantin, Shamir: Weaknesses in the Key Scheduling Algorithm of RC4 (SAC 2001, Springer)](https://link.springer.com/chapter/10.1007/3-540-45537-X_1)
- [Fluhrer, Mantin, Shamir: Weaknesses in the Key Scheduling Algorithm of RC4 (full text PDF)](https://www.cs.cornell.edu/People/egs/615/rc4_ksaproc.pdf)
- [Stubblefield, Ioannidis, Rubin: Using the Fluhrer, Mantin, and Shamir Attack to Break WEP (NDSS 2002)](https://www.ndss-symposium.org/ndss2002/using-fluhrer-mantin-and-shamir-attack-break-wep/)
- [Arbaugh, Shankar, Wan: Your 802.11 Wireless Network has No Clothes (2001)](https://www.cs.umd.edu/~waa/wireless.pdf)
- [Tews, Weinmann, Pyshkin: Breaking 104 bit WEP in less than 60 seconds (2007)](https://eprint.iacr.org/2007/120)
- [Vanhoef, Piessens: Key Reinstallation Attacks (CCS 2017), section 2.1 on 802.11i, WPA and WPA2](https://papers.mathyvanhoef.com/ccs2017.pdf)
