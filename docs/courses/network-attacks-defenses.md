# Network attacks and defences

How attackers abuse ARP, DHCP, VLANs, DNS, BGP and TCP, and how floods and amplification work. How switches, DNSSEC, RPKI, firewalls, segmentation and IDS stop or reveal these attacks, with real cases.

Security · Foundation · 17 lessons · about 190 minutes · https://devdump.katkode.com/courses/network-attacks-defenses

Why it matters: Spoofing, DNS poisoning, BGP hijacks and DDoS, with firewalls, segmentation and intrusion detection.

Prerequisites: [How networks work, seen by an attacker and a defender](https://devdump.katkode.com/courses/networking-for-security.md)

## What you will learn

- Explain what on-path, off-path and local-network attackers can do, and why switching alone does not stop sniffing
- Explain how DHCP snooping, dynamic ARP inspection and 802.1X stop ARP spoofing, rogue DHCP and unauthorised devices
- Compute the odds of DNS cache poisoning, including the birthday effect. Explain how Kaminsky's 2008 attack and its fixes work
- Classify BGP hijacks and route leaks. Decide which RPKI validation state a route has: Valid, Invalid or NotFound
- Explain SYN floods, SYN cookies, blind RST injection and challenge ACKs, with the numbers behind each
- Compute amplification factors and attacker bandwidth. Describe scrubbing, anycast and HTTP/2 Rapid Reset defences
- Recognise scanning, floods, tunnelling and exfiltration in Zeek logs, flow records and Suricata alerts
- Design firewall rules, segmentation and zero trust access that would have contained a breach like Target 2013

## Lesson 1: Where the attacker stands: on-path, off-path and on your LAN

Every network attack starts with one question: **where is the attacker, relative to the packets?** Picture a café. Ana's laptop talks to a bank's server. The café's Wi-Fi router, the café's internet provider and every router after it all handle Ana's packets. A stranger at the next table handles none of them, but shares the same local network. Someone in another country handles none of them and shares nothing.

These three people can do very different things. Most defences only make sense once you know which one you are stopping.

RFC 3552 gives the vocabulary that this course uses. An RFC (Request for Comments) is a numbered internet standards document. RFC 3552 is the IETF's guide to writing security sections for protocols.

- A **passive attack** only reads packets. One example is sniffing, which means recording traffic that passes you. An **active attack** also writes: it sends, changes, drops or replays packets.
- An **on-path** attacker sits on the route the packets take, like a router. So it can "read, modify, or remove any datagram transmitted along that path". Older texts call this position man-in-the-middle.
- An **off-path** attacker can send packets that "appear to come from any hosts" (spoofing). But it cannot see replies. To read traffic, it must first "subvert the topology" to get on-path.

**Animation: Three attacker positions around one connection**
1. Ana's packets cross the café router, then the ISP's routers, then reach the bank. Each box on that line is on-path.
2. On-path: the ISP's routers handle every packet, so they can read, delay, drop or rewrite them. This is the strongest position.
3. Off-path: the remote attacker can send forged packets to the bank, but replies go to the real address. It must guess anything it cannot see, such as sequence numbers.
4. Local network: the stranger is not on the path yet, but can speak LAN protocols (ARP, DHCP) that were built to trust neighbours. Lessons 2 and 3 show how that turns into on-path.

**Sniffing and switches.** On an old shared hub, every frame reached every port. A **switch** seems to fix sniffing. Recall from the prerequisite: a switch learns which MAC address lives on which port and forwards frames only to that port. But a switch does not stop sniffing, for four reasons:

1. **Flooded and broadcast traffic** still reaches everyone: broadcasts, and frames to MAC addresses that the switch has not learned yet.
2. **Table overflow.** Juniper Networks makes routers and switches. Its switch documentation describes this attack: an intruder "sends so many requests from new MAC addresses that the table cannot learn all the addresses". The switch then floods frames to all ports, and "the attacker might also be able to sniff that broadcast traffic".
3. **ARP and DHCP tricks** (next two lessons) make victims send their frames to the attacker on purpose.
4. **Shared media** such as Wi-Fi put every nearby radio in range (the Wireless and mobile security course covers shared media).

**Animation: A switch MAC table overflowing (toy table of 4 entries)**
1. Simplified: real tables hold thousands of entries. Two hosts are learned. A frame for B goes only to port 2, so a sniffer on port 3 sees nothing.
2. A device on port 3 sends frames from many invented source MACs. Each one is learned, filling the free slots.
3. Old entries age out and are replaced by more invented MACs. B's entry is gone.
4. A frame for B now has no table entry, so the switch floods it out of every port, including port 3. The switch has fallen back to behaving like a hub.

```
# Toy model of a learning switch with a tiny MAC table, to see why overflow
# turns unicast into flooding. Not a real switch: real tables age entries out.
from collections import OrderedDict

class Switch:
    def __init__(self, size, ports):
        self.table, self.size, self.ports = OrderedDict(), size, ports

    def frame(self, src, dst, in_port):
        self.table.pop(src, None)
        if len(self.table) >= self.size:
            self.table.popitem(last=False)        # evict the oldest entry
        self.table[src] = in_port                 # learn where src lives
        if dst in self.table:
            return [self.table[dst]]              # known: one port only
        return [p for p in self.ports if p != in_port]   # unknown: flood

sw = Switch(size=4, ports=[1, 2, 3, 4])
sw.frame("A", "B", 1); sw.frame("B", "A", 2)
print(sw.frame("A", "B", 1))        # [2]: only B's port
for i in range(4):                   # port 3 sends from 4 invented MACs
    sw.frame(f"X{i}", "A", 3)
print(sw.frame("A", "B", 1))        # [2, 3, 4]: B forgotten, frame flooded
```
*Runs as is. The second print shows port 3 receiving B's traffic once the table is full of invented addresses. Simplified: this toy evicts the oldest entry to make room. A real full table stops learning, and B's entry disappears when it ages out, as in the figure.*

**Defender's view.** Switches can cap how many MAC addresses one port may learn. Juniper calls this cap **MAC limiting**. Juniper recommends it together with a list of explicitly allowed MACs for critical devices, so that no other address can push out their entries. Watch for two signals: one access port that suddenly announces hundreds of new MAC addresses, and MAC-limit violation messages in the switch's system log.

The broader lesson: a switch is a performance device that happens to reduce exposure. Treat the local network as a place where an attacker can be. Protect the traffic itself with encryption.

> **key:** Know the position before you pick the defence. Encryption (TLS) defeats on-path reading and rewriting of content. Unpredictable numbers (random ports, sequence numbers, IDs) defeat off-path guessing. Switch features such as MAC limiting, DHCP snooping and ARP inspection stop local attackers from becoming on-path.

**Quiz:** A host 3,000 km away sends a packet with a forged source address to your server. Which statement is true?
A. It is on-path, because its packet reached your server
B. It will receive your server's reply, because the source address is in the packet
C. It cannot reach your server at all without being on the same LAN
D. It cannot see the reply, so it must guess any secret your server puts in the reply (such as a sequence number)

*Answer:* D. It cannot see the reply, so it must guess any secret your server puts in the reply (such as a sequence number). Replies go to the forged address, not to the sender. That limit defines an off-path attacker. The same limit is why protocols put unguessable values (TCP sequence numbers, DNS transaction IDs) in places that only the real peer can see.

**Quiz:** Your office uses only switches, no hubs. A colleague says sniffing is therefore impossible on the office LAN. What is the best reply?
A. Wrong, because switches copy every frame to a monitoring port by default
B. Wrong: switches flood broadcasts and unknown destinations, table overflow can force flooding, and ARP or DHCP tricks can redirect frames to an attacker
C. Wrong, but only for Wi-Fi users
D. Correct: switches send each frame only to its destination port

*Answer:* B. Wrong: switches flood broadcasts and unknown destinations, table overflow can force flooding, and ARP or DHCP tricks can redirect frames to an attacker. Switching reduces what a sniffer sees, but it does not stop a local attacker. Flooding, MAC table overflow and redirection attacks all deliver other people's frames to the attacker's port. Mirror ports exist, but administrators configure them. They are not on by default.

## Lesson 2: ARP spoofing up close, and how switches stop it

Recall from the prerequisite: **ARP** (Address Resolution Protocol, RFC 826) turns an IP address into a MAC address on the local network. A host overwrites its cache with whatever an ARP packet claims, even when the host did not ask. One forged reply redirects one direction of traffic. This lesson follows the full attack, then the switch features that exist to stop it.

Tiny example: Ana's laptop is `192.168.1.23`, the router is `192.168.1.1`, and Mallory is `192.168.1.66` on the same switch. Mallory is the conventional name for an active attacker.

**Getting fully in the middle.** Juniper's documentation describes ARP spoofing as "one way to initiate man-in-the-middle attacks". The attacker sends ARP packets that claim another device's IP address with the attacker's own MAC. To capture both directions, the attacker poisons two caches:

- tell Ana that `192.168.1.1` is at Mallory's MAC, and
- tell the router that `192.168.1.23` is at Mallory's MAC.

If Mallory then passes each frame on to the real destination, both sides keep working and notice nothing. Mallory is now on-path for everything Ana sends off the LAN. A related form is the **gratuitous ARP**: an unrequested ARP announcement about an address. A host normally sends one after a network card changes, and a poisoner can abuse it the same way.

**Animation: Two forged replies put Mallory between Ana and the router**
1. Normal state: Ana's cache maps .1 to the router's MAC, the router maps .23 to Ana's MAC. Frames go straight between them.
2. Mallory sends Ana an ARP reply: '.1 is at Mallory's MAC'. RFC 826 lets it overwrite the existing entry.
3. Mallory sends the router a matching lie about Ana. Both directions are now poisoned.
4. Ana's next frame for the internet goes to Mallory, who reads it and passes it on. The router's replies take the same detour back.
5. The attacker must keep re-sending the lies, because real ARP traffic would otherwise repair the caches. That steady repetition is one of the signals defenders see.

**What the attacker gets.** The attacker gets anything unencrypted. Examples are old protocols that send passwords in clear text, plain HTTP pages and cookies, and DNS questions and answers. The attacker can also alter the DNS traffic and send Ana to a fake site. Against well-configured HTTPS, the attacker mostly sees metadata and ciphertext, as the prerequisite's TLS lesson explained. So ARP spoofing today is usually a first step: get on-path, then attack DNS, downgrade connections or harvest plaintext from internal systems.

**The switch defences.** Two features work together. We describe them from Juniper's documentation. Other vendors have equivalents under the same names.

- **DHCP snooping** watches DHCP exchanges and builds a **binding table**. For each lease on an untrusted port, the table records the MAC address, IP address, lease time, VLAN and interface. You mark ports toward real DHCP servers as *trusted*. By default, Juniper switches treat access ports as untrusted and trunk ports (links to other switches) as trusted.

- **Dynamic ARP inspection (DAI)** intercepts ARP packets that arrive on untrusted ports and checks them against the binding table. "If no IP-MAC entry in the database corresponds to the information in the ARP packet, DAI drops the ARP packet". The target's cache stays unchanged, and the switch records a system log message. You turn on DAI per VLAN, and it is off by default.

A host with a static address has no DHCP binding. So that host needs a static entry, or DAI will drop its legitimate ARP.

**Animation: Dynamic ARP inspection, as a function**
1. The binding table comes from DHCP snooping: who leased which address, with which MAC, on which port.
2. Ana's own ARP announcement arrives on Ana's port. Not a trusted port, so it is checked.
3. The table entry matches both the MAC and the port, so the ARP packet is forwarded.
4. Mallory claims the router's address .1 from port ge-0/0/7. There is no lease for .1 on this port with this MAC.
5. No match, so the forged ARP is dropped and logged. Ana's cache is never touched.

```
# Junos (ELS style) for a VLAN named staff: trust the uplink port,
# turn on DHCP snooping and dynamic ARP inspection for the VLAN.
set vlans staff forwarding-options dhcp-security group uplink interface ge-0/0/47.0
set vlans staff forwarding-options dhcp-security group uplink overrides trusted
set vlans staff forwarding-options dhcp-security arp-inspection
```
*This configuration form comes from Juniper's DAI and trusted DHCP server documentation. Port names are examples. When you configure DHCP security on a VLAN, the switch turns on DHCP snooping for that VLAN.*

**Detection without DAI.** Where switches cannot inspect ARP, watch the traffic itself. Signals:

- one IP address that two different MAC addresses claim in a short time (Wireshark flags this case as `arp.duplicate-address-detected`);
- a change in a host's gateway MAC;
- one MAC that claims many IP addresses;
- a steady stream of unsolicited ARP replies from one port.

Response: find the port where the switch learned the attacker's MAC, and shut that port. Then review what crossed the network unencrypted during the poisoning.

> **warn:** Static ARP entries on every laptop are not a practical fix. They break when hardware changes, and they do not scale. Put the check in the switch (DHCP snooping plus DAI), where one configuration covers every port. Also encrypt traffic, so that a successful poisoner learns little.

**Quiz:** DAI is on for a VLAN. Suddenly nobody can reach a server with a manually configured (static) IP address. What is the most likely cause?
A. The server's MAC address is too long
B. DAI only works on trunk ports
C. DAI blocks all servers by design
D. DAI drops the server's ARP packets, because DHCP snooping never saw a lease for the server, so it has no binding

*Answer:* D. DAI drops the server's ARP packets, because DHCP snooping never saw a lease for the server, so it has no binding. DAI validates ARP against the DHCP snooping table. A statically addressed host never leased its address, so its ARP fails the check. The fix is a static binding (or ARP access list) for that host, or a trusted port where appropriate.

**Quiz:** Mallory poisons only Ana's cache (telling Ana that the router's IP is at Mallory's MAC) and relays frames. What does Mallory see?
A. Only broadcast frames
B. Both directions of Ana's internet traffic
C. Ana's outgoing frames to the internet, but not the replies, which the router sends straight to Ana
D. Nothing, because the router still knows Ana's real MAC

*Answer:* C. Ana's outgoing frames to the internet, but not the replies, which the router sends straight to Ana. ARP poisoning works per direction. Ana's poisoned cache sends Ana's frames to Mallory. The router's cache has no change, so replies go directly to Ana. To sit fully in the middle, an attacker must poison both caches. Poisoning both caches is exactly what doubles the signal for defenders.

## Lesson 3: DHCP starvation and rogue DHCP servers

**DHCP** (Dynamic Host Configuration Protocol) gives a joining device its IP address, its default gateway and its DNS server, as the prerequisite showed. So whoever answers DHCP decides where the device sends all its traffic and all its name lookups. Two attacks follow from that fact. Juniper's port security documentation describes both.

Tiny example: an office VLAN has a DHCP server with a pool of 8 addresses. Real pools are larger: a /24 subnet has 254 usable host addresses.

**DHCP starvation.** "An attacker floods an Ethernet LAN with DHCP requests from spoofed (counterfeit) MAC addresses" until the server's address pool "is completely used up". New, legitimate clients then get no address. The result is a denial of service.

**Rogue DHCP server.** An attacker runs their own DHCP server on the LAN. The rogue server "can start issuing leases to the network's DHCP clients". The leases can name the attacker's machine as default gateway or DNS server. Then the attacker is on-path for every device that accepts those leases. Clients usually take the first offer that arrives, so the two attacks combine well: starve the real server, then be the only server that answers.

**Animation: A DHCP pool of 8 addresses being starved (toy pool)**
1. The pool starts with 8 free addresses. Each lease is tied to the MAC address in the client's request.
2. Two real employees join and get leases.
3. One port sends DHCP requests from six invented MAC addresses. The server cannot tell them from real clients and leases them all.
4. Chen arrives. The pool is exhausted, so Chen gets no address from the real server. A rogue server's offer is now the only one Chen will receive.

**Animation: DHCP snooping drops the rogue offer**
1. The laptop broadcasts DHCPDISCOVER. The switch floods broadcasts, so both servers hear it.
2. Without snooping: the rogue answers first, offering itself as gateway and DNS. The laptop takes the first offer.
3. With DHCP snooping the rogue's port is untrusted. Server messages (OFFER, ACK) arriving there are dropped and logged.
4. The real server's offer arrives on the trusted uplink and is forwarded. The laptop completes the exchange and the switch records the binding.

**Defences for each attack** (Juniper's recommendations):

- Against the rogue server: **DHCP snooping**, with only the real server's port trusted. Juniper: "If the DHCPOFFER packet is from a trusted interface, the switch forwards the packet". Untrusted ports drop DHCP server traffic, and the switch logs server messages that it sees there.
- Against starvation: **MAC limiting**, a cap on how many MAC addresses one access port may learn. With this cap, one port cannot claim the whole pool.
- **DHCP option 82** is the Relay Agent Information option: the switch adds which port and switch a request came from. Option 82 lets the server apply per-port policy, and it helps against address spoofing and starvation.
- **802.1X** (next lesson) stops unknown devices from getting a lease at all.

```
5 untrusted DHCPOFFER received, interface ge-0/0/0.0[65], vlan v1[10] server ip/mac
12.12.12.1/00:00:00:00:01:12 offer ip/client mac 12.12.12.253/00:AA:BB:CC:DD:01
```
*A Juniper switch log message, quoted from its documentation: five DHCP offers arrived on an untrusted port. The message names the port, the VLAN, the rogue server's IP and MAC, and the client that the rogue tried to serve.*

**Defender's view.** Reading that log line is incident response on a small scale:

- the interface tells you which wall socket to visit;
- the server IP and MAC identify the device;
- the client MAC tells you who may have accepted a bad lease.

Other signals: DHCP pool usage that jumps to 100 percent in minutes, and hundreds of leases to MAC addresses never seen before. Also watch for clients that report a gateway or DNS server that is not yours. Response: shut the port, release the rogue leases, and check the DNS and gateway settings of affected clients.

> **key:** Whoever answers DHCP chooses a device's gateway and DNS server. So a rogue DHCP server is an on-path attack on every device that it reaches. Only trusted ports may send DHCP server messages.

**Quiz:** A switch has DHCP snooping on. But someone plugged the real DHCP server into an access port that nobody marked trusted. What happens?
A. The switch drops the real server's offers like a rogue's, so clients get no addresses until someone marks the port trusted
B. Nothing changes, snooping only logs
C. The switch automatically trusts the first server it hears
D. Clients get addresses faster

*Answer:* A. The switch drops the real server's offers like a rogue's, so clients get no addresses until someone marks the port trusted. Snooping drops server messages on untrusted ports, whoever sends them. Juniper's documentation says that if a DHCP server connects to an access port, you must configure that port as trusted.

## Lesson 4: VLANs, VLAN hopping and 802.1X port authentication

A **VLAN** (virtual local area network) lets one physical switch act as several separate LANs. Each frame carries a VLAN number, or the switch assigns one. The switch keeps VLANs apart. A host on VLAN 1 cannot reach a host on VLAN 2 except through a router or firewall, where rules can apply. Networks use VLANs to keep, for example, guests, staff, printers and payment terminals apart. The IEEE standard for VLAN tagging is 802.1Q, so people often call tagged frames "dot1q" frames.

Two kinds of switch port matter:
- An **access port** connects one end device and belongs to one VLAN. The device sends ordinary untagged frames.
- A **trunk port** connects switches (or a switch and a router) and carries many VLANs. Each frame on a trunk has a tag with its VLAN number. A trunk can also have one **native VLAN** whose frames cross the trunk untagged. The switch puts an untagged frame that arrives on the trunk into that native VLAN ([Juniper's VLAN guide](https://www.juniper.net/documentation/us/en/software/junos/multicast-l2/topics/topic-map/bridging-and-vlans.html)).

**VLAN hopping** means sending traffic into a VLAN you are not on, which skips the router where the rules live. A LevelBlue (formerly AT&T Cybersecurity) explainer describes the two classic forms:

- **Switch spoofing.** DTP (Dynamic Trunking Protocol) lets two switches agree automatically to form a trunk. DTP is a proprietary protocol of Cisco, a maker of network equipment. An administrator can leave an access port in a negotiating mode ("dynamic desirable", "dynamic auto" or "trunk"). In that case, a host can pretend to be a switch and get a trunk. The host can then reach every VLAN on that trunk.
- **Double tagging.** A frame carries two VLAN tags. The first switch removes only the outer tag (the native VLAN's) and forwards the frame over a trunk. The next switch reads the inner tag and delivers the frame into the victim VLAN. The attack only works if the sender is on the trunk's native VLAN. It is also one-way, since replies cannot come back the same route.

**Animation: Double tagging: one tag is peeled off at each switch**
1. Simplified. The sender sits on VLAN 1, which is also the trunk's native VLAN, and builds a frame with two tags: outer 1, inner 20 (the payment VLAN).
2. Switch 1 accepts it on VLAN 1 and removes the outer tag. Native VLAN frames cross the trunk untagged, so it sends the rest as is.
3. Switch 2 receives a frame on the trunk that now carries tag 20 and delivers it into VLAN 20. The frame skipped the router and its rules. Replies cannot return this way.

**Fixes** are configuration hygiene:

- Set every port that faces end devices to fixed access mode, with negotiation off.
- Make the native VLAN of every trunk a VLAN that no user port belongs to.
- Do not put users on the default VLAN.

Defenders can also audit configurations: any access port in a dynamic trunking mode is a finding.

Remember the purpose of a VLAN: it separates broadcast domains, so that a router or firewall can enforce rules between them. The rules live in that firewall, not in the VLAN number (lesson 16 returns to this point).

**802.1X: who may plug in at all.** Everything so far assumed that the attacker can plug into a port and get an address. **IEEE 802.1X** (the IEEE's standard for *port-based network access control*) closes that door. In Juniper's description, the switch is the **authenticator**, and the device is the **supplicant**. The switch blocks all supplicant traffic at the port "until the supplicant's credentials are presented and matched on the authentication server (a RADIUS server)". RADIUS (Remote Authentication Dial-In User Service) is the long-standing protocol that switches and VPNs use to ask a central server "is this user allowed?".

The device and switch speak **EAP over LAN** (EAPoL). EAP is the Extensible Authentication Protocol, a framework that carries many login methods such as certificates. In Juniper's words, authenticating supplicants "before they receive an IP address from a DHCP server prevents unauthorized supplicants from gaining access". The server can also place the device in a specific VLAN.

**Animation: 802.1X: the port stays closed until RADIUS says yes**
1. The laptop plugs in. The port forwards nothing except authentication frames.
2. The switch asks who it is; the answer is relayed to the RADIUS server inside RADIUS messages.
3. The EAP method runs end to end between laptop and server, for example EAP-TLS with a device certificate.
4. The server accepts, optionally naming a VLAN. Only now does the switch open the port, and only now can the laptop send DHCP.

> **warn:** 802.1X checks a device when the port opens, not every frame. Juniper's single supplicant mode authenticates only the first device and lets others behind it pass, so prefer single-secure or multiple supplicant mode. Even those modes then admit frames by source MAC address. So a bridge slipped in behind a real device can use that device's session. Where that matters, add MACsec (IEEE 802.1AE), which authenticates and encrypts every frame on the link. Also keep DHCP snooping and ARP inspection on.

**Quiz:** A trunk's native VLAN is 1 and the guest Wi-Fi bridge is also on VLAN 1. Which change best removes the double-tagging risk?
A. Add more VLANs
B. Turn on DHCP snooping
C. Give the trunk a native VLAN that no user or guest port uses
D. Move the payment terminals to VLAN 2

*Answer:* C. Give the trunk a native VLAN that no user or guest port uses. Double tagging needs the sender to be on the trunk's native VLAN, because the first switch strips that tag. A native VLAN with no user ports removes the precondition. The other options do not touch the tag handling.

**Quiz:** Why does 802.1X authenticate a device before DHCP rather than after?
A. To make DHCP faster
B. So that an unauthorised device never gets an address, a gateway or any traffic onto the LAN, which also blocks it from DHCP and ARP attacks
C. DHCP cannot work on authenticated ports
D. Because RADIUS servers need the device's IP address

*Answer:* B. So that an unauthorised device never gets an address, a gateway or any traffic onto the LAN, which also blocks it from DHCP and ARP attacks. With the port closed until authentication, an unknown device cannot even attempt DHCP starvation, rogue offers or ARP spoofing. Authentication first is what makes 802.1X an access-control boundary.

## Lesson 5: DNS cache poisoning: the race and the birthday maths

A recursive resolver sends a question over UDP and must decide which reply is genuine. Recall from the prerequisite: a recursive resolver is the server that looks up names for you and caches the answers. Poison the resolver's cache once, and every user of that resolver goes to the attacker's address until the record expires. This lesson calculates how hard that poisoning is. It uses the model in RFC 5452 ("Measures for Making DNS More Resilient against Forged Answers", 2009).

Tiny example: the resolver asks the authoritative server for `www.bank.example`. An off-path attacker cannot see the question. So they send forged answers and hope that one matches before the real one arrives.

**What a forged reply must match.** Steve Friedl, a software consultant, wrote an illustrated guide to the Kaminsky bug (Unixwiz.net Tech Tips, August 2008). The guide lists a resolver's acceptance rules:

- The reply arrives on the UDP port that the query left from.
- Its question section matches the pending query.
- Its 16-bit **query ID** (transaction ID) matches.
- Its extra records are in the same domain as the question. The name for this rule is **bailiwick checking**. A [bailiwick](https://en.wiktionary.org/wiki/bailiwick) is the district where a bailiff has jurisdiction. So the resolver accepts only data about the question's own domain.

The reply must also come from the server's address, which spoofing provides. It must also arrive first: "the real answer that arrives later is dropped". The time between the question leaving and the real answer arriving is the **window of opportunity**.

$$
P_s = \frac{D \cdot F}{N \cdot P \cdot I} \qquad P_{cs} = 1 - (1 - P_s)^{T/\mathrm{TTL}}
$$
*RFC 5452 symbols: F counts forged packets that land in one window, and I = 65,536 query IDs. P counts source ports used, N counts authoritative servers, and D counts identical queries outstanding. Over time T, the attacker gets a fresh window each time the record's TTL expires.*

Read the formula as "guesses landed divided by the size of the haystack". With a fixed source port ($P = 1$), the haystack is only $N \cdot 65{,}536$. RFC 5452 gives a worked example with an attacker who sends 7,000 forged packets per second (about 4.5 Mbit/s):

- Against a record with a 3,600-second TTL, the attacker has about a 10 percent chance in 24 hours, and 50 percent after a week.
- For a 60-second TTL, the chance is 10 percent after 24 minutes, and 90 percent after about 9 hours.

The TTL matters because the attacker can only race when the record is not already cached.

**The birthday attack (2002).** In the birthday paradox, 23 people are enough for an even chance that two share a birthday, because every pair is a chance to match. CERT/CC note VU#457875 (November 2002) credits Vagner Sacramento of the Federal University of Rio Grande do Norte, Brazil. The note showed that some resolvers sent several identical queries for the same name at once, if clients asked several times. Then each forged reply could match any of the $q$ outstanding queries, and the number of packets needed fell dramatically. RFC 5452's $D$ is exactly this count, and the fix was to never have more than one identical query outstanding.

```
import math

def p_success(q, r, m):
    """q identical queries outstanding, r forged replies with distinct IDs,
    m possible ID values. Returns the chance at least one reply matches."""
    log_miss = sum(math.log1p(-q / (m - i)) for i in range(r))
    return 1 - math.exp(log_miss)

def replies_for_half(q, m):
    lo, hi = 1, m                      # binary search for the smallest r
    while lo < hi:
        mid = (lo + hi) // 2
        if p_success(q, mid, m) >= 0.5: hi = mid
        else: lo = mid + 1
    return lo

m = 2 ** 16                            # 16-bit query ID, fixed source port
for q in (1, 4, 200):
    r = replies_for_half(q, m)
    print(q, r, q + r)                 # total packets = queries + replies
# 1 32768 32769   |   4 10427 10431   |   200 227 427
best = min((q + replies_for_half(q, m), q) for q in range(1, 600))
print(best)                            # (426, 204): the cheapest mix
```
*Reproduces CERT VU#457875's table (32.7k, 10.4k, 427, and 426 packets for an unlimited number of queries). Runs in a few seconds.*

**Animation: Packets an attacker needs for a 50% chance (16-bit ID, fixed port)**
1. One outstanding query: the attacker must cover half of 65,536 IDs, 32,769 packets in total. This is the classic brute force.
2. Each extra identical query is another target every forged reply can hit. Four queries cut the cost to about a third.
3. With 200 identical queries outstanding, 427 packets give even odds: about 77 times cheaper. That is the birthday effect, and why resolvers now merge duplicate questions.

**Predict:** A resolver once used one fixed source port. Now the resolver picks a random port from about 64,000 for each query. By roughly what factor does the attacker's work grow?

*Answer:* RFC 5452 says the problem space "expands by a factor of 64000". The attacker must now match port and ID together, so $P \approx 64{,}000$ in the formula. CERT's 2008 note describes the same change as "approximately 16 additional bits of randomness" ($2^{16} = 65{,}536$). The next lesson shows why this change mattered so urgently in 2008.

**Quiz:** Using RFC 5452's model, which change does NOT reduce an attacker's chance of poisoning a record?
A. Lowering the record's TTL so that wrong data expires sooner
B. Randomising the source port of each query
C. Raising the record's TTL
D. Never sending two identical queries at once

*Answer:* A. Lowering the record's TTL so that wrong data expires sooner. A shorter TTL means the record leaves the cache more often. So the attacker gets more windows to race in (more attempts, T/TTL). Random ports grow the haystack, and merging duplicates keeps D at 1. A longer TTL means fewer windows.

**Quiz:** Why does a forged reply need to arrive before the real one?
A. Because the first reply that passes the checks completes the query, and the resolver drops the real answer that arrives later
B. Because the resolver checks timestamps
C. Because UDP delivers only one packet per port
D. Because the real server would detect the forgery

*Answer:* A. Because the first reply that passes the checks completes the query, and the resolver drops the real answer that arrives later. Once the resolver accepts a matching reply, the query is no longer pending. So the later genuine reply has nothing to match, and the resolver discards it. The attacker is racing the real server, and only the attacker knows that a race is happening.

## Lesson 6: Kaminsky 2008: poisoning a whole domain

Recall from the prerequisite: in 2008, Dan Kaminsky showed that cache poisoning was far more practical than people believed. Kaminsky was a researcher at the security firm IOActive. The sources are CERT/CC note VU#800113 (8 July 2008) and CVE-2008-1447. CVE (Common Vulnerabilities and Exposures) is the public catalogue of numbered flaws. This lesson takes the attack apart and puts numbers on it.

Before 2008, poisoning had a built-in speed limit. Suppose that `www.bank.example` was already in the cache. Then the attacker had to wait for its TTL to expire before the next race. So attempts were minutes or hours apart. Kaminsky found a way around the wait, and a way to make one win far more valuable. The emergency patches randomised source ports.

**Trick 1: names that are never cached.** As Friedl's guide explains, the attacker asks the resolver for a random name such as `www12345678.bank.example`. That name cannot be in the cache, so the resolver must ask the real server. Each such query opens a fresh race window. If the attacker loses, they ask for `www12345679.bank.example` and race again at once. There is no TTL to wait for: in RFC 5452's terms, the effective TTL becomes the window itself.

**Trick 2: forge the delegation, not the answer.** The forged reply does not give a fake address for one random name. Instead, it says "I do not know, ask these name servers". It carries an **authority** (NS) record for `bank.example`, plus **glue** records (the addresses of those name servers) that point at the attacker. Bailiwick checking accepts these records, because they are in the same domain as the question. One match makes the resolver believe that the attacker runs the entire zone.

Friedl notes that the forger also sets a very high TTL, so the poison stays.

**Animation: One round of the Kaminsky race**
1. The attacker (any client the resolver serves, or a web page that makes a browser look names up) asks for a random, uncached name.
2. The resolver sends its own query to the real name server, with a query ID and source port the attacker cannot see.
3. The attacker floods forged replies, each guessing an ID (and port). Their content: 'ask ns.bank.example, which is at the attacker's IP'.
4. Usually the real answer wins and the forgeries are discarded. Nothing is lost: the attacker simply starts again with a new random name.
5. Eventually one guess matches first. The resolver caches the attacker's servers as authoritative for all of bank.example, with a long TTL.

**How fast?** RFC 5452 works out this case. Assume the same 7,000 forged packets per second and a single source port. Then the chance "rises to 50% within 7 seconds". With 64,000 random ports, the same rate needs "around 116 hours".

The plot uses that model with one authoritative server. A fresh name every window makes the window length cancel out. The result is $P(T) = 1 - e^{-T R / (P \cdot 65536)}$. Drag the rate slider. Even a far larger attacker stays slow against random ports. That is why source port randomisation was the emergency patch.

**Animation: Chance of poisoning over time, with uncached random names**
1. Simplified model from RFC 5452 section 8.1. With one source port, 7,000 forged packets per second reach even odds in about 6.5 seconds (the RFC rounds to 7).
2. Random ports multiply the haystack by 64,000. The same attacker needs about 415,000 seconds, roughly 115 hours, and that much spoofed traffic is easy to notice.
3. A 14 times bigger attacker (100,000 packets per second) still needs about 8 hours against random ports. Randomisation buys time and visibility, not certainty.

**Animation: Time to a 50% chance, log10 of seconds (7,000 forged packets/s)**
1. Each cell is log10 of the seconds to even odds, for one authoritative server. The TTL figures quoted in lesson 5 use RFC 5452's typical 2.5 servers, so they are 2.5 times longer. 0.8 is about 6 s, 5.6 about 4.8 days, 10.2 about 500 years.
2. Top row: Kaminsky's random names remove the TTL wait, so even 2,048 ports (Friedl's rounding of the 2,500 ports Microsoft's patched server was said to use) fall in about 3.7 hours.
3. Right column: with 64,000 random ports every scenario is days or longer. Bottom row: long TTLs helped only while attackers had to wait for expiry.

**Defender's view in 2008 and now.** CERT gave four pieces of advice:
- Patch resolvers to randomise source ports.
- Restrict recursion to your own clients. An open resolver answers anyone.
- Filter spoofed packets at the network edge (BCP 38).
- Watch for traffic that NAT (network address translation) devices may un-randomise. Port address translation can rewrite random source ports into predictable ones.

Resolver logs show two signals: bursts of queries for many random names under one domain, and floods of replies with wrong query IDs. Friedl adds that attackers can target a resolver even if it does not face the internet. A web page can make browsers inside the network trigger the lookups.

> **key:** Kaminsky's insight was economic. Random names make every attempt repeatable at once. Forged delegations make one success worth a whole domain. The fix multiplied the guessing space by about 64,000. Only signed data (DNSSEC, next lesson) removes the guessing game entirely.

**Quiz:** Why did Kaminsky's attack use names like www12345678.bank.example and not www.bank.example?
A. An uncached name forces a new query to the real server at once, so the attacker can race again immediately without waiting for a TTL
B. Random names are shorter, so forged packets are smaller
C. Random names bypass bailiwick checking
D. Resolvers do not check query IDs for random names

*Answer:* A. An uncached name forces a new query to the real server at once, so the attacker can race again immediately without waiting for a TTL. The whole speed-up comes from always asking for an uncached name. Each uncached name opens a fresh window. So the attacker's send rate limits the attempts, not the record TTLs.

**Quiz:** A company patched its resolver to randomise source ports in 2008. But its firewall performs port address translation on outgoing DNS and assigns ports in sequence. What is the effect?
A. The firewall makes the outgoing ports predictable again, undoing much of the patch
B. DNS stops working
C. None: the resolver's randomness survives translation
D. The firewall blocks all forged replies

*Answer:* A. The firewall makes the outgoing ports predictable again, undoing much of the patch. CERT's note warns that port address translation (PAT) devices rewrite source ports. Such devices 'can reduce or eliminate improvements gained by patching DNS software'. The attacker sees the translated port. So predictable translation hands back the 16 bits that the patch added.

## Lesson 7: DNSSEC, encrypted DNS, and DNS tunnelling as a signal

Random ports make forgery expensive. **DNSSEC** (DNS Security Extensions, RFC 4033) makes forgery pointless. Zone owners sign their records. A validating resolver rejects anything whose signature does not check, however well the attacker guessed the ID. The extensions "provide origin authentication and integrity assurance services for DNS data". They use four new record types:

- **DNSKEY**: a zone's public key.
- **RRSIG** (Resource Record Signature): a signature over a set of records.
- **DS** (Delegation Signer): a hash of the child zone's key, placed in the *parent* zone. The DS record links parent to child.
- **NSEC** (Next Secure): signed proof that a name does not exist. So an attacker cannot forge "no such name" either.

**Animation: The DNSSEC chain of trust for www.example.**
1. A validating resolver starts from a trust anchor: a key it was configured with outside DNS (RFC 4033).
2. The root's key verifies the root's records, including a DS record holding a hash of example.'s key.
3. The resolver fetches example.'s DNSKEY and checks its hash against the DS. A match extends trust one level down.
4. example.'s key verifies the RRSIG over the www address record. The answer is authentic.
5. A forged reply, even with the right query ID, carries no signature made with example.'s private key. Validation fails and the resolver returns an error instead of the lie.

**What DNSSEC does not do**, in RFC 4033's own words: DNSSEC is "not designed to provide confidentiality". Queries and answers are still readable. DNSSEC also "provides no protection against denial of service attacks". DNSSEC helps only where the zone owner signs the zone *and* the resolver validates. In the 2018 MyEtherWallet case (lesson 8), Cloudflare noted that signed records would have exposed the fake answers.

**Encrypted transport** solves a different problem: who can read or alter DNS between your device and your resolver.
- **DoT**, DNS over TLS ([RFC 7858](https://www.rfc-editor.org/rfc/rfc7858)), runs DNS inside TLS on TCP port **853**.
- **DoH**, DNS over HTTPS ([RFC 8484](https://www.rfc-editor.org/rfc/rfc8484)), sends DNS messages as HTTPS requests (GET or POST, media type `application/dns-message`). DoH uses port 443, like other web traffic. DNS over QUIC (RFC 9250) is a newer option.

Both stop an on-path attacker (an ARP spoofer, a hostile Wi-Fi) from reading or forging your lookups. Neither one authenticates the data itself. The resolver that you chose still sees every name.

> **tip:** Defender's trade-off: encrypted DNS removes a signal that security teams relied on (plaintext DNS on port 53). The usual answer has two parts. Point managed devices at the organisation's own resolver over DoT or DoH, and keep the logs there. Treat DNS traffic to unexpected outside resolvers as worth investigating.

**DNS tunnelling.** DNS is allowed almost everywhere, so attackers hide data in it. MITRE ATT&CK is a public catalogue of attacker techniques, run by the non-profit MITRE. It lists DNS tunnelling as technique T1071.004: "Commands to the remote system, and often the results of those commands, will be embedded within the protocol traffic".

The pattern works like this. Malware encodes stolen data into the leftmost label of a name under a domain that the attacker controls, for example `mzxw6ytboi2dcmrtgq3tmnzy.t.example.net`. The resolver dutifully forwards the query to the attacker's authoritative server. That server decodes the label and answers with commands, often in TXT records.

MITRE suggests these detections: "high volume, long subdomain lengths, encoded payload patterns", queries from processes that do not normally do DNS, and infrequent but regular beacons.

```
{"ts":1700000000.11,"id.orig_h":"10.0.4.17","id.resp_h":"10.0.0.53","proto":"udp",
 "query":"www.example.com","qtype_name":"A","rcode_name":"NOERROR"}
{"ts":1700000060.12,"id.orig_h":"10.0.4.17","id.resp_h":"10.0.0.53","proto":"udp",
 "query":"mzxw6ytboi2dcmrtgq3tmnzy.t.example.net","qtype_name":"TXT","rcode_name":"NOERROR"}
{"ts":1700000120.12,"id.orig_h":"10.0.4.17","id.resp_h":"10.0.0.53","proto":"udp",
 "query":"gezdgnbvgy3tqojqgezdgnbv.t.example.net","qtype_name":"TXT","rcode_name":"NOERROR"}
```
*Illustrative dns.log lines in JSON from Zeek, an open-source network monitor that turns traffic into logs (lessons 14 and 17 cover it). Field names come from Zeek's documentation; values are invented. Note the 60-second spacing, the TXT type, and the long random-looking first label under one domain.*

```
import math
from collections import Counter

def entropy(s):
    """Shannon entropy in bits per character: how unpredictable the text is."""
    n = len(s)
    return 0.0 - sum(c / n * math.log2(c / n) for c in Counter(s).values())

def score(query):
    first = query.split(".")[0]
    return len(query), len(first), round(entropy(first), 2)

for q in ["www.example.com", "login.example.net",
          "mzxw6ytboi2dcmrtgq3tmnzy.t.example.net"]:
    print(q, score(q))
# www.example.com (15, 3, 0.0)
# login.example.net (17, 5, 2.32)
# mzxw6ytboi2dcmrtgq3tmnzy.t.example.net (38, 24, 4.02)
```
*Two classic features: the length of the first label and its character entropy. Real detections combine them with volume per domain and per host. The reason is that CDNs also use long, random-looking names.*

**Animation: First-label length and entropy: normal names vs a tunnel**
1. Length of the leftmost label in characters. Ordinary hostnames are short words; tunnel labels are packed with encoded data (24 characters here, and often far longer).
2. Entropy in bits per character, computed by the script above. Encoded data looks random (3.5 to 4.0 here); words repeat letters.

```
alert dns $HOME_NET any -> any any (msg:"Possible DNS tunnelling: very long query name"; dns.query; bsize:>60; threshold: type both, track by_src, count 20, seconds 300; classtype:policy-violation; sid:1000101; rev:1;)
```
*A Suricata rule. Suricata is an open-source intrusion detection engine (lesson 17); dns.query, bsize and threshold are keywords from its documentation. The rule alerts once per source when a host sends 20 or more queries longer than 60 bytes within five minutes. Tune the thresholds for each network.*

**Quiz:** A site's zone is DNSSEC-signed, and your resolver validates. An attacker on the café Wi-Fi can read your DNS traffic. Which statement is true?
A. DNSSEC hides your queries from the attacker
B. Nothing is protected without DoH
C. The attacker can forge answers as long as the query ID matches
D. The attacker can read which names you look up but cannot get a forged answer accepted for that signed zone

*Answer:* D. The attacker can read which names you look up but cannot get a forged answer accepted for that signed zone. DNSSEC gives integrity and origin authentication, not confidentiality. Forged answers fail validation, but the questions are still visible. Hiding the questions is the job of DoT or DoH between you and the resolver.

**Quiz:** Which pattern in DNS logs most suggests tunnelling rather than normal browsing?
A. Many A queries for popular sites during working hours
B. Queries for the company's own domain
C. A few NXDOMAIN answers for typos
D. One host sending a steady stream of TXT queries with long, high-entropy first labels under the same unfamiliar domain

*Answer:* D. One host sending a steady stream of TXT queries with long, high-entropy first labels under the same unfamiliar domain. A tunnel needs many queries to move data, all under one domain that the attacker controls. It uses encoded labels, and it often uses TXT records for replies. Ordinary browsing spreads over many domains with short, word-like labels.

## Lesson 8: BGP hijacks and route leaks: the MyEtherWallet case

Recall from the prerequisite: networks called **autonomous systems** (ASes) tell each other which address blocks (prefixes) they can reach. Each AS has a number, such as AS16509. ASes use **BGP** (Border Gateway Protocol) for these announcements. Routers prefer the most specific matching prefix. Nothing in BGP itself checks that an AS has the right to announce what it announces.

Two kinds of incident follow:
- A **hijack**: an AS announces a prefix that it does not hold. It announces either the same prefix as the owner or a more specific one. A more specific prefix wins everywhere that networks accept it, as YouTube learned in 2008.
- A **route leak**: [RFC 7908](https://www.rfc-editor.org/rfc/rfc7908) defines it as "the propagation of routing announcement(s) beyond their intended scope". For example, a customer passes routes that it learned from one provider to another provider. RFC 9234 notes that leaks "are usually the result of misconfigured or absent BGP route filtering".

The Pakistan Telecom case was both: a hijack meant for domestic use that leaked to the world.

**Case: Amazon Route 53 and MyEtherWallet, 24 April 2018.** Louis Poinsignon of Cloudflare reconstructed the incident from Cloudflare's route collectors. Between about 11:05 and 12:55 UTC (other monitors saw it until 13:03), eNet Inc (AS10297) announced five /24 prefixes inside Amazon's (AS16509) address space. The provider eNet is based in Columbus, Ohio. Hurricane Electric (AS6939), a large transit network that eNet forwarded the prefixes to, passed them on.

Those addresses, such as `205.251.192.0/24`, belong to **Route 53**, Amazon's authoritative DNS service.

Any resolver whose network accepted the route sent its Route 53 questions to the attacker's server. That server answered only for `myetherwallet.com`, a web wallet for the Ethereum cryptocurrency. Its answers gave addresses at a Russian hosting provider. Other names got errors (SERVFAIL).

Cloudflare's own public resolver 1.1.1.1 was poisoned in cities including Chicago, Sydney and Manila. Users did not need to accept the bad route themselves. They only needed to use a resolver that had accepted it.

**Animation: Route 53 hijack: routing, then DNS, then the browser**
1. Normally resolvers reach Route 53's name servers at Amazon, which answer for thousands of customer domains.
2. 11:05 UTC: eNet announces more-specific /24s of Route 53's space; Hurricane Electric propagates them. Where accepted, they beat Amazon's routes.
3. Those resolvers now send Route 53 questions to the impostor. It answers myetherwallet.com with an attacker IP and caches it in the resolver.
4. Users of those resolvers reach the phishing copy. Its certificate was self-signed, so browsers warned. Users who clicked through sent their credentials; the attacker used them to take Ethereum.

**Defender's view.** Cloudflare's write-up concludes that each of three layers could have stopped the attack:

1. **Routing:** the other providers that eNet used (CenturyLink, Cogent and NTT) did not seem to accept the route. Cloudflare says that filters were possibly the reason. Filters that check customer announcements against registry data, and RPKI (next lesson), stop most such routes.
2. **DNS:** if the zone had been DNSSEC-signed and resolvers had validated, the forged answers would have failed.
3. **TLS:** the browser warning was correct. HSTS (HTTP Strict Transport Security) is a header with which a site tells browsers to reach it only over HTTPS. Per RFC 6797, browsers must then fail certificate errors with "no user recourse". Some browsers already held the policy from an earlier visit or a built-in preload list. Those browsers would have refused to continue.

**Detection:** routing changes are public. Route collectors (Cloudflare's, RIPE NCC's RIS) record every announcement. So an operator can get an alert within minutes when anyone else originates their prefixes or announces more specifics of them.

> **warn:** A BGP hijack does not need to touch your servers or your users' networks. The hijack moves traffic somewhere else on the internet. There, your TLS certificate, DNSSEC signatures and user training are the remaining defences.

**Quiz:** An AS announces 205.251.192.0/24, and the owner announces 205.251.192.0/23. Where networks accept the /24, which route wins, and why?
A. The /24, because routers choose the longest (most specific) matching prefix
B. Neither: routers drop overlapping prefixes
C. Whichever has the shorter AS path
D. The /23, because it was announced first

*Answer:* A. The /24, because routers choose the longest (most specific) matching prefix. Routers apply longest prefix match before any BGP preference between routes. A /24 is more specific than a /23, so destinations inside the /24 follow the /24. AS path length decides only between announcements of the same prefix.

**Quiz:** Some MyEtherWallet users used a resolver whose network had NOT accepted the bad route. Were those users affected?
A. Affected because Route 53 was offline everywhere
B. Not affected: their resolver still reached Amazon's real name servers
C. Affected only if they used DNS over HTTPS
D. Also affected, because the hijack changed the domain's registration

*Answer:* B. Not affected: their resolver still reached Amazon's real name servers. The hijack diverted traffic only in networks that accepted the more-specific routes. Cloudflare saw 1.1.1.1 poisoned in some cities and working normally in the rest of the world. That is why the impact had a geography.

## Lesson 9: RPKI and route origin validation

The fix for "anyone can announce anything" lets address holders publish who may announce their addresses, in a way that others can verify. That system is the **RPKI** (Resource Public Key Infrastructure, RFC 6480). The RPKI is a hierarchy of certificates that attest who holds which IP blocks and AS numbers. Its roots are the regional internet registries that hand out addresses.

The holder then signs a **ROA** (Route Origin Authorization): "an explicit authorization by an address holder that a given AS is permitted to originate routes to a set of addresses". A ROA names a prefix, an origin AS, and a **maxLength**. The maxLength is the longest (most specific) prefix length that the AS may announce within the prefix.

**Route origin validation** (ROV, RFC 6811) is what routers do with ROAs. Validators download and check the signed objects. Then they give routers a list of **VRPs** (Validated ROA Payloads: prefix, max length, origin AS). For each route, the router asks two questions, in RFC 6811's terms:

- Is the route's prefix **covered** by a VRP (equal to it or more specific)?
- Is the route **matched**? Matched means covered, with a prefix length no more than the VRP's maxLength, and with an origin AS equal to the VRP's AS. The origin AS is the last AS in the route's path.

The result is one of three states:
- **Valid**: at least one VRP matches.
- **Invalid**: some VRP covers the route, but none matches.
- **NotFound**: no VRP covers the route.

Networks that do ROV typically drop Invalid routes. RFC 6811 leaves that choice as local policy.

**Animation: Route origin validation, step by step (RFC 6811 logic)**
1. Two illustrative VRPs. These are not real ROAs from the 2008 or 2018 incidents; they show what such records would have done.
2. The owner's own /21 from AS16509: covered by the first VRP, length 21 within maxLength 21, origin matches.
3. A /24 from AS10297: covered (inside the /21), but too specific for maxLength 21 and from the wrong AS. Covered but not matched means Invalid.
4. Pakistan Telecom's 2008 /24 from AS17557: covered by YouTube's VRP, wrong origin AS. Invalid, and dropped by any network doing ROV.
5. The same /24 from YouTube's own AS is Valid because maxLength 24 allows it, so the owner could have answered with a /24 of its own.
6. No VRP covers this prefix, so ROV has no opinion: NotFound. Most routes on the internet were in this state before ROAs became common.

**Limits, stated by RFC 6811 itself.** ROV checks only the *origin*. An attacker can "prepend the 'valid' source AS to a forged BGP route announcement". The result is a fake path that ends in the right AS. ROV "does not protect against 'AS-in-the-middle attacks' or provide any path validation". It "should be thought of more as a protection against misconfiguration than as true 'security' in the strong sense".

That protection is still a great deal. Most famous incidents, including both cases above, were wrong-origin announcements.

Two practical rules follow:
1. Set maxLength no longer than the prefixes that you announce in practice. A generous maxLength lets a forged-origin attacker announce a more specific prefix that still validates. RFC 9319, a 2022 Best Current Practice, says operators "SHOULD avoid using the maxLength attribute" unless they need it.
2. Remember that ROV protects only through the networks that do it. Cloudflare's [Is BGP safe yet?](https://isbgpsafeyet.com/) page tests whether your own provider drops Invalid routes.

**Route leaks need a different tool**, because a leaked route usually has the correct origin. RFC 9234 (2022) has neighbours agree on their relationship in the BGP OPEN message (provider, customer, peer, and so on). It also adds an **OTC** (Only to Customer) attribute that marks routes, "allowing both prevention and detection of route leaks".

MANRS (Mutually Agreed Norms for Routing Security) is an industry initiative. It asks operators for the basics:
- Filter customer announcements.
- Prevent spoofed source addresses.
- Coordinate with each other.
- Publish routing data such as ROAs.

For paths, the IETF is standardising ASPA (Autonomous System Provider Authorization). ASPA records are signed lists of each AS's upstream providers. They let routers spot leaks and forged paths. As of late 2026, ASPA is still an Internet-Draft.

> **key:** RPKI answers the question 'may this AS originate this prefix?'. RPKI turns the most common hijack, a wrong origin or an unexpected more specific, into an Invalid route. Validating networks drop Invalid routes. RPKI does not validate paths or stop leaks with the correct origin.

**Quiz:** A ROA says 203.0.113.0/24, maxLength 24, AS64500. A route for 203.0.113.0/25 arrives with origin AS64500. What is the route's ROV state?
A. Valid, because the origin AS matches
B. Valid, because /25 is inside /24
C. NotFound, because no ROA has exactly that prefix
D. Invalid, because the /25 is covered by the ROA but longer than its maxLength

*Answer:* D. Invalid, because the /25 is covered by the ROA but longer than its maxLength. The /25 is covered, because it is inside the /24. It is not matched, because 25 is more than maxLength 24. Covered and not matched is Invalid, even with the right origin. This rule stops anyone, including a misconfigured owner, from announcing unexpected more specifics.

**Quiz:** Why does RFC 6811 call origin validation mainly protection against misconfiguration?
A. Because a deliberate attacker can forge a path ending in the authorised origin AS, which ROV accepts
B. Because ROAs are unsigned
C. Because ROV only works for IPv6
D. Because routers ignore Invalid routes by default

*Answer:* A. Because a deliberate attacker can forge a path ending in the authorised origin AS, which ROV accepts. ROV checks the last AS in the path and nothing else. A careful attacker appends the legitimate origin to their announcement. Accidental hijacks, such as the 2008 YouTube event, carry the wrong origin, so ROV catches them.

## Lesson 10: SYN floods and SYN cookies

Recall the TCP three-way handshake:
1. The client sends SYN.
2. The server answers SYN-ACK and waits.
3. The client finishes with ACK.

While the server waits, it holds a record of the half-open connection. The record is part of what RFC 9293 calls a TCB (Transmission Control Block). A **SYN flood** fills the space for those records.

Here is a tiny example. A server keeps at most 4 half-open connections per listening port. It forgets one after 75 seconds without an ACK. Four forged SYNs every 75 seconds keep the server full. So the server turns away every real client.

**History** comes from RFC 4987, "TCP SYN Flooding Attacks and Common Mitigations" (2007). The weakness "was discovered as early as 1994 by Bill Cheswick and Steve Bellovin". They removed a paragraph about it from their book on firewalls. Phrack Magazine, an online hacker magazine, made the attack public in 1996 with working code. By September 1996, an attack on an ISP's mail servers "caused well-publicized outages", and CERT issued advisory CA-96.21. The attack was serious because it "targets end-host resources, which require fewer packets to deplete".

**Mechanism:** the attacker sends SYNs fast enough to keep the **backlog** full. The backlog is the queue of half-open connections for a port. The SYNs usually come from spoofed source addresses that will never answer the SYN-ACK.

RFC 4987 notes that typical defaults then were "a half-dozen to several dozen" entries. Servers used timers such as 75 seconds before they reclaimed an entry. Linux's `tcp_max_syn_backlog` is at least 128 and grows with memory.

**Animation: A 4-slot backlog held full by forged SYNs (toy numbers)**
1. Simplified: 4 slots, 75-second timeout. At t=0 four forged SYNs arrive. The server answers each to a spoofed address that never replies.
2. At t=30 a real client sends SYN. Every slot is taken, so it is dropped. It retries, and is dropped again.
3. At t=75 slots expire, and the attacker refills them at once. Four packets per 75 seconds hold the port shut: the attack needs almost no bandwidth.

Scale the toy up. A 128-entry backlog with a 75-second timer stays full with only about 128 / 75, or 1.7 SYNs per second. Bigger backlogs and shorter timers help a little (RFC 4987 discusses both). But the real fix removes the state altogether.

**SYN cookies** "allocate no state at all" for half-open connections. The idea is credited to the cryptographer Daniel J. Bernstein. RFC 4987 points to Bernstein's site as the best reference. The server encodes what it needs into the initial sequence number of its SYN-ACK. RFC 4987's appendix describes one layout of the 32 bits:
- The top 5 bits come from a counter that ticks every 64 seconds.
- 3 bits pick one of 8 common MSS values. MSS (Maximum Segment Size) is the largest chunk that the client accepts.
- 24 bits come from a secret function of the addresses, ports and counter.

A real client's ACK echoes that number plus one. So the server can recompute and check the number, and then create the connection.

**Animation: Making and checking a SYN cookie (simplified from RFC 4987)**
1. A SYN arrives. Instead of storing anything, the server computes a cookie from the connection's addresses and a secret.
2. Top 5 bits: time counter. Next 3: MSS index. Low 24: keyed hash. RFC 4987 also XORs in the client's own ISN. This number becomes the SYN-ACK's sequence number; no state is kept.
3. Only a client that really received the SYN-ACK can send ACK = cookie + 1. The server undoes the XOR and splits the fields.
4. Old counters are rejected (a cookie is valid for about two minutes), then the hash is recomputed. A spoofed SYN never produces an ACK, so it costs the server nothing.

**The price.** Only a few bits fit, so the server may lose options such as window scaling. RFC 4987 calls the loss of window scaling "the largest price". So Linux uses cookies as a fallback. Its `tcp_syncookies` [setting](https://docs.kernel.org/networking/ip-sysctl.html) defaults to 1, meaning "send out syncookies when the syn backlog queue of a socket overflows". The kernel documentation warns that cookies "MUST NOT be used to help highly loaded servers" cope with legitimate load.

**Defender's view.** On the host, look for two signs:
- a large and growing count of connections in SYN-RECV state
- kernel log warnings about possible SYN flooding

On the network, look for many SYNs to one destination port from many sources, with the handshake never completed. Zeek's `conn.log` has a history field that uses upper case for the originator and lower case for the responder. In that field, such connections show `Sh` (SYN, then the server's SYN-ACK) and never the client's ACK. Mirai's attacks on Dyn in 2016 (lesson 13) were largely SYN floods on DNS port 53.

```
# Linux: check the setting (1 = cookies when the backlog overflows)
sysctl net.ipv4.tcp_syncookies
# Count half-open connections right now
ss -Hn state syn-recv | wc -l

# Suricata: many SYNs to one of our hosts in a short time (tune count and seconds)
alert tcp any any -> $HOME_NET any (msg:"Possible SYN flood"; flow:stateless; flags:S,12; threshold: type both, track by_dst, count 5000, seconds 10; classtype:attempted-dos; sid:1000102; rev:1;)
```
*Run the first two commands on your own Linux machine. The rule's flags:S,12 matches SYN without ACK. It ignores the two bits that ECN (Explicit Congestion Notification) uses, CWR and ECE, as in Suricata's documentation examples.*

> **key:** A SYN flood attacks memory, not bandwidth. A few packets per second can hold a backlog full. SYN cookies move the half-open state into the sequence number that the client must echo. So spoofed SYNs cost the server almost nothing.

**Quiz:** Why do SYN floods usually use spoofed source addresses, and why does that matter for SYN cookies?
A. Spoofed sources never send the final ACK, so their entries sit in the backlog; with cookies there is no entry, and no ACK means no work
B. Spoofing makes packets smaller; cookies need small packets
C. Spoofed addresses bypass the firewall; cookies re-enable it
D. Spoofing is required by TCP; cookies remove the requirement

*Answer:* A. Spoofed sources never send the final ACK, so their entries sit in the backlog; with cookies there is no entry, and no ACK means no work. The flood works because each SYN creates state that waits for an ACK that never comes. SYN cookies create no state. Only a correct ACK creates a connection. A spoofing attacker never sees the SYN-ACK, so they cannot compute that ACK.

**Quiz:** A server enables SYN cookies permanently (Linux setting 2) to improve performance under normal heavy load. What does the kernel documentation say about this choice?
A. It disables the three-way handshake
B. It has no side effects
C. It is wrong: cookies are a fallback; they lose TCP extensions and can degrade service, so tune the backlog for real load instead
D. It is the recommended setting for busy servers

*Answer:* C. It is wrong: cookies are a fallback; they lose TCP extensions and can degrade service, so tune the backlog for real load instead. The documentation says that syncookies must not be used to help highly loaded servers handle legal connection rates. The reason is that cookies do not allow TCP extensions. Setting 2 exists to test the effect of cookies, not as a tuning setting.

## Lesson 11: RST injection and the history of TCP session hijacking

SYN floods stop new connections. Other attacks target connections that already exist. RFC 5961 (2010) lists what an off-path attacker can inject into someone else's TCP connection. First, the attacker must make the receiver accept a forged segment. Then it can inject one of three things:

- a **RST**, to tear the connection down
- a **SYN**, to make the receiver think its peer restarted
- **data**, to corrupt the stream

The receiver accepts a forged segment only if two things are right. The segment needs the right 4-tuple: both addresses and ports. Under the original 1981 TCP rules, it also needs a sequence number anywhere inside the receiver's current **window**. The window is the range of byte numbers that the receiver is ready to accept.

RFC 5961 points out that long-lived connections with predictable ports make the 4-tuple easy to guess. Its example is BGP sessions between routers.

**The arithmetic.** Sequence numbers are 32 bits, so there are about 4.29 billion values. If the receiver accepts any value inside a 65,535-byte window, the attacker steps through the space one window at a time. $2^{32} / 65{,}535 \approx 65{,}537$ forged RSTs cover every possibility, and half that number is enough on average. At 10,000 packets per second, the attack takes under 7 seconds. RFC 5961 notes default windows of "32,768 or 65,535 depending upon the operating system", and bigger windows make the attack cheaper.

**The fix (RFC 5961 section 3).** The receiver resets only if the sequence number *exactly* equals the next expected one. If the number is inside the window but not exact, the receiver drops the segment and sends a **challenge ACK** with the real expected number. A real peer that did mean to reset replies with an exact RST, but a blind attacker never sees the challenge. The attacker now needs the exact value: $2^{31}$ tries on average, about 2.5 days at the same rate.

SYNs that arrive on an open connection get the same challenge treatment.

**Animation: Forged RSTs needed to cover the sequence space**
1. Old rules: one forged RST per window-sized step. A 65,535-byte window needs about 65,537 packets to cover all 2^32 numbers, and larger windows need fewer.
2. RFC 5961: only an exact match resets; in-window guesses get a challenge ACK. The space to cover is the full 2^32 whatever the window size.

**Animation: A blind RST meets a challenge ACK**
1. Routers A and B hold a long-lived BGP session over TCP. B next expects sequence number 5,000,000 from A.
2. The attacker spoofs A's address and sends RSTs with guessed sequence numbers. Most land outside the window and are silently dropped.
3. One guess lands inside the window but is not exact. Old TCP would tear the session down here.
4. RFC 5961 behaviour: B sends a challenge ACK to the real A, saying 'I expect 5,000,000', and drops the RST.
5. A never sent a RST, so it simply carries on. The session survives, and the attacker never saw the challenge.

**Session hijacking, the history.** To forge a whole connection, an attacker must predict the server's initial sequence number (ISN). The client must acknowledge the ISN without seeing it. RFC 6528 (2012) tells the story.

In 1985, Robert Morris described the attack in the AT&T Bell Laboratories report "A Weakness in the 4.2BSD UNIX TCP/IP Software". In the attack, "the attacker gags a host trusted by the target, impersonates the IP address of the trusted host". The attacker then "completes the three-way handshake based on its guess at the next ISN".

Together with address-based trust, the attack let attackers run commands. For example, the old Unix `rsh` commands accepted logins because of the source IP alone. The "exploitation was widely publicized about 10 years later", in 1995. In that year, Tsutomu Shimomura, a security researcher, posted technical details of such an attack to the USENET discussion system.

The root cause was the ISN generator in the original TCP specification. The generator was a global counter "incremented by 1 roughly every 4 microseconds". After one probe connection, the next ISN was trivial to predict.

```
import hashlib, os, time

SECRET = os.urandom(16)          # chosen at boot, never revealed

def isn(local_ip, local_port, remote_ip, remote_port):
    """RFC 6528: ISN = M + F(4-tuple, secret key).
    M is a 4-microsecond timer, so numbers still increase over time;
    F is a keyed hash, so each connection's numbers start somewhere secret."""
    m = int(time.monotonic() * 1_000_000) // 4
    f = hashlib.sha256(f"{local_ip}{local_port}{remote_ip}{remote_port}".encode()
                       + SECRET).digest()
    return (m + int.from_bytes(f[:4], "big")) % 2**32

print(isn("192.0.2.10", 22, "198.51.100.7", 50001))
print(isn("192.0.2.10", 22, "198.51.100.7", 50002))  # unrelated value
```
*RFC 6528's design, simplified. RFC 6528 suggests a hash such as MD5 of the 4-tuple and key, and we use SHA-256 here. The ISN of your own connection tells you nothing about the ISN of another 4-tuple.*

**What is left today.** Off-path guessing is hard because of random ISNs, random client ports and RFC 5961. An *on-path* attacker needs no guessing at all. The attacker sees the numbers and can inject or reset at will. RFC 6528 states plainly that "the proper solution for these attacks is cryptographic authentication".

TLS and SSH protect the *content*: injected data fails their integrity check. But TLS and SSH run on top of TCP, so they cannot authenticate TCP's own control bits. A forged RST can still end a TLS connection. So long-lived router sessions use TCP-level options that authenticate segments. RFC 5961 mentions TCP MD5 signatures (RFC 2385). TCP-AO, the TCP Authentication Option (RFC 5925), has since replaced them.

Even the fix needed a fix. Linux capped challenge ACKs with one global counter. That counter let an off-path attacker infer and hijack connections (CVE-2016-5696, fixed in Linux 4.7).

**Defender's view:** watch for these signs.
- bursts of RSTs or challenge ACKs
- BGP sessions that flap for no operational reason
- router counters for TCP segments with bad sequence numbers

> **warn:** Address-based trust is the real bug behind classic hijacking. Some systems grant access because a packet claims a source IP. Examples are old rsh, IP allow lists alone, and zone transfers allowed by address. These systems rely on something that an attacker can forge. Use cryptographic authentication.

**Quiz:** Under the original TCP rules, an off-path attacker targets a session with a 65,535-byte window. About how many forged RSTs does the attacker need to be sure of a hit inside the window?
A. 65,535 squared
B. Exactly 1, if the 4-tuple is right
C. About 65,537
D. 2^32, about 4.3 billion

*Answer:* C. About 65,537. The receiver accepts any value inside the window. So the attacker steps by the window size and covers the 2^32 space in 2^32 / 65,535, about 65,537 packets. RFC 5961's exact-match rule removes the window from the calculation. The attacker must then cover the full 2^32 space.

**Quiz:** A company runs SSH everywhere. An attacker gets on-path between two servers. Which attack still works?
A. Tearing the connection down with a forged TCP RST
B. Reading the SSH session's commands
C. Injecting commands into the SSH stream
D. Predicting the SSH host key

*Answer:* A. Tearing the connection down with a forged TCP RST. SSH encrypts and authenticates its stream, so reading and injection fail. TCP's control bits sit below SSH, and SSH does not authenticate them. An on-path attacker also sees the exact sequence numbers. So a forged RST still resets the connection.

## Lesson 12: DDoS: three classes, and the maths of amplification

A **denial of service** (DoS) attack makes a service unavailable to its real users. A **distributed** DoS (DDoS) attack uses many machines, often a botnet (a group of hacked devices that an attacker controls). Engineers sort floods by the resource they exhaust:

- **Volumetric:** fill the network links with more bits than they carry (UDP floods, reflection and amplification).
- **Protocol, or state exhaustion:** use up the tables that servers, firewalls or load balancers keep (SYN floods, ACK floods).
- **Application layer:** send requests that are expensive to answer (HTTP floods). These requests are usually small and hard to tell apart from real users.

Antonakakis and colleagues studied the Mirai botnet (USENIX Security 2017). They classified the 15,194 attack commands that Mirai's operators issued between September 2016 and February 2017 in exactly this way. They found the three classes "equally prevalent".

**Animation: Mirai's 15,194 attack commands by class (USENIX Security 2017)**
1. Application-layer commands in the paper's Table 9: HTTP, DNS, GRE (Generic Routing Encapsulation, a tunnelling protocol) and VSE floods, which the paper ties to Valve's Steam game servers. 5,274 in total.
2. Volumetric (UDP and plain UDP floods): 4,982. TCP state exhaustion (SYN, ACK and ACK-STOMP floods): 4,938. Sums computed from the paper's Table 9.

**Reflection and amplification.** Recall from the prerequisite: a UDP request is a complete transaction. So an attacker can forge the victim's address as the source. The server, called the **reflector**, then sends its answer to the victim. If the answer is much bigger than the question, the reflector is also an **amplifier**.

CISA (the US Cybersecurity and Infrastructure Security Agency) measures amplification with the **bandwidth amplification factor** (BAF). CISA credits researcher Christian Rossow for this measure. The BAF is "the number of UDP payload bytes that an amplifier sends to answer a request, compared to the number of UDP payload bytes of the request".

$$
\text{BAF} = \frac{\text{response payload bytes}}{\text{request payload bytes}} \qquad \text{attacker bandwidth} = \frac{\text{bandwidth at victim}}{\text{BAF}}
$$
*The second formula shows the attacker's economics. Divide the flood you want by the BAF. The result is the spoofed traffic that you must send.*

```
def baf(request_bytes, response_bytes):
    return response_bytes / request_bytes

# Cloudflare's memcached measurement: a 15-byte request, a 750 kB answer
print(baf(15, 750 * 1024))                    # 51200.0

target_bps = 1.35e12                          # GitHub's 2018 peak, bits/s
for name, factor in [("DNS", 54), ("SSDP", 30.8), ("CharGEN", 358.8),
                     ("NTP", 556.9), ("memcached", 51200)]:
    print(f"{name:10s} needs {target_bps / factor / 1e9:8.3f} Gbit/s of spoofed requests")
# abbreviated: DNS 25.000 | SSDP 43.831 | CharGEN 3.763 | NTP 2.424 | memcached 0.026

print(1.35e12 / 8 / 126.9e6)                  # about 1330 bytes per packet
```
*BAF values are from CISA's table: DNS up to 54; SSDP (Simple Service Discovery Protocol) 30.8; CharGEN (Character Generator Protocol) 358.8; NTP (Network Time Protocol) 556.9. The memcached figure is Cloudflare's, which counts 750 kB as 768,000 bytes. The last line uses GitHub's reported peak rates.*

**Animation: Spoofed traffic needed for a 1.35 Tbps flood, by reflector**
1. Even DNS, the classic amplifier, needs 25 Gbit/s of spoofed queries to produce 1.35 Tbps at the victim.
2. NTP and CharGEN cut that to a few Gbit/s. memcached needs about 26 Mbit/s, roughly one home connection's upload. That is why the 2018 attacks were sudden and huge.

**Case: GitHub, 28 February 2018, from the defender's chair.** GitHub's incident report gives the timeline. At 17:21 UTC, monitoring "detected an anomaly in the ratio of ingress to egress traffic". Far more bytes came in than went out. That shape is the opposite of a web service's normal shape.

Inbound transit passed 100 Gbps in one facility. So at 17:26, engineers withdrew GitHub's BGP announcements from its transit providers. They announced GitHub's network (AS36459) only through Akamai, a provider with far more edge capacity. Akamai's access control lists dropped the attack.

GitHub reported full recovery at 17:30. The attack "originated from over a thousand different autonomous systems (ASNs) across tens of thousands of unique endpoints". The attack peaked at 1.35 Tbps and 126.9 million packets per second. That is about 1,330 bytes per packet: large reflected responses, not small requests.

**Animation: GitHub, 28 February 2018 (minutes after 17:00 UTC)**
1. 17:21: the flood arrives. Monitoring flags the ingress to egress ratio and pages the on-call engineer. The site is unavailable.
2. 17:26: GitHub announces its prefixes only via Akamai, which scrubs the attack at its edge. Service is intermittent while routes converge.
3. 17:30: full recovery. 17:34: routes to internet exchanges withdrawn to shift 40 Gbps more. A second 400 Gbps spike came a little after 18:00, already absorbed.

**Defences, layer by layer.**
- **Remove the amplifiers.** [memcached 1.5.6](https://github.com/memcached/memcached/wiki/ReleaseNotes156) came out the day before, and it "primarily disables the UDP protocol by default". Nothing that answers UDP should face the internet without a reason.
- **Stop spoofing at the source.** BCP 38 (RFC 2827) describes ingress filtering. Providers drop packets whose source address could not come from the customer that sent them. Without spoofing, there is no reflection.

- **Absorb and scrub.** A **scrubbing** service (Akamai for GitHub) attracts the traffic through BGP, filters it, and forwards the clean part. **Anycast** means one address announced from many sites ([RFC 4786](https://www.rfc-editor.org/rfc/rfc4786)). Anycast spreads a flood across all the sites, and each site "can act as a sink for attack traffic" from its region.
- **Detect.** CISA advises alerting on "abnormally large responses to a particular IP address". CISA also advises alerting on large UDP packets to high ports, and on UDP traffic with no matching request.

```
alert udp any 11211 -> $HOME_NET any (msg:"Possible memcached reflection toward us"; dsize:>1000; threshold: type both, track by_dst, count 100, seconds 10; classtype:attempted-dos; sid:1000103; rev:1;)
```
*Suricata: the rule matches large UDP payloads from source port 11211 to our hosts. It alerts once per destination when 100 arrive within 10 seconds. We never asked these servers anything, and that is the signature of reflection.*

**Quiz:** A protocol's response is 30 times its request. An attacker wants 300 Gbit/s at the victim. How much spoofed request traffic must they send, and to where?
A. 9,000 Gbit/s, to the reflectors
B. 300 Gbit/s, to the victim
C. 10 Gbit/s, to the victim, with the reflectors' addresses as source
D. 10 Gbit/s, to the reflectors, with the victim's address as source

*Answer:* D. 10 Gbit/s, to the reflectors, with the victim's address as source. Attacker bandwidth is victim bandwidth divided by BAF: 300 / 30 = 10 Gbit/s. The requests go to the reflectors. The attacker forges them to look as if the victim sent them, so the large answers land on the victim.

**Quiz:** At 17:26 GitHub withdrew its BGP announcements from its transit providers and announced its prefixes only through Akamai. Why did that relieve GitHub's own links?
A. It changed GitHub's IP addresses, so the reflectors lost their target
B. BGP withdrawal blocks UDP traffic everywhere on the internet
C. Traffic for GitHub's prefixes now followed routes into Akamai's much larger edge, where filters dropped the flood before it reached GitHub
D. Akamai asked the memcached servers to stop answering

*Answer:* C. Traffic for GitHub's prefixes now followed routes into Akamai's much larger edge, where filters dropped the flood before it reached GitHub. BGP decides which networks carry traffic toward a prefix. With announcements only through Akamai, every packet for GitHub entered through Akamai, attack traffic included. Akamai's capacity absorbed 1.35 Tbps, and its access control lists dropped the memcached responses. The addresses and the reflectors did not change.

## Lesson 13: Flooding DNS and HTTP/2: Dyn 2016 and Rapid Reset 2023

Two record-setting attacks show where floods hurt most. One hit a shared dependency. The other used the cost asymmetry inside a protocol.

**Case: Dyn, 21 October 2016.** Dyn was a managed DNS provider. Its servers answered as the authoritative name servers for many companies' domains.

The prerequisite introduced Mirai, the botnet of hacked cameras and routers. The USENIX Security 2017 study of Mirai rebuilds the Dyn day from the botnet's own commands: "23 attack commands that targeted Dyn infrastructure, from 11:07 to 16:55 UTC".

The first 21 commands were short SYN floods on DNS port 53, about 25 seconds each, with a few ACK and GRE floods. Sustained 1-hour and 5-hour SYN floods on TCP port 53 followed. Name resolution failed for Dyn's customers, including Amazon, GitHub, Netflix, PayPal, Reddit and Twitter. But the customers' own servers were fine.

**Animation: Mirai commands against Dyn, 21 October 2016 (hours UTC)**
1. From 11:07 UTC: 21 short bursts, about 25 seconds each, mostly SYN floods on port 53 (drawn as one block).
2. Then sustained 1-hour and 5-hour SYN floods on TCP/53. Exact start times are simplified here; the commands end by 16:55.
3. At 22:17 UTC a final 10-hour attack hit Dyn and PlayStation infrastructure together, past midnight (the chart is cut at 24:00).

The paper adds two lessons. First, 107,464 addresses attacked Dyn, and 71 percent of them were also seen scanning as Mirai. So "while the attack clearly involved Mirai, there may have been other hosts involved". Second, the targets: the attacked Dyn addresses were the name servers for PlayStation's network. That fact suggests the attacker "was likely targeting gaming infrastructure that incidentally disrupted service to Dyn's broader customer base". Mirai used direct, non-reflected floods, and the number of devices alone was enough.

**Defender's view:** a domain whose names come from one DNS provider shares that provider's outages. Two measures reduce that dependency:

- Serve a zone from more than one provider. [RFC 2182](https://www.rfc-editor.org/rfc/rfc2182) asks for name servers on diverse networks, so one provider's failure cannot make them all unreachable.
- Keep record TTLs long enough that resolvers can answer from cache through a short outage. [RFC 9199](https://www.rfc-editor.org/rfc/rfc9199) cites measurements that show caching protects users through DDoS attacks.

**Case: HTTP/2 Rapid Reset, 2023 (CVE-2023-44487).** HTTP/2 (RFC 9113) carries many requests over one TCP connection as **streams**. A stream is a numbered request and response pair, interleaved with the other streams.

A server advertises how many streams may be open at once with `SETTINGS_MAX_CONCURRENT_STREAMS`. RFC 9113 recommends no fewer than 100. A client can cancel a stream at any time with a **RST_STREAM** frame, which is useful when a user leaves a page.

Google's write-up (Juho Snellman and Daniele Iamartino) explains the trick: open streams and cancel each one immediately. A cancelled stream no longer counts against the limit. So "each connection [can] have an indefinite number of requests in flight". Only bandwidth limits the requests, not round-trip time. Meanwhile, the server still allocates stream state, decompresses headers, maps the URL and may already have forwarded the request to a backend. The client pays almost nothing, and that difference is the cost asymmetry.

**Animation: Normal HTTP/2 versus Rapid Reset on one connection**
1. Normal: the client opens up to 100 streams and waits. New streams open only as responses come back, so throughput is about 100 requests per round trip.
2. Rapid Reset: the client sends a request and cancels it in the same breath. The stream closes, freeing a slot at once.
3. The proxy has already parsed and decompressed the request, and may have sent it to the backend. That work is wasted, and no response is sent back.
4. Repeat without waiting for any reply. The concurrency limit never fills, so requests per connection are bounded by bandwidth, not round trips.

**Scale.** Google reported a peak above **398 million requests per second** in August 2023. [Its largest the year before](https://cloud.google.com/blog/products/identity-security/google-cloud-mitigated-largest-ddos-attack-peaking-above-398-million-rps) was 46 million. [Cloudflare measured](https://blog.cloudflare.com/technical-breakdown-http2-rapid-reset-ddos-attack/) a little above **201 million** per second from a botnet of "merely 20,000 machines". That is about 10,050 requests per second from each machine.

**Mitigations** come from Google's analysis. Blocking individual requests is not enough: "the entire TCP connection needs to be closed when abuse is detected". The server closes the connection with a GOAWAY frame, HTTP/2's "stop opening streams" message. The server uses the form that takes effect immediately, not the slow graceful form. The server judges abuse from connection statistics, for example "more than 100 requests with more than 50% of the given requests canceled".

Servers should also close connections that try to exceed the stream limit. Cloudflare added an "IP Jail" that bars offending addresses from HTTP/2 for a while.

**Animation: Scoring an HTTP/2 connection for Rapid Reset abuse**
1. Each connection keeps counters. This is the heuristic Google describes, written as code; real servers tune the thresholds.
2. A browser that cancelled a few requests (user clicked away): 7 of 150 is under 5 percent.
3. A bot cancelling almost everything: 150 of 150 is far above half after more than 100 requests. Close the whole connection, not just the stream.
4. The non-cancelling variant opens more streams than allowed. Repeat offenders get the connection closed too, as Google recommends.

> **key:** Application-layer floods win through asymmetry. An action is cheap for the client (open and cancel a stream) but expensive for the server. Defences measure behaviour per connection and close abusive connections outright. Per-request blocking leaves the cheap channel open. The pattern recurs: MadeYouReset (CVE-2025-8671, 2025) uses malformed control frames to make the server reset streams itself.

**Quiz:** Why does a lower SETTINGS_MAX_CONCURRENT_STREAMS value not stop Rapid Reset?
A. Because RST_STREAM frames are encrypted
B. Because the limit only applies to HTTP/1.1
C. Because clients ignore the setting
D. Because cancelled streams stop counting toward the limit. The client can keep opening new ones without waiting, so bandwidth sets the request rate, not the limit

*Answer:* D. Because cancelled streams stop counting toward the limit. The client can keep opening new ones without waiting, so bandwidth sets the request rate, not the limit. The limit caps the streams that are open at one moment. When the client resets a stream immediately, the stream closes, so the attacker never reaches the cap. Cloudflare's write-up says stream concurrency on its own cannot mitigate rapid reset.

**Quiz:** Many unrelated websites failed on 21 October 2016, but their own servers were healthy. What did they have in common?
A. Dyn served their domains' authoritative DNS, so resolvers could not look up their addresses
B. They all used HTTP/2
C. They were all infected with Mirai
D. They all used the same web host

*Answer:* A. Dyn served their domains' authoritative DNS, so resolvers could not look up their addresses. Mirai flooded Dyn's DNS servers. Once cached records expired, users' resolvers could not get answers for those domains. So the sites were unreachable by name, even though they were up.

## Lesson 14: Scanning, as defenders see it

Most attacks start with **reconnaissance**: finding which addresses are alive and which ports are open. MITRE ATT&CK lists scanning of IP blocks as technique T1595.001. Such scans range "from simple pings (ICMP requests and responses) to more nuanced scans that may reveal host software/versions". Scanners probe internet-facing addresses constantly. So the defender's job is not to panic at every scan. The job is to tell background noise from attention aimed at you, and to know your own exposure first.

Tiny example: one outside address touches 1,000 ports on one of your servers in 40 seconds. Three ports answer. What do your logs show?

**What the scanner sends, and what you record.** The prerequisite showed Nmap's default **SYN scan**. Nmap sends a SYN, and the answer depends on the port:

- An open port answers SYN-ACK.
- A closed port answers RST.
- A filtered port (a firewall drops the packet silently) answers nothing.

Nmap's documentation calls the SYN scan "relatively unobtrusive and stealthy since it never completes TCP connections". But the scan is not invisible to a network sensor.

**Zeek** is a network monitor that turns traffic into structured logs. Its `conn.log` has a `conn_state` and a `history` for every connection attempt.

Zeek's reference defines the states. **S0** means "Connection attempt seen, no reply". **REJ** means "Connection attempt rejected". History letters are upper case for the originator and lower case for the responder: `S` SYN, `h` SYN-ACK, `r`/`R` RST, `a` ACK, `d` data.

- Filtered port: history `S`, state `S0`.
- Closed port: history `Sr`, state `REJ`.
- Open port probed by a SYN scan: history `ShR`. The port answered the handshake, and then the scanner abandoned it.

**Animation: Finding the scanner in conn.log records**
1. Seven records. Two sources: one touching many ports, one making ordinary HTTPS connections. Addresses are from documentation ranges.
2. For each source, collect distinct destination ports, and count attempts where the originator never sent an ACK (no 'A' in history).
3. The first source: 5 distinct ports, all 5 never completed. Closed ports (Sr), a filtered one (S), and open ones it abandoned (ShR).
4. The second: one port, full handshakes with data and clean FIN closes (ShADadFf). Normal client. Fan-out plus unfinished handshakes is the scan signature.

**Animation: Distinct destination ports per source in one hour (illustrative)**
1. Illustrative counts. Most sources touch one or two ports. Your own monitoring and authorised scanners touch many, and should be on an allow list.
2. An unknown outside host touching 1,000 ports looks just like your scanner. The difference is who it is, which is why defenders keep an inventory of authorised scanning.

**Other views of the same scan.** Firewall logs show a burst of denied packets from one source across many ports. Flow records (lesson 17) show many tiny flows of one or two packets each. An IDS (intrusion detection system, lesson 17) can count the packets, as in the rule below. Scans also come in two shapes:

- **Horizontal scans** probe one port across many hosts. Worms like Mirai do this when they hunt for Telnet.
- **Vertical scans** probe many ports on one host.

The two shapes look different. So count distinct destination hosts per source as well as distinct ports.

**Response.** For outside scans of your internet edge, mostly record and correlate. Act in these cases:

- After the scan, connections arrive at the ports that the scan found.
- A scan targets a service that you did not know was exposed.
- The source is *inside* your network. An internal host that scans its neighbours often means that the host is compromised.

```
alert tcp $EXTERNAL_NET any -> $HOME_NET any (msg:"Possible port scan: many SYNs from one source"; flow:stateless; flags:S,12; threshold: type both, track by_src, count 200, seconds 60; classtype:attempted-recon; sid:1000104; rev:1;)
```
*Suricata: the rule alerts at most once per source per minute, after the source sends 200 SYNs (without ACK) into our network. Exclude your own scanners with a pass rule or by address.*

> **tip:** Scan yourself first, with permission and on your own address space. Then compare the result to what you believe is exposed. The prerequisite's legal line applies: scanning networks that you do not own and have no written permission to test can be a crime.

**Quiz:** In conn.log you see thousands of records from one internal workstation. Each record goes to a different internal IP on port 445, and nearly all have history S and state S0. What is the most reasonable reading?
A. Normal file sharing
B. The workstation's antivirus updating
C. A horizontal scan from a possibly compromised internal host; most targets did not answer
D. A SYN flood against the workstation

*Answer:* C. A horizontal scan from a possibly compromised internal host; most targets did not answer. One source, one port, many destinations and almost no answers: this is a horizontal scan. Worms and attackers who move laterally show this pattern. The internal source makes the scan urgent, so isolate and examine the workstation.

**Quiz:** You probe a closed port and a filtered port with a SYN. How do they differ in Zeek's conn.log?
A. Closed: history S, state S0. Filtered: history Sr, state REJ.
B. Closed: history Sr, state REJ. Filtered: history S, state S0.
C. Both show ShR
D. Zeek does not log either

*Answer:* B. Closed: history Sr, state REJ. Filtered: history S, state S0.. A closed port answers with RST (lower-case r, from the responder), and Zeek records that answer as REJ. A filtered port gives no answer at all. Zeek records that silence as S0, a connection attempt with no reply.

## Lesson 15: Firewalls: stateless, stateful and application-aware

The prerequisite introduced firewalls as rule lists that allow or block traffic. NIST is the US National Institute of Standards and Technology. Its firewall guide (SP 800-41 Rev. 1) separates firewalls by how much they remember and understand. That difference decides which of this course's attacks a firewall can stop.

Tiny example: a rule set allows inbound web traffic to a server. It also allows replies to connections that the server itself started. An attacker sends a packet with only the ACK flag set, and pretends that the packet is a reply. Does the packet get through?

- **Packet filtering (stateless).** The firewall judges each packet alone, on its header: addresses, ports, protocol and flags. NIST says a packet filter does not "associate multiple requests within a single session to each other". A typical router access list is a packet filter. To allow replies, such rule sets matched any TCP packet with ACK or RST set (Cisco's `established` keyword). So the forged ACK above passes.
- **Stateful inspection.** The firewall "keeps track of each connection in a state table". The table records addresses, ports and connection state, and the firewall checks each packet against the table. NIST gives its own example: a packet may claim to be part of an established connection. The firewall accepts that packet only if the connection is in the table. So the firewall drops the forged ACK.

- **Application firewalls** add "stateful protocol analysis", which some vendors call deep packet inspection. These firewalls understand the application protocol. So they can block, for example, executable attachments or a protocol tunnelled over port 80. Some firewalls combine stateful inspection, application awareness and intrusion prevention. Vendors sell them as **next-generation firewalls** (NGFWs).

**Animation: The same four packets through a stateless and a stateful firewall**
1. Rules: allow new inbound TCP to port 443; allow replies. Four packets: a real client's SYN to 443, the server's SYN-ACK, a forged lone ACK to port 3389 (ACK*), and the real client's ACK.
2. Stateless: 'allow replies' can only be written as 'allow TCP with ACK set', so the forged ACK to 3389 passes the filter.
3. Stateful: the SYN creates a table entry; the SYN-ACK and the client's ACK match it. The forged ACK matches no entry and is dropped as invalid.

```
table inet firewall {
    chain inbound {
        # By default, drop all traffic unless a rule below accepts it
        type filter hook input priority 0; policy drop;

        # Stateful core: replies to known connections pass, junk is dropped
        ct state vmap { established : accept, related : accept, invalid : drop }

        iifname lo accept                     # loopback
        icmpv6 type { nd-neighbor-solicit, nd-router-advert, nd-neighbor-advert } accept   # IPv6 neighbour discovery
        tcp dport { 22, 80, 443 } accept      # the only new connections allowed

        # log prefix "[nftables] Inbound Denied: " counter drop
    }
    chain forward {
        type filter hook forward priority 0; policy drop;   # not a router
    }
}
```
*We adapted this ruleset from the nftables wiki's 'Simple ruleset for a server' page. The Linux kernel's firewall framework is nftables. The 'ct state' match reads the connection tracking table, and that table makes the ruleset stateful.*

**Guidelines from NIST SP 800-41:**
- **Deny by default:** "block all inbound and outbound traffic that has not been expressly permitted". The ruleset above does this with `policy drop`.
- **Egress filtering** ("filtering of outgoing network traffic") matters as much as inbound filtering. It stops internal machines from reaching attacker servers. NIST also says to block outbound traffic with invalid source addresses. That rule is BCP 38 applied at your own edge: no spoofed packets leave your network to join someone else's amplification attack.
- Firewalls keep state, so attackers can flood the firewalls themselves. A SYN flood or many half-open connections can fill a state table. Protocol floods (lesson 12) target firewalls and load balancers as often as servers.

> **warn:** A firewall that allows port 443 allows every attack that arrives over port 443. Firewalls decide who may talk to whom on which port. Other layers decide whether the conversation itself is malicious: the application, TLS, and IDS or application-layer inspection.

**Quiz:** A router access list allows 'TCP from any with the ACK flag set' so that replies work. What can an outside attacker do that a stateful firewall would block?
A. Decrypt TLS traffic
B. Nothing different: both read the ACK flag
C. Flood the router with SYNs
D. Send packets with ACK set to any internal port. They pass because the filter cannot check that a real connection exists, which is useful for probing and some attacks

*Answer:* D. Send packets with ACK set to any internal port. They pass because the filter cannot check that a real connection exists, which is useful for probing and some attacks. A stateless filter has no memory of which connections exist, so any packet with ACK set looks like a reply. A stateful firewall checks its table and drops ACKs that belong to no known connection.

**Quiz:** Which rule best implements NIST's egress advice for a company network 192.0.2.0/24?
A. Allow outbound only on port 53
B. Drop outbound packets whose source address is not in 192.0.2.0/24, and allow only the outbound services the business needs
C. Drop all inbound traffic
D. Allow all outbound traffic, since it comes from inside

*Answer:* B. Drop outbound packets whose source address is not in 192.0.2.0/24, and allow only the outbound services the business needs. Egress filtering drops packets that could not legitimately come from your network. These packets have spoofed sources, which feed reflection attacks. Egress filtering also limits outbound services, which hinders malware that needs to reach its controller. A port 53 only rule would break the business and still allow DNS tunnelling.

## Lesson 16: Segmentation, zero trust and the Target breach

**Segmentation** divides a network into zones, with VLANs, subnets and firewalls between them. A compromise in one zone then does not give access to everything. **Microsegmentation** goes further. NIST SP 800-207 describes placing "individual or groups of resources on a unique network segment protected by a gateway security component". Software on each host can also enforce the segments. Even machines in the same data centre must then pass a policy check to talk.

Target, 2013, is the case that made segmentation a board-level topic.

**Case: Target, November and December 2013.** The US Senate Commerce Committee's "kill chain" analysis (2014) summarises public reporting. First, the attackers sent malware-laden email to Fazio Mechanical Services and stole its credentials. Fazio is a refrigeration and HVAC (heating, ventilation and air conditioning) contractor. Fazio "had remote access to Target's network for electronic billing, contract submission, and project management".

With the credentials, the attackers entered Target's network around 12 November. Then they moved "from less sensitive areas of Target's network to areas storing consumer data".

From 15 November, the attackers installed RAM-scraping malware on point-of-sale (POS) terminals. This malware reads card data from a register's memory while the data is briefly unencrypted. The attackers had infected most terminals by 30 November.

From 2 December, the stolen data moved through another compromised Target server to outside FTP (File Transfer Protocol) servers. About 11 GB left over two weeks. The attackers took around 40 million card numbers and up to 70 million customer records. Target learned of the breach from the US Department of Justice on 12 December.

**Animation: Target 2013: a flat path from vendor portal to cash registers**
1. September or earlier: phishing gives the attackers Fazio's credentials for Target's vendor systems (Senate report: at least two months before the breach).
2. Mid-November: from the vendor-facing edge into the internal network. The Senate report: the outside portal was likely 'not fully isolated from the rest of Target's network'.
3. 15 to 30 November: malware installed on POS terminals. A later Verizon assessment found 'no controls limiting their access to any system', registers included.
4. From 2 December: card data collected on an internal server and sent out by FTP. The intrusion-detection tool alerted; nobody acted. Egress filtering should have blocked FTP to the internet.
5. With segmentation: vendor access confined to the billing systems, POS in its own zone that accepts only what registers need, and no direct outbound FTP. Each red edge would need a separate breach.

**What the investigations found.** Brian Krebs, an investigative security journalist, [later reported](https://krebsonsecurity.com/2015/09/inside-target-corp-days-after-2013-breach/) excerpts of Verizon's confidential post-breach assessment for Target. Verizon's consultants "were able to directly communicate with point-of-sale registers and servers from the core network". In one case, they reached checkout-lane registers after they compromised "a deli meat scale located in a different store". They also cracked 472,308 of 547,470 Target passwords (86 percent) within a week.

The Senate report adds the detection failure. Target's FireEye intrusion detection system "triggered urgent alerts with each installation of the data exfiltration malware". Exfiltration means moving stolen data out of a network. But Target's security team "neither reacted to the alarms nor allowed the FireEye software to automatically delete the malware". The lesson: segmentation slows attackers, and detection only helps if someone acts.

**Zero trust.** Segmentation still trusts whatever is inside a zone. **Zero trust** (NIST SP 800-207) "assumes there is no implicit trust granted to assets or user accounts based solely on their physical or network location". Three of its seven tenets carry the networking idea:

- "All communication is secured regardless of network location." Inside traffic gets the same encryption and authentication as outside traffic.
- "Access to individual enterprise resources is granted on a per-session basis", with least privilege (each user gets only the access they need). Access to one resource does not give access to another.
- A "dynamic policy" decides access. The policy includes the device's state, not only the user's password.

In the architecture, a **policy decision point** (PDP) makes each decision. A **policy enforcement point** (PEP) enforces the decision in front of every resource. A PEP can be a gateway, a proxy or a host agent.

**Animation: Zero trust: every session is checked, inside or not**
1. A vendor technician's laptop asks for the billing application. Being on the network grants nothing by itself.
2. The gateway asks the policy engine: who is this, is the device healthy, is this resource allowed for this role, now?
3. Allowed for this session only, to this application only.
4. The same laptop then tries to reach a POS management server. A new request, a new decision: denied. This is the check Target's vendor path lacked.

> **key:** Segmentation limits how far one compromise spreads. Zero trust removes network location as a reason to trust anything. Both assume that a breach will happen. Both give value only when someone watches the alerts at the boundaries.

**Quiz:** Target's attackers entered with a vendor's credentials. Which control would most directly stop them from reaching cash registers, even with those credentials?
A. Longer passwords for Target's staff
B. Segmentation that limits vendor access to the billing and project systems, with a POS zone that accepts no connections from there
C. A faster internet connection
D. Antivirus on the vendor's computers

*Answer:* B. Segmentation that limits vendor access to the billing and project systems, with a POS zone that accepts no connections from there. The credentials were valid. The failure was in what they could reach. When you confine vendor access and isolate the POS zone, a stolen vendor login stays a billing-system problem. The other measures help elsewhere, but they do not cut the path.

**Quiz:** Which statement matches NIST SP 800-207's idea of zero trust?
A. The system authenticates and authorises every access request per session, with a policy that includes device state, wherever on the network it comes from
B. The network trusts devices inside the corporate network, but not devices outside it
C. Once a user logs in to the VPN, they may access any internal system
D. Zero trust means that you block all traffic

*Answer:* A. The system authenticates and authorises every access request per session, with a policy that includes device state, wherever on the network it comes from. Zero trust removes the implicit trust that comes from network location. The log-in-to-the-VPN model is exactly the implicit trust zone that zero trust replaces. Zero trust does not mean that you block everything. It means that you decide each session explicitly.

## Lesson 17: Intrusion detection, network monitoring, and where to practise

Every lesson so far ended with "what defenders see". This lesson is about the systems that see that activity. An **IDS** (intrusion detection system) watches traffic and raises alerts. An **IPS** (intrusion prevention system) sits in the traffic path and can also block traffic. [NIST SP 800-94](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-94.pdf) describes two placements:

- An **inline** sensor is one that the traffic "must pass through". You deploy a sensor inline so that it can stop attacks.
- A **passive** sensor "monitors a copy of the actual network traffic". The copy can come from a switch's spanning (mirror) port or from a network tap.

Tiny example: take the memcached rule from lesson 12. On a passive sensor, the rule raises an alert. With the action set to `drop` on an inline sensor, the same rule discards the packets.

NIST SP 800-94 names the main detection methods:

- **Signature-based:** compare activity with patterns of known threats. NIST calls this method "Very effective at detecting known threats but largely ineffective at detecting previously unknown threats". A small variation in an attack can easily get past it.
- **Anomaly-based:** compare activity with a profile of normal behaviour. The detector builds the profile over a training period ("typically days, sometimes weeks"). This method can catch new attacks. But it produces many false positives when normal behaviour changes. Also, a patient attacker can slowly train the profile to accept their activity.
- **Stateful protocol analysis:** check traffic against how the protocol is supposed to behave.

Every detector trades **false positives** (alerts on benign activity) against **false negatives** (attacks that the detector misses). In NIST's words, "reducing the occurrences of one increases the occurrences of the other".

**The tools.** **Snort** is the long-standing open-source signature IDS. CISA's amplification alert quotes a Snort rule. **Suricata** is a newer open-source IDS and IPS engine with rules of the same shape. Its [documentation](https://docs.suricata.io/en/latest/rules/intro.html) has a section on differences from Snort.

**Zeek** is a network monitor, and alerting is not its primary job. Zeek turns traffic into structured logs (`conn.log`, `dns.log`, `http.log` and others). Analysts search these logs, and other tools build detections on them. Many teams run Suricata and Zeek together on the same passive sensor.

**Animation: Anatomy of a Suricata rule (split across lines to read)**
1. Action: alert (others include drop on an inline IPS, and pass). Suricata's docs: a rule is an action, a header and options.
2. Header: protocol dns (Suricata checks it really is DNS, whatever the port), source network and port, direction, destination network and port.
3. msg is the alert text an analyst reads. dns.query is a sticky buffer: the following match applies to the query name.
4. bsize:>60 matches query names longer than 60 bytes. threshold limits noise: alert once per source after 20 matches in 300 seconds.
5. classtype groups alerts; sid is the rule's unique ID (local rules use high numbers) and rev its version.

**Flow monitoring.** Full packet capture everywhere is expensive. **NetFlow** and **IPFIX** summarise traffic as **flows** instead. NetFlow is Cisco's format, and RFC 3954 documents version 9. IPFIX (IP Flow Information Export, RFC 7011) is its IETF successor.

A flow is "a set of IP packets passing an Observation Point in the network during a certain time interval". The packets in a flow share common properties, typically the 5-tuple (source and destination address, source and destination port, and protocol). Routers and switches export flow records to a **collector**. A record holds addresses, ports, protocol, packet and byte counts, timestamps and interfaces.

Flows cannot show content. But they answer the questions that most of this course's attacks raise: who talked to whom, how much and how often. Each attack leaves its own pattern:

- Scans appear as a fan-out of tiny flows.
- Reflection appears as huge inbound UDP flows from port 11211 or 123 that you never asked for.
- Exfiltration appears as an unusual outbound volume (Target's 11 GB of FTP).
- Beaconing (malware that checks in with its controller on a schedule) appears as small flows at regular intervals.

```
# Illustrative flow records (NetFlow/IPFIX fields), as a collector might print them
start               proto src:port             dst:port            pkts   bytes
2026-11-02 10:00:01 UDP   198.51.100.20:11211  192.0.2.80:443      9120   12.1M   # reflection, unasked
2026-11-02 10:00:01 TCP   203.0.113.9:51514    192.0.2.15:22          1      44   # one of 1,000 scan flows
2026-11-02 10:00:05 TCP   10.0.7.31:49822      203.0.113.200:21     310    1.1M   # internal host to outside FTP
2026-11-02 10:01:05 UDP   10.0.4.17:53022      10.0.0.53:53             1      98   # long query every 60 s
```
*The values are invented for teaching, and each line matches a pattern from this course. Real collectors add interfaces, TCP flags and AS numbers.*

> **key:** Detection is a pipeline. Sensors (Suricata, Zeek, flow exporters) produce signals. Analysts and rules turn signals into decisions. Then the decision must reach someone who acts. Target had the alert, but the pipeline broke at the last step.

**Wi-Fi.** Wireless networks bring their own versions of this course's attacks: rogue access points, deauthentication floods, and attacks on the handshake that sets up encryption. The **Wireless and mobile security** course covers them. Everything here about positions, encryption and monitoring still applies.

**Practise legally**, only on systems you own or on platforms built for practice:
- Analyse real captures from the [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures) page. Find ARP, DNS and TCP handshakes, then search for this course's patterns.
- Try the network forensics and IDS challenges on [Blue Team Labs Online](https://blueteamlabs.online/).
- Read Zeek's [conn.log](https://docs.zeek.org/en/master/logs/conn.html) and [dns.log](https://docs.zeek.org/en/master/logs/dns.html) guides, and run Zeek on your own captures.

**Quiz:** An anomaly-based detector learned its profile during a week when an attacker was already quietly exfiltrating data. What is the risk?
A. The detector will block all traffic
B. The system will delete its signatures
C. The attacker's traffic becomes part of the 'normal' profile, so the detector will not flag it
D. None, anomaly detection catches everything new

*Answer:* C. The attacker's traffic becomes part of the 'normal' profile, so the detector will not flag it. NIST SP 800-94 warns about malicious activity that occurs while the detector builds its profiles: the profiles include that activity as normal. This is a classic source of false negatives. It is one reason to combine anomaly detection with signatures, and to review what 'normal' contains.

**Quiz:** You need to detect large outbound transfers from any internal host to the internet across a big network, cheaply. Which data source fits best?
A. Full packet capture on every switch port
B. Antivirus logs
C. Flow records (NetFlow or IPFIX) exported from border routers to a collector
D. DNSSEC signatures

*Answer:* C. Flow records (NetFlow or IPFIX) exported from border routers to a collector. Flows summarise who sent how many bytes to whom, without storing content. So they are cheap enough to keep for the whole network and for long periods. And outbound volume per host is exactly what flows measure.

**Quiz:** You connect a Suricata sensor to a switch's mirror port. A rule with action 'drop' matches an attack. What happens?
A. The sensor blocks nothing: a passive sensor sees copies of traffic, so it can alert but cannot stop the original packets
B. The rule fails to load
C. The sensor drops the attack packets
D. The switch shuts the port

*Answer:* A. The sensor blocks nothing: a passive sensor sees copies of traffic, so it can alert but cannot stop the original packets. A sensor on a mirror (spanning) port is passive by definition: it receives copies. To block, you need an inline deployment, where traffic must pass through the sensor, as NIST SP 800-94 describes.

## Sources

- [RFC 3552: Guidelines for Writing RFC Text on Security Considerations (on-path and off-path)](https://www.rfc-editor.org/rfc/rfc3552)
- [Juniper: Port security overview (MAC table overflow, rogue DHCP, DHCP starvation)](https://www.juniper.net/documentation/us/en/software/junos/security-services/topics/topic-map/overview-port-security.html)
- [Juniper: Understanding and using dynamic ARP inspection](https://www.juniper.net/documentation/us/en/software/junos/security-services/topics/topic-map/understanding-and-using-dai.html)
- [Juniper: 802.1X authentication on switching devices](https://www.juniper.net/documentation/en_US/junos/topics/topic-map/802-1x-authentication-switching-devices.html)
- [LevelBlue: VLAN hopping and mitigation](https://levelblue.com/blogs/security-essentials/vlan-hopping-and-mitigation)
- [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452)
- [CERT/CC VU#457875: DNS birthday attack (multiple simultaneous queries)](https://www.kb.cert.org/vuls/id/457875)
- [CERT/CC VU#800113: Multiple DNS implementations vulnerable to cache poisoning (CVE-2008-1447)](https://www.kb.cert.org/vuls/id/800113)
- [Steve Friedl: An Illustrated Guide to the Kaminsky DNS Vulnerability](http://unixwiz.net/techtips/iguide-kaminsky-dns-vuln.html)
- [RFC 4033: DNS Security Introduction and Requirements (DNSSEC)](https://www.rfc-editor.org/rfc/rfc4033)
- [MITRE ATT&CK T1071.004: Application Layer Protocol, DNS](https://attack.mitre.org/techniques/T1071/004/)
- [Cloudflare: BGP leaks and cryptocurrencies (Route 53 and MyEtherWallet, 2018)](https://blog.cloudflare.com/bgp-leaks-and-crypto-currencies/)
- [RFC 6811: BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811)
- [RFC 9234: Route Leak Prevention and Detection Using Roles in UPDATE and OPEN Messages](https://www.rfc-editor.org/rfc/rfc9234)
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987)
- [RFC 5961: Improving TCP's Robustness to Blind In-Window Attacks](https://www.rfc-editor.org/rfc/rfc5961)
- [RFC 6528: Defending against Sequence Number Attacks](https://www.rfc-editor.org/rfc/rfc6528)
- [CISA: UDP-based amplification attacks (amplification factor table)](https://www.cisa.gov/news-events/alerts/2014/01/17/udp-based-amplification-attacks)
- [GitHub: February 28th DDoS incident report](https://github.blog/news-insights/company-news/ddos-incident-report/)
- [Antonakakis et al.: Understanding the Mirai Botnet (USENIX Security 2017)](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf)
- [Google Cloud: How it works, the novel HTTP/2 Rapid Reset DDoS attack](https://cloud.google.com/blog/products/identity-security/how-it-works-the-novel-http2-rapid-reset-ddos-attack)
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-41r1.pdf)
- [US Senate Commerce Committee: A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [NIST SP 800-207: Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf)
