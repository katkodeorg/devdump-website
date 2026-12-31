# Telecom and satellite security: SS7, SIM swapping, 5G and space links

Attacks on mobile and satellite networks, and their defences: SS7 and Diameter abuse, IMSI catchers, 5G identity and core security, SIM swaps, lawful-intercept targeting, cleartext GEO links, KA-SAT and GNSS spoofing.

Security · Core · 18 lessons · about 234 minutes · https://devdump.katkode.com/courses/telecom-satellite-security

Why it matters: Telecom security roles; CyBOK Physical Layer and Telecom KA; widened with satellite (no draft course had it).

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md), [Authentication and identity attacks](https://devdump.katkode.com/courses/authentication-identity-attacks.md)

## What you will learn

- Explain why SS7 and Diameter let outsiders track phones and redirect SMS, and how category filtering and home routing stop that abuse
- Trace 3G/4G AKA and 5G SUCI concealment step by step, and say what IMSI catchers and downgrades still exploit
- Describe 5G core security: NRF OAuth tokens, SEPP checks on N32, and network slice authorisation
- Treat SIM swaps, port-outs and eSIM activation as identity events, with controls at the carrier and at the relying party
- Explain how attackers abused lawful-interception systems and carrier routers (Athens, Salt Typhoon), and audit for that abuse
- Assess satellite links and GNSS timing: cleartext GEO backhaul, the KA-SAT attack, and the detection of jamming and spoofing

## Lesson 1: How a mobile network fits together: radio, core and the HLR

Every attack in this course targets one of a few boxes inside a mobile network. So we start by drawing those boxes. Most of the rules come from **3GPP** (the 3rd Generation Partnership Project, the body that writes mobile standards). ETSI (the European Telecommunications Standards Institute) publishes the 3GPP specifications free.

Here is a small example. Ana, in London, texts Raj, whose phone is roaming in France. Ana's phone sends the text (an SMS, short message service message) by radio to a nearby mast. The operator's core network searches a database for Raj and finds which French network serves Raj right now. The core network forwards the text across an operator-to-operator link to that French network. The French network delivers the text by radio.

That one text touched the radio network, two core networks, the link between operators and a subscriber database. Each part is an attack surface, and each part has its own defences.

The parts, with their standard names:

- **UE** (user equipment): the phone. Inside it, the **SIM** (subscriber identity module) holds the subscriber's secret key. From 3G on, the **USIM** (Universal SIM) does the same job.
- **RAN** (radio access network): the base stations. Their names changed per generation: BTS (base transceiver station) in 2G, NodeB in 3G, eNodeB in 4G, gNB in 5G.
- **Core network**: switches and databases that route calls, texts and data.
- **HLR** (home location register), called **HSS** (home subscriber server) in 4G: the subscriber database. [ENISA](https://www.enisa.europa.eu/publications/signalling-security-in-telecom-ss7-diameter-5g) was then the European Union Agency for Network and Information Security. ENISA lists what the HLR holds: each subscriber's profile, the shared secret also stored in their SIM, and transient data such as their current location.
- **VLR** (visitor location register), or **MME** (mobility management entity) in 4G: a local copy of profiles in the serving network. It holds the profiles of phones attached to that network right now.

Two identifiers matter. The **IMSI** (international mobile subscriber identity) names the subscription inside networks. [3GPP TS 23.003](https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/19.08.00_60/ts_123003v190800p.pdf) defines the IMSI as at most 15 digits, in three parts:

- a 3-digit **MCC** (mobile country code)
- a 2 or 3-digit **MNC** (mobile network code), which names the home network
- the **MSIN** (mobile subscriber identification number)

The **MSISDN** (mobile station international subscriber directory number) is the phone number people dial. Someone's phone number is easy to learn. The IMSI is meant to stay inside the networks. Later lessons show why attackers work hard to get it.

**Roaming** is the reason operators must talk to each other. A French network has never seen Raj's SIM and does not hold Raj's key. So the French network asks Raj's home HLR for authentication data and the profile.

ENISA notes two ways for operators to connect: direct bilateral links, or a carrier (an SS7 or IPX, Internetwork Packet Exchange, provider). With a carrier, protection stops at each carrier's boundary.

**Animation: One text to a roaming subscriber**
1. Raj's phone, in France, attaches by radio to a French base station, which hands it to the visited core (its VLR or MME).
2. The visited core has never seen this SIM and does not hold its key, so it asks Raj's home HLR/HSS, across the interconnect, for authentication data and the profile.
3. Once Raj is authenticated, the home HLR records which visited core is serving Raj. That location record is exactly what later attacks ask for.
4. Ana texts Raj. The home SMS centre asks the HLR where Raj is, then the text crosses the interconnect to the French core and goes out by radio.

```
# Split an IMSI into its parts (3GPP TS 23.003) and build the Diameter home realm
THREE_DIGIT_MNC = {"310", "311", "312", "313", "316"}   # toy table: North American MCCs

def split_imsi(imsi: str):
    assert imsi.isdigit() and len(imsi) <= 15, "IMSI is at most 15 digits"
    mcc = imsi[:3]
    n = 3 if mcc in THREE_DIGIT_MNC else 2   # real code looks this up per network
    return mcc, imsi[3:3 + n], imsi[3 + n:]

def home_realm(mcc: str, mnc: str) -> str:
    return f"epc.mnc{mnc.zfill(3)}.mcc{mcc}.3gppnetwork.org"

for imsi in ["234150999999999", "310410123456789"]:
    mcc, mnc, msin = split_imsi(imsi)
    print(f"{imsi}: MCC={mcc} MNC={mnc} MSIN={msin}  realm={home_realm(mcc, mnc)}")
```
*Run with python3. The MNC length in fact depends on the country (TS 23.003). The toy table stands in for that lookup. The realm format epc.mnc<MNC>.mcc<MCC>.3gppnetwork.org is the 4G home network domain from TS 23.003. Its example (MCC 234, MNC 15) gives epc.mnc015.mcc234.3gppnetwork.org.*

Output:

```
234150999999999: MCC=234 MNC=15 MSIN=0999999999  realm=epc.mnc015.mcc234.3gppnetwork.org
310410123456789: MCC=310 MNC=410 MSIN=123456789  realm=epc.mnc410.mcc310.3gppnetwork.org
```

Notice what this output means for a defender: the first digits of an IMSI say which network owns the subscriber. So a firewall at the edge of your network can ask a precise question. Is this message about one of *our* subscribers, and does it come from a network that may speak about them? Lessons 4, 5 and 9 build exactly that check for three generations of signalling.

**Signalling versus user traffic.** Messages that set things up (attach, authenticate, update location, route a text) are **signalling**, also called the control plane. The calls, texts and data themselves are the user plane. Most telecom attacks in this course abuse signalling. The messages have a legitimate form, but the sender should not be allowed to send them.

**Defender view.** The HLR/HSS is the most valuable target. It holds every subscriber's key and knows where everyone is. Protect three things:

- who may query the HLR/HSS (lessons 2 to 5 and 9)
- the secret it shares with the SIM (lessons 6 and 10)
- the management systems around it (lessons 12 and 13)

> **key:** The home HLR/HSS holds each subscriber's secret key and current location. Other networks must be able to query it, or roaming does not work. So mobile security is largely about who is allowed to ask the HLR/HSS what.

**Quiz:** A partner network sends your HLR a request about IMSI 234150999999999. Your network is MCC 234, MNC 15. What does the IMSI tell your HLR?
A. Nothing: an IMSI is only a random serial number
B. Which country the subscriber is in right now
C. That the subscriber is yours, because the MCC and MNC name your network as home
D. The subscriber's phone number

*Answer:* C. That the subscriber is yours, because the MCC and MNC name your network as home. The MCC and MNC at the start of an IMSI identify the home network (TS 23.003). They do not say where the phone is now: that is the HLR's location record. The phone number is the separate MSISDN.

**Quiz:** A roaming phone attaches to a visited network. Why must the visited network contact the subscriber's home network?
A. Only the home HLR/HSS holds the subscriber's key and profile, and the visited network needs them to authenticate and serve the phone
B. To ask the home network to switch on the phone's radio
C. To download the phone's operating system updates
D. It does not: the visited network authenticates roaming phones by their phone number

*Answer:* A. Only the home HLR/HSS holds the subscriber's key and profile, and the visited network needs them to authenticate and serve the phone. The shared secret lives only in the SIM and the home network (ENISA describes the HLR/HSS as the place that holds it). The visited network gets authentication data and the profile from the home network. That need is why operators must exchange signalling at all.

## Lesson 2: SS7: why operator signalling now answers strangers

Imagine a phone exchange in 1980. It answers any question from another phone company: "where is this subscriber?", "send me their texts from now on". That was safe when only a few national operators could ask. Networks still answer those questions today, but the group that can ask is no longer small.

**SS7** (Signalling System No. 7) is, in [ENISA](https://www.enisa.europa.eu/publications/signalling-security-in-telecom-ss7-diameter-5g)'s words, a set of signalling protocols developed in 1975. Networks use SS7 between and within themselves for call routing, roaming information and subscriber features. 2G and 3G networks rely on SS7. **SIGTRAN** (signalling transport, an IETF protocol framework) carries SS7 over IP. Three parts matter here:

- **MAP** (Mobile Application Part): the messages about subscribers and mobility (update location, send routing info, insert subscriber data).
- **SCCP** (Signalling Connection Control Part) routes messages with **Global Titles** (GTs). A GT is an address for a signalling node, roughly like an IP address.
- **STPs** (signal transfer points) relay messages between networks, like routers.

**Why trust broke.** ENISA explains that operators built the interconnect on trust between a small closed group of operators. They had no real need for access control. Then deregulation and market opening let many more parties in: virtual operators, bulk SMS firms, location services. ENISA notes SS7 access "can be easily purchased".

A [report](https://www.itu.int/en/ITU-T/extcoop/figisymposium/Documents/ITU_SIT_WG_Technical%20report%20on%20the%20SS7%20vulnerabilities%20and%20their%20impact%20on%20DFS%20transactions_f.pdf) for the ITU (International Telecommunication Union, the UN agency for telecommunications) covers SS7 and digital finance. The report quotes dark-web offers of USD 150 to 2,500 for access.

The protocol itself does not help. ENISA's attack table says identifiers at various SS7 and Diameter levels "are not authenticated and may be spoofed". A message carries a sender GT, but nothing proves that the sender owns that GT. Many attacks use only ordinary functions of the network.

That is the core lesson. These attacks are not bugs in one product. They are messages that work as designed, but the network accepts them from someone who should not send them.

**Location tracking.** To deliver a text, a network must ask the recipient's HLR where they are. So the HLR answers. ITU's 2021 webinar deck by the security firm AdaptiveMobile ([slides](https://itu.int/en/ITU-T/webinars/dfs/sc/20211022/Documents/Session%232%20-Adaptive%20Mobile.pdf)) shows two routes:

- **Direct**: ask the HLR with AnyTimeInterrogation, which returns a cell ID.
- **Indirect**: SendRoutingInfoForSM, meant for SMS delivery, returns the IMSI and the address of the serving switch. Then ProvideSubscriberInfo, sent to that switch, returns the cell.

The cell ID names the mast that serves the phone. ENISA calls the cell ID the subscriber's coarse location, and a prerequisite for further attacks.

**Interception.** UpdateLocation tells the HLR "this subscriber is now registered at my VLR". The ITU report describes it as an operation "causing the victim's home network to believe they have roamed to another network". Suppose the HLR accepts that message from an outsider. Then the network routes incoming texts to the outsider.

ENISA states the effect plainly. SMS serves as a second factor, so attackers can intercept SMS to bypass 2FA (two-factor authentication).

**Animation: Why the HLR answers strangers (simplified)**
1. Any node with interconnect access can send SendRoutingInfoForSM with Raj's phone number. This is the normal first step of delivering a text, so it is hard to block outright.
2. The HLR replies as it must for real SMS delivery: Raj's IMSI and the address of the switch serving Raj. The outsider now holds the internal identifier.
3. With the IMSI and switch address, a ProvideSubscriberInfo request asks the switch directly for Raj's cell. Nothing checks that the asker is Raj's home network.
4. Interception: an UpdateLocation claims Raj has moved to a VLR the outsider controls. Without filtering, the HLR records it.
5. Texts for Raj, including one-time codes, now go to the fake VLR. Raj's phone simply stops receiving texts, which few people notice quickly.

> **warn:** The common mistake is to look for a bug to patch. SS7 location tracking and SMS redirection use messages exactly as specified. The fix is a decision at the network edge: who may send which message about which subscriber.

**It happened in public.** In 2016 the US TV programme 60 Minutes showed researchers who tracked and eavesdropped on US Representative Ted Lieu. The researchers used only Lieu's phone number and SS7 access ([Ars Technica](https://arstechnica.com/information-technology/2017/05/thieves-drain-2fa-protected-bank-accounts-by-abusing-ss7-routing-protocol/)). In 2017 criminals used the same weakness to empty bank accounts, as the next lesson shows.

**Defender view.**

- *Prevent*: category filtering and SMS home routing at the edge (lesson 4).
- *Detect*: ENISA surveyed 39 EU operators (published March 2018). Inspection at the STP or HLR was common. 76% monitored the simplest message category, but only about 43% monitored the harder ones.
- *Respond*: operators "blacklist SCCP Global Titles" that emit malicious traffic (ENISA). They also notify affected customers.

**Quiz:** A location query about one of your subscribers arrives from a Global Title that belongs to a real foreign operator. Why is that not enough to trust it?
A. Global Titles are encrypted, so you cannot read them
B. Foreign operators are never allowed to send any SS7 message
C. Location queries are always sent by the subscriber's own phone
D. SS7 access is leased and resold, and nobody authenticates SS7 identifiers, so a real operator's GT does not prove a legitimate sender or purpose

*Answer:* D. SS7 access is leased and resold, and nobody authenticates SS7 identifiers, so a real operator's GT does not prove a legitimate sender or purpose. ENISA notes that SS7 access can be bought and that SS7 identifiers can be spoofed. Foreign operators do send many legitimate messages, because roaming needs them. So a blanket ban is wrong. The real question is whether this message type, about this subscriber, makes sense from that source.

**Quiz:** After a successful fake UpdateLocation, what is the most likely thing the victim notices?
A. Their phone shows a security warning
B. Incoming texts stop arriving, while the phone otherwise seems normal
C. Their battery drains quickly
D. Their phone number changes

*Answer:* B. Incoming texts stop arriving, while the phone otherwise seems normal. The attack changes where the home network sends traffic for the subscriber. It does not touch the phone. The ITU report describes UpdateLocation used to cut someone off. If the victim then places a call or sends a text, the effect reverses almost immediately. (Our inference: redirection is most useful briefly, around the moment a one-time code is sent.)

## Lesson 3: Case: SMS codes rerouted to drain German bank accounts (2017)

In 2017 the German newspaper Süddeutsche Zeitung reported a fraud. Criminals had emptied German bank accounts by redirecting their victims' text messages over SS7. [Ars Technica](https://arstechnica.com/information-technology/2017/05/thieves-drain-2fa-protected-bank-accounts-by-abusing-ss7-routing-protocol/) summarised the report. The banks used **mTANs** (mobile transaction authentication numbers): one-time codes sent by SMS to approve a transfer. Online banking needed a password to log in and an mTAN to move money.

The attackers needed both factors. They got them from two different weaknesses:

1. **The password**: traditional banking trojans (malware) on the victims' computers stole their online banking passwords. With the passwords, the attackers could log in and see balances, but could not move money.
2. **The code**: the attackers redirected the victims' incoming texts, so the mTANs went to numbers the attackers controlled. Then the attackers used the mTANs to transfer money out.

**Animation: Two factors, two separate weaknesses (order only, not to scale)**
1. Step 1: a banking trojan on the victim's computer steals the online banking password. The attackers can now log in and see the balance, but transfers need an mTAN.
2. Step 2: over SS7, the victim's incoming texts are redirected to the attackers. O2 Telefonica said the attack came from a foreign operator's network.
3. Step 3: the attackers start a transfer, the bank sends the mTAN by SMS, and it arrives at the attackers instead of the victim, whose phone receives nothing.
4. Response: the operator blocked the foreign network the attack came from and informed affected customers. Blocking one source stops one campaign, not the class of attack.

O2 Telefónica, a German operator, confirmed the attack: "Criminals carried out an attack from a network of a foreign mobile network operator in the middle of January ... The attack redirected incoming SMS messages for selected German customers to the attackers." The operator blocked the foreign provider and informed affected customers. ENISA's 2018 report lists the same case among confirmed signalling attacks.

Ars points out why SS7 appealed to the criminals. The older way to get someone's mTANs was a duplicate SIM card (a SIM swap, lesson 11). Criminals got a duplicate SIM one victim at a time. In contrast, SS7 compromises "can be done remotely on a much larger quantity of phone numbers".

> **warn:** Each factor fell to a different weakness. Malware on the PC took the password. The phone network gave away the SMS code. Two factors only help when they fail independently. An SMS code depends on a network that the bank does not control.

**What a bank can do.** The [ITU report](https://www.itu.int/en/ITU-T/extcoop/figisymposium/Documents/ITU_SIT_WG_Technical%20report%20on%20the%20SS7%20vulnerabilities%20and%20their%20impact%20on%20DFS%20transactions_f.pdf) on digital finance lists mitigations that need no help from the operator:

- Stop the reliance on SMS. Where customers have smartphones, use an app-based or out-of-band method outside the telecom ecosystem.
- Check telecom signals before approval. Has the IMSI behind the number changed (a sign of SIM swap)? Does the phone's network location make sense?
- Where SMS must stay, make SMS flows bidirectional. Show a code on screen and ask the user to send it *from* their phone. Then the bank can check the network origin of the reply.

The 2026 ITU follow-up ([DFS-SS7-2026](https://www.itu.int/en/ITU-T/dfs/seclab/PublishingImages/Pages/default/Recommendations%20to%20mitigate%20Signalling%20System%20No.%207%20vulnerabilities%20in%20digital%20financial%20services.pdf)) adds a caution. Signalling-derived data such as location, IMSI or SMS delivery "must not be the sole basis for authentication decisions". The report adds that such data must be combined with additional authentication factors.

**Predict:** Suppose the bank used codes from an authenticator app (TOTP, from the prerequisite course) instead of SMS. Which part of the 2017 attack fails? Is the account now safe?

*Answer:* The SS7 step fails. There is no SMS to redirect, and the phone computes the code from a shared secret. But the account is not fully safe.

The attackers still had malware on the victim's PC. Also, an attacker can phish or relay a TOTP code in real time (prerequisite lesson "Real-time phishing proxies and help-desk social engineering"). Phishing-resistant methods such as passkeys bind the login to the bank's real site, so they also defeat the relay. When you fix one channel, the attacker moves to the next weakest one.

**Quiz:** In the 2017 German case, who was best placed to stop the SMS redirection itself?
A. The victims, by installing antivirus on their phones
B. The mobile operators, by filtering signalling messages at their network edge
C. The banks, by encrypting their text messages
D. The newspaper that reported it

*Answer:* B. The mobile operators, by filtering signalling messages at their network edge. SS7 messages travel between the core networks of operators. ENISA stresses that subscribers can do very little, and that providers must do most of the protection. Phone antivirus cannot see core signalling, and the bank cannot encrypt SMS end to end. Banks can reduce their reliance on SMS, but only the operator can stop the redirection.

## Lesson 4: Signalling firewalls: message categories, home routing, monitoring

A firewall for IP traffic asks "which address and port?". A signalling firewall asks a richer question: "is this message type, about this subscriber, plausible from this network, given where the subscriber was a minute ago?".

Here is a small example. A request for the location of one of your subscribers arrives from a network on another continent. But your HLR knows that the subscriber is at home. No legitimate roaming flow produces that request.

The **GSMA** is the industry body for mobile operators. The name was originally the GSM Association; GSM (the Global System for Mobile Communications) is the 2G standard. The GSMA wrote the rulebooks: **FS.11** (SS7 interconnect security monitoring and firewall guidelines), FS.07 (SS7 and SIGTRAN security), **FS.19** (Diameter), FS.20 (GTP) and others.

The rulebooks are restricted to members. The [ITU report](https://www.itu.int/en/ITU-T/extcoop/figisymposium/Documents/ITU_SIT_WG_Technical%20report%20on%20the%20SS7%20vulnerabilities%20and%20their%20impact%20on%20DFS%20transactions_f.pdf) notes this restriction, and ENISA says GSMA opened access to regulators. So this lesson works from public descriptions of the rulebooks.

Public material describes three FS.11 categories of MAP messages. One source is ITU's 2021 webinar deck by AdaptiveMobile ([slides](https://itu.int/en/ITU-T/webinars/dfs/sc/20211022/Documents/Session%232%20-Adaptive%20Mobile.pdf)).

- **Category 1**: messages that should normally never pass between operators (intra-network only). Examples: SendIMSI, SendRoutingInfo, SendRoutingInfoForLCS, AnyTimeInterrogation. Rule: block at the edge.
- **Category 2**: messages that must cross between operators, but only the subscriber's **home** network may send them. Examples: ProvideSubscriberInfo, InsertSubscriberData, ProvideRoamingNumber. Rule: the sender's GT must belong to the network that owns the IMSI.
- **Category 3**: messages that must come from the network the subscriber is **visiting**. Examples: UpdateLocation, UpdateGPRSLocation, SendAuthenticationInfo. Rule: "trajectory plausibility" (could the subscriber travel there that fast?). Category 3.1 messages such as MO-Forward-SM get "network memory" (right country?).

The deck adds a caution: messages "do not always strictly fit into a single Category".

```
# Toy SS7 firewall: FS.11-style categories on synthetic messages
HOME = "23415"   # our MCC+MNC
CAT1 = {"AnyTimeInterrogation", "SendIMSI", "SendRoutingInfo"}
CAT2 = {"ProvideSubscriberInfo", "InsertSubscriberData"}
CAT3 = {"UpdateLocation", "SendAuthenticationInfo"}
MAX_KMH = 1000   # faster than any airliner
last = {"234150000000001": ((51.5, -0.1), 0.0)}

def km(a, b):   # rough, toy only
    return ((a[0]-b[0])**2 + ((a[1]-b[1])*0.62)**2) ** 0.5 * 111

def check(m):
    op, src, imsi = m["op"], m["src"], m["imsi"]
    if src == HOME:
        return "allow (internal)"
    if op in CAT1:
        return "block cat1: never valid between networks"
    if op in CAT2 and not imsi.startswith(src):
        return "block cat2: only the subscriber's home may send it"
    if op in CAT3 and imsi in last:
        pos, t = last[imsi]
        kmh = km(pos, m["pos"]) / max(m["h"] - t, 0.01)
        if kmh > MAX_KMH:
            return f"block cat3: implies {kmh:,.0f} km/h"
        last[imsi] = (m["pos"], m["h"])
    return "allow"

me, guest = "234150000000001", "208010000000042"
for m in [
    {"op": "AnyTimeInterrogation", "src": "99901", "imsi": me},
    {"op": "ProvideSubscriberInfo", "src": "99901", "imsi": me},
    {"op": "ProvideSubscriberInfo", "src": "20801", "imsi": guest},
    {"op": "UpdateLocation", "src": "99901", "imsi": me, "pos": (-6.2, 106.8), "h": 0.5},
    {"op": "UpdateLocation", "src": "20801", "imsi": me, "pos": (48.9, 2.4), "h": 3.0},
]:
    print(f'{m["op"]:21} from {m["src"]}: {check(m)}')
```
*A toy, not a product. Real firewalls decode SCCP and TCAP (transaction capabilities application part, the layer that carries MAP operations). They also keep state per subscriber, handle many more message types and use real geography. Run with python3.*

Output:

```
AnyTimeInterrogation  from 99901: block cat1: never valid between networks
ProvideSubscriberInfo from 99901: block cat2: only the subscriber's home may send it
ProvideSubscriberInfo from 20801: allow
UpdateLocation        from 99901: block cat3: implies 19,508 km/h
UpdateLocation        from 20801: allow
```

In the third line, a French network asks about its *own* subscriber, who roams in our network. That request is legitimate. The fourth line claims that our London subscriber registered near Jakarta 30 minutes later. The fifth line, a Paris registration three hours later, is plausible. Note that the blocked registration did not update `last`. A firewall must never let a rejected message change its own memory.

**Animation: The rule engine, one message at a time**
1. AnyTimeInterrogation is category 1: it should never arrive from another network at all, whoever it is about. Blocked on type alone.
2. ProvideSubscriberInfo is category 2. It is about our subscriber, but it comes from network 99901, which is not that subscriber's home. Blocked.
3. The same message type from 20801 about 20801's own subscriber, who is roaming here, is how roaming is supposed to work. Allowed.
4. UpdateLocation is category 3. Our subscriber was in London half an hour ago; a registration near Jakarta implies about 19,500 km/h. Blocked, and memory is not updated.
5. A Paris registration three hours after London is plausible travel. Allowed, and the firewall now expects the subscriber in France.

**SMS home routing.** Category 3 attacks need the victim's IMSI. So the deck calls the prevention of IMSI leaks "the most important line of defense". The classic leak is SendRoutingInfoForSM (lesson 2), which the network must answer for texts to work.

With home routing, an SMS router in the home network answers instead. So foreign senders no longer receive the real IMSI and switch address in every inbound SMS flow. The ITU report adds that the IMSI may still leak through other signalling. So home routing complements filtering. It does not replace filtering.

**Adoption.** ENISA surveyed 39 EU operators. 87% used SMS home routing, and 71% filtered on transit and end nodes. Only about 28% ran a dedicated signalling firewall. Three quarters named cost and complexity as the obstacle.

**What goes wrong.**

- *False positives.* ENISA notes that tracking detection is "more subject to false positives than any other type". Most false positives come from misconfiguration. ENISA also notes that an operator who blocks a legitimate message can carry liability.
- *Border cases.* The deck gives an example. A subscriber can cross into a neighbouring country within minutes. So trajectory rules need real geography and tolerances.
- *Inbound roamers.* Operators usually enforce category 2 checks only for their own IMSIs. So visitors who roam in your network get less protection (deck).
- *One protocol at a time.* The 2026 ITU report ([DFS-SS7-2026](https://www.itu.int/en/ITU-T/dfs/seclab/PublishingImages/Pages/default/Recommendations%20to%20mitigate%20Signalling%20System%20No.%207%20vulnerabilities%20in%20digital%20financial%20services.pdf)) asks for rate limiting and for anomaly detection on volume and origin. It also asks for cross-protocol consistency checks across SS7, Diameter and SIP.

> **key:** Signalling firewalls apply three ideas. Some messages never belong on the interconnect. Some messages may only come from the subscriber's home. Some messages must match where the subscriber is now. Home routing hides the IMSI, and that makes the third kind much harder to abuse.

**Quiz:** Only the subscriber's home network should send a certain message type about that subscriber. That message arrives from a network that does not own the IMSI. Which category rule catches it?
A. Category 1: block the message type everywhere
B. Category 3: check trajectory plausibility
C. None: home routing handles it
D. Category 2: check the sender against the IMSI's home network

*Answer:* D. Category 2: check the sender against the IMSI's home network. That is the definition of category 2: legitimate between operators, but only from the subscriber's home. A block on the type everywhere would break roaming. Trajectory checks apply to messages from the visited network.

**Quiz:** Home routing hides the real IMSI in SMS delivery. Why does that reduce category 3 attacks such as fake UpdateLocation?
A. Category 3 messages are addressed by IMSI, so an attacker who only knows the phone number cannot target them
B. It encrypts all SS7 messages
C. It blocks all foreign UpdateLocation messages
D. It makes the HLR reject every message from abroad

*Answer:* A. Category 3 messages are addressed by IMSI, so an attacker who only knows the phone number cannot target them. The deck notes that category 3 attacks are only possible if the attacker knows the IMSI. SendRoutingInfoForSM was the easy way to turn a phone number into an IMSI. Home routing closes that route, but not every route, so filtering is still needed.

## Lesson 5: Diameter in 4G roaming: the same trust model on IP

4G replaced SS7 between core networks with **Diameter**. [ENISA](https://www.enisa.europa.eu/publications/signalling-security-in-telecom-ss7-diameter-5g) describes Diameter as an authentication, authorisation and accounting protocol derived from RADIUS (Remote Authentication Dial-In User Service). The HLR became the HSS, and the VLR became the MME.

[TS 29.272](https://www.etsi.org/deliver/etsi_ts/129200_129299/129272/19.06.00_60/ts_129272v190600p.pdf) defines the roaming procedures. The visited MME sends an Update-Location-Request (ULR) to tell the home HSS that it now serves the user. The HSS sends Insert-Subscriber-Data-Requests (IDR) to whichever MME serves its user.

Each Diameter message carries **AVPs** (attribute-value pairs). [RFC 6733](https://www.rfc-editor.org/rfc/rfc6733) requires every message to carry **Origin-Host** and **Origin-Realm**, which name the sender. A **realm** is a domain name. For 4G home networks, TS 23.003 fixes the realm as `epc.mnc<MNC>.mcc<MCC>.3gppnetwork.org`. Messages travel through **IPX** (Internetwork Packet Exchange) carriers and Diameter relay agents.

ENISA's verdict: Diameter "has borrowed many concepts from SS7, along with its vulnerabilities". ENISA adds that Diameter is purely IP-based, so it may be simpler to exploit. Nothing in a plain Diameter message proves that the sender owns the Origin-Realm it claims.

**Animation: A 4G roaming request, a spoofed one, and the edge check**
1. Legitimate: our subscriber roams in network 208-01. Its MME sends an Update-Location-Request with Origin-Realm epc.mnc001.mcc208..., through the IPX, to our HSS.
2. Spoofed: a sender with leased interconnect access sends Insert-Subscriber-Data about our own subscriber, claiming the partner's realm. Only our HSS ever sends that about our users.
3. The edge applies a category 2 style rule: only the subscriber's home realm sends Insert-Subscriber-Data about them. Our own IMSI from a foreign realm: rejected before it reaches our nodes.

```
# Toy Diameter edge check: does the claimed sender match the subscriber?
# Realm format from 3GPP TS 23.003: epc.mnc<MNC>.mcc<MCC>.3gppnetwork.org
OUR_REALM = "epc.mnc015.mcc234.3gppnetwork.org"
PEERS = {"epc.mnc001.mcc208.3gppnetwork.org"}        # roaming agreements

def realm_of(imsi, mnc_len=2):
    return f"epc.mnc{imsi[3:3+mnc_len].zfill(3)}.mcc{imsi[:3]}.3gppnetwork.org"

def edge_check(req):
    o, imsi, cmd = req["Origin-Realm"], req["User-Name"], req["cmd"]
    if o not in PEERS:
        return "reject: no roaming agreement"
    if cmd == "Insert-Subscriber-Data" and realm_of(imsi) != o:
        return "reject: only the subscriber's home realm sends IDR"
    if cmd == "Update-Location" and realm_of(imsi) != OUR_REALM:
        return "reject: ULR for someone else's subscriber"
    return "accept"

reqs = [
  {"cmd": "Update-Location", "Origin-Realm": "epc.mnc001.mcc208.3gppnetwork.org",
   "User-Name": "234150000000001"},                    # our user roaming in 208-01
  {"cmd": "Insert-Subscriber-Data", "Origin-Realm": "epc.mnc001.mcc208.3gppnetwork.org",
   "User-Name": "234150000000001"},                    # peer edits OUR user's profile
  {"cmd": "Update-Location", "Origin-Realm": "epc.mnc099.mcc999.3gppnetwork.org",
   "User-Name": "234150000000001"},                    # unknown network
]
for r in reqs:
    net = ".".join(r["Origin-Realm"].split(".")[1:3])
    print(f'{r["cmd"]:22} from {net}: {edge_check(r)}')
```
*Toy Diameter edge rules on Python dictionaries, not real Diameter decoding. Run with python3.*

Output:

```
Update-Location        from mnc001.mcc208: accept
Insert-Subscriber-Data from mnc001.mcc208: reject: only the subscriber's home realm sends IDR
Update-Location        from mnc099.mcc999: reject: no roaming agreement
```

**The limit of this check**: the check trusts the Origin-Realm field, and the sender writes that field. A real edge must also bind the claimed realm to *how the message arrived*: which IPX connection, which authenticated peer. That cross-layer idea returns in 5G. There, the SEPP (Security Edge Protection Proxy) must verify that the sending peer is authorised for the network ID it claims (lesson 9).

**Adoption lags.** ENISA found Diameter security less mature than SS7 security. 60% of surveyed operators inspected Diameter interconnect traffic fully or partially, and many did not monitor it at all. ENISA also wrote that "attacks spoofing application ID are likely to work in most cases". At the time, no respondent reported real Diameter attacks. ENISA said this was partly because attackers still found SS7 easier.

The ITU deck also lists a **low layer** threat category next to categories 1 to 3. This category covers malformed messages and protocol abuse that target the receiving node itself.

**GTP** (GPRS Tunnelling Protocol; GPRS is General Packet Radio Service, packet data for GSM) is the third interconnect protocol. GTP carries the data sessions of roaming users. ENISA found that 53% of respondents monitored its control messages (GTP-C). GSMA FS.20 covers GTP filtering.

> **warn:** A move from SS7 to Diameter, or to any IP protocol, does not add authentication by itself. The edge must check which peer may speak for which subscribers. If the edge does not check, the new protocol inherits the old trust model.

**Quiz:** Your edge sees an Update-Location-Request about IMSI 208010000000042. It comes from a partner realm, and your network is 234-15. What should a category-style rule conclude?
A. Accept: ULRs from partners are always fine
B. Accept, but only if the subscriber is a VIP
C. Reject: your HSS is not that subscriber's home, so nobody should send you a ULR for them
D. Reject: ULRs are category 1 and never cross networks

*Answer:* C. Reject: your HSS is not that subscriber's home, so nobody should send you a ULR for them. A visited MME sends Update-Location to the subscriber's home HSS. IMSI 20801... belongs to network 208-01, not to you. So a ULR for that IMSI, addressed to your HSS, has no legitimate purpose. ULRs do cross networks, so they are not category 1.

**Quiz:** Why is checking Origin-Realm alone not enough?
A. Origin-Realm is encrypted and cannot be read
B. Origin-Realm only exists in SS7
C. Realms change every hour
D. The sender writes Origin-Realm, so the edge must bind it to the authenticated peer or connection that the message truly came from

*Answer:* D. The sender writes Origin-Realm, so the edge must bind it to the authenticated peer or connection that the message truly came from. The field is a claim. Without a binding to the transport peer, a rogue sender with interconnect access only has to write a partner's realm. 5G makes this binding explicit at the SEPP.

## Lesson 6: Who proves what on the radio: GSM one-way, 3G and 4G mutual

When your phone joins a mast, two questions need an answer. Is this SIM a genuine subscriber? Is this mast a genuine network? GSM (2G) answered only the first question. The network challenged the SIM, but the SIM never challenged the network.

3GPP's own 3G design document, [TS 33.120](https://www.etsi.org/deliver/etsi_ts/133100_133199/133120/04.00.00_60/ts_133120v040000p.pdf) (2001), lists the GSM weaknesses that 3G aimed to correct. They include:

- "active attacks using a 'false BTS' are possible" (a BTS is a base transceiver station, the radio part of a mast);
- "cipher keys and authentication data are transmitted in clear between and within networks";
- encryption stopped at the base station, so traffic stayed in clear on the microwave links behind it;
- "data integrity is not provided";
- "fraud and LI were not considered in the design phase" (LI is lawful interception, lesson 12).

The first item is the root of the IMSI catcher (next lesson).

**AKA** (Authentication and Key Agreement) fixes the one-way problem. [TS 33.102](https://www.etsi.org/deliver/etsi_ts/133100_133199/133102/19.01.00_60/ts_133102v190100p.pdf), clause 6.3, specifies AKA. The USIM and the home **AuC** (authentication centre) share a secret key K. They also keep sequence numbers: SQN_MS in the USIM and SQN_HE at home.

The steps:

1. Home makes an authentication vector: a random challenge RAND, the expected response XRES, cipher and integrity keys CK and IK, and an authentication token AUTN.
2. The serving network sends RAND and AUTN to the phone.
3. The USIM computes the anonymity key AK and recovers SQN. It recomputes the MAC (message authentication code) and compares it with the one in AUTN. A wrong MAC means the network does not know K, so the USIM rejects it.
4. The USIM checks that SQN is fresh and rejects an old vector.
5. Only then does the USIM return RES. The network compares RES with XRES.

So the phone authenticates the network (steps 3 and 4), and the network authenticates the phone (step 5). TS 33.102 calls this mutual authentication. 4G and 5G AKA keep the same core.

$$
\mathrm{AUTN} = (\mathrm{SQN} \oplus \mathrm{AK}) \,\|\, \mathrm{AMF} \,\|\, \mathrm{MAC}, \quad \mathrm{MAC} = f1_K(\mathrm{SQN} \,\|\, \mathrm{RAND} \,\|\, \mathrm{AMF}), \quad \mathrm{AK} = f5_K(\mathrm{RAND})
$$
*From TS 33.102. AMF here is the authentication management field. The XOR with AK hides SQN, because SQN could otherwise reveal identity and location. The operator chooses the algorithm set. 3GPP publishes example sets such as MILENAGE.*

```
# Toy AKA (shape of TS 33.102 6.3). HMAC stands in for MILENAGE f1, f2, f5.
import hmac, hashlib
def f(K, tag, data, n=8): return hmac.new(K, tag + data, hashlib.sha256).digest()[:n]
def xor(a, b): return bytes(x ^ y for x, y in zip(a, b))
AMF = b"\x80\x00"

def home_make_vector(K, sqn, rand):                # runs in the home AuC
    s = sqn.to_bytes(6, "big")
    mac = f(K, b"f1", s + rand + AMF)
    autn = xor(s, f(K, b"f5", rand, 6)) + AMF + mac
    return rand, autn, f(K, b"f2", rand)           # RAND, AUTN, XRES

class USIM:
    def __init__(self, K): self.K, self.sqn_ms = K, 0
    def answer(self, rand, autn):
        s = xor(autn[:6], f(self.K, b"f5", rand, 6))  # undo the anonymity key
        xmac = f(self.K, b"f1", s + rand + autn[6:8])
        if not hmac.compare_digest(xmac, autn[8:]):
            return "reject: MAC fails, network does not know K"
        sqn = int.from_bytes(s, "big")
        if sqn <= self.sqn_ms:
            return "reject: SQN not fresh (replayed vector)"
        self.sqn_ms = sqn
        return "RES=" + f(self.K, b"f2", rand).hex()

K = bytes(range(16))                               # fixed demo key
sim = USIM(K)
rand, autn, xres = home_make_vector(K, 1, b"R" * 16)
print("real network :", sim.answer(rand, autn), "| XRES=" + xres.hex())
print("replay       :", sim.answer(rand, autn))
print("fake network :", sim.answer(b"F" * 16, b"X" * 16))
```
*A toy with the shape of TS 33.102 AKA. HMAC-SHA-256 stands in for MILENAGE, so the numbers are not real SIM outputs. Run it with python3. The code fixes the key and RAND, so the output repeats.*

Output:

```
real network : RES=5c9b9f2e246ff191 | XRES=5c9b9f2e246ff191
replay       : reject: SQN not fresh (replayed vector)
fake network : reject: MAC fails, network does not know K
```

**Animation: The USIM checks the network before it answers**
1. The home AuC builds a vector for SQN 1: the MAC covers SQN, RAND and AMF under K, and SQN is hidden by XOR with AK.
2. The real network relays RAND and AUTN. The USIM removes AK, recovers SQN 1, and its own MAC matches: the network must know K.
3. SQN 1 is above the stored SQN_MS 0, so it is fresh. The USIM stores 1 and returns RES, which equals XRES.
4. A false base station that recorded RAND and AUTN replays them. The MAC still verifies, but SQN 1 is not above SQN_MS 1: rejected.
5. A fake network without K must invent AUTN. The recomputed MAC cannot match, so the USIM refuses before saying anything useful.

**What AKA does not fix.** AKA runs *after* the phone has said who it is. Phone and network exchange some messages before any keys exist. A network that cannot recognise a phone's temporary identity may send an Identity Request. Before 5G, the phone answered with its IMSI in clear (5G changes this, lesson 8). Also, AKA does not help if an attacker can push the phone down to 2G, where network authentication does not exist.

IMSI catchers use these two gaps.

**Defender view.** AKA moves trust into two places. The first is the secrecy of K (in the SIM and the AuC, lesson 10). The second is the integrity of the home network that issues vectors. Protect the AuC/HSS like a key-management system. TS 33.120 lists authentication data sent in clear between networks as a GSM weakness to avoid.

**Quiz:** A false base station recorded yesterday's RAND and AUTN from a real network. Today it replays them to your phone. What stops the attack?
A. The sequence number check: SQN is not higher than the last one the USIM accepted
B. The MAC check, because the MAC changes every day
C. Nothing: replayed vectors always work
D. The phone checks the base station's GPS position

*Answer:* A. The sequence number check: SQN is not higher than the last one the USIM accepted. The MAC is valid because the real home network made it, so step 3 passes. Freshness comes from SQN. The USIM accepts only a sequence number above the highest one it has seen, as the trace shows.

**Quiz:** According to TS 33.120, which of these was a design weakness of GSM security?
A. SIM cards had no secret key
B. The network never authenticated itself to the phone, so active attacks with a false base station were possible
C. Calls were encrypted end to end between handsets, which blocked lawful interception
D. GSM required a password for every call

*Answer:* B. The network never authenticated itself to the phone, so active attacks with a false base station were possible. TS 33.120 lists false-BTS attacks as the first weakness to fix in 3G. GSM SIMs did hold a key, for one-way authentication. Encryption stopped at the base station, so it was not end to end.

## Lesson 7: IMSI catchers and false base stations: downgrade and detection

A phone picks a mast by signal strength and by the broadcast information that the mast sends. Google's Android security team described the problem in 2023: "a smartphone cannot reliably know the legitimacy of the cellular base station before attempting to connect to it" ([Android 14 announcement](https://security.googleblog.com/2023/08/android-14-introduces-first-of-its-kind.html)). A **false base station** (FBS) is a radio transmitter that pretends to be a network's mast. An **IMSI catcher** is a false base station that collects the permanent identities of nearby phones. Google's post also uses the name "Stingrays" for such surveillance devices.

These devices exploit the two gaps from the previous lesson:

1. **Identity before security.** Before 5G, a network could ask a phone for its identity before any keys existed. The phone answered with the IMSI in clear. The [ITU report](https://www.itu.int/en/ITU-T/extcoop/figisymposium/Documents/ITU_SIT_WG_Technical%20report%20on%20the%20SS7%20vulnerabilities%20and%20their%20impact%20on%20DFS%20transactions_f.pdf) lists "IMSI catching (of all phones in the vicinity)" as an information-gathering step.
2. **Downgrade.** Android's team writes that an attacker can silently downgrade devices from 5G and 4G to 2G. On 2G, GSM's lack of mutual authentication "enables trivial Person-in-the-Middle attacks". The team calls this downgrade "the most common use of FBSs, IMSI catchers and Stingrays".

**Animation: What a false base station relies on (conceptual)**
1. The false station broadcasts as a strong cell of the victim's network. The phone has no way to verify a mast before connecting, so it starts a normal procedure.
2. Before any keys exist, the station asks who the phone is. On 2G, 3G and 4G the phone could answer with its IMSI in clear: the 'catch'.
3. Interception needs more: the station pushes the phone towards 2G, where the network is never authenticated. It cannot pass the 3G/4G AKA check of the last lesson.
4. Defence on the phone: with 2G disabled at the modem (Android 12 onward) there is no unauthenticated network to fall back to. A false 4G cell can still ask for the IMSI; only on 5G is the identity concealed.

**Research shows that 4G has gaps too.** Altaf Shaik, Ravishankar Borgaonkar and colleagues analysed the access protocols of LTE (Long Term Evolution, the 4G standard) in 2016 ([abstract](https://arxiv.org/abs/1510.07563)). With commercial phones in real networks, they showed "inexpensive, and practical attacks". Three of the attacks make a device leak its location, from a coarse area of a city to precise coordinates. Other attacks "persistently deny some or all services".

Their point: LTE was "considered to be significantly better than its predecessors" for security and privacy, yet its access-network protocols still had practical weaknesses.

**Null ciphers.** Even a genuine network chooses whether to encrypt the radio link. Android 14 added a switch to refuse **null-ciphered** connections (connections with no encryption). Google noted that "recent reports identified usage of null ciphers in commercial networks". Such connections expose voice and SMS, including one-time passwords.

**Defences, grouped by owner.**

- *Phone users and fleets:* Android 12 added a modem-level switch to disable 2G (Pixel 6 first). Android 14 lets organisations that use Android Enterprise block 2G on managed devices. Android 14 also adds the null-cipher setting. Emergency calls keep working.
- *Operators:* disable 2G (Google notes that most major US carriers have done so). Also detect false stations from the network side. TS 33.501 Annex E describes how to use phones' **measurement reports** (the signal strength, cell ID and frequency that each phone sees). The reports can expose cells with an unknown ID, an unplanned frequency, or a signal far stronger than planning predicts. Reports from many phones filter out a single lying phone.
- *Regulators:* the ITU report suggests continuous testing with operators to detect IMSI catchers.

```
# Flag suspicious cells in UE measurement reports (ideas from TS 33.501 Annex E)
DEPLOYED = {   # cell id: (frequency channel, expected strongest dBm nearby)
    1101: (632628, -75), 1102: (632628, -80), 1201: (643296, -85)}

reports = [    # (reporting UE, cell id, channel, measured dBm)
    ("ue1", 1101, 632628, -78), ("ue2", 1102, 632628, -83),
    ("ue3", 1101, 632628, -48), ("ue4", 1101, 632628, -47),   # far too strong
    ("ue5", 1999, 632628, -60), ("ue6", 1999, 632628, -62),   # unknown cell
    ("ue7", 1201, 650000, -70), ("ue8", 1201, 650000, -71),   # wrong channel
    ("ue9", 1102, 632628, -40),                               # one odd report
]

def flags(cell, chan, dbm):
    if cell not in DEPLOYED:
        return "cell id not in our deployment"
    exp_chan, exp_dbm = DEPLOYED[cell]
    if chan != exp_chan:
        return "cell on a channel we never configured"
    if dbm > exp_dbm + 20:
        return "signal 20+ dB stronger than planned"
    return None

seen = {}
for ue, cell, chan, dbm in reports:
    why = flags(cell, chan, dbm)
    if why:
        seen.setdefault((cell, why), set()).add(ue)
for (cell, why), ues in sorted(seen.items()):
    verdict = "ALERT" if len(ues) >= 2 else "watch (single UE, could be a rogue report)"
    print(f"cell {cell}: {why}; {len(ues)} UE(s), {verdict}")
```
*A toy network-side detector in the spirit of TS 33.501 Annex E. It runs on synthetic reports. Real systems use radio planning data, location and many more reports. Run it with python3.*

Output:

```
cell 1101: signal 20+ dB stronger than planned; 2 UE(s), ALERT
cell 1102: signal 20+ dB stronger than planned; 1 UE(s), watch (single UE, could be a rogue report)
cell 1201: cell on a channel we never configured; 2 UE(s), ALERT
cell 1999: cell id not in our deployment; 2 UE(s), ALERT
```

Cell 1101 is a real cell ID. A false station can copy a genuine cell's identity, and then only the power anomaly catches it. The detector alerts only when two independent phones report a problem. So one faulty or malicious phone cannot trigger a response.

> **warn:** 5G on its own does not remove the 2G risk. While the phone still accepts 2G, an attacker can try to push it there. Disabling 2G on the device is what closes the fallback.

**Quiz:** Why can a false base station not impersonate a 4G network all the way to call interception?
A. 4G masts have unique colours that phones check
B. 4G phones never send any messages before authentication
C. 4G AKA makes the phone verify a MAC that only the home network can make, because only it knows K. So the false station pushes the phone to 2G instead
D. 4G uses satellites instead of masts

*Answer:* C. 4G AKA makes the phone verify a MAC that only the home network can make, because only it knows K. So the false station pushes the phone to 2G instead. AKA authenticates the network to the phone, so a false 4G station cannot complete authentication. That is why the common route is a downgrade to 2G, where the phone never authenticates the network. In 4G, phone and network still exchange some messages before authentication. Shaik et al. exploited those messages for location leaks and denial of service.

**Quiz:** In the detector, cell 1102 has one report that is 40 dB too strong. Why is the cell only on 'watch'?
A. Because 40 dB is a normal variation
B. Because cell 1102 is not in the deployment
C. Because one report could come from a faulty or malicious phone, and Annex E suggests filtering with reports from several phones
D. Because the frequency is wrong

*Answer:* C. Because one report could come from a faulty or malicious phone, and Annex E suggests filtering with reports from several phones. One phone's report is weak evidence. TS 33.501 Annex E notes that measurement reports from multiple UEs can filter out incorrect reports from a potential rogue UE.

## Lesson 8: 5G identity privacy: SUPI, SUCI and ECIES concealment

5G stops the phone from ever sending its permanent identity in clear. Here is a small example: the test subscriber in TS 33.501 Annex C registers. Its IMSI is home network 274-012 plus MSIN 001002086. The phone does not send 001002086. Instead, it sends 45 bytes that look random and differ every time. It also sends the readable network code 274-012, so the visited network knows where to forward the bytes.

The names come from [TS 33.501](https://www.etsi.org/deliver/etsi_ts/133500_133599/133501/19.07.00_60/ts_133501v190700p.pdf), clause 6.12:

- **SUPI** (subscription permanent identifier): the permanent identity. For example, a SUPI can contain the IMSI.
- **SUCI** (subscription concealed identifier): the SUPI with its subscriber part encrypted under the **home network's public key**. The MCC, MNC and routing indicator stay in clear, so the request can reach the home network.
- **SIDF** (subscription identifier de-concealing function): a function in the home **UDM** (unified data management). The SIDF is the only place that holds the private key.
- **5G-GUTI** (globally unique temporary UE identity): the temporary identity after registration. The network must refresh the 5G-GUTI, for example after paging (a network message that looks for an idle phone).

The spec is blunt: "In response to the Identity Request message, the UE never sends the SUPI."

**Animation: What a SUCI contains (IMSI-based, Profile A)**
1. Everything except the scheme output is in clear: the visited network must read the home network code and routing indicator to forward the SUCI. Values are illustrative.
2. Scheme 0x1 is ECIES Profile A. The output is the UE's fresh ephemeral public key (32 bytes), the encrypted MSIN (5 bytes here) and an 8-byte MAC tag.
3. With scheme 0x0, the null-scheme, the 'output' is the MSIN itself. The SUCI then conceals nothing: the spec says the null-scheme provides no privacy protection.

**ECIES** (Elliptic Curve Integrated Encryption Scheme) combines a key agreement with symmetric encryption and a MAC. Annex C of TS 33.501 fixes two profiles that every phone and SIDF must implement:

- **Profile A**: Curve25519 with X25519 key agreement, the ANSI X9.63 KDF (key derivation function) with SHA-256, AES-128 in counter mode, and HMAC-SHA-256 truncated to 8 bytes.
- **Profile B**: the NIST P-256 curve (secp256r1) with point compression. Everything else is the same.

For every SUCI, the phone makes a fresh ephemeral (single-use) key pair. It agrees a shared secret with the home public key. From the secret it derives 64 bytes: a 16-byte encryption key, a 16-byte counter block and a 32-byte MAC key. It outputs the ephemeral public key, the ciphertext and the tag. First, the phone packs the MSIN as BCD (binary-coded decimal) digits. The code below reproduces the spec's own test vector.

```
# SUCI, ECIES Profile A (TS 33.501 Annex C), checked against test data C.4.3.1
import hashlib, hmac
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey as Priv, X25519PublicKey as Pub
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

def kdf(z, info, n):   # ANSI X9.63 KDF, SHA-256
    out, c = b"", 1
    while len(out) < n:
        out += hashlib.sha256(z + c.to_bytes(4, "big") + info).digest(); c += 1
    return out[:n]

def bcd(msin):   # packed BCD, low nibble first
    d = msin + "F" * (len(msin) % 2)
    return bytes(int(d[i+1], 16) << 4 | int(d[i], 16) for i in range(0, len(d), 2))

def conceal(msin, hn_pub, eph):
    eph_pub = eph.public_key().public_bytes_raw()
    k = kdf(eph.exchange(Pub.from_public_bytes(hn_pub)), eph_pub, 64)
    ek, icb, mk = k[:16], k[16:32], k[32:]
    e = Cipher(algorithms.AES(ek), modes.CTR(icb)).encryptor()
    ct = e.update(bcd(msin)) + e.finalize()
    return eph_pub + ct + hmac.new(mk, ct, hashlib.sha256).digest()[:8]

hn = bytes.fromhex("5a8d38864820197c3394b92613b20b91633cbd897119273bf8e4a6f4eec0a650")
eph = Priv.from_private_bytes(bytes.fromhex(
      "c80949f13ebe61af4ebdbd293ea4f942696b9e815d7e8f0096bbf6ed7de62256"))
out = conceal("001002086", hn, eph)
print("BCD input :", bcd("001002086").hex())
print("ciphertext:", out[32:-8].hex(), "| MAC:", out[-8:].hex())
print("matches spec:", out.hex().endswith("cb02352410cddd9e730ef3fa87"))
a, b = (conceal("001002086", hn, Priv.generate()) for _ in range(2))
print("two fresh SUCIs equal?", a == b, "| bytes:", len(a))
```
*Needs the cryptography package: run python3 -m venv venv, then venv/bin/pip install cryptography. The keys are the published test data from TS 33.501 C.4.3.1, never real keys.*

Output:

```
BCD input : 00012080f6
ciphertext: cb02352410 | MAC: cddd9e730ef3fa87
matches spec: True
two fresh SUCIs equal? False | bytes: 45
```

Two SUCIs for the same subscriber differ because each SUCI uses a new ephemeral key. So a listener cannot link them. The size matches Annex C: a 256-bit public key, a 64-bit MAC, plus the input.

**When SUCI protects nothing.** The phone must use the null-scheme (which leaves the MSIN in clear) in three cases:

- an unauthenticated emergency session without a 5G-GUTI;
- the home network configured the null-scheme;
- the home network did not provision a public key in the USIM.

An operator that skips provisioning ships 5G with 4G-level identity privacy.

**Formal analysis found gaps.** David Basin and colleagues built the first comprehensive formal model of 5G AKA in 2018 ([abstract](https://arxiv.org/abs/1806.10360)). They checked the model with Tamarin, a tool that verifies security protocols. They found that "some critical security goals are not met, except under additional assumptions missing from the standard". They also proposed fixes. And SUCI does nothing if an attacker pushes the phone down to 4G or 2G (lesson 7).

**Long-lived keys and quantum computers.** The home network key pair lives for years in USIMs. Annex C caps proprietary scheme outputs at 3000 octets plus input. The cap exists precisely "to allow the introduction of quantum-resistant protection schemes". [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) deprecates elliptic-curve schemes after 2030 and disallows them after 2035. So plan a migration path.

> **key:** SUCI encrypts the subscriber part of the identity under the home network's public key. It uses a fresh ephemeral key each time, so listeners can neither read nor link the identity. SUCI works only if the operator provisions the key and nobody can downgrade the phone.

**Quiz:** An operator launches 5G but never provisions the home network public key in its USIMs. A 5G phone on that network gets an identity request. What does the phone send?
A. A SUCI using the null-scheme, which contains the MSIN in clear
B. A SUCI encrypted with a default public key
C. Nothing: the phone refuses to register
D. Its 5G-GUTI, which the network can always resolve

*Answer:* A. A SUCI using the null-scheme, which contains the MSIN in clear. TS 33.501 says that the phone uses the null-scheme if the home network has not provisioned the public key. The null-scheme returns the input unchanged, so the identity is in effect in clear.

**Quiz:** Why do two SUCIs for the same subscriber, made one second apart, look completely different?
A. The MSIN changes every second
B. The home network rotates its private key every second
C. The phone adds a timestamp to the MSIN
D. Each SUCI uses a fresh ephemeral key pair, so the shared secret, keys and ciphertext all change

*Answer:* D. Each SUCI uses a fresh ephemeral key pair, so the shared secret, keys and ciphertext all change. ECIES makes a new ephemeral key pair for each encryption. That gives unlinkability: a passive listener cannot tell that two SUCIs belong to the same person.

## Lesson 9: Inside the 5G core: service APIs, OAuth tokens, SEPP and slices

In earlier generations, core nodes spoke specialised telecom protocols. The 5G core uses a **service-based architecture** (SBA): network functions (NFs) expose HTTP APIs to each other. NFs register with the **NRF** (Network Repository Function) and use it to discover each other.

Here is a small example. The **AMF** (Access and Mobility Management Function) handles a phone's registration. This AMF is not the AKA field of lesson 6. The AMF calls an API on the **AUSF** (Authentication Server Function) to authenticate the phone. The AUSF then calls the **UDM** for credentials.

So 5G core security looks like web API security. [TS 33.501](https://www.etsi.org/deliver/etsi_ts/133500_133599/133501/19.07.00_60/ts_133501v190700p.pdf) clause 5.9.2 sets these requirements, among others:

- mutual authentication between NF service consumer and producer when they talk directly;
- confidentiality, integrity and replay protection for discovery and registration;
- the NRF can hide internal topology from other networks;
- each NF "shall validate all incoming messages".

**Authorisation with OAuth 2.0.** The NRF "shall act as authorization server" (clause 5.9.2.2), and clause 13.4.1 says how. An NF that wants a service requests an access token with the OAuth 2.0 **client credentials grant**. In this grant the NF asks on its own behalf, and no user takes part.

Tokens are **JWTs** (JSON Web Tokens) protected with JWS (JSON Web Signature). The spec does not recommend the MAC option, because the MAC option needs pre-shared key management. So in practice the NRF signs tokens, and producers verify them with the NRF's public key. The token's scope lists the allowed services per NF type, and the scope can optionally be narrower. Support is mandatory for the NRF and for NFs.

**The edge: SEPP.** The **SEPP** (Security Edge Protection Proxy) sits at the edge of a 5G operator network. Such a network is a **PLMN** (public land mobile network), named by its MCC and MNC. The SEPP protects all control-plane messages to other networks over the **N32** interface. N32 has two parts:

- N32-c is the control connection. On N32-c, two SEPPs authenticate each other and agree security.
- N32-f carries the forwarded messages.

Between two SEPPs with no intermediary, N32-f uses TLS. When IPX providers sit in between, operators use either TLS or the **PRINS** protocol (PRotocol for N32 INterconnect Security). With PRINS, the SEPPs encrypt chosen message elements with JSON Web Encryption (JWE). IPX providers that must modify messages sign their changes with JWS. So the receiving SEPP can see who changed what.

**Animation: 5G roaming signalling through two SEPPs**
1. Before any traffic, the two SEPPs set up N32-c: they authenticate each other with certificates and negotiate cipher suites and protection policy.
2. A roaming phone registers. The visited AMF's request crosses N32-f. With PRINS, the SEPP encrypts sensitive elements (JWE) and IPX providers may only add signed patches (JWS).
3. The home SEPP checks that the network ID claimed in the 3gpp-Sbi-Originating-Network-Id header belongs to the peer's certificate, then forwards to the AUSF.
4. Inside the home network, the AUSF needs an NRF-signed token whose scope allows the UDM service it calls. The UDM's SIDF turns the SUCI back into the SUPI.
5. A peer that claims to speak for a network not in its certificate is discarded at the home SEPP: the 5G version of the category 2 check, bound to an authenticated peer.

```
# Toy 5G core checks: SEPP origin check (TS 33.501 5.9.3.2) and NRF token scope (13.4.1)
import json
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.exceptions import InvalidSignature

PEER_CERT_PLMNS = {"208-01"}          # PLMN IDs in the peer SEPP's certificate

def sepp_receive(msg):
    claimed = msg["headers"]["3gpp-Sbi-Originating-Network-Id"]
    if claimed not in PEER_CERT_PLMNS:
        return f"discard: peer SEPP may not speak for {claimed}"
    return "forward to NF"

nrf_key = Ed25519PrivateKey.generate()            # NRF = OAuth 2.0 server
def nrf_issue(claims):
    body = json.dumps(claims, sort_keys=True).encode()
    return body, nrf_key.sign(body)

def producer_accepts(token, wanted_scope):        # e.g. the UDM checking a request
    body, sig = token
    try:
        nrf_key.public_key().verify(sig, body)
    except InvalidSignature:
        return "401: token not signed by our NRF"
    return "200 OK" if wanted_scope in json.loads(body)["scope"].split() else "403: scope"

print(sepp_receive({"headers": {"3gpp-Sbi-Originating-Network-Id": "208-01"}}))
print(sepp_receive({"headers": {"3gpp-Sbi-Originating-Network-Id": "234-15"}}))
tok = nrf_issue({"sub": "amf-7", "aud": "UDM", "scope": "nudm-sdm"})
print(producer_accepts(tok, "nudm-sdm"))
print(producer_accepts(tok, "nudm-uecm"))
forged = (tok[0].replace(b"nudm-sdm", b"nudm-sdm nudm-uecm"), tok[1])
print(producer_accepts(forged, "nudm-uecm"))
```
*Needs the cryptography package (the same venv as lesson 8). Real tokens are JWTs per RFC 7519, with fields such as iss, aud and exp. This toy keeps only what the check needs.*

Output:

```
forward to NF
discard: peer SEPP may not speak for 234-15
200 OK
403: scope
401: token not signed by our NRF
```

The SEPP must also do these tasks (clause 5.9.3.2):

- perform topology hiding;
- rate-limit signalling, including SEPP to SEPP;
- discard malformed messages;
- apply "anti-spoofing mechanisms that enable cross-layer validation" of addresses and identifiers.

Each of these tasks answers a failure from lessons 2 to 5.

**Network slicing.** A **slice** is a logical network with its own properties, identified by an **S-NSSAI** (single network slice selection assistance information). Clause 16 says that a phone gets an allowed slice only after primary authentication. Some slices add **NSSAA** (network slice-specific authentication and authorisation), with credentials separate from the SIM. NSSAA runs against an AAA (authentication, authorisation and accounting) server that "may be owned by an external 3rd party enterprise". Slices share infrastructure, so their isolation is only as good as the configuration and the NFs that serve them.

**Exposure.** The **NEF** (Network Exposure Function) lets outside applications use network capabilities. The spec forbids the NEF to send the SUPI or internal identifiers outside the operator.

> **warn:** SEPP and OAuth protect only the traffic that passes through them. ENISA warned in 2018 that 5G risked "repeating history". Networks still interwork with SS7 and Diameter for older phones and roaming partners. As long as they do, the old interfaces stay attack surfaces.

**Quiz:** A message reaches your home SEPP over N32. The peer's certificate lists PLMN (public land mobile network, an operator network ID) 208-01. But the 3gpp-Sbi-Originating-Network-Id header says 234-15, your own network. What should the SEPP do?
A. Forward it, because it claims to come from your own network
B. Discard it: the claimed network is not one the sending SEPP's certificate represents
C. Forward it, but log a warning
D. Ask the phone to confirm

*Answer:* B. Discard it: the claimed network is not one the sending SEPP's certificate represents. TS 33.501 5.9.3.2 says that the receiving SEPP checks the asserted network ID. The ID must belong to the sending SEPP: its certificate, N32-f context or configured list. If not, the SEPP discards the message. A claim to be your own network is a classic spoof.

**Quiz:** An AMF presents a valid NRF-signed token with scope nudm-sdm. It calls a UDM operation that needs nudm-uecm. What should the UDM return?
A. 403: the token is genuine but does not grant this service
B. 200 OK: any signed token is enough
C. 401: the signature is invalid
D. It should ask the NRF to widen the scope automatically

*Answer:* A. 403: the token is genuine but does not grant this service. Authentication and authorisation are separate checks. Authentication asks whether the signature is valid. Authorisation asks whether the scope covers this service. TS 33.501 13.4.1 puts the allowed services in the scope claim.

## Lesson 10: SIM and eSIM: the key in your pocket, and how it gets there

The SIM is a tiny computer, not a memory chip. Its physical form is a **UICC** (universal integrated circuit card), a smart card that runs the USIM application. The USIM holds the key K that it shares with the home AuC. The USIM also runs the AKA functions inside the card (TS 33.102), so K never needs to leave the card. In 5G, the operator can even have the USIM compute the SUCI (TS 33.501 6.12.2).

Two more features matter for security:

- **SIM Toolkit** (STK): lets applications on the card send commands to the phone, such as display text, send an SMS or report location.
- **Over-the-air (OTA) updates**: operators manage cards remotely. They typically use specially formatted binary SMS that the phone passes straight to the card.

Both features are powerful. Anyone who can send a text message to the phone can reach both, unless the network and the card filter them.

**Case: Simjacker (2019).** The mobile security firm AdaptiveMobile Security reported an attack that it called Simjacker. [CERT-EU](https://cert.europa.eu/publications/security-advisories/2019-020/pdf) (the computer emergency response team of the EU institutions) summarised it.

The attacker crafted an SMS with SIM Toolkit instructions so that the phone handed it to the card. There, an old card application, the **S@T Browser**, executed the instructions. The main attack asked the phone for its location and IMEI (international mobile equipment identity, the handset's serial identity). The attack then sent this data out in another SMS, with no sign to the user.

CERT-EU reported that attackers were actively exploiting the flaw, and that it could affect up to 1 billion devices. The attackers targeted devices from nearly every manufacturer, because the flaw lived on the card.

CERT-EU's recommendation: users can do nothing. Operators should "analyse and block suspicious messages that contain S@T Browser commands". Operators could also change card security settings remotely or stop using S@T Browser. The 2026 ITU report makes this advice general: block binary OTA SMS except from allow-listed sources.

**Animation: Simjacker: the card as the attacker's agent**
1. A binary SMS containing SIM Toolkit instructions is sent to the target. Any phone, modem or bulk SMS account can send SMS.
2. The handset passes the message to the card without showing anything. The S@T Browser on the card executes the instructions.
3. The card uses STK commands to ask the handset for its location and IMEI, then has it send them in a new SMS.
4. Defence: the operator filters binary SMS carrying S@T commands, or anything OTA not from its own platform, before it reaches the phone.

**eSIM.** An **eUICC** (embedded UICC) is a SIM soldered into the device. It can hold several operator **profiles**, which the device downloads remotely. The GSMA's consumer **RSP** (remote SIM provisioning) specification, [SGP.22](https://www.gsma.com/esim/wp-content/uploads/2023/12/SGP.22-v3.1.pdf), defines the parties:

- The operator's **SM-DP+** (subscription manager data preparation, enhanced) server prepares and serves profiles.
- The **LPA** (local profile assistant) on the device fetches the profiles.
- Each eUICC has an **EID** (eUICC identifier).

To start a download, the user usually gets an **Activation Code**, often as a QR code. The code joins three parts with `$`: a format digit, the SM-DP+ address and a **Matching ID**. SGP.22's example is `1$SMDP.EXAMPLE.COM$04386-AGYFT-A74Y8-3F815`. An optional flag can also require a **Confirmation Code**, which the operator gives the user "separately from the Activation Code". The SM-DP+ "SHALL limit the number of download attempts and the number of Confirmation Code attempts". If the operator knows the EID when the customer places the order, the operator links the profile to that device.

```
# Parse an eSIM Activation Code (GSMA SGP.22 section 4.1) and review how it is issued
def parse_ac(ac: str):
    parts = ac.split("$")
    if parts[0] != "1":
        raise ValueError("AC_Format must be 1")
    return {"smdp": parts[1], "matching_id": parts[2],
            "cc_required": len(parts) > 4 and parts[4] == "1"}

def review(info, eid_bound, channel, after_sim_change):
    issues = []
    if not info["cc_required"] and not eid_bound:
        issues.append("no Confirmation Code, no EID binding: any holder can download it")
    if channel == "email":
        issues.append("code sent to a mailbox an attacker may already control")
    if after_sim_change:
        issues.append("issued right after a number or SIM change: handle as a SIM swap")
    return issues or ["ok"]

orders = [("1$SMDP.EXAMPLE.COM$04386-AGYFT-A74Y8-3F815", False, "email", True),
          ("1$SMDP.EXAMPLE.COM$04386-AGYFT-A74Y8-3F815$$1", True, "in-app", False)]
for ac, eid_bound, channel, recent in orders:
    info = parse_ac(ac)
    print(info["smdp"], info["matching_id"], "cc_required =", info["cc_required"])
    for issue in review(info, eid_bound, channel, recent):
        print("  -", issue)
```
*Parses the SGP.22 Activation Code format and applies a small issuing policy. Run it with python3.*

Output:

```
SMDP.EXAMPLE.COM 04386-AGYFT-A74Y8-3F815 cc_required = False
  - no Confirmation Code, no EID binding: any holder can download it
  - code sent to a mailbox an attacker may already control
  - issued right after a number or SIM change: handle as a SIM swap
SMDP.EXAMPLE.COM 04386-AGYFT-A74Y8-3F815 cc_required = True
  - ok
```

An activation code without a Confirmation Code or EID binding is a **bearer secret**: whoever holds the code can claim the line. For account security, issuing such a code is the same act as giving someone a new SIM card. The next lesson covers that subject.

> **key:** The SIM is a computer that holds the subscriber's key and runs code. Protect what can reach the SIM: filter OTA and binary SMS. Treat every way of putting a number onto a new card or eSIM as a credential reset.

**Quiz:** Why could Simjacker work on phones from almost every manufacturer?
A. All those phones ran the same operating system version
B. It exploited a bug in the radio chipset of every phone
C. It used SS7 to change each phone's firmware
D. The vulnerable software was the S@T Browser on the SIM card, and phones passed the SMS to the card

*Answer:* D. The vulnerable software was the S@T Browser on the SIM card, and phones passed the SMS to the card. CERT-EU notes that the attack depends on software on the UICC, not on the device. Handsets forward such messages to the card, so the brand of phone did not matter. That is also why the fix sat with operators and card settings.

**Quiz:** An operator emails eSIM activation QR codes with no Confirmation Code and no EID binding. What is the main risk?
A. The QR code will not scan on older phones
B. The SM-DP+ will run out of profiles
C. Anyone who gets the email can download the profile and take over the number
D. The phone number will change

*Answer:* C. Anyone who gets the email can download the profile and take over the number. Without a Confirmation Code or EID binding, the Activation Code alone identifies the order. So the code acts as a bearer secret. Email accounts are a common entry point for attackers, so both the delivery channel and the second factor matter.

## Lesson 11: SIM swaps and port-outs: an identity problem, not a radio problem

The prerequisite lesson "Wearing MFA down: SIM swaps, push fatigue and Uber 2022" showed the attack from the account owner's side. A criminal persuades or bribes a carrier to move the victim's number. This lesson looks at the two organisations that can stop the attack. The **carrier** moves numbers. The **relying party** (a bank, an email provider) decides whether to trust a number.

The US FCC (Federal Communications Commission) [defines](https://docs.fcc.gov/public/attachments/DOC-397990A1.pdf) both forms:

- **SIM swapping**: a bad actor convinces the victim's wireless provider to transfer the victim's service and number to a device the bad actor holds.
- **Port-out fraud**: the bad actor poses as the victim and opens an account with a *different* provider. Then the bad actor has the number ported (moved) to that account.

Neither attack touches radio or signalling. Both are failures of **identity verification** at the carrier.

**Case: Jack Dorsey's Twitter account (2019).** On 30 August 2019, someone posted offensive tweets from the account of Jack Dorsey, Twitter's chief executive. The tweets went out for about 20 minutes. [Engadget](https://www.engadget.com/2019-08-30-jack-dorsey-twitter-hack-sms.html) noted that they came through Cloudhopper, the SMS service Twitter had bought in 2010.

Twitter's statement: "The phone number associated with the account was compromised due to a security oversight by the mobile provider. This allowed an unauthorized person to compose and send tweets via text message from the phone number."

The attacker needed no password. An old feature trusted the phone number itself as the login. On 4 September Twitter temporarily turned off tweeting by SMS. Twitter said it would bring the feature back "in markets that depend on SMS for reliable communication" ([NBC News](https://www.nbcnews.com/tech/security/twitter-halts-feature-enabled-hack-ceo-s-account-n1049766)).

**Animation: Dorsey 2019: the number was the credential (not to scale)**
1. Day 0 (30 August 2019): through what Twitter called a security oversight by the mobile provider, the attacker gains control of the phone number.
2. Texts from that number are treated as the account owner by Twitter's legacy SMS-to-tweet feature, so tweets go out with no password and no second factor.
3. Twitter secures the account the same day. Five days later it switches off tweeting by SMS, closing the channel that trusted a phone number alone.

**Carrier controls.** The FCC released its Report and Order FCC 23-95 on 16 November 2023. The order requires wireless providers to:

- use secure methods to authenticate a customer before a SIM change or port
- keep records of SIM change requests
- have processes for failed authentication attempts
- train employees on SIM swap and port-out fraud
- keep customer-facing staff away from customer data until the customer is authenticated
- notify customers immediately of SIM change and port-out requests
- offer free account **locks**

Compliance waited on paperwork review. The Wireline Competition Bureau published notices in the Federal Register on 17 and 18 November 2026. The notices require compliance from 17 December 2026 for the SIM change rules. For the port-out rules, the compliance date is 18 December 2026 ([notice](https://www.govinfo.gov/content/pkg/FR-2026-11-17/pdf/2026-23400.pdf)).

The [ITU report](https://www.itu.int/en/ITU-T/extcoop/figisymposium/Documents/ITU_SIT_WG_Technical%20report%20on%20the%20SS7%20vulnerabilities%20and%20their%20impact%20on%20DFS%20transactions_f.pdf) lists other playbooks:

- Notify the current SIM and wait for a response before a swap.
- Hold a new SIM for 2 to 4 hours before you hand it over.
- Ask challenge questions.

CISA (the US Cybersecurity and Infrastructure Security Agency) gives advice to highly targeted people. Set a carrier account PIN. Turn on MFA (multi-factor authentication) on the carrier account ([guidance](https://www.cisa.gov/sites/default/files/2024-12/guidance-mobile-communications-best-practices.pdf)).

**Relying-party controls.** [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) classes phone-delivered codes as a **restricted** authenticator. NIST says verifiers "SHOULD consider risk indicators (e.g., device swap, SIM change, number porting ...)" before they send such a code. NIST also requires a phishing-resistant option at AAL2 (authenticator assurance level 2).

Operators can expose those risk signals. The **CAMARA** open-source API project offers a [SIM Swap API](https://github.com/camaraproject/SimSwap). The API answers "when did the last SIM swap occur?" and "has one occurred in the last n hours?" (1 to 2400). Its definition counts three events as SIM swaps: a new SIM, a port to another provider and a new line on an old number.

The durable fix is to stop using the number as an authenticator. CISA's mobile guidance says: "Do not use SMS as a second factor". Enrol FIDO passkeys or security keys, and then disable SMS. CISA explains why: leaving SMS enrolled creates "a weak, exploitable fallback mechanism".

```
# Toy SIM-swap risk score for a bank about to send an SMS code or move money
WEIGHTS = {
    "sim_changed_72h": 40,      # e.g. from an operator SIM-swap check API
    "number_ported_30d": 30,
    "new_device": 15,
    "new_payee_or_reset": 20,   # adding a payee, password or phone change
    "login_country_changed": 10,
}

def score(signals):
    return sum(w for k, w in WEIGHTS.items() if signals.get(k))

def decide(s):
    if s >= 60:
        return "hold: no SMS, verify with a passkey or an out-of-band call to known details"
    if s >= 30:
        return "step up: require the passkey, never SMS"
    return "proceed"

cases = {
    "routine login":           {},
    "new phone, same SIM":     {"new_device": True},
    "SIM changed yesterday":   {"sim_changed_72h": True},
    "swap then payee + reset": {"sim_changed_72h": True, "new_device": True,
                                "new_payee_or_reset": True},
}
for name, sig in cases.items():
    s = score(sig)
    print(f"{name:24} score {s:3}  {decide(s)}")
```
*The weights and thresholds are illustrative, not from any standard. Tune them on your own fraud data. Run with python3.*

Output:

```
routine login            score   0  proceed
new phone, same SIM      score  15  proceed
SIM changed yesterday    score  40  step up: require the passkey, never SMS
swap then payee + reset  score  75  hold: no SMS, verify with a passkey or an out-of-band call to known details
```

The fourth row is the classic pattern that the ITU report suggests banks check for. A SIM swap request comes close in time to adding a payee or resetting credentials. Note that the step-up never uses SMS as a fallback. After a recent SIM change, the SMS channel may belong to the attacker.

**Animation: Risk score per case, with step-up at 30 and hold at 60**
1. Scores from the code. A new phone alone (15) is common and stays below the step-up line at 30.
2. A SIM change within 72 hours crosses 30: require the passkey. Combined with a new device and a payee or password change, the score passes 60: hold the action.

> **key:** A phone number is an account at someone else's company. Carriers must verify people before they move numbers. Everyone else should treat a recent SIM change as a warning sign and stop letting SMS alone prove identity.

**Quiz:** A bank's fraud check says the customer's number had a SIM swap 6 hours ago. The customer now asks to add a new payee. What should the bank do?
A. Send an SMS code to confirm, because SMS is a second factor
B. Hold or step up with a factor not tied to the number, such as a registered passkey, or call back on independently known details
C. Approve the request, because the password was correct
D. Ask the customer to reply STOP

*Answer:* B. Hold or step up with a factor not tied to the number, such as a registered passkey, or call back on independently known details. Right after a SIM swap, the attacker may control the SMS channel. So an SMS code proves nothing. NIST lists SIM change as a risk indicator to check before the phone channel is used. The ITU report recommends exactly this timing check.

**Quiz:** In the Dorsey case, which control would most directly have prevented the tweets?
A. Not accepting posts authenticated only by the sending phone number
B. A longer Twitter password
C. Encrypting tweets
D. Disabling 2G on the phone

*Answer:* A. Not accepting posts authenticated only by the sending phone number. The SMS-to-tweet feature trusted the number as the credential, so the attacker needed no password. Twitter's own response was to switch that feature off. Radio-layer settings are irrelevant, because the number moved at the carrier.

## Lesson 12: Lawful interception: a built-in wiretap, and the Athens affair

Most countries require operators to be able to intercept a specific subscriber's communications when the operator receives a legal order. The network includes this interception capability on purpose. For an attacker, the capability is a ready-made surveillance system. It also comes with a list of who the authorities are watching.

[3GPP TS 33.127](https://www.etsi.org/deliver/etsi_ts/133100_133199/133127/19.08.00_60/ts_133127v190800p.pdf) describes the architecture of lawful interception (LI). These are the parts:

- A **LEA** (law enforcement agency) presents a **warrant**.
- Inside the operator, the **ADMF** (LI administration function) contains the LICF and the LIPF.
- The **LICF** (control function) is "the master record of all sensitive information and LI configuration data". The LICF is also responsible for auditing other LI components.
- The **LIPF** (provisioning function) provisions **POIs** (points of interception) inside network functions over the **LI_X1** interface.
- A POI that detects the target's traffic sends two kinds of data to the **MDF** (mediation and delivery function). It sends **xIRI** (intercept-related information: who, when, where) over LI_X2. It sends **xCC** (content of communication) over LI_X3.
- The MDF hands IRI and CC to the agency's **LEMF** (law enforcement monitoring facility) over handover interfaces HI2 and HI3.
- HI1 carries the warrant administration.

**Animation: The lawful path, the audit, and a rogue path**
1. Lawful path: a warrant reaches the ADMF, which provisions a POI. Intercepted IRI and content flow through mediation to the agency.
2. The LICF holds the master list of warrants and audits POIs. An audit asks each network element what it is actually intercepting.
3. Athens 2004 to 2005: rogue software inside the switches drove the built-in interception functions directly, never through the management system, so no warrant record existed.
4. Comparing what the switches intercept with the warrants on record exposes the extra taps: the audit the IEEE Spectrum analysis recommends.

**Case: the Athens affair.** Vassilis Prevelakis and Diomidis Spinellis reconstructed the case for [IEEE Spectrum](https://spectrum.ieee.org/the-athens-affair) in 2007. They are university researchers in computer science and software engineering. The tapping began in the months before the August 2004 Athens Olympics. Attackers tapped about 100 phones on the Vodafone Greece network, including the prime minister's phone. Rogue software in Vodafone's Ericsson AXE switches used the switches' own lawful-interception functions.

Vodafone had not bought Ericsson's interception management system. So the taps never appeared in any operator interface. The Greek privacy authority described how the software hid. The software changed the switch's command parser so that commands followed by six spaces disabled the transaction log and its alarm. The software copied intercepted calls to "shadow" phones. The shadow phones also received location and call details by automated text.

The rogue software surfaced on 24 January 2005. The perpetrators updated their planted software, and the update broke the forwarding of some text messages. The undelivered messages triggered an automated failure report.

Ericsson was called in to diagnose the failure. Ericsson examined the switches' memory dumps and found the software. Ericsson alerted Vodafone on 4 March 2005, and Vodafone removed the software on 7 March. The authors say that this removal almost certainly alerted the perpetrators.

**What the authors say would have caught the taps.**

- An audit "could then find a discrepancy between the numbers monitored by the exchange and the warrants active" in the management system.
- Store logs where rogue software cannot change them, such as on a separate monitoring computer.
- The response must preserve evidence. Logs were kept for only five days because of storage space. The early removal also cost the chance to trace the shadow phones.

TS 33.120's list of GSM weaknesses (lesson 6) already said that LI was an afterthought in 2G. TS 33.127 now makes the LICF responsible for auditing POIs and MDFs. The code below is that audit in miniature.

```
# Audit: compare intercept tasks found on network elements with the warrant master list
from datetime import date
TODAY = date(2026, 11, 23)
warrants = {   # warrant id: (target number, expires, approved delivery point)
    "W-101": ("+44700900001", date(2026, 12, 31), "LEMF-A"),
    "W-102": ("+44700900002", date(2026, 11, 1), "LEMF-A"),
}
# what each switch / POI reports when audited directly, not through the LI GUI
tasks = [
    ("msc-1", "+44700900001", "LEMF-A", "W-101"),
    ("msc-1", "+44700900002", "LEMF-A", "W-102"),
    ("msc-2", "+44700900777", "+44700555123", None),   # no warrant, odd destination
]

for poi, target, dest, wid in tasks:
    w = warrants.get(wid)
    if w is None:
        print(f"CRITICAL {poi}: tap on {target} to {dest} has no warrant")
    elif w[0] != target:
        print(f"CRITICAL {poi}: {wid} covers {w[0]}, not {target}")
    elif w[1] < TODAY:
        print(f"HIGH {poi}: {wid} expired {w[1]}, tap still active")
    elif dest != w[2]:
        print(f"CRITICAL {poi}: {wid} delivers to {dest}, approved {w[2]}")
    else:
        print(f"ok {poi}: {wid}")
```
*Synthetic warrants and tasks. The important design choice is the data source. Ask the network elements directly, not the LI management GUI. Athens showed that attackers can bypass the GUI. Run with python3.*

Output:

```
ok msc-1: W-101
HIGH msc-1: W-102 expired 2026-11-01, tap still active
CRITICAL msc-2: tap on +44700900777 to +44700555123 has no warrant
```

The audit finds two different failures. The first is a lawful tap that outlived its warrant, which is a compliance and privacy breach. The second is a tap with no warrant that delivers to an ordinary phone number: the Athens pattern.

> **warn:** Lawful interception systems are high-value targets for two reasons. They can listen, and their warrant lists reveal investigations. Treat the LI system, its management plane and its logs as the most sensitive systems the operator runs.

**Quiz:** In the Athens case, why did Vodafone's operators not see the taps in their tools?
A. The taps were encrypted
B. The taps were run from a satellite
C. The rogue software used the switches' interception functions directly, and Vodafone had no interception management system installed to display them
D. The prime minister's phone was on another network

*Answer:* C. The rogue software used the switches' interception functions directly, and Vodafone had no interception management system installed to display them. IEEE Spectrum reports that Vodafone had not bought the interception management system. The rogue code drove the built-in functions of the AXE switches without that system. The rogue code also suppressed the transaction log.

**Quiz:** Which audit design would most reliably find an Athens-style tap?
A. Reviewing the list of warrants in the LI management system
B. Checking that every warrant has been provisioned
C. Asking engineers whether they set up any taps
D. Querying each switch for its active intercepts and comparing them with the warrant master list, using logs the switch software cannot alter

*Answer:* D. Querying each switch for its active intercepts and comparing them with the warrant master list, using logs the switch software cannot alter. The rogue taps existed only in the switches. So a review that starts from the management system sees nothing. The authors recommend comparing what the exchange itself monitors with the active warrants. They also recommend logging that rogue software cannot modify.

## Lesson 13: Salt Typhoon: espionage inside carrier networks (2024 to 2025)

**Salt Typhoon** is Microsoft's name for a China-based espionage group. In Microsoft's [naming scheme](https://learn.microsoft.com/en-us/unified-secops/microsoft-threat-actor-naming), "Typhoon indicates origin or attribution to China". Other firms use other names for overlapping activity.

On 13 November 2024 the FBI and CISA issued a [joint statement](https://www.cisa.gov/news-events/news/joint-statement-fbi-and-cisa-peoples-republic-china-prc-targeting-commercial-telecommunications). The statement said PRC-affiliated actors had compromised networks at multiple telecommunications companies "to enable the theft of customer call records data, the compromise of private communications of a limited number of individuals who are primarily involved in government or political activity, and the copying of certain information that was subject to U.S. law enforcement requests pursuant to court orders". (PRC means the People's Republic of China.) The last item ties straight to the previous lesson. Data from the lawful-interception process was itself a target.

In December 2024 CISA gave advice to highly targeted people ([guidance](https://www.cisa.gov/sites/default/files/2024-12/guidance-mobile-communications-best-practices.pdf)):

- "assume that all communications between mobile devices ... and internet services are at risk of interception"
- use end-to-end encrypted messaging
- use FIDO authentication
- do not use SMS as a second factor

**How they operated.** The joint advisory [AA25-239A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a) compiles what investigations found about activity since at least 2021. CISA, NSA, FBI and many international partners released the advisory in August 2025 and revised it the next month.
- *Targets*: large backbone routers of major providers, provider edge (PE) and customer edge (CE) routers, and trusted provider-to-provider or provider-to-customer links. The actors used those links to pivot into other networks.
- *Initial access*: known, patched vulnerabilities. They include Ivanti Connect Secure (CVE-2024-21887, chained with CVE-2023-46805), Palo Alto PAN-OS GlobalProtect (CVE-2024-3400) and Cisco IOS XE web UI (CVE-2023-20198 with CVE-2023-20273). CISA's December 2024 guide said that no novel activity had been observed. The compromises matched existing weaknesses.
- *Persistence*: the actors added their addresses to access control lists (ACLs), often named "access-list 20". They opened SSH and web servers on high non-standard ports, and they added SSH keys.

- *Collection*: packet captures on routers, especially of **TACACS+** (Terminal Access Controller Access-Control System Plus, the router admin login protocol, TCP port 49). The actors also redirected a router's TACACS+ server to their own address. They recovered a shared secret stored with reversible "Type 7" encoding.
- *Hiding and exfiltration*: the actors ran tools in the routers' on-box Linux container (Cisco Guest Shell), which device logs barely watch. They moved data out through GRE (generic routing encapsulation) or IPsec (IP security, a protocol suite that authenticates and encrypts IP packets) tunnels.

**Animation: The intrusion path in AA25-239A, and where defenders cut it**
1. Entry through an internet-facing device with a known, patched CVE. Patching the listed CVEs closes this step.
2. On the router: ACL entries for actor addresses, new management ports, packet capture of TACACS+ logins, or the TACACS+ server pointed at the actor.
3. Tools run inside the router's Linux container, which normal syslog barely sees; data leaves through tunnels built to look like expected traffic.
4. Trusted interconnections to customers and other providers become the next entry point, which is why one carrier's compromise is everyone's problem.
5. Defender cuts: patch edge devices; management only from an out-of-band network; config from a central source of truth with drift alerts; AAA accounting; alerts on captures, containers and tunnels.

**The advisory's defences** (selected):

- Put all management services in a dedicated out-of-band network or management VRF (virtual routing and forwarding instance). Block its outbound traffic (egress) except to approved collectors.
- Use default-deny management ACLs.
- Use SNMPv3 (Simple Network Management Protocol version 3) with authentication and privacy only, and no default community strings. Alert on SNMP SET (write) changes to AAA (authentication, authorisation and accounting), tunnels, mirroring or ACLs.
- Turn on AAA command accounting, so that container use is recorded.
- Hunt for `guestshell enable` and on-box capture commands.
- Flag TACACS+ traffic to unapproved addresses.

CISA's [December 2024 guide](https://www.cisa.gov/resources-tools/resources/enhanced-visibility-and-hardening-guidance-communications-infrastructure) adds: "Store configurations centrally and push to devices. Do not allow devices to be the trusted source of truth for their configuration." A central copy makes drift detection possible: you can spot any device whose configuration has moved away from the approved one.

```
# Diff a router's running config against the golden copy and rank changes using
# the signals in CISA advisory AA25-239A. Synthetic config; documentation IP ranges.
import re
golden = """hostname pe-7
tacacs server MGMT address ipv4 10.0.0.5
snmp-server group OPS v3 priv
access-list 20 permit 10.0.0.0 0.0.0.255""".splitlines()
running = """hostname pe-7
tacacs server MGMT address ipv4 203.0.113.9
snmp-server group OPS v3 priv
snmp-server community public RW
access-list 20 permit 10.0.0.0 0.0.0.255
access-list 20 permit 198.51.100.44
ip http server
interface Tunnel7
 tunnel destination 198.51.100.44
iox""".splitlines()

RULES = [  # (pattern, why it matters)
    (r"^tacacs server .* address ipv4 (?!10\.)", "AAA server moved off the management net"),
    (r"^snmp-server community (public|private)", "default SNMP community string"),
    (r"^access-list \d+ permit (?!10\.)", "ACL now permits an outside address"),
    (r"^ip http server", "web UI enabled (CVE-2023-20198 entry point)"),
    (r"^interface Tunnel", "new tunnel interface (GRE used for exfiltration)"),
    (r"^iox", "app hosting on: Guest Shell containers possible"),
]
for line in running:
    if line in golden:
        continue
    hits = [why for pat, why in RULES if re.search(pat, line.strip())]
    tag = "ALERT " if hits else "review"
    print(f"{tag} {line.strip():45} {'; '.join(hits)}".rstrip())
```
*The configuration lines use simplified IOS-style syntax on synthetic data with documentation IP ranges. Adapt the patterns to your platforms. Run with python3.*

Output:

```
ALERT  tacacs server MGMT address ipv4 203.0.113.9   AAA server moved off the management net
ALERT  snmp-server community public RW               default SNMP community string
ALERT  access-list 20 permit 198.51.100.44           ACL now permits an outside address
ALERT  ip http server                                web UI enabled (CVE-2023-20198 entry point)
ALERT  interface Tunnel7                             new tunnel interface (GRE used for exfiltration)
review tunnel destination 198.51.100.44
ALERT  iox                                           app hosting on: Guest Shell containers possible
```

A diff against a central golden copy (the approved configuration) turns the advisory's indicators into alerts. Note that the tunnel destination equals the address newly added to the ACL. When you correlate two weak signals, you get a strong one.

> **key:** Salt Typhoon worked through routers and management planes, not through exotic telecom protocols. Patch edge devices and keep management out of band. Make a central copy the source of truth for configuration. Treat lawful-interception data as a prime target.

**Quiz:** Why does AA25-239A warn against relying on device syslog alone on routers that support Guest Shell?
A. Syslog is always disabled on routers
B. Guest Shell encrypts syslog
C. Syslog cannot record IP addresses
D. Activity inside the on-box container is not closely monitored, so you need AAA command accounting, container logs and off-box flow data too

*Answer:* D. Activity inside the on-box container is not closely monitored, so you need AAA command accounting, container logs and off-box flow data too. The advisory says that activities and data in the container do not get close monitoring. It recommends combining syslog, AAA command accounting, container logs and off-box telemetry.

**Quiz:** A router's running config shows that the TACACS+ server changed to an address outside your management network. What is the most important concern?
A. The router will boot slower
B. Administrator logins may now go to an attacker, who can capture credentials
C. SNMP will stop working
D. The router's clock will drift

*Answer:* B. Administrator logins may now go to an attacker, who can capture credentials. AA25-239A reports that actors redirected TACACS+ to their own infrastructure to capture authentication attempts. Treat the change as a credential compromise. Revert from the golden config, rotate the TACACS+ secret and admin credentials, and hunt for other changes.

## Lesson 14: Satellite links: segments, footprints and cleartext GEO traffic

A satellite network has three parts, usually called segments:

- **Space segment**: the satellites. A communications satellite carries **transponders**. A transponder is an on-board unit that receives a signal from the ground and sends it back down on another frequency.
- **Ground segment**: hubs and gateways that connect satellite links to the internet or a private network. The ground segment also includes the network operations centres and management systems that run the service.
- **User segment**: dishes and modems (terminals) at homes, ships, aircraft, mines and phone masts.

**GEO** (geostationary) satellites orbit so that they appear fixed in the sky. The "Don't Look Up" paper (Zhang et al., ACM CCS 2025) explains the result. Each transponder's **footprint** can cover up to a third of Earth's surface. The hub broadcasts the forward link to terminals across that whole area.

Anyone in the footprint with a dish can receive the forward link. Satellite TV has encrypted its content for decades for that reason. The question is whether IP traffic is encrypted too.

**The 2025 study.** Wenyi Morty Zhang, Annie Dai, Keegan Ryan, Dave Levin, Nadia Heninger and Aaron Schulman are from UC San Diego and the University of Maryland. They published "Don't Look Up: There Are Sensitive Internal Links in the Clear on GEO Satellites" at ACM CCS 2025.

Their abstract says they performed "the first broad scan of IP traffic on 39 GEO satellites across 25 distinct longitudes with 411 transponders using consumer-grade equipment". They found "50% of GEO links contained cleartext IP traffic". They observed unencrypted cellular backhaul (the link from remote masts to the core), including call and text contents. They also saw industrial control traffic for utilities, military asset tracking, retail inventory and in-flight Wi-Fi. They note that a receiving station costs about USD 600.

The most striking finding for this course is **T-Mobile cellular backhaul**. The backhaul carried plaintext SMS and voice, user internet traffic and signalling. Its IMS (IP Multimedia Subsystem, the 4G voice and SMS service) traffic used IPsec with a null cipher. In a 9-hour recording the researchers saw the phone numbers of 2,711 users. The radio link from phone to mast was encrypted, but the backhaul behind it was not. This gap echoes TS 33.120's old complaint that GSM encryption stopped at the base station.

**Animation: How often encryption was on, by layer (Don't Look Up, 2025)**
1. Satellite TV transponders that use MPEG framing (the Moving Picture Experts Group video transport format) mostly scramble content: two thirds did.
2. Non-TV links using MPEG framing scrambled only 10% of the time; links using GSE (Generic Stream Encapsulation) had encryption on only 20% of the time.
3. At the network layer, only 6% of the transponders where IP was recovered consistently carried IPsec. Overall, half of GEO links had cleartext IP traffic.

**Why the traffic stays unencrypted**, from the paper's discussion:

- Encryption that was disabled by misconfiguration or a software update "failed open", with no sign to operators.
- Terminals may need extra licence fees to use their crypto subsystem.
- Panasonic Avionics told the authors that encryption could cost 20 to 30% of capacity.
- IPsec adds 20 to 30 bytes per packet, which is a lot for small voice packets.
- Some users choose unencrypted links for reliability.
- Providers said that encryption made troubleshooting impossible.
- Products still show artefacts of old US export controls, such as optional 56-bit keys.

The paper quotes a 2022 NSA advisory on GEO links: "Most of these links are unencrypted, relying on frequency separation or predictable frequency hopping rather than encryption".

**Disclosure and fix.** The team disclosed the problem to T-Mobile on 19 December 2024, and "T-Mobile quickly enabled encryption". Disclosures to the US military, Walmart Mexico, AT&T, Intelsat, Panasonic Avionics and others followed.

**Defender view.**

- *Prevent*: treat every satellite hop as an untrusted network. Encrypt at the network layer (IPsec or another VPN, a virtual private network) or the application layer (TLS). Add this encryption on top of any link-layer option, so that one layer that fails open does not expose traffic.
- *Detect*: verify, do not assume. The authors found that "no auditing tools exist that allow vendors to audit the security of their own satellite backhaul". They also found organisations that had intended to enable encryption but had not. Capture your own link's traffic at your own terminal and check it.
- *Respond*: if you find cleartext, rotate any credentials or keys that crossed the link. Anyone in the footprint may have recorded them.

```
# Audit your OWN satellite link captures: is each flow's payload encrypted?
# Shannon entropy in bits per byte: text sits near 4-5, ciphertext near 8.
import math, hashlib
from collections import Counter

def entropy(data: bytes) -> float:
    n = len(data)
    return -sum(c / n * math.log2(c / n) for c in Counter(data).values())

def pseudo_cipher(n):        # deterministic stand-in for encrypted bytes
    out, i = b"", 0
    while len(out) < n:
        out += hashlib.sha256(i.to_bytes(4, "big")).digest(); i += 1
    return out[:n]

sip = (b"MESSAGE sip:+15550100@ims.example SIP/2.0\r\nVia: SIP/2.0/UDP "
       b"10.1.2.3:5060\r\nContent-Type: application/vnd.3gpp.sms\r\n") * 20
scada = b"\x01\x03\x00\x10\x00\x02\xc5\xce" * 200    # repetitive polling frames
flows = {"cell backhaul (SIP)": sip, "utility polling": scada,
         "ipsec tunnel": pseudo_cipher(2048)}
for name, payload in flows.items():
    h = entropy(payload)
    print(f"{name:20} {h:4.2f} bits/byte  {'looks encrypted' if h > 7.5 else 'CLEARTEXT?'}")
```
*The code audits payloads captured from your own link. Entropy is a hint, not proof, because compressed data also looks random. Confirm with protocol headers, such as an IPsec ESP header or a TLS handshake. Run with python3.*

Output:

```
cell backhaul (SIP)  5.09 bits/byte  CLEARTEXT?
utility polling      2.75 bits/byte  CLEARTEXT?
ipsec tunnel         7.91 bits/byte  looks encrypted
```

Shannon entropy measures how unpredictable each byte is, on a scale of 0 to 8 bits per byte. Text and repetitive control protocols sit well below 8. Good ciphertext is indistinguishable from random data and sits a little under 8.

> **warn:** Link-layer encryption that silently turns off is worse than none you knew about. Put the protection you rely on at a layer you control and can monitor. For example, use IPsec or TLS between your own endpoints.

**Quiz:** Why can one receiving station observe traffic meant for terminals hundreds of kilometres away?
A. A GEO transponder's forward link is broadcast across a footprint that can cover a third of Earth, so any dish inside it can receive the signal
B. Satellites forward every packet to every country on purpose
C. The researchers hacked the satellites
D. Terminals send copies of their traffic to anyone who asks

*Answer:* A. A GEO transponder's forward link is broadcast across a footprint that can cover a third of Earth, so any dish inside it can receive the signal. The study was passive: it received broadcasts. GEO footprints are huge by design. So confidentiality has to come from encryption, not from location.

**Quiz:** A remote mast encrypts its phone-to-mast radio link, but not its satellite backhaul. What can a listener in the footprint see?
A. Nothing: radio encryption protects the whole path
B. Only encrypted data
C. Whatever crosses the backhaul in clear: in the T-Mobile case, SMS and call contents, phone numbers and signalling
D. Only the satellite's position

*Answer:* C. Whatever crosses the backhaul in clear: in the T-Mobile case, SMS and call contents, phone numbers and signalling. Radio encryption ends at the mast. The backhaul behind the mast needs its own protection. The paper found IMS traffic that used IPsec with a null cipher, which provides no confidentiality.

## Lesson 15: Case: the Viasat KA-SAT attack (24 February 2022)

Tens of thousands of satellite broadband modems across Europe went offline on the morning that Russia's full-scale invasion of Ukraine began. They dropped off over the next two hours and did not come back. Nobody touched the satellite. The attackers came in through the management network, which is part of the **ground segment**. They used the management network to send ordinary management commands that disabled the modems.

The service was a consumer broadband partition of the **KA-SAT** network, sold under the Tooway brand. Viasat had bought the business from Eutelsat in 2021. A Eutelsat subsidiary, Skylogic, still ran the ground operations for Viasat under a transition agreement ([Viasat's incident overview](https://news.viasat.com/blog/corporate/ka-sat-network-cyber-attack-overview)).

**Animation: 24 February 2022, minutes after 03:00 UTC (from Viasat's report)**
1. About 03:02 UTC: high volumes of malicious traffic come from SurfBeam2 modems (Viasat consumer modems) in Ukraine, a denial of service that makes it hard for other modems to stay online.
2. Staff force malicious modems offline, but others appear and continue for several hours. Meanwhile the number of modems online in the partition declines gradually.
3. From about 04:15 UTC, large numbers of modems across much of Europe leave the network over about 45 minutes, and are not seen trying to rejoin.
4. The UK government later said the attack began about an hour before the invasion. The primary target is believed to have been the Ukrainian military; others were hit too.

**What broke.** A VPN (virtual private network) appliance lets remote staff connect to an internal network. Viasat describes the attack in its own words: "a ground-based network intrusion by an attacker exploiting a misconfiguration in a VPN appliance to gain remote access to the trusted management segment of the KA-SAT network. The attacker moved laterally through this trusted management network to a specific network segment used to manage and operate the network, and then used this network access to execute legitimate, targeted management commands on a large number of residential modems simultaneously."

The commands "overwrote key data in flash memory on the modems, rendering the modems unable to access the network, but not permanently unusable".

Viasat found no damage to electrical components, no tampering with modem firmware images and no supply-chain interference. A factory reset could restore the modems. Viasat said there was no evidence that the satellite or its ground infrastructure "were directly involved, impaired or compromised". It also said there was no evidence that anyone accessed end-user data. Over-the-air updates fixed some modems, and Viasat shipped nearly 30,000 replacements to speed recovery.

**Impact and attribution.** Viasat counted several thousand affected customers in Ukraine and tens of thousands across Europe. On 10 May 2022 the UK, the EU, the US and allies [attributed](https://www.gov.uk/government/news/russia-behind-cyber-attack-with-europe-wide-impact-an-hour-before-ukraine-invasion) the attack to Russia. The UK's NCSC (National Cyber Security Centre) assessed this attribution as "almost certain".

The UK statement noted that the attack also affected wind farms in central Europe. It quoted Viasat: "tens of thousands of terminals have been damaged, made inoperable and cannot be repaired". That was an earlier statement; the overview later found that a factory reset could restore the modems.

**What stopped the spread.** The attack stayed in one consumer partition. The attack did not affect Viasat's mobility and government users on the same satellite, or its other networks. Partitioning limited the blast radius.

**Defender lessons** (our reading; Viasat did not publish its mitigations):

- *The entry was an edge device*: a misconfigured VPN appliance. Inventory and harden remote-access appliances. Salt Typhoon also entered through such appliances (lesson 13).
- *The management plane was "trusted"*: once inside, the attacker could reach the segment that commands every modem. Require strong authentication and separate zones *inside* management networks, not only at their edge.

- *Legitimate commands were the delivery path*: the attacker used the management system's own command channel. SentinelLabs, the research team of the security firm SentinelOne, later described a modem wiper (malware that destroys data) that it named AcidRain. Viasat told journalists that the analysis matched its findings: a destructive program run on the modems through a legitimate management command. So fleet-wide operations need their own guardrails: who may issue them, from where, to how many devices at once, and with whose approval.
- *Recovery is a capacity plan*: decide spares, factory-reset procedures and over-the-air repair paths before the incident.

```
# Guard in front of a terminal-management system: limit the blast radius of commands
DESTRUCTIVE = {"flash_write", "factory_reset", "firmware_push"}
OPS_HOSTS = {"10.20.0.11", "10.20.0.12"}     # jump hosts in the ops segment
MAX_UNATTENDED = 50                          # devices per destructive job without review

def gate(job):
    reasons = []
    if job["src"] not in OPS_HOSTS:
        reasons.append(f"issued from {job['src']}, not an ops jump host")
    if job["cmd"] in DESTRUCTIVE and job["targets"] > MAX_UNATTENDED:
        if len(set(job["approvers"])) < 2:
            reasons.append(f"{job['targets']:,} devices needs two approvers")
        if not job.get("change_ticket"):
            reasons.append("no change ticket")
    return ("BLOCK: " + "; ".join(reasons)) if reasons else "run in waves of 50, watch health"

jobs = [
    {"cmd": "config_push", "targets": 1200, "src": "10.20.0.11", "approvers": ["ana"]},
    {"cmd": "firmware_push", "targets": 8000, "src": "10.20.0.12",
     "approvers": ["ana", "raj"], "change_ticket": "CHG-4411"},
    {"cmd": "flash_write", "targets": 40000, "src": "172.16.9.4", "approvers": ["svc-vpn"]},
]
for j in jobs:
    print(f"{j['cmd']:13} x{j['targets']:>6,}: {gate(j)}")
```
*An illustrative guardrail for any device-fleet manager (modems, routers, phones, meters). It is not Viasat's design. The thresholds are examples. Run with python3.*

Output:

```
config_push   x 1,200: run in waves of 50, watch health
firmware_push x 8,000: run in waves of 50, watch health
flash_write   x40,000: BLOCK: issued from 172.16.9.4, not an ops jump host; 40,000 devices needs two approvers; no change ticket
```

Even approved jobs run in waves. If the first 50 devices go offline, the job stops before 40,000 do. A rule like this does not stop an attacker who also controls the approvers' accounts. So the rule sits on top of strong authentication, not in place of strong authentication.

> **key:** Attackers hit KA-SAT through its ground segment: a VPN appliance, a trusted management network and legitimate commands sent at scale. Protect the management plane like the product itself. Limit how much any single command can break.

**Quiz:** Which statement best matches Viasat's account of how the modems were disabled?
A. Legitimate management commands, sent from inside the management network after a VPN misconfiguration was exploited, overwrote data in the modems' flash memory
B. Malicious firmware was pushed through the normal update server
C. The satellite was hacked from space
D. Users downloaded malware onto their PCs

*Answer:* A. Legitimate management commands, sent from inside the management network after a VPN misconfiguration was exploited, overwrote data in the modems' flash memory. Viasat found no evidence that its firmware distribution or update processes were used. It also found no evidence that anyone compromised the satellite or ground infrastructure itself. The destructive step travelled over normal management functionality, which the attacker reached through a misconfigured VPN appliance. The step ran a wiper on the modems instead of replacing their firmware.

**Quiz:** Which design property limited the damage to one part of the KA-SAT service?
A. The satellite's solar panels
B. Partitioning: the attack was confined to a single consumer-oriented partition, so mobility and government users were unaffected
C. All modems used different passwords
D. The modems were made by many vendors

*Answer:* B. Partitioning: the attack was confined to a single consumer-oriented partition, so mobility and government users were unaffected. Viasat says the incident stayed in a single consumer partition. It did not affect directly managed mobility or government users, or other networks. Segmentation bounded the blast radius.

## Lesson 16: GNSS: how a receiver finds position and time, and what jamming does

**GNSS** (Global Navigation Satellite System) is the general name for satellite navigation. Examples are the US GPS (Global Positioning System), Europe's Galileo and others. Each satellite broadcasts its precise time and its orbit. A receiver notes when each signal arrives. The delay times the speed of light gives a distance. With exact clocks, three distances would fix a point in space.

But a receiver's clock is cheap, and it is wrong by an unknown offset b. So each measured distance is off by c times b. We call that distance-plus-clock-error a **pseudorange**. Four unknowns (x, y, z and b) need at least four satellites.

The output is position, navigation and **timing** (PNT). When the receiver solves for b, it gets very accurate time. A lot of infrastructure uses GNSS only for that time.

$$
\rho_i = \lVert \mathbf{s}_i - \mathbf{r} \rVert + c\,b, \qquad i = 1, \dots, n \ge 4
$$
*Pseudorange to satellite i. It is the true distance from receiver position r to satellite position s_i. Add the speed of light c times the receiver clock bias b.*

```
# Solve position (x, y, z) and clock bias b from 4+ pseudoranges (synthetic, km)
C = 299792.458   # km/s
SATS = [(15600, 7540, 20140), (18760, 2750, 18610),
        (17610, 14630, 13480), (19170, 610, 18390), (-1000, 16000, 21000)]
TRUE = (-41.8, -16.8, 6370.0)   # receiver on the surface

def dist(a, b): return sum((p - q) ** 2 for p, q in zip(a, b)) ** 0.5

def solve(A, v):   # Gaussian elimination
    n = len(v); M = [r[:] + [x] for r, x in zip(A, v)]
    for i in range(n):
        p = max(range(i, n), key=lambda r: abs(M[r][i])); M[i], M[p] = M[p], M[i]
        for r in range(n):
            if r != i:
                f = M[r][i] / M[i][i]; M[r] = [a - f * b for a, b in zip(M[r], M[i])]
    return [M[i][n] / M[i][i] for i in range(n)]

def fix(pr):   # Gauss-Newton least squares
    x = [0.0, 0.0, 6370.0, 0.0]   # x[3] = c * bias, in km
    for _ in range(8):
        J, r = [], []
        for s, p in zip(SATS, pr):
            d = dist(x[:3], s)
            J.append([(x[k] - s[k]) / d for k in range(3)] + [1.0])
            r.append(p - (d + x[3]))
        JtJ = [[sum(a[i] * a[j] for a in J) for j in range(4)] for i in range(4)]
        Jtr = [sum(a[i] * e for a, e in zip(J, r)) for i in range(4)]
        x = [a + b for a, b in zip(x, solve(JtJ, Jtr))]
    return x

bias_ms = 0.5
honest = [dist(TRUE, s) + C * bias_ms / 1000 for s in SATS]
for name, pr in [("honest", honest), ("all delayed 3 ms", [p + C * 0.003 for p in honest])]:
    x = fix(pr)
    print(f"{name:17} error {dist(x[:3], TRUE)*1000:8.3f} m   clock {x[3] / C * 1000:6.3f} ms")
```
*The satellite positions are synthetic. They are about 26,500 km from Earth's centre, like GPS orbits, and the receiver is on the surface. The solver uses Gauss-Newton least squares and needs no libraries. Run with python3.*

Output:

```
honest            error    0.000 m   clock  0.500 ms
all delayed 3 ms  error    0.000 m   clock  3.500 ms
```

The second line is the key insight for timing users. Delay every signal by the same 3 ms, and the solver puts all of the delay into the clock term. The position is still perfect, but the time is 3 ms wrong. Some receivers are used only for time, for example on a phone mast or in a substation. Such a receiver has no position change to notice.

**Why telecom cares.** A 2026 preprint on spoofing (faking satellite signals) in mobile networks makes this point ([abstract](https://arxiv.org/abs/2607.11398)). TDD (time division duplex) mobile networks need synchronisation within plus or minus 1.5 microseconds (3GPP TS 38.104). GNSS-disciplined clocks are the predominant timing source. So spoofed time can corrupt timing "across all downstream base stations".

The US Cybersecurity and Infrastructure Security Agency (CISA) lists communications network operations among the critical infrastructure uses of GPS ([CISA Insights](https://www.cisa.gov/sites/default/files/2023-02/CISA-Insights_GPS-Interference_508.pdf)).

**Animation: Four ranges, one clock, and two kinds of interference**
1. Each satellite's signal gives one pseudorange. Four of them fix the receiver's three coordinates and its clock error.
2. Jamming: a transmitter floods the band with noise. The very weak satellite signals are drowned out, and the receiver loses its fix: loud and obvious.
3. Spoofing: counterfeit signals, stronger than the real ones, make the receiver compute a wrong but self-consistent position or time, with nothing obviously failing.

**Jamming versus spoofing.** The EU Aviation Safety Agency (EASA) defines both terms in Safety Information Bulletin [2022-02R4](https://ad.easa.europa.eu/blob/EASA_SIB_2022_02R4.pdf/SIB_2022-02R4_1) (3 July 2026). Jamming is intentional radio interference that "prevents receivers from locking onto satellites signals". Spoofing broadcasts counterfeit signals "causing them to compute incorrect position, navigation, and timing (PNT) data".

EASA reports that jamming and spoofing have increased since February 2022. They have increased especially around conflict zones, such as the eastern Mediterranean, Black Sea, Middle East, Baltic Sea and Arctic. Jamming is usually immediately noticeable. Spoofing "may be more difficult and not immediate" to detect, "thus posing more safety risk".

Observed effects include:

- spurious terrain "PULL UP" alerts that led to steep climbs
- corrupted ADS-B (Automatic Dependent Surveillance-Broadcast, the position reports that aircraft broadcast)
- wrong position, even after the aircraft leaves the affected area
- wrong time in clocks and flight management systems

EASA recommends two things. Keep non-GNSS navigation aids operational: instrument landing systems, distance measuring equipment and very high frequency (VHF) omnidirectional range beacons. Also, crews should cross-check position by non-GNSS means.

**Case: Denver, January 2022.** CISA describes a 33-hour GPS interference event near Denver International Airport. Pilots noticed first. The FAA (Federal Aviation Administration) issued a notice to aircraft. The event also affected rail and road systems, and communications towers that use GPS timing.

The cause was an emitter that transmitted unintentionally in the GPS L1 band. Affected receivers on the ground were within about 50 nautical miles. Affected aircraft at altitude were up to about 230 nautical miles away. The Enforcement Bureau of the FCC (Federal Communications Commission) found the emitter and shut it down. Systems with "resilient alternate timing" saw minor or no degradation.

CISA's detection tip is simple. The constellation is very reliable, so "multiple receivers should not lose reception at the same time". If several receivers of different makes lose GPS together, suspect interference and report it.

> **key:** A GNSS receiver solves for position and its own clock from at least four pseudoranges. Jamming removes the signals, and it is loud. Spoofing replaces the signals, and it can be quiet. A uniform delay shifts the time without moving the position.

**Quiz:** A spoofer delays every satellite signal to a static timing receiver by the same amount. What does the receiver report?
A. A position far from its real location
B. No fix at all
C. A warning that it is being spoofed
D. The correct position but a wrong time

*Answer:* D. The correct position but a wrong time. In the pseudorange equation, the clock term c times b absorbs a common delay entirely. The code shows the result: zero position error, and the clock is off by the delay. A timing-only receiver has no position jump to notice.

**Quiz:** According to EASA, why is spoofing considered a bigger safety risk to aircraft than jamming?
A. Spoofing equipment is always more powerful
B. Spoofing affects only military aircraft
C. Jamming effects are usually immediate and noticeable, but spoofing may be harder to detect and not immediate
D. Jamming is legal

*Answer:* C. Jamming effects are usually immediate and noticeable, but spoofing may be harder to detect and not immediate. EASA SIB 2022-02R4 says that jamming typically produces immediate, recognisable failures. Detection of spoofing may be more difficult and not immediate, so spoofing poses more safety risk.

## Lesson 17: Detecting GNSS spoofing, and authenticated navigation signals

A spoofed receiver is not broken. It calmly computes the answer that the spoofer designed. So detection asks one question: is that answer **consistent** with everything else you know? Compare it with physics, your own clock, other receivers and other sources.

The US Department of Homeland Security (DHS) sets the mindset in its [Resilient PNT Conformance Framework](https://www.dhs.gov/sites/default/files/publications/2020_12_resilient_pnt_conformance_framework.pdf) (2020). Manipulation "can also result in biased or ramping errors within the expected performance bounds that are erroneous and misleading". So a careful attacker stays inside your thresholds. Detection "is generally probabilistic": it trades false positives against missed attacks. The framework defines resilience levels:

- Level 1 must verify stored data against standards and support full recovery.
- Level 2 must also identify compromised PNT sources and keep them out of the solution.
- Higher levels bound how far the output may degrade.

**Checks that a receiver or its operator can run:**

- *Plausibility*: could the platform really have moved this way? EASA asks crews to cross-check GNSS position against non-GNSS means.
- *Clock self-consistency*: a receiver reports its clock bias and its clock drift (the rate of change of the bias). Normally the bias changes by the drift times the elapsed time. A 2026 paper in the journal *Sensors* ([Chen et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12845604/)) uses this idea. Its detection statistic is "the cumulative difference between the estimated clock bias and the bias obtained by integrating clock drift". In their tests, the fastest alarm delay was 2 seconds or less.
- *Independent references*: a local oscillator in holdover (keeping time on its own after it loses GNSS), a network time source, or other receivers. The telecom preprint from the last lesson correlates anomalies across base stations that share the same GNSS-disciplined master clock.
- *Many receivers at once*: CISA's rule that several receivers should not fail together.

```
# Consistency checks on a GNSS receiver's own output (synthetic, 1 record per second)
MAX_MPS = 70          # a truck: faster than this is implausible
MAX_GAP_NS = 100      # allowed gap between clock bias and integrated drift

# t (s), east (m), north (m), clock bias (ns), clock drift (ns/s) as the receiver reports
log = [(0, 0, 0, 100, 1), (1, 20, 0, 101, 1), (2, 40, 0, 102, 1), (3, 60, 0, 103, 1),
       (4, 80, 1, 133, 1), (5, 100, 2, 163, 1), (6, 120, 4, 193, 1), (7, 140, 7, 223, 1),
       (8, 160, 11, 253, 1), (9, 180, 16, 283, 1)]

predicted = log[0][3]           # bias predicted by integrating the drift
prev = log[0]
for t, e, n, bias, drift in log[1:]:
    dt = t - prev[0]
    predicted += drift * dt
    speed = ((e - prev[1])**2 + (n - prev[2])**2) ** 0.5 / dt
    gap = bias - predicted
    alarms = []
    if speed > MAX_MPS:
        alarms.append(f"speed {speed:.0f} m/s")
    if abs(gap) > MAX_GAP_NS:
        alarms.append(f"bias {gap:+.0f} ns away from its own drift")
    print(f"t={t} speed {speed:4.1f} m/s gap {gap:+4.0f} ns",
          "SUSPECT: " + ", ".join(alarms) if alarms else "ok")
    prev = (t, e, n, bias)
```
*A synthetic log from a vehicle receiver. A spoofer starts to pull time just after t = 3, about 29 ns per second beyond the reported drift. The spoofer keeps the position smooth. The thresholds are illustrative. Run with python3.*

Output:

```
t=1 speed 20.0 m/s gap   +0 ns ok
t=2 speed 20.0 m/s gap   +0 ns ok
t=3 speed 20.0 m/s gap   +0 ns ok
t=4 speed 20.0 m/s gap  +29 ns ok
t=5 speed 20.0 m/s gap  +58 ns ok
t=6 speed 20.1 m/s gap  +87 ns ok
t=7 speed 20.2 m/s gap +116 ns SUSPECT: bias +116 ns away from its own drift
t=8 speed 20.4 m/s gap +145 ns SUSPECT: bias +145 ns away from its own drift
t=9 speed 20.6 m/s gap +174 ns SUSPECT: bias +174 ns away from its own drift
```

The speed check never fires. The position drifts by a few metres, well inside the 70 m/s limit. The drift is exactly DHS's "ramping errors within the expected performance bounds". The clock check accumulates the small inconsistency of each second until the gap crosses 100 ns at t = 7.

**Animation: Gap between clock bias and integrated drift during a time pull**
1. The code's case: the spoofer starts at t = 3 and pulls 29 ns per second. The gap crosses 100 ns between t = 6 and t = 7, so the alarm fires at t = 7.
2. A patient spoofer pulling only 10 ns per second takes 10 seconds to cross the same threshold: slower attacks are detected later.
3. Lowering the threshold to 50 ns catches the slow pull sooner, at the cost of more false alarms from ordinary clock noise: the trade-off DHS describes.

**Authenticated navigation data: Galileo OSNMA.** Detection only helps if signals can be faked. Europe's Galileo now signs part of what it broadcasts.

**OSNMA** (Open Service Navigation Message Authentication) adds a "digital signature" to Galileo's open-service navigation data ([EUSPA](https://www.euspa.europa.eu/galileo-osnma)). It signs the ephemeris (the satellite's broadcast orbit parameters) and timing parameters of the I/NAV navigation message. That message is on E1-B, a component of the Galileo E1 signal. OSNMA uses previously reserved bits, so it costs no extra bandwidth.

Receivers implement the protocol and download certified public keys from the European GNSS Service Centre. The EU Agency for the Space Programme (EUSPA) declared OSNMA operational on 24 July 2025. A public test phase ran before that, from November 2021. OSNMA is mandatory for the new generation of EU smart tachographs ([announcement](https://www.euspa.europa.eu/newsroom-events/news/testing-operations-galileo-osnma-service-now-available-users)).

EUSPA says that OSNMA makes signals "unpredictable and difficult to replay". It also says that a planned Signal Authentication Service will add "protection at pseudorange level". So OSNMA today proves that the navigation *data* came from Galileo. It does not yet prove the timing of the signal itself.

> **warn:** Authenticated navigation data is not the same as an authenticated measurement. Keep consistency checks running, even with OSNMA. Do not let one GNSS source be the only clock for systems such as base stations or substations.

> **key:** Inconsistency reveals spoofing: inconsistency with physics, with your own clock's history, with other receivers and with other time sources. Signing the navigation data (OSNMA) makes attacks harder. A backup timing source keeps you running while you investigate.

**Quiz:** A spoofer attacks the receiver in the detector's log. Why does the speed check never fire?
A. The vehicle is parked
B. The spoofer keeps the position change small and smooth, inside the plausibility limit, while pulling the time
C. Speed checks only work for aircraft
D. The log has too few records

*Answer:* B. The spoofer keeps the position change small and smooth, inside the plausibility limit, while pulling the time. DHS warns that manipulation can produce ramping errors within expected bounds. An attacker can easily stay under a single plausibility check. Combine the plausibility check with clock self-consistency to catch what it misses.

**Quiz:** What does Galileo OSNMA authenticate, as declared operational in 2025?
A. The Galileo open-service navigation data (ephemeris and timing parameters), so receivers can verify it came from Galileo unmodified
B. Every receiver's position
C. The exact arrival time of every signal at pseudorange level
D. GPS signals only

*Answer:* A. The Galileo open-service navigation data (ephemeris and timing parameters), so receivers can verify it came from Galileo unmodified. OSNMA signs I/NAV navigation data on E1-B. EUSPA says that pseudorange-level protection will come from the planned Signal Authentication Service. GPS L1 C/A data authentication is a future evolution.

## Lesson 18: Putting it together: a telecom and space defence map

Every lesson found the same pattern. A system was built for a small, trusted group. Then it was opened to many parties, and nobody added checks on who may ask for what:

- SS7 trusted any Global Title.
- Diameter trusts a sender's own Origin-Realm.
- GSM trusted any mast.
- Carriers trusted callers who knew a few personal details.
- An old Twitter feature trusted a phone number.
- KA-SAT's management network trusted anyone inside it.
- GEO links trusted that nobody listens.
- GNSS receivers trust any signal that looks right.

The fixes are also similar:

- Authenticate the peer, and bind its claims to that authentication (SEPP, AKA, OSNMA).
- Check that requests are plausible for the subject (signalling categories, trajectory checks, SIM-swap signals, clock consistency).
- Encrypt every hop that you do not control (satellite backhaul, null ciphers).
- Audit what systems actually do against what you approved (lawful interception, router configuration, fleet commands).

**Animation: Where each control sits**
1. Interconnect (lessons 2 to 5, 9): category filtering and SMS home routing for SS7, realm checks for Diameter, SEPP with N32 protection for 5G.
2. Radio and SIM (lessons 6 to 8, 10): mutual AKA, SUCI with a provisioned key, 2G and null ciphers disabled, OTA and binary SMS filtered, eSIM codes protected.
3. Customer identity (lesson 11): carrier authentication, locks and notifications before SIM changes and ports; relying parties check SIM-swap signals and move to passkeys.
4. Management and lawful interception (lessons 12, 13): out-of-band management, golden configs, AAA accounting, and audits of intercepts against warrants.
5. Satellite and timing (lessons 14 to 17): encrypt backhaul yourself and verify it; guard fleet commands; cross-check GNSS time and keep a backup clock.

**Detection signals, by source:**

- *Signalling firewall and STP/HLR logs*: category 1 messages from outside, category 2 messages whose sender is not the IMSI's home, impossible travel in location updates, and bursts of SendRoutingInfoForSM from one Global Title.
- *Diameter and SEPP logs*: a realm or network ID that does not match the connection's peer, discarded N32 messages, and rate-limit hits.
- *Radio network*: measurement reports that show unknown cells, unplanned channels or implausible signal strength.
- *Carrier CRM (customer relationship management) systems*: SIM changes and port-outs, failed authentication attempts, and staff who access accounts before authentication.
- *Router and LI systems*: configuration drift, AAA command accounting, on-box containers and captures, tunnels to unknown addresses, and intercepts without warrants.
- *Satellite and PNT*: cleartext on your own captures, clock bias and drift that disagree, and several receivers that lose lock at once.

**Practise legally.** Do not transmit on any radio band. Do not send signalling to networks you do not operate. Do not capture other people's satellite traffic. These actions can need a licence or be illegal. Everything in this course runs on a laptop:
- Run and extend this course's code: add Diameter rules, a SEPP policy for more headers, and more GNSS checks.
- Open the GSM MAP captures on the [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures) page. Name each operation, and check whether the categories of lesson 4 cover it.
- Read the specs you met, all free from ETSI: [TS 33.501](https://www.etsi.org/deliver/etsi_ts/133500_133599/133501/19.07.00_60/ts_133501v190700p.pdf), [TS 33.102](https://www.etsi.org/deliver/etsi_ts/133100_133199/133102/19.01.00_60/ts_133102v190100p.pdf) and [TS 33.127](https://www.etsi.org/deliver/etsi_ts/133100_133199/133127/19.08.00_60/ts_133127v190800p.pdf).
- Practise log analysis and incident response on [Blue Team Labs Online](https://blueteamlabs.online/), and general skills on [CyLab Security Academy](https://cylabacademy.org/).

**Related courses.** The **Wireless and mobile security** course covers Wi-Fi, Bluetooth and phone platform security. The **Social engineering, human factors and physical security** course covers carrier insiders and help-desk verification in depth.

> **key:** Telecom and space systems fail in the same way: they give trust to whoever can reach an interface. Bind every claim to an authenticated peer. Check that requests make sense for their subject. Encrypt hops that you do not control, and audit what the system really does.

**Quiz:** Which pair of controls addresses the same underlying problem in two generations of signalling?
A. SMS home routing and Galileo OSNMA
B. SUCI and router golden configs
C. Satellite IPsec and carrier account locks
D. SS7 category 2 filtering and the 5G SEPP's check of the originating network ID against the peer's certificate

*Answer:* D. SS7 category 2 filtering and the 5G SEPP's check of the originating network ID against the peer's certificate. Both controls decide whether the sender may speak about this subscriber or network. Category 2 filtering compares the sender's GT (Global Title) with the home network of the IMSI. The SEPP compares the claimed network ID with what the certificate of the authenticated peer represents. That comparison closes the spoofing gap.

**Quiz:** Your company relies on SMS one-time codes and on a GEO satellite link to a remote site. Its masts use GNSS for timing. Which single principle from this course covers all three risks?
A. Buy more bandwidth
B. Move all servers to the cloud
C. Do not trust a channel you do not control without your own verification: phishing-resistant MFA, your own encryption on the link, and independent time checks
D. Turn off logging to reduce attack surface

*Answer:* C. Do not trust a channel you do not control without your own verification: phishing-resistant MFA, your own encryption on the link, and independent time checks. SMS depends on carriers and signalling. The satellite link is broadcast to a footprint. GNSS signals can be spoofed. In each case, you add verification that you control: passkeys, IPsec or TLS, and clock consistency with a backup source.

## Sources

- [3GPP TS 33.501: Security architecture and procedures for 5G System (ETSI TS 133 501 V19.7.0)](https://www.etsi.org/deliver/etsi_ts/133500_133599/133501/19.07.00_60/ts_133501v190700p.pdf)
- [3GPP TS 33.102: 3G security architecture (ETSI TS 133 102 V19.1.0)](https://www.etsi.org/deliver/etsi_ts/133100_133199/133102/19.01.00_60/ts_133102v190100p.pdf)
- [3GPP TS 33.120: 3G security principles and objectives (2001)](https://www.etsi.org/deliver/etsi_ts/133100_133199/133120/04.00.00_60/ts_133120v040000p.pdf)
- [3GPP TS 33.127: Lawful Interception architecture and functions (ETSI TS 133 127 V19.8.0)](https://www.etsi.org/deliver/etsi_ts/133100_133199/133127/19.08.00_60/ts_133127v190800p.pdf)
- [ENISA: Signalling Security in Telecom SS7/Diameter/5G (2018)](https://www.enisa.europa.eu/publications/signalling-security-in-telecom-ss7-diameter-5g)
- [ITU FIGI: Technical report on SS7 vulnerabilities and mitigation measures for DFS](https://www.itu.int/en/ITU-T/extcoop/figisymposium/Documents/ITU_SIT_WG_Technical%20report%20on%20the%20SS7%20vulnerabilities%20and%20their%20impact%20on%20DFS%20transactions_f.pdf)
- [ITU-T DFS-SS7-2026: Recommendations to mitigate SS7 vulnerabilities in DFS (May 2026)](https://www.itu.int/en/ITU-T/dfs/seclab/PublishingImages/Pages/default/Recommendations%20to%20mitigate%20Signalling%20System%20No.%207%20vulnerabilities%20in%20digital%20financial%20services.pdf)
- [ITU webinar (AdaptiveMobile, 2021): SS7 attack scenarios and FS.11 categories](https://itu.int/en/ITU-T/webinars/dfs/sc/20211022/Documents/Session%232%20-Adaptive%20Mobile.pdf)
- [Ars Technica: Thieves drain 2FA-protected bank accounts by abusing SS7 (2017)](https://arstechnica.com/information-technology/2017/05/thieves-drain-2fa-protected-bank-accounts-by-abusing-ss7-routing-protocol/)
- [Shaik et al.: Practical attacks against privacy and availability in 4G/LTE (arXiv 1510.07563)](https://arxiv.org/abs/1510.07563)
- [Basin et al.: A Formal Analysis of 5G Authentication (arXiv 1806.10360)](https://arxiv.org/abs/1806.10360)
- [Google: Android 14 introduces first-of-its-kind cellular connectivity security features (2023)](https://security.googleblog.com/2023/08/android-14-introduces-first-of-its-kind.html)
- [GSMA SGP.22 v3.1: RSP Technical Specification (consumer eSIM)](https://www.gsma.com/esim/wp-content/uploads/2023/12/SGP.22-v3.1.pdf)
- [CERT-EU Security Advisory 2019-020: Simjacker](https://cert.europa.eu/publications/security-advisories/2019-020/pdf)
- [FCC fact sheet: Protecting Consumers from SIM Swap and Port-out Fraud (2023)](https://docs.fcc.gov/public/attachments/DOC-397990A1.pdf)
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [CISA: Mobile Communications Best Practice Guidance (December 2024)](https://www.cisa.gov/sites/default/files/2024-12/guidance-mobile-communications-best-practices.pdf)
- [FBI and CISA joint statement on PRC targeting of telecommunications (November 2024)](https://www.cisa.gov/news-events/news/joint-statement-fbi-and-cisa-peoples-republic-china-prc-targeting-commercial-telecommunications)
- [CISA advisory AA25-239A: Countering Chinese state-sponsored actors compromise of networks worldwide](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a)
- [Prevelakis and Spinellis: The Athens Affair, IEEE Spectrum (2007)](https://spectrum.ieee.org/the-athens-affair)
- [Viasat: KA-SAT network cyber attack overview](https://news.viasat.com/blog/corporate/ka-sat-network-cyber-attack-overview)
- [EASA SIB 2022-02R4: GNSS outage and alterations (July 2026)](https://ad.easa.europa.eu/blob/EASA_SIB_2022_02R4.pdf/SIB_2022-02R4_1)
- [EUSPA: Galileo Open Service Navigation Message Authentication (OSNMA)](https://www.euspa.europa.eu/galileo-osnma)
