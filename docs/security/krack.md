# KRACK: key reinstallation attacks on WPA2

A flaw in the WPA2 standard itself: by replaying handshake messages, an attacker in radio range could make a device reinstall a key already in use, resetting its nonces so that Wi-Fi traffic could be replayed, decrypted and sometimes forged.

## Affected

Every correct WPA and WPA2 implementation (personal and enterprise, any cipher), per the researchers and CERT/CC; Linux wpa_supplicant 2.4 and later and Android 6.0 and later could be made to install an all-zero key.

## Story

WPA2 is the protocol that protected essentially every password-protected Wi-Fi network in 2017. When a device joins such a network it runs the **4-way handshake** with the access point (AP), which proves both sides know the network credentials and negotiates a fresh session key for encrypting traffic.

Mathy Vanhoef of imec-DistriNet at KU Leuven noticed the problem while double-checking claims about OpenBSD's handshake code for another paper: a call that installs the session key caught their attention. Working with Frank Piessens, they found that the handshake, as the IEEE 802.11 standard defines it, lets the same key be installed more than once, and that most clients they tested did exactly that. Because the weakness is in the standard, "any correct implementation of WPA2 is likely affected", as both the disclosure site and CERT/CC put it. Android, Linux, Apple, Windows, OpenBSD, MediaTek and Linksys were among the products found vulnerable to some variant.

Vanhoef notified the vendors they had tested around 14 July 2017, then asked CERT/CC to coordinate; CERT/CC sent a broad vendor notification on 28 August 2017. Public disclosure came on 16 October 2017 with the website krackattacks.com, ten CVE identifiers and CERT/CC note VU#228519, and the paper was presented at ACM CCS on 1 November 2017.

KRACK mattered because the 4-way handshake had been formally proven secure. The proofs were right about what they modelled (the key stays secret, messages cannot be forged) but they never modelled *when* a key is installed, and that gap is where the bug lived.

## How it worked

Data frames on a WPA2 network are encrypted with a session key, the **temporal key** (TK), together with a **packet number** that increases with every frame. The packet number is the nonce (a number that must be used only once) for the encryption protocol, and the receiver also uses it as a replay counter.

In the 4-way handshake the client installs the new key after it receives **message 3** from the AP. Radio frames get lost, so the standard lets the AP retransmit message 3 if it does not see the client's reply, and the client must accept the retransmission. Each time the client processes message 3 it installs the same key again, and installing a key resets its transmit nonce and receive replay counter to their initial values.

An attacker who can sit between client and AP on the radio channel (a channel-based man-in-the-middle position, which by itself does not let them read anything) can hold back the client's reply so that the AP retransmits message 3, then deliver it. The client reinstalls the key it is already using and starts reusing nonces. With the same key and the same nonce, the encryption protocol produces the same keystream again, so a frame with known content reveals the keystream for other frames encrypted under that nonce. The attacks do not reveal the Wi-Fi password or the session key itself.

The impact depends on the cipher. With AES-CCMP, frames can be replayed and decrypted. With WPA-TKIP and GCMP, nonce reuse also allows forging and injecting frames; GCMP uses the same authentication key in both directions, which nonce reuse can expose. The same idea applies to the group key handshake, the Fast BSS Transition (FT, 802.11r) handshake used for roaming, PeerKey, TDLS and WNM Sleep Mode frames, each with its own CVE.

One implementation made it far worse. A remark in the standard suggests clearing the key from memory once installed, and wpa_supplicant 2.4 and later did so. On a replayed message 3 it reinstalled the cleared buffer, an **all-zero key**, so every frame from Linux and Android 6.0+ clients became trivially readable.

## Timeline

- 2017-05-19: Vanhoef and Piessens submit the KRACK paper for review at ACM CCS.
- 2017-07-14: Vanhoef notifies the vendors whose products they tested (date from the disclosure site).
- 2017-07-15: OpenBSD is notified, before CERT/CC is involved.
- 2017-08-28: CERT/CC sends a broad notification to vendors.
- 2017-08-30: OpenBSD publishes an errata that silently fixes the issue, under a compromise agreed with the researcher.
- 2017-10-16: Public disclosure: krackattacks.com, CERT/CC VU#228519 with ten CVEs, the hostapd/wpa_supplicant advisory and a Wi-Fi Alliance statement.
- 2017-11-01: The paper is presented at ACM CCS 2017.
- 2018-10: A follow-up paper generalises the attacks, audits patches and shows the official defence could be bypassed.

## Impact

The researchers judged the attack on the 4-way handshake the most widespread and practical, because most clients they tested were affected. It lets an attacker decrypt frames the client sends, which can expose passwords or cookies sent without HTTPS; decrypting TCP SYN packets reveals sequence numbers and makes TCP connection hijacking and injection into plain HTTP possible. CERT/CC listed the possible impacts as packet decryption and injection, TCP hijacking, HTTP content injection, and replay of unicast and group frames.

Against wpa_supplicant 2.4 and later (and so Android 6.0 and later) the all-zero key made all traffic from the client readable and forgeable; the disclosure site estimated that 50% of Android devices were vulnerable to that variant. The attacker has to be within radio range of both the client and the network, and the attacks do not recover the Wi-Fi password. The Wi-Fi Alliance said there was no evidence of malicious exploitation, and the researchers said they could not determine whether it had been exploited.

## Fix

Patch every device. Fixes are backward compatible: a patched device sends exactly the same handshake messages at the same times, but makes sure a key is installed only once, so patched and unpatched devices still talk to each other. Clients matter most; home APs needed updates mainly if they supported FT (802.11r) or acted as a client in repeater mode, while enterprise networks with FT had to update their infrastructure. Changing the Wi-Fi password does not help, and moving back to WEP is far worse.

The hostapd/wpa_supplicant advisory listed eight patches, including refusing to reinstall an in-use group key and preventing an all-zero TK, and suggested disabling FT as a temporary mitigation on APs. The paper describes two layers of defence: the entity that implements encryption should not reset nonces and replay counters when an already-in-use key is installed again, and the handshake should install a given key only once. APs can also protect unpatched clients by not retransmitting message 3 or group message 1. The Wi-Fi Alliance added testing for the vulnerability to certification.

## Detection

Because the bug is in the protocol and the attack happens on the radio link, there was little to see in host logs. The practical defence was inventory: finding every Wi-Fi client, AP, repeater and embedded device and tracking its vendor's patch status through VU#228519 and vendor advisories.

Vanhoef published scripts that test whether an implementation of the 4-way, group key or FT handshake reinstalls keys, and the Wi-Fi Alliance gave members a detection tool based on them for certification testing. The disclosure site also notes that reinstallations can happen spontaneously when a handshake message is lost to noise, so a retransmission alone is not evidence of an attack.

## Lessons

- A key must be installed once. Installing it again must never reset the nonce or replay counter that goes with it.
- Nonce reuse breaks stream-style ciphers such as CCMP and GCMP: the same key and nonce give the same keystream.
- A security proof covers only what it models. The handshake proofs never modelled key installation, which is where the bug was.
- Retransmission and retry paths are part of the protocol state machine and need the same scrutiny as the happy path.
- Wiping secrets from memory is good hygiene, but code must not later use the wiped buffer as if it still held the key.
- Design fixes to be backward compatible where possible: it let the whole Wi-Fi ecosystem patch without a flag day.

## Sources

- [KRACK Attacks: Breaking WPA2 (Mathy Vanhoef, disclosure site)](https://www.krackattacks.com/)
- [Vanhoef and Piessens, Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2 (ACM CCS 2017)](https://papers.mathyvanhoef.com/ccs2017.pdf)
- [CERT/CC VU#228519: WPA handshake traffic can be manipulated to induce nonce and session key reuse](https://www.kb.cert.org/vuls/id/228519)
- [NVD: CVE-2017-13077](https://nvd.nist.gov/vuln/detail/CVE-2017-13077)
- [hostapd/wpa_supplicant advisory 2017-1: WPA packet number reuse with replayed messages and key reinstallation](https://w1.fi/security/2017-1/wpa-packet-number-reuse-with-replayed-messages.txt)
- [hostap patch: Prevent installation of an all-zero TK](https://w1.fi/security/2017-1/0004-Prevent-installation-of-an-all-zero-TK.patch)
- [Wi-Fi Alliance security update (October 2017)](https://www.wi-fi.org/news-events/newsroom/wi-fi-alliance-security-update)
- [Matthew Green, Falling through the KRACKs](https://blog.cryptographyengineering.com/2017/10/16/falling-through-the-kracks/)
- [Vanhoef and Piessens, Release the Kraken: New KRACKs in the 802.11 Standard (ACM CCS 2018)](https://papers.mathyvanhoef.com/ccs2018.pdf)
