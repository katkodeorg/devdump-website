# Dragonblood: side channels and downgrades in WPA3's Dragonfly handshake

WPA3 was meant to make Wi-Fi passwords impossible to crack offline, but its Dragonfly handshake leaked password information through timing and cache side channels, and its WPA2 transition mode allowed downgrades to a crackable handshake.

## Affected

Early WPA3-Personal (SAE) implementations, including hostapd and wpa_supplicant up to 2.7, and EAP-pwd implementations such as hostapd/wpa_supplicant and FreeRADIUS.

## Story

After KRACK, the Wi-Fi Alliance released WPA3 as the successor to WPA2. Its headline feature for home networks (WPA3-Personal) is the **Dragonfly** handshake, called Simultaneous Authentication of Equals (SAE) in the 802.11 standard. Dragonfly is a password-authenticated key exchange: it is designed so that someone who records a handshake cannot then guess the password offline, which is the standard way WPA2 passwords are cracked.

Mathy Vanhoef (New York University Abu Dhabi) and Eyal Ronen (Tel Aviv University and KU Leuven) analysed it and found that even with WPA3 an attacker in range could still recover the password. They worked with the Wi-Fi Alliance and CERT/CC to notify vendors, and disclosed in April 2019 as "Dragonblood", alongside a hostapd/wpa_supplicant advisory and a Wi-Fi Alliance statement that the issues affected "a limited number of early implementations" and could be fixed by software updates.

The story continued. The Wi-Fi Alliance had privately written recommendations during disclosure, saying Brainpool curves were safe if implemented carefully. In August 2019 the researchers reported a second timing leak that appeared exactly with Brainpool curves, which affected even patched hostapd. Their conclusion was that implementing Dragonfly without side-channel leaks is "surprisingly hard", and both the Wi-Fi standard and EAP-pwd were updated with a more secure, though not backward-compatible, password encoding. The paper was presented at IEEE Symposium on Security and Privacy in May 2020.

## How it worked

Before the handshake starts, both sides turn the shared password into a **password element**, a point on an elliptic curve (or a number in a MODP group, a multiplicative group modulo a prime). Dragonfly does this by **try-and-increment**, which the specification calls hunting and pecking: hash the password, a counter and the two devices' MAC addresses; if the result is not usable as a point, increment the counter and try again. How many tries are needed depends on the password and the MAC addresses, so the loop's behaviour is a fingerprint of the password.

The design tries to hide this by always running a fixed number of iterations (many implementations use k = 40). Dragonblood showed that this was not enough:

- **Timing leak.** With MODP groups 22, 23 and 24, and later with Brainpool curves, how long an AP takes to answer a commit frame depends on the password and the sender's MAC address. Measuring responses for many spoofed MAC addresses gives information about the password.
- **Cache leak.** With the mandatory NIST curve group 19, the loop had timing defences, but which code branch ran in each iteration showed up in memory access patterns. Unprivileged code on the same device, such as an app or possibly JavaScript in a browser, could observe them.
- **Partitioning.** Each leaked observation rules out a share of candidate passwords, so the leaks enable an offline dictionary attack; the researchers estimated the largest known dictionaries could be searched for less than USD 1 of cloud compute.
- **Downgrades.** WPA3 transition mode accepts both WPA3 and WPA2 with the same password. A rogue WPA2-only network can lure a WPA3-capable client into a WPA2 handshake, which is open to ordinary dictionary attacks. Forged decline messages can also push a client to a weaker security group.

The researchers also found EAP-pwd implementations that failed to check that received points lie on the curve (invalid curve attacks), which allowed authentication bypass without the password, and an expensive-commit denial of service against APs.

## Timeline

- 2019-02-26: Jouni Malinen authors the hostap patch that makes the SAE password-element loop constant time (CVE-2019-9494), under embargo.
- 2019-04-10: Public disclosure: the Dragonblood site, hostapd/wpa_supplicant advisory 2019-1 and a Wi-Fi Alliance security update; CERT/CC tracks it as VU#871675.
- 2019-08: The researchers report a new timing leak with Brainpool curves (CVE-2019-13377) that affects patched hostapd, and a FreeRADIUS EAP-pwd leak (CVE-2019-13456).
- 2019-08-07: Dragonblood is presented at Black Hat USA.
- 2019: Late in the year the Wi-Fi Alliance releases updated security recommendations (per the Dragonblood site).
- 2020-05: The paper is presented at the IEEE Symposium on Security and Privacy 2020.

## Impact

The main practical risks, in the researchers' own assessment, were the downgrade attacks and timing attacks against resource-constrained devices, plus the EAP-pwd authentication bypasses. The downgrade attacks could reuse existing WPA2 cracking tools and hardware. Results varied by client: Linux NetworkManager and the Google Pixel 3 resisted the transition-mode downgrade, while the Samsung Galaxy S10 and the iNet Wireless Daemon could be downgraded even on WPA3-only networks.

For EAP-pwd, used in some enterprise networks, all implementations they tested were vulnerable to invalid curve attacks that bypass authentication, and most to reflection attacks. A cheap denial of service was also possible: as few as 16 forged commit frames per second could overload an AP's CPU. The Wi-Fi Alliance described the WPA3 issues as affecting a limited number of early implementations, at a time when WPA3-Personal was in the early stages of deployment.

## Fix

Update hostapd and wpa_supplicant to 2.8 or later, or merge the eight patches in advisory 2019-1, which make the password-element derivation use constant-time operations and constant memory access patterns. Remove MODP groups 1, 2, 5, 22, 23 and 24 from the `sae_groups` setting if they were ever enabled; they are disabled by default and considered too weak. Use strong, random passwords, since every leak still ends in a dictionary search.

For EAP-pwd, implementations must reject received points that are not on the curve (and the point at infinity), and abort when the peer's scalar and element equal their own, which stops reflection. Longer term, the 802.11 standard and EAP-pwd were updated with a new password encoding that prevents most of the attacks, though it is not backward compatible. The Wi-Fi Alliance added testing for the findings to WPA3-Personal certification.

## Detection

Side-channel attacks leave little on the wire, so the realistic defensive work was patch and configuration management: identifying devices that implement SAE or EAP-pwd, confirming vendor updates, and checking that only the mandatory and strong groups are enabled.

Some attack steps are visible to wireless monitoring: bursts of SAE commit frames from many different MAC addresses, which the denial-of-service and timing attacks both rely on, and a second network advertising the same name with only WPA2, which is what the transition-mode downgrade needs. The researchers released testing tools for invalid curve and denial-of-service resistance, and used automated leakage analysis (MicroWalk) to rediscover the side channels in code.

## Lessons

- Code that handles a secret must take the same time and touch the same memory whatever the secret is; loops that stop on success leak.
- Count iterations, branches and memory accesses, not just wall-clock time: a cache side channel can see which branch ran.
- Backward-compatibility modes are part of the attack surface; a downgrade path can erase the new protocol's guarantees.
- Always validate received public values: a point must be on the right curve, and a peer must not be able to echo your own values back.
- Standards should say how to implement them without side channels, and be developed in the open; private fixes missed a new leak.
- Prefer algorithms that are constant time by design, such as constant-time hash-to-curve methods, over defences bolted onto a leaky loop.

## Sources

- [Dragonblood: Analysing WPA3's Dragonfly Handshake (Vanhoef and Ronen, disclosure site)](https://wpa3.mathyvanhoef.com/)
- [Vanhoef and Ronen, Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd (IEEE S&P 2020)](https://papers.mathyvanhoef.com/dragonblood.pdf)
- [hostapd/wpa_supplicant advisory 2019-1: SAE side-channel attacks](https://w1.fi/security/2019-1/sae-side-channel-attacks.txt)
- [hostap patch: SAE: Minimize timing differences in PWE derivation](https://w1.fi/security/2019-1/0005-SAE-Minimize-timing-differences-in-PWE-derivation.patch)
- [NVD: CVE-2019-9494](https://nvd.nist.gov/vuln/detail/CVE-2019-9494)
- [Wi-Fi Alliance security update (April 2019)](https://www.wi-fi.org/news-events/newsroom/wi-fi-alliance-security-update-april-2019)
- [Ars Technica: Serious flaws leave WPA3 vulnerable to hacks that steal Wi-Fi passwords](https://arstechnica.com/information-technology/2019/04/serious-flaws-leave-wpa3-vulnerable-to-hacks-that-steal-wi-fi-passwords/)
