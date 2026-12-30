# How networks work, seen by an attacker and a defender

From bits and packets to Ethernet, ARP, IP, routing, NAT, TCP, UDP, ICMP, DNS, HTTP and TLS, with what each layer exposes to attackers and what defenders watch for in captures.

Security · Foundation · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/networking-for-security

Why it matters: Packets, IP, ports, TCP, UDP, DNS and HTTP from scratch, because almost every attack and alert is described in these terms.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain how data becomes packets and how encapsulation maps onto the OSI and TCP/IP layers
- Compute a subnet's network address, broadcast address and host count from CIDR notation
- Trace a web request end to end: DHCP, ARP, DNS, routing, NAT, the TCP handshake, HTTP and TLS
- Explain why ARP, DNS, UDP and BGP trust forged data, using ARP spoofing and the Kaminsky, memcached and YouTube cases
- Tell open, closed and filtered ports apart from TCP flags, and read tcpdump lines
- Describe what proxies, VPNs, firewalls and TLS hide, and from whom
- Spot scanning, ARP spoofing, DNS oddities and beaconing in a packet capture

## Lesson 1: From bits on a wire to packets

A **network** is a set of devices that can send each other bits. A **bit** (binary digit) is a 0 or a 1; a **byte** is 8 bits, enough for one letter of plain English text. On copper cable bits travel as voltage changes, on optical fibre as pulses of light, on Wi-Fi as radio waves. Whatever the medium, everything you send, a web page, a photo, a password, is first turned into a sequence of bytes.

Tiny example: the login form text `user=ana&pw=hunter2` is 19 characters, so 19 bytes. The letter `u` is the byte `0x75` (hexadecimal 75, decimal 117). The `0x` prefix just says "this number is written in hexadecimal", base 16, where two hex digits describe exactly one byte.

```
msg = "user=ana&pw=hunter2".encode("ascii")   # text to bytes
print(len(msg))          # 19
print(msg.hex(" "))      # 75 73 65 72 3d 61 6e 61 26 70 77 3d 68 75 6e 74 65 72 32

# Chop the bytes into chunks of at most 8, the way a network chops data into packets
chunks = [msg[i:i + 8] for i in range(0, len(msg), 8)]
print(chunks)            # [b'user=ana', b'&pw=hunt', b'er2']
```
*Python: text becomes bytes, and bytes are split into chunks. Real packets carry up to about 1500 bytes each on Ethernet (the usual wired network standard, lesson 3); 8 keeps the example small.*

Networks do not send a long message as one unbroken stream. They chop it into **packets**: small units, each with a **header** in front and the **payload** (the actual data) behind it. The header works like the address on an envelope: who sent it, who it is for, and how to put the pieces back in order.

This design is called **packet switching**: many conversations share the same cables, packets from different users take turns on each link, and a lost packet can be resent on its own. The Internet Protocol was written, in the words of its specification RFC 791, "for use in interconnected systems of packet-switched computer communication networks". An **RFC** (Request for Comments) is a numbered document published by the IETF (Internet Engineering Task Force), the body that writes internet standards; the modest name is historical, and many RFCs are the internet's official standards.

**Animation: A message becomes bytes, then packets**
1. The form text as 19 characters. To a network these are just positions in a byte sequence.
2. The same 19 positions as bytes in hexadecimal. This is what actually travels; the letters are only our interpretation.
3. The sender cuts the bytes into three payloads (8, 8 and 3 bytes). Each will travel as its own packet, possibly on a different path.
4. Packet 2 is lost on the way. Only its 8 bytes need to be sent again, not the whole message. That cheap recovery is a big reason networks use packets.
5. Attacker's view: nothing here is secret. Anyone who can copy these packets off the path reads the password `hunter2` (bytes 12 to 18) directly, unless the payload is encrypted.

> **key:** Every packet is a header plus a payload. Every device on the path must read the header to deliver it, and can read the payload too unless it is encrypted. Both facts drive almost everything in network security.

**The attacker's view.** Packets are built by software, so whoever builds a packet chooses what its header says, including the "from" address. And anyone with access to a link the packets cross (a shared Wi-Fi, a compromised router (a device that forwards packets between networks, lesson 6), a tapped cable) can copy them.

**The defender's view.** Packets are also evidence. A **packet capture** (a recording of the packets that crossed a point in the network) shows who talked to whom, when, how much, and often what was said. The last lesson of this course teaches you to read one.

**Predict:** A 3000-byte file is sent as packets that each carry at most 1000 bytes of payload. The second packet is lost. How many payload bytes must be sent again, and who notices the loss?

*Answer:* Only the lost packet's 1000 bytes. The network itself does not notice anything: routers simply drop packets when they cannot deliver them. The **sender's software** notices, because the receiver never confirms those bytes. Which protocol does that bookkeeping (TCP, the Transmission Control Protocol) and which one does not bother (UDP, the User Datagram Protocol) is a big topic later in this course.

**Quiz:** Why do networks split data into packets instead of sending each message as one continuous stream?
A. Packets are encrypted by default, a continuous stream is not
B. Links can be shared by many conversations, and a lost piece can be resent on its own
C. Packets are required because cables can only carry one byte at a time
D. Splitting hides the content from attackers because no packet has the whole message

*Answer:* B. Links can be shared by many conversations, and a lost piece can be resent on its own. Packet switching lets many users share links and makes loss cheap to repair. Packets are not encrypted by default, and splitting does not hide anything: an observer who sees all the packets reassembles the message as easily as the receiver does.

**Quiz:** A packet's header says it comes from address A. What does that prove about who sent it?
A. It proves the packet came from A, because routers check the sender
B. It proves the packet came from A's network, but not which device
C. Nothing by itself: the sender's own software wrote that field
D. It proves the packet came from A only if the payload is longer than the header

*Answer:* C. Nothing by itself: the sender's own software wrote that field. The header is just bytes written by whoever built the packet. Some networks filter packets with impossible source addresses (you will meet this as ingress filtering), but the basic protocols do not verify the sender. Treat a source address as a claim, not a proof.

## Lesson 2: Layers: the OSI and TCP/IP models, and why both exist

Sending a web page needs many separate jobs: turn bits into signals on a cable, get a frame to the next device, find a route across the world, put lost and reordered pieces back in order, and finally speak the language of the web. Network designers split these jobs into **layers**. Each layer does one job and uses the layer below it as a service, without caring how that layer works.

Tiny example: your browser hands "GET /index.html" to the layer below and trusts it to arrive. It does not know or care whether the bits will travel over Wi-Fi, fibre or a mobile network.

Each layer adds its own header in front of what it received from above. This wrapping is called **encapsulation** (putting something inside a capsule). On the receiving side each layer removes its own header and passes the rest up. A useful picture: a letter (your data) goes in an envelope with a street address (IP), which goes in a mail bag labelled for the next post office (Ethernet).

The **TCP/IP model**, named after its two central protocols TCP (Transmission Control Protocol) and IP (Internet Protocol), is the one the internet actually runs. RFC 1122, the internet's host requirements standard, lists its four layers: **link**, **internet**, **transport** and **application**.

**Animation: Encapsulation: each layer wraps the one above**
1. The application (say, a browser) produces data: an HTTP request (Hypertext Transfer Protocol, the language of the web; lesson 11). Nothing else exists yet.
2. Transport layer: TCP adds a header with port numbers (which program) and sequence numbers (byte order). Data plus TCP header is called a segment.
3. Internet layer: IP adds source and destination IP addresses (which machine, anywhere on earth). The result is an IP packet.
4. Link layer: Ethernet adds hardware addresses for the next hop only, plus a trailing checksum (FCS, frame check sequence). This frame is what crosses one cable.
5. At the next router the Ethernet header and FCS are stripped and new ones are added for the next link. The IP packet inside travels end to end mostly unchanged.

The other model you will hear constantly is the **OSI model** (Open Systems Interconnection reference model), published by ISO (the International Organization for Standardization; ISO is a short name from the Greek isos, equal, not an acronym) and the ITU (International Telecommunication Union) as recommendation X.200. It has seven numbered layers:

1. Physical: signals on the medium
2. Data link: frames between neighbours (Ethernet)
3. Network: addressing and routing across networks (IP)
4. Transport: end-to-end delivery between programs (TCP, UDP)
5. Session: managing a dialogue
6. Presentation: data formats and encoding
7. Application: the protocol the program speaks (HTTP for the web; DNS, the Domain Name System that turns names into addresses)

**Animation: OSI's seven layers next to TCP/IP's four**
1. Seven OSI layers on the left, four TCP/IP layers on the right. The numbers on the left are the ones people use in conversation: layer 2, layer 3, layer 7.
2. TCP/IP's application layer covers OSI 5, 6 and 7. RFC 1122 says it combines OSI's presentation and application layers; session duties end up inside applications too.
3. Transport and network line up one to one: TCP and UDP are layer 4, IP is layer 3. A 'layer 4 load balancer' (a box that spreads connections across servers) looks at ports; a 'layer 3 device' (router) looks at IP addresses.
4. TCP/IP's link layer covers OSI 1 and 2: the cable or radio and the frames on it. A 'layer 2 switch' forwards frames by hardware address.

**Why both exist.** OSI was designed as a reference model and also came with its own protocol suite (RFC 1122 mentions "the OSI protocol suite" as a separate thing). The internet runs TCP/IP. But OSI's clean numbering stuck as shared vocabulary, so security people describe devices and attacks by OSI number even when every protocol involved is TCP/IP: a "layer 7 firewall" understands application protocols like HTTP, a "layer 3/4 DDoS" (distributed denial of service: many machines flooding one target, lesson 7) floods packets or connections, a "layer 7 DDoS" sends expensive but valid web requests.

**Attacker and defender.** Every layer has its own weaknesses and its own defences. Layer 2: forged hardware-address claims on a local network. Layer 3: forged source addresses and bogus routes. Layer 4: connection floods and port scans. Layer 7: injection, stolen session cookies. A defender asks of every control: which layers can it see? A device that only sees layers 3 and 4 cannot tell a normal web request from a malicious one.

```
def wrap(header, payload):
    return header + payload          # encapsulation is literally prepending bytes

app     = b"GET / HTTP/1.1\r\nHost: example.com\r\n\r\n"   # application data
segment = wrap(b"<TCP header, 20+ bytes>", app)                  # transport (RFC 9293)
packet  = wrap(b"<IP header, 20+ bytes>", segment)               # internet (RFC 791)
frame   = wrap(b"<Ethernet header, 14 bytes>", packet) + b"<FCS>"  # link (RFC 894)

print(len(app), len(frame))
```
*A toy model: the headers are placeholders, not real bytes, but the nesting is exactly what happens. Minimum header sizes come from the cited RFCs.*

> **warn:** Models are maps, not territory. Real protocols do not always fit one layer: ARP (lesson 5) sits between layers 2 and 3, and TLS (Transport Layer Security, the encryption under HTTPS; lesson 12) between 4 and 7. Use the numbers to communicate, not to argue about where a protocol "really" belongs.

**Quiz:** A vendor sells a 'layer 7 firewall'. What can it do that a firewall that only reads IP addresses and ports cannot?
A. Block traffic from a list of IP addresses
B. Inspect the application protocol, for example tell a normal HTTP request from one with an attack string in it
C. Forward Ethernet frames between switch ports
D. Encrypt the traffic between two offices

*Answer:* B. Inspect the application protocol, for example tell a normal HTTP request from one with an attack string in it. Layer 7 is the application layer, so the device parses HTTP, DNS and so on. Blocking by IP address is a layer 3 job any packet filter can do; forwarding frames is layer 2 switching; encrypting between offices is a VPN.

**Quiz:** A frame crosses three routers on its way to a server. Which header is replaced at every hop, and which travels end to end?
A. The IP header is replaced at every hop; the Ethernet header travels end to end
B. Both are replaced at every hop
C. Neither changes; routers only read headers
D. The Ethernet (link) header is replaced at every hop; the IP header travels end to end, apart from small fields like the hop counter

*Answer:* D. The Ethernet (link) header is replaced at every hop; the IP header travels end to end, apart from small fields like the hop counter. Link-layer addresses only mean something on one link, so each router builds a new frame for the next link. The IP addresses stay the same from source to destination (address translation, lesson 7, is the big exception). The router does change a few IP fields, such as the hop counter TTL you will meet in lessons 4 and 6.

## Lesson 3: Ethernet frames and MAC addresses

A **LAN** (local area network) is the network inside one home, office floor or data-centre rack. Most wired LANs use **Ethernet**, a family of standards maintained by the IEEE (Institute of Electrical and Electronics Engineers) under the number 802.3; Wi-Fi is the related IEEE 802.11 family, and it uses the same style of addresses. On a LAN, devices find each other by hardware address, not by IP address.

That hardware address is the **MAC address**. MAC stands for Media Access Control (RFC 9542 spells this out, adding that it does not mean Message Authentication Code, a cryptography term). It is the name of the sublayer that controls access to the shared medium, and the address belongs to that sublayer.

A MAC address is **48 bits**, written as six bytes in hex, for example `00:00:5e:00:53:01` (one of the values RFC 9542 reserves for documentation, so it is safe to use in examples). Per RFC 9542, the first three bytes are usually an **OUI** (Organizationally Unique Identifier), a prefix the IEEE assigns to a manufacturer; the manufacturer numbers the last three bytes itself.

Two bits in the first byte have special meaning. The **group bit** (value 01) set means a multicast address, meant for many receivers. The **local bit** (value 02) set means the address was chosen locally by an administrator or software, not burned in by a manufacturer. The all-ones address `ff:ff:ff:ff:ff:ff` is the **broadcast** address: every device on the LAN accepts it.

```
mac = "00:00:5e:00:53:01"
first = int(mac.split(":")[0], 16)        # the first byte holds the two special bits

print("OUI:", mac[:8])                                                        # 00:00:5e
print("multicast" if first & 0x01 else "unicast")                             # group bit
print("locally administered" if first & 0x02 else "globally unique (OUI)")    # local bit

# See your own interfaces' MAC addresses:  ip link show (Linux), ifconfig (macOS), getmac (Windows)
```
*Reading the group and local bits of a MAC address (RFC 9542).*

**Animation: An Ethernet frame carrying an IP packet, byte by byte**
1. Bytes 0 to 5: destination MAC. It comes first so a network card can decide quickly whether the frame is for it.
2. Bytes 6 to 11: source MAC, here the laptop `00:00:5e:00:53:01`. Like the IP source, it is written by the sender's software.
3. Bytes 12 and 13: the type field. RFC 894 says IP packets use hex 0800; the IANA EtherType registry lists 0806 for ARP (lesson 5). It tells the receiver which protocol is inside.
4. Then the payload, the IP packet: between 46 and 1500 bytes on Ethernet per RFC 894 (short ones are padded). Last comes the FCS (frame check sequence), a CRC (cyclic redundancy check) checksum to detect damage.

A **switch** is the box that connects the devices of a wired LAN. The capture guide of Wireshark (a free packet analyzer, covered in the last lesson) describes what it does: it infers from the traffic seen on each port which MAC addresses live there, and forwards unicast frames (frames for one address) only to the port of their destination, while broadcast and multicast frames go to every port. Older **hubs** simply repeated every frame to every port.

This matters twice for security. First, on a switched LAN your machine normally sees only its own traffic plus broadcasts, which limits passive eavesdropping. Second, the switch builds its table from **source** MAC addresses, which any device can set to whatever it likes.

**Animation: How a switch learns where each MAC address lives**
1. Simplified model of a switch with three hosts. Its MAC table starts empty.
2. Host A sends a frame to C. The switch notes 'A is on port 1' from the source MAC. It does not know C yet, so it sends the frame out of every other port (flooding).
3. C replies. The switch learns 'C is on port 3' and, since it knows A, sends the reply only to port 1. B no longer sees this conversation.
4. From now on A and C talk privately through the switch. A broadcast frame (destination ff:ff:ff:ff:ff:ff) would still reach every port, including B.
5. Attacker's view: the table is built from source addresses, which software chooses. A device on port 2 that sends frames with C's MAC as source moves 'C' to port 2. Defenders limit MACs per port and watch for MACs that jump.

> **warn:** A MAC address is not an identity. Operating systems let you change it, [Android](https://source.android.com/docs/core/connect/wifi-mac-randomization) uses a randomized address per Wi-Fi network by default since Android 10, and it never leaves the local link: routers replace it at every hop. "Allow only these MAC addresses" stops honest mistakes, not attackers.

**Quiz:** You capture traffic on your laptop, plugged into a switched office LAN, in promiscuous mode (the card hands every frame it receives to the capture program, not only frames addressed to it). What will you see by default?
A. Every frame sent by every device on the LAN
B. Only frames to or from your laptop, plus broadcast and multicast frames
C. Nothing at all, because switches encrypt frames
D. Only frames whose source MAC matches your OUI

*Answer:* B. Only frames to or from your laptop, plus broadcast and multicast frames. Promiscuous mode makes your card accept every frame it receives, but the switch only sends your port the frames meant for you plus broadcasts and multicasts. Seeing other hosts' traffic needs a hub, a mirror port on the switch (a port configured to receive copies of other ports' traffic), or tricking the switch or the hosts, which is exactly what layer 2 attacks try.

**Quiz:** A frame's destination MAC is `ff:ff:ff:ff:ff:ff`. What happens to it on a switched LAN?
A. The switch drops it as invalid
B. It goes only to the router
C. It is delivered to every device on the LAN
D. It is delivered to the device with the lowest MAC address

*Answer:* C. It is delivered to every device on the LAN. All ones is the broadcast address, so the switch sends it out of every port and every card accepts it. Protocols that must find someone before they know their address, such as ARP and DHCP in lesson 5, rely on this.

## Lesson 4: IP addresses, subnets and CIDR

A MAC address only works on one LAN. To reach a machine anywhere, the internet uses the **IP address** (Internet Protocol address). The "inter" in internet is literal: RFC 791 describes IP as built for "interconnected systems" of networks, a network of networks.

An IPv4 address (IP version 4, the original and still very widely used version; its successor is IPv6) is **32 bits**, written as four decimal numbers from 0 to 255 separated by dots, one per byte: `10.20.30.77`. Each of those bytes is called an **octet** (a group of eight bits). IPv6 addresses ([RFC 8200](https://www.rfc-editor.org/rfc/rfc8200)) are 128 bits and written in hex; the prefix ideas carry over, but IPv6 has no broadcast address and no ARP: it uses Neighbor Discovery instead.

An IP address has two parts. The leading bits, the **network prefix**, say which network the machine is on; the remaining bits, the **host part**, say which machine within it. The **prefix length** is written after a slash: `10.20.30.77/27` means the first 27 bits are the network.

The same split is often written as a **subnet mask**, a 32-bit value with ones over the network bits: /24 is `255.255.255.0`, /27 is `255.255.255.224`. A **subnet** (sub-network) is one such block of addresses. This notation is **CIDR** (Classless Inter-Domain Routing, RFC 4632). "Classless" because it replaced the old fixed classes (8, 16 or 24-bit networks only) with prefixes of any length, so address space could be handed out and routed in right-sized blocks.

**Animation: Splitting 10.20.30.77/27 into network and host**
1. The address 10.20.30.77 is just these 32 bits, one row per octet.
2. With /24, the first three octets (24 bits) are the network and the last octet (8 bits) names the host: 2^8 = 256 addresses.
3. With /27 the network takes 3 more bits. Only 5 host bits remain, so the subnet holds 2^5 = 32 addresses.
4. Network address: keep the network bits, set every host bit to 0. Last octet 01000000 = 64, so the subnet is 10.20.30.64/27.
5. Broadcast address: set every host bit to 1. Last octet 01011111 = 95. Usable hosts are .65 to .94, 30 in all (the first and last are reserved).

$$
\text{addresses} = 2^{32-p}, \qquad \text{usable hosts} = 2^{32-p} - 2
$$
*For prefix length p (for p up to 30). /24: 256 addresses, 254 hosts. /27: 32 and 30. /16: 65,536 and 65,534.*

**Animation: Addresses in a block shrink by half per prefix bit**
1. Each extra prefix bit halves the block. /8 is 16,777,216 addresses, /24 is 256, /32 is a single address. Note the log scale on the y axis.

```
import ipaddress

iface = ipaddress.ip_interface("10.20.30.77/27")
net = iface.network
print(net)                    # 10.20.30.64/27
print(net.netmask)            # 255.255.255.224
print(net.broadcast_address)  # 10.20.30.95
print(net.num_addresses)      # 32
hosts = list(net.hosts())
print(hosts[0], hosts[-1])    # 10.20.30.65 10.20.30.94

print(ipaddress.ip_address("172.20.5.4").is_private)  # True  (inside 172.16.0.0/12)
print(ipaddress.ip_address("172.32.0.1").is_private)  # False (just outside it)
```
*Python's standard ipaddress module does the bit arithmetic. Use it in scripts rather than computing masks by hand.*

Some ranges are special. RFC 1918 reserves three **private** ranges for internal networks: `10.0.0.0/8`, `172.16.0.0/12` (172.16.0.0 to 172.31.255.255) and `192.168.0.0/16`. They are not routed on the public internet, so many homes and companies reuse them; lesson 7 explains how they still reach the internet. `127.0.0.0/8` is **loopback**: traffic to 127.0.0.1 never leaves the machine. `192.0.2.0/24`, `198.51.100.0/24` and `203.0.113.0/24` are reserved for documentation ([RFC 6890](https://www.rfc-editor.org/rfc/rfc6890) lists them all), which is why this course uses them for "public" examples.

**The IP header.** RFC 791 defines the fields every IPv4 packet carries in front of its payload. The ones you will read most: **source** and **destination address**; **TTL** (time to live, a counter each router decrements, so a packet stuck in a loop eventually dies); **protocol** (what is inside: 6 is TCP, 17 is UDP, 1 is ICMP, the Internet Control Message Protocol for error reports, lesson 9); and a total length.

**Attacker's view:** nothing in IP checks that the source address belongs to the sender. Forging it is called **IP spoofing**. It cannot get replies back (they go to the forged address), but it is enough for floods and reflection attacks (lesson 9). **Defender's view:** networks can drop packets whose source address could not legitimately come from where they entered. That practice is **ingress filtering**, published as best current practice BCP 38 ([RFC 2827](https://www.rfc-editor.org/rfc/rfc2827)).

> **key:** Prefix length decides everything: which addresses are "local" (same subnet, reached directly) and which need a router. If you can turn /27 into a network address, a broadcast address and a host count, you can read any firewall rule or scan scope.

**Quiz:** A firewall rule allows `10.20.30.64/27`. Which of these source addresses does it match?
A. 10.20.30.100
B. 10.20.30.63
C. 10.20.30.90
D. 10.20.31.70

*Answer:* C. 10.20.30.90. 10.20.30.64/27 covers 10.20.30.64 to 10.20.30.95. Only .90 falls inside. .63 is one below the block, .100 is in the next /27 (.96 to .127), and 10.20.31.70 differs in the third octet.

**Quiz:** An alert says traffic came from 172.32.8.9 and an analyst writes 'internal host, private range'. What is wrong?
A. Nothing, all 172.x.x.x addresses are private
B. 172.32.8.9 is outside 172.16.0.0/12 (which ends at 172.31.255.255), so it is a public address
C. Private ranges only exist in IPv6
D. Only 192.168.0.0/16 is private

*Answer:* B. 172.32.8.9 is outside 172.16.0.0/12 (which ends at 172.31.255.255), so it is a public address. The /12 means the first 12 bits are fixed: 172.16 through 172.31. 172.32 is the first value outside it. Misreading private ranges is a classic triage mistake: it can make an external attacker look like an internal machine, or the reverse.

## Lesson 5: Joining a network: DHCP and ARP

When your laptop joins Wi-Fi it knows nothing: not its own IP address, not the router, not who to ask for names. Two small protocols solve this, and both were designed for friendly networks where everyone tells the truth.

**DHCP** (Dynamic Host Configuration Protocol, RFC 2131) hands out configuration. "Dynamic" because addresses are **leased** for a limited time and reused, rather than typed in by hand. A lease usually includes an IP address, the subnet mask, the **default gateway** (the router to use for anything outside the subnet) and the DNS server to use for names.

**Animation: DHCP: discover, offer, request, acknowledge**
1. The laptop has no address yet, so it broadcasts a DHCPDISCOVER to the whole LAN. DHCP runs over UDP: clients send to server port 67, servers answer on client port 68 (RFC 2131).
2. Every DHCP server that hears it may answer with an offer: an address and the settings that go with it.
3. Attacker's view: nothing authenticates the server. A rogue DHCP server that answers first can name itself as gateway or DNS server and sit in the middle of the victim's traffic.
4. The laptop picks one offer and requests it, again by broadcast, so other servers learn they were not chosen.
5. The chosen server confirms with an ACK carrying the lease time, mask, gateway 192.168.1.1 and DNS server. The laptop now has an identity on this network.

Now the laptop wants to send a packet to the router at `192.168.1.1`. It knows the IP address, but an Ethernet frame needs a destination MAC. **ARP** (Address Resolution Protocol, RFC 826) "resolves" an IP address into a hardware address: the laptop broadcasts "who has 192.168.1.1? tell 192.168.1.23", and the owner answers "192.168.1.1 is at" its MAC, directly to the asker. The answer goes into an **ARP cache** so the question is not repeated for every packet.

ARP frames use Ethernet type 0806 (the IANA EtherType registry). tcpdump, the command-line capture tool you will meet in the last lesson, prints them almost word for word: `ARP, Request who-has 192.168.1.1 tell 192.168.1.23` and `ARP, Reply 192.168.1.1 is-at 00:00:5e:00:53:fe`.

**Animation: The laptop's ARP cache, and why it trusts too much**
1. Fresh start: the cache is empty. Before the first packet to the router, the laptop must broadcast an ARP request.
2. The router replies 'I am 00:00:5e:00:53:fe' (shown shortened). The laptop stores it and can now build frames for the router.
3. RFC 826 says: if the sender's IP is already in my table, overwrite its MAC with the one in this packet, before even looking at whether it is a request or a reply.
4. A device at 00:00:5e:00:53:66 sends an ARP packet claiming 'sender 192.168.1.1, MAC ..53:66'. The entry is silently replaced. Frames for the router now go to that device.
5. Defender's signal: one IP address seen with two different MACs in a short time. Wireshark flags it as arp.duplicate-address-detected; a capture shows both claims.

```
# Watch ARP and DHCP on your own machine (needs admin rights; your own network only)
sudo tcpdump -n -e -i eth0 'arp or (udp port 67 or udp port 68)'

#  -n   print numbers, do not look up names
#  -e   also print the Ethernet header (source and destination MAC)
#  -i   which interface to listen on (eth0 here; en0 on many Macs)

# Show the operating system's current ARP cache
ip neigh show      # Linux
arp -a             # macOS and Windows
```
*Commands to observe the two protocols. The filter in quotes is a capture filter, explained in the last lesson.*

**Why this is a security topic.** ARP has no authentication, and RFC 826 deliberately lets new information replace old, so that, in the words of the 1982 specification, the network recovers quickly "if a host does move" to different hardware. Sending forged ARP replies so that a victim maps the router's IP to the attacker's MAC is called **ARP spoofing** (or ARP poisoning); combined with a rogue DHCP server it is the classic way to get "in the middle" on a LAN. How those attacks work in detail, and how switches defend against them, is the subject of the network attacks course.

**Defences in brief:** watch for one IP mapping to two MACs; let switches check DHCP and ARP against what they have seen legitimately; set static ARP entries for a few critical hosts; and, above all, encrypt (lesson 12), so that a device in the middle sees only ciphertext (encrypted, unreadable data).

> **warn:** "It is on our LAN, so it is trusted" is the assumption ARP and DHCP were built on, and the one attackers exploit. Any device that joins the LAN, including a compromised printer or a guest laptop, can speak these protocols.

**Quiz:** Your laptop wants to send a packet to `192.168.1.40`, on its own /24 subnet, but has no ARP entry for it. What does it do first?
A. Sends the packet to the default gateway and lets the router find the host
B. Asks the DHCP server for the MAC address
C. Asks the DNS server for the MAC address
D. Broadcasts an ARP request: who has 192.168.1.40?

*Answer:* D. Broadcasts an ARP request: who has 192.168.1.40?. Same subnet means direct delivery, which needs the target's MAC, which ARP finds by broadcast. DHCP hands out addresses but does not answer MAC lookups, and DNS maps names to IP addresses, not IPs to MACs.

**Quiz:** Why does a single forged ARP reply work even if the victim never sent an ARP request?
A. Because RFC 826 updates an existing entry from any ARP packet whose sender IP is already in the table, before checking the opcode
B. Because ARP replies are encrypted and therefore trusted
C. Because switches forward ARP replies only to the router
D. Because DHCP tells the victim to accept it

*Answer:* A. Because RFC 826 updates an existing entry from any ARP packet whose sender IP is already in the table, before checking the opcode. The reception algorithm in RFC 826 merges the sender's IP and MAC pair into the table first ("NOW look at the opcode!!" comes later). That was a deliberate efficiency choice for a trusted network, and it is why unsolicited replies are accepted.

## Lesson 6: Routing: gateways, TTL, traceroute and BGP

Your laptop at `192.168.1.23/24` wants to reach a server at `198.51.100.10`. The first decision is simple: is the destination inside my subnet? `198.51.100.10` is not inside `192.168.1.0/24`, so the laptop sends the packet to its **default gateway**, the router at `192.168.1.1`. The frame is addressed to the router's MAC, but the IP destination stays `198.51.100.10`.

A **router** is a device that connects networks and forwards packets between them. Each one holds a **routing table**: a list of prefixes and, for each, where to send matching packets next (the **next hop**). When several prefixes match, the router picks the most specific one, the **longest prefix match**. A route for `0.0.0.0/0` matches everything and is called the default route. A home router's default route points at a router of its ISP (Internet service provider, the company that sells the connection).

**Animation: One packet, many hops: what changes and what does not**
1. The laptop sends to its gateway. The IP header says 192.168.1.23 to 198.51.100.10; the Ethernet header says laptop MAC to router MAC. Suppose the TTL starts at 64.
2. The home router decrements the TTL to 63, looks up the destination (only the default route matches) and builds a new frame for its uplink. Lesson 7 shows it also rewrites the private source address.
3. Each router repeats the same steps: decrement TTL, longest prefix match, new link-layer header. The destination IP never changes.
4. The last router finds the server on a directly connected subnet, uses ARP there, and delivers. The server sees TTL 61: 64 minus one for each of the three routers.
5. If the TTL reaches 0 before arrival (a routing loop, or a deliberately small TTL), the router drops the packet and sends an ICMP 'time exceeded' message back to the source. traceroute builds on exactly this.

**traceroute** (a tool that traces the route to a host) uses the TTL on purpose. Its manual page explains: it sends probes with a small TTL and listens for the ICMP TIME_EXCEEDED replies from each gateway along the path. TTL 1 dies at the first router, which reveals itself in the reply; TTL 2 dies at the second, and so on. Attackers use it to map a network's layout; defenders use it to find where traffic is going wrong.

Inside one organisation, routers learn routes from configuration or internal routing protocols. Between organisations the internet uses **BGP** (Border Gateway Protocol, [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271)), the protocol spoken at the border between independently run networks. Each such network is an **autonomous system** (AS), identified by a number like AS36561. An AS **announces** the prefixes it owns to its neighbours, they pass the announcement on, and routers everywhere build their tables from what they hear.

```
import ipaddress as ip

table = [
    (ip.ip_network("0.0.0.0/0"),       "default route (ISP uplink)"),
    (ip.ip_network("208.65.152.0/22"), "AS36561, YouTube"),
    (ip.ip_network("208.65.153.0/24"), "AS17557, Pakistan Telecom"),
]

def lookup(addr):
    a = ip.ip_address(addr)
    matches = [(net, hop) for net, hop in table if a in net]
    return max(matches, key=lambda m: m[0].prefixlen)   # longest prefix wins

for addr in ["208.65.153.238", "208.65.152.10", "192.0.2.1"]:
    net, hop = lookup(addr)
    print(addr, "matches", net, "via", hop)

# 208.65.153.238 matches 208.65.153.0/24 via AS17557, Pakistan Telecom
# 208.65.152.10 matches 208.65.152.0/22 via AS36561, YouTube
# 192.0.2.1 matches 0.0.0.0/0 via default route (ISP uplink)
```
*Longest prefix match in a few lines, loaded with the two routes from the 2008 YouTube incident.*

**Case: Pakistan Telecom and YouTube, 24 February 2008.** BGP believes what neighbours announce. According to the RIPE NCC (Réseaux IP Européens Network Coordination Centre), a regional internet registry that runs a route-collecting service called RIS (Routing Information Service), Pakistan aimed to block the YouTube website. YouTube (AS36561) normally announced `208.65.152.0/22`. At 18:47 UTC (Coordinated Universal Time) Pakistan Telecom (AS17557) began announcing `208.65.153.0/24`, and its upstream provider PCCW Global (AS3491) passed the announcement to the rest of the internet. youtube.com's addresses, such as `208.65.153.238`, fell inside the more specific /24, so routers worldwide sent YouTube traffic to Pakistan.

**Animation: The 2008 YouTube hijack, as routers saw it**
1. Before: YouTube announces 208.65.152.0/22. Routers everywhere send traffic for youtube.com's addresses to YouTube.
2. 18:47 UTC: Pakistan Telecom announces the /24, meant as a domestic block. PCCW forwards it worldwide. A /24 is more specific than a /22, so longest prefix match picks it.
3. 20:07 UTC: YouTube announces the same /24. With two identical prefixes, BGP policy such as the shortest AS path decides, so YouTube wins back only part of the traffic.
4. 20:18 UTC: YouTube announces two /25s covering the same space. Longer than /24, so every router that receives them sends the traffic to YouTube again.
5. 21:01 UTC: PCCW withdraws the prefixes originated by Pakistan Telecom and the hijack ends, a little over two hours after it began.

**Defender's view.** The RIPE report shows how the event was reconstructed from public route collectors, which is also how operators watch for hijacks of their own prefixes in real time. The longer-term fixes are for providers to filter which prefixes their customers may announce, and for origins to publish signed statements of which AS may announce which prefix, the **RPKI** (Resource Public Key Infrastructure, [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480)), so routers can reject announcements from the wrong origin. Route hijacks are taught in depth in the network attacks course.

> **key:** Routing is decided hop by hop from tables, and the most specific matching prefix wins. On the internet those tables are built from announcements other networks make, which BGP accepts on trust unless someone filters or validates them.

**Predict:** YouTube could not stop Pakistan Telecom's announcement directly. Using only longest prefix match, how could it pull its traffic back, and why does announcing the same /24 not fully work?

*Answer:* Announce something **more specific** than the hijack: two /25s that together cover the /24. Every router that hears them prefers /25 over /24. Announcing the identical /24 only ties on prefix length, so other BGP rules (such as shortest AS path) decide, and part of the internet keeps choosing the hijacker. That is exactly the sequence RIPE recorded at 20:07 and 20:18 UTC.

**Quiz:** A router has routes for `208.65.152.0/22` (to X), `208.65.153.0/24` (to Y) and `0.0.0.0/0` (to Z). Where does it send a packet for `208.65.155.4`?
A. Y, because /24 is the longest prefix in the table
B. Z, because only exact matches count
C. X, because 208.65.155.4 is inside the /22 (152.0 to 155.255) but not inside the /24
D. It drops the packet as ambiguous

*Answer:* C. X, because 208.65.155.4 is inside the /22 (152.0 to 155.255) but not inside the /24. Longest prefix match only chooses among prefixes that actually contain the address. 208.65.152.0/22 spans 208.65.152.0 to 208.65.155.255, so it matches; the /24 covers only 208.65.153.x. The default route also matches but is shorter.

**Quiz:** traceroute shows the routers on the path to a host. Which mechanism makes each router reveal itself?
A. Routers answer a special 'who are you' broadcast
B. Each probe has a TTL one higher than the last; the router where it reaches zero sends back ICMP time exceeded from its own address
C. BGP announcements list every router on the path
D. The destination host sends back a list of routers it was reached through

*Answer:* B. Each probe has a TTL one higher than the last; the router where it reaches zero sends back ICMP time exceeded from its own address. TTL is a hop counter for loop protection. A router that decrements it to zero must drop the packet and may send an ICMP time exceeded message, whose source address is the router itself. traceroute raises the TTL step by step to collect one router per step.

## Lesson 7: Ports, sockets and NAT

An IP address gets a packet to the right machine. But one machine runs many programs that talk on the network at once: a web server, an SSH server, your browser's twenty tabs. A **port** is a 16-bit number (0 to 65535) in the transport header that says which program a packet is for. Think of the IP address as a building's street address and the port as the flat number.

RFC 6335 divides the range: **system** or well-known ports 0 to 1023, **user** ports 1024 to 49151 (registered by IANA, the Internet Assigned Numbers Authority), and **dynamic** ports 49152 to 65535, never assigned, which RFC 6335 recommends operating systems hand to clients for their side of a connection (often called ephemeral ports; Linux by default uses 32768 to 60999).

Ports worth knowing by heart: 22 SSH (Secure Shell, encrypted remote login), 23 Telnet (old unencrypted remote login), 25 SMTP (Simple Mail Transfer Protocol, mail between servers), 53 DNS, 67 and 68 DHCP, 80 HTTP, 443 HTTPS (HTTP inside TLS encryption, lesson 12), 445 SMB (Server Message Block, Windows file sharing) and 3389 RDP (Remote Desktop Protocol, Windows remote desktop). A server **listens** on a known port; a client connects from an ephemeral one.

A **socket** is the operating system's handle for one end of a network conversation: a program asks for a socket, then binds, listens, connects, sends and receives through it. A TCP connection is identified by its **5-tuple**: protocol, source IP, source port, destination IP, destination port. That tuple is also the basic unit of firewall rules and flow logs (records that summarise each conversation by its 5-tuple, start time, duration and bytes).

**Animation: A TCP echo server and client with Python sockets**
1. Create a socket: AF_INET means IPv4, SOCK_STREAM means TCP (a byte stream).
2. Bind to 127.0.0.1 port 9000 and listen. Loopback means only programs on this machine can connect: a safe lab setup.
3. accept() blocks until a client completes the TCP handshake (next lesson), then returns a new socket for that one connection.
4. The client connects. The OS picks an ephemeral source port for it, say 51514. The connection's 5-tuple is now fixed.
5. Client sends 5 bytes; the server receives them and sends back 'echo: hello'.
6. The client prints the reply and both sides close.

**Case: Mirai, 2016.** A port that listens on the internet is an open door, and attackers scan for doors at scale. Mirai was malware that built a **botnet** (a network of hijacked devices, "robot network") out of cameras, video recorders and routers. A study presented at USENIX Security 2017 (the security conference of USENIX, a computing systems association) by Manos Antonakakis and colleagues describes how each bot sent TCP SYN probes (the first packet of a TCP handshake, next lesson) to random IPv4 addresses on **Telnet ports 23 and 2323**, then tried 10 username and password pairs picked from a list of **62 default credentials**. Successful logins were sent to a report server, and a separate loader program then logged in and installed the malware.

The botnet peaked at about 600,000 infected devices and launched distributed denial-of-service floods (DDoS: many machines flooding one target until it cannot serve real users), including a 623 Gbps (gigabits per second) attack on journalist Brian Krebs's blog on 21 September 2016 and attacks on the DNS provider Dyn on 21 October 2016.

> **tip:** Defender's checklist from Mirai: know every port your devices expose (scan yourself), close Telnet, change default passwords, and alert on inbound SYNs to 23/2323 or, worse, outbound SYNs from your own cameras to random internet addresses: that means they are already infected and scanning.

**NAT.** IPv4 has only about 4.3 billion addresses, far fewer than devices. Homes and companies therefore use private addresses inside and share one or a few public addresses through **NAT** (Network Address Translation, [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022)). The common form, which RFC 3022 calls NAPT (network address port translation), rewrites both the source address and the source port of outgoing packets and remembers the mapping in a table, so replies can be translated back.

**Animation: A home router's NAT table**
1. Laptop 192.168.1.23 opens a connection from port 51514 to 198.51.100.10:443. The private source address cannot be used on the internet.
2. The router rewrites the source to its public address 203.0.113.7 (pub) with a free port, 40001, and stores the mapping.
3. A second device, 192.168.1.40, also uses port 51514. The router gives it a different public port, 40002, so replies can be told apart.
4. A reply arrives for 203.0.113.7:40002. The table says: translate back to 192.168.1.40:51514. The server never learns the private address.
5. An unsolicited packet arrives for port 45000. No entry exists, so the router has nowhere to send it and drops it.

> **warn:** NAT is not a firewall. It drops unsolicited inbound packets only as a side effect of having no table entry. Port-forwarding rules, devices that open forwards automatically, IPv6 (often no NAT at all) and connections started from inside all bypass that "protection". Use an actual firewall policy.

**Quiz:** A server logs a connection from `203.0.113.7:40002`. What can it conclude about the client?
A. Its private address is 192.168.1.40
B. It is the only device at that site
C. The connection came through 203.0.113.7, possibly from one of many devices behind NAT
D. It is a server, because its port is above 1023

*Answer:* C. The connection came through 203.0.113.7, possibly from one of many devices behind NAT. Behind NAT, many devices share one public address and the server sees only the translated address and port. Mapping that back to a device needs the NAT device's own logs, which is why incident responders ask for router or firewall NAT logs with exact timestamps and ports.

**Quiz:** Which 5-tuple field is usually different for two browser tabs connected to the same HTTPS server from one laptop?
A. The source port
B. The destination port
C. The protocol
D. The destination IP

*Answer:* A. The source port. Both tabs talk TCP to the same server address on port 443. The OS gives each connection its own ephemeral source port, which is what keeps the two byte streams apart.

## Lesson 8: TCP: handshake, sequence numbers, flags and teardown

IP delivers packets on a best-effort basis: they can be lost, duplicated or arrive out of order. **TCP** (Transmission Control Protocol, RFC 9293) builds a reliable, ordered **byte stream** on top. Its tools are simple. Every byte gets a **sequence number**. The receiver sends back an **acknowledgment number**: "I have everything before byte N, send N next". Anything not acknowledged in time is sent again. A **window** field tells the sender how much more the receiver can accept right now.

Tiny example: if the client's bytes are numbered from 4001 and it sends 100 bytes, the server answers with acknowledgment 4101, meaning "bytes 4001 to 4100 arrived, 4101 is next".

Each TCP segment carries one-bit **flags** that say what kind of segment it is. RFC 9293 lists the ones in use: **SYN** (synchronize sequence numbers, opens a connection), **ACK** (the acknowledgment field is valid), **FIN** (no more data from the sender), **RST** (reset: abort the connection now), **PSH** (push: deliver to the application promptly), **URG** (urgent pointer valid), and the congestion signals **ECE** (ECN-Echo) and **CWR** (Congestion Window Reduced), used by Explicit Congestion Notification (ECN) to report congestion without dropping packets.

**Animation: The TCP flag bits for common segments**
1. Bits left to right: CWR, ECE, URG, ACK, PSH, RST, SYN, FIN. SYN alone: 'I want to open a connection, my sequence numbers start here.' The first packet of every TCP connection, and the probe a port scanner sends.
2. SYN plus ACK: the server agrees, acknowledges the client's SYN and sends its own starting sequence number. Seeing this from a port means something is listening.
3. ACK alone: completes the handshake, and from then on acknowledges data. Almost every segment after the first has ACK set.
4. PSH plus ACK: a segment carrying application data, such as an HTTP request.
5. FIN plus ACK: 'I have finished sending.' Each direction closes separately.
6. RST: 'abort'. Sent when a segment arrives for a port with no listener, or when an application kills a connection. No graceful goodbye.

**Animation: One whole TCP connection, with the numbers**
1. Handshake step 1: the client sends SYN with its initial sequence number (ISN), 4000 in this toy example. The SYN itself consumes one sequence number.
2. Step 2: the server replies SYN-ACK with its own ISN 9000 and ack=4001, meaning 'I got your SYN, your next byte is 4001'.
3. Step 3: the client acknowledges with ack=9001. This is the three-way handshake; both sides now know both starting numbers. State: ESTABLISHED.
4. The client sends 100 bytes (sequence 4001 to 4100). The server acknowledges 4101.
5. The server answers with 300 bytes (9001 to 9300); the client acknowledges 9301. Simplified: real stacks often combine an ACK with data going the other way.
6. Teardown: the client sends FIN (it consumes one sequence number, 4101); the server acknowledges 4102. The client can still receive.
7. The server sends its own FIN (9301), the client acknowledges 9302 and waits in TIME-WAIT, twice the maximum segment lifetime (RFC 9293 takes MSL as 2 minutes), so stray old segments die out.

**Why the starting number must be unguessable.** If an attacker who cannot see the traffic (an **off-path** attacker) could guess the sequence numbers of a connection, they could inject forged segments that the receiver accepts as genuine, or reset it. RFC 9293 therefore requires a fresh 32-bit ISN per connection and recommends computing it as a clock value plus a keyed hash of the two addresses and ports: `ISN = M + F(localip, localport, remoteip, remoteport, secretkey)`. [RFC 6528](https://www.rfc-editor.org/rfc/rfc6528), "Defending against Sequence Number Attacks" (now folded into RFC 9293, which obsoletes it), explains the reasoning; the attacks themselves belong to the network attacks course.

**What a port scanner sees.** The handshake leaks whether a port is open before any data is sent. Nmap (Network Mapper, a free port scanner) in its default "SYN scan" sends a SYN and reads the answer, as its documentation explains: SYN-ACK means **open**; RST means **closed** (RFC 9293 says a host answers a segment for a port with no listener with a reset); no answer, or an ICMP unreachable error, means **filtered**, usually by a firewall. Because the scanner never completes the handshake, this is also called half-open scanning. Scan only your own machines, a lab, or systems you have written permission to test: unauthorised scanning can break the law and the target's terms.

**Animation: Three ports, three answers**
1. Port 22: SYN gets SYN-ACK, so something is listening. The scanner answers RST instead of completing the handshake.
2. Port 23: the host answers RST-ACK. Nothing listens there: closed, but the host is clearly alive.
3. Port 25: nothing comes back, even after a retry. A firewall probably dropped the probe: filtered. Dropping silently tells a scanner the least.

```
# Only SYN set, ACK not set: connection attempts (and SYN scan probes)
sudo tcpdump -n -i eth0 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'

# Resets: lots of them pointing at one scanner suggests it is hitting closed ports
sudo tcpdump -n -i eth0 'tcp[tcpflags] & tcp-rst != 0'
```
*pcap-filter syntax (used by tcpdump and Wireshark capture filters): tcp[tcpflags] is the flags byte, tested with bit masks.*

> **tip:** Defender's signals at layer 4: one source sending SYNs to many ports or many hosts (a scan); many SYNs with no completed handshakes (a scan, or a SYN flood: a stream of handshake openings, often from forged addresses, meant to fill the server's table of half-open connections); bursts of RSTs. Each shows up in firewall logs, flow records and captures before any application log notices anything.

**Predict:** A host receives a SYN for port 8080, where no program is listening and no firewall interferes. What does it send back, and what does that tell a scanner?

*Answer:* A **RST** (with ACK). RFC 9293 says a segment arriving for a connection that does not exist is answered with a reset. The scanner learns two things: the port is **closed**, and the **host is up**. That is why careful networks drop probes to unused ports at a firewall instead: silence reveals less than a reset.

**Quiz:** The client's ISN is 7000. It sends SYN, completes the handshake, then sends 250 bytes. What acknowledgment number should the server send after receiving them?
A. 7250
B. 7001
C. 7251
D. 250

*Answer:* C. 7251. The SYN consumes sequence number 7000, so data starts at 7001. 250 bytes cover 7001 to 7250, and the acknowledgment names the next expected byte: 7251.

**Quiz:** Why does RFC 9293 want initial sequence numbers to be unpredictable?
A. So an attacker who cannot see the connection cannot forge segments the receiver would accept
B. To compress the data stream
C. Because the network card requires random numbers
D. To hide the port numbers from firewalls

*Answer:* A. So an attacker who cannot see the connection cannot forge segments the receiver would accept. A receiver accepts segments whose sequence numbers fall in the expected window. A predictable ISN lets a blind attacker hit that window and inject data or resets. Randomness keyed by a secret makes the window a needle in a 32-bit haystack.

## Lesson 9: UDP and ICMP: no handshake, and messages about the network

Not every program wants TCP's handshake and retransmissions. **UDP** (User Datagram Protocol, RFC 768) sends independent messages called **datagrams** (a datagram is a self-contained message that carries its own addressing). Its header is just 8 bytes: source port, destination port, length and checksum. No connection, no ordering, no retransmission; the program gets each datagram or nothing.

UDP suits small question-and-answer exchanges and real-time traffic: DNS queries (port 53), DHCP (67 and 68), voice and video calls, online games, and many VPNs (lesson 13). Low overhead is the benefit. The security cost follows directly from "no handshake".

With TCP, a spoofed source address cannot start a real conversation: the server's SYN-ACK goes to the forged address and the handshake never completes (spoofed SYNs can still fill a server's table of half-open connections, the SYN flood, but they cannot fetch a big answer). With UDP, a single datagram is a complete request, and the server sends its answer to whatever source address the request claims. If the answer is much larger than the request, an attacker can bounce traffic off public servers onto a victim. This is a **reflection and amplification** attack: reflection because servers reflect the traffic, amplification because they enlarge it.

**Animation: Reflection and amplification with spoofed UDP**
1. The attacker sends small UDP requests to many public servers, each forged with the victim's IP as source address.
2. Each server answers the address in the request. They are not hacked; they are doing their job for a request they cannot tell is forged.
3. The responses are far larger than the requests, so the victim receives much more traffic than the attacker sent, from thousands of legitimate-looking sources.
4. Defences: networks drop forged sources at their edge (BCP 38), servers stop answering UDP on the internet, and the victim gets help absorbing traffic upstream.

**Case: memcached and GitHub, 2018.** Memcached is an in-memory cache server that, at the time, also answered on UDP port 11211. Marek Majkowski of Cloudflare (a web security and content delivery company) reported on 27 February 2018 that a 15-byte request could trigger a 750 kB response, an amplification of 51,200 times. The next day, 28 February, GitHub was unavailable from 17:21 to 17:26 UTC and intermittently until 17:30. GitHub's incident report describes an amplification attack using this memcached technique, from over a thousand different autonomous systems, peaking at **1.35 Tbps** (terabits per second) via 126.9 million packets per second.

**Detection and response**, in GitHub's words: monitoring flagged an anomaly in the ratio of ingress to egress traffic. Engineers then changed GitHub's BGP announcements so traffic flowed through Akamai, a provider with more edge capacity, whose access control lists mitigated the attack at its border; GitHub reported full recovery at 17:30 UTC. **Prevention**: memcached 1.5.6 disabled UDP by default, per its release notes.

**Animation: One memcached request versus its response (Cloudflare's figures)**
1. Bytes the attacker sends per request: 15. At this scale the bar is invisible, which is the point.
2. Bytes the reflected response can carry: about 750 kB, roughly 50,000 times the request (Cloudflare's 51,200x counts a kB as 1,024 bytes). The victim, not the attacker, receives it.

**ICMP** (Internet Control Message Protocol, RFC 792) carries messages about the network itself, inside IP packets. The ones you will meet most, by type number:

- **8 echo request** and **0 echo reply**: used by `ping`. Mike Muuss, a computer scientist at the US Army Ballistic Research Laboratory (BRL) who wrote ping for UNIX in December 1983, named it after the sound a sonar makes, since it works by echo-location ([The Story of the PING Program](https://ftp.arl.army.mil/~mike/ping.html)).
- **3 destination unreachable**, with codes such as 3 port unreachable (the UDP equivalent of a TCP reset) and 4 fragmentation needed (the packet is too big for the next link and is marked do not split).
- **11 time exceeded**: a router's report that a packet's TTL ran out, the basis of traceroute.

**Animation: traceroute: raising the TTL one hop at a time**
1. Probe 1 has TTL 1. The first router decrements it to 0, drops it and returns ICMP type 11 from its own address: hop 1 found.
2. Probe 2 has TTL 2. It passes the first router (TTL now 1) and dies at the second, which reveals itself.
3. Probe 3 reaches the target. With UDP probes to an unlikely port, the target answers ICMP port unreachable (type 3, code 3): destination reached, stop.

> **warn:** "Block all ICMP" is a common overreaction. It hides hosts from ping sweeps, but it also breaks useful signals such as fragmentation needed (type 3, code 4), which hosts rely on to size their packets. Filter selectively: allow the error messages your network needs, rate-limit echo, and log the rest.

**Quiz:** Why are amplification attacks built on UDP services rather than TCP services?
A. UDP is always faster than TCP
B. UDP servers are usually unpatched
C. TCP traffic is encrypted, UDP is not
D. A single forged UDP datagram is a whole request, so the server replies to the forged address; TCP needs a handshake the spoofer cannot complete

*Answer:* D. A single forged UDP datagram is a whole request, so the server replies to the forged address; TCP needs a handshake the spoofer cannot complete. The handshake is TCP's accidental anti-spoofing check: the SYN-ACK goes to the real owner of the forged address and nothing further happens. UDP has no such step, so any server that answers a small UDP request with a big reply is a potential amplifier.

**Quiz:** GitHub's first signal in 2018 was an anomaly in the ratio of ingress (incoming) to egress (outgoing) traffic. Why is that ratio a good detector for this attack?
A. Reflected responses arrive in huge volume without matching requests from GitHub, so incoming traffic jumps far above outgoing
B. Because memcached traffic is always outgoing
C. Because BGP announcements change the ratio
D. Because the attacker's packets carry a special flag

*Answer:* A. Reflected responses arrive in huge volume without matching requests from GitHub, so incoming traffic jumps far above outgoing. Normal web serving sends much more out than it takes in. A reflection flood is pure unsolicited inbound traffic, so the ratio flips sharply. Volume and ratio monitoring catches this class of attack whatever service is being abused.

## Lesson 10: DNS: from a name to an address, end to end

People type names; packets need IP addresses. **DNS** (Domain Name System, RFC 1034 and 1035) is the distributed database that maps one to the other. Names form a tree read right to left: the **root** (written as a final dot), then a **TLD** (top-level domain) such as `com`, then `example`, then `www`. Each part of the tree is a **zone** run by someone, and that operator's **authoritative** name servers hold the true records for it.

DNS stores typed **records**. The most common: **A** (an IPv4 address), **AAAA** (an IPv6 address, which is four times as long as an IPv4 one), **CNAME** (canonical name: "this name is an alias for that one"), **MX** (mail exchanger: where to deliver email), **NS** (name server: who is authoritative for a zone) and **TXT** (free text, widely used for verification and email security policies).

Three kinds of software take part. Your operating system has a **stub resolver** that only asks one question and waits. It asks a **recursive resolver** (run by your ISP, your company or a public service), which does the legwork: it starts at one of the root servers (13 named root servers, run by 12 independent organisations, per [root-servers.org](https://root-servers.org/)), follows **referrals** down the tree, and **caches** every answer for as long as the record's **TTL** (time to live, in seconds, set by the zone's owner) allows. DNS normally uses UDP port 53, and TCP port 53 for large answers.

**Animation: Resolving www.example.com from scratch, then from cache**
1. The laptop's stub resolver asks the recursive resolver for the A record of www.example.com, and waits.
2. The resolver's cache is empty, so it asks a root server. The root does not know the answer, but returns a referral: the NS records for the .com servers.
3. It asks a .com server, which refers it to the name servers for example.com, with their addresses attached ('glue' records).
4. The authoritative server for example.com answers: A 198.51.100.10 (a documentation address in this example), TTL 3600 seconds.
5. The resolver caches the answer and every referral, then replies to the laptop. Several round trips were needed, all usually in plaintext UDP.
6. Another user asks within the hour: answered straight from cache. Caching makes DNS fast, and it also means a poisoned entry is served to everyone until it expires.

**How a resolver decides an answer is genuine.** It sent a query over UDP, so it accepts the first reply that matches: the right question, coming from the IP address of the server it asked, arriving at the source port it used, and carrying the same 16-bit **transaction ID** it chose (RFC 5452 lists these four checks). The server's address is public and a UDP source address can be forged, so in practice the attacker must guess the ID and the port. Nothing in classic DNS proves the answer itself is genuine. Anyone who can send a matching forged reply before the real one arrives gets their answer cached. That is **DNS cache poisoning**.

```
import os, socket, struct

def dns_query(name, resolver="1.1.1.1"):          # a public recursive resolver
    qid = int.from_bytes(os.urandom(2), "big")      # random 16-bit transaction ID
    header = struct.pack(">HHHHHH", qid, 0x0100, 1, 0, 0, 0)  # flags: recursion desired; 1 question
    qname = b"".join(bytes([len(p)]) + p.encode() for p in name.split(".")) + b"\x00"
    question = qname + struct.pack(">HH", 1, 1)     # type A (IPv4 address), class IN (internet)
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:   # UDP
        s.settimeout(3)
        s.sendto(header + question, (resolver, 53))
        resp, _ = s.recvfrom(512)
    print("ID matches:", struct.unpack(">H", resp[:2])[0] == qid)
    print("answers:", struct.unpack(">H", resp[6:8])[0])

dns_query("example.com")
```
*A DNS query built by hand over UDP, to see the 16-bit ID and port 53. Run it only against resolvers you are allowed to use. Day to day, the tools `dig example.com A` (Linux, macOS) and `nslookup example.com` (Windows too) do the same and print the answer.*

**Case: Kaminsky, 2008 (CVE-2008-1447).** CERT/CC (the CERT Coordination Center at Carnegie Mellon, which coordinates vulnerability disclosure) published note VU#800113 on 8 July 2008, crediting Dan Kaminsky, a security researcher at the security consultancy IOActive. CERT notes that with a 16-bit random ID an attacker needs on average 32,768 attempts, and that many resolvers used a fixed source port, so the ID was the only secret.

Poisoning was known before, but each attempt had to wait for the real answer's TTL to expire. Kaminsky's insight, as the illustrated guide by Steve Friedl, author of the Unixwiz.net technical guides, explains: ask the resolver for random names that cannot be cached (`www12345678.` plus the target domain), so every query starts a fresh race; and make the forged reply carry **authority** records claiming the attacker's servers run the whole domain. One win poisons the entire zone.

**Animation: Chance a resolver accepts a forged reply (simplified)**
1. Simplified model: each forged reply independently guesses one value. With only the 16-bit ID to guess, 65,536 guesses give about a 63% chance and 200,000 about 95%. Kaminsky's random names make that many tries easy.
2. Add a random source port (CERT: about 16 more bits) and the space is 2^32. After 200,000 forged replies the chance is about 0.005%. That is the 2008 emergency patch in one picture.

**Defences.** The immediate fix in 2008 was **source port randomisation**, which CERT says adds roughly 16 bits of randomness; [RFC 5452](https://datatracker.ietf.org/doc/html/rfc5452) later collected such measures. The long-term fix is **DNSSEC** (DNS Security Extensions, [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033)), in which zones sign their records so resolvers can verify them. Defenders also watch resolver logs for floods of queries for random subdomains of one domain and for spikes of replies with mismatched IDs.

**DNS is also a single point of failure.** The Mirai botnet from lesson 7 attacked the DNS provider Dyn on 21 October 2016: when the servers that answer for many companies' names are flooded, those companies' sites become unreachable by name even though their own servers are fine.

**And a privacy leak:** classic DNS is plaintext, so anyone on the path sees every name you look up. DNS over HTTPS ([RFC 8484](https://www.rfc-editor.org/rfc/rfc8484)) encrypts the queries, which protects users and also removes a signal network defenders relied on.

**Quiz:** A resolver sends a query with transaction ID 0x1a2b from source port 33333. Which forged reply would it accept?
A. One with ID 0x1a2b, for the same question, sent to port 53
B. One with ID 0x1a2b, for the same question, arriving at port 33333 before the real reply
C. Any reply arriving at port 33333, whatever its ID
D. Any reply signed by the attacker

*Answer:* B. One with ID 0x1a2b, for the same question, arriving at port 33333 before the real reply. Classic DNS matching is: same question, same ID, sent from the queried server's address (which a spoofer simply forges) to the port the query came from, and first one wins. A reply to port 53 would not reach the waiting query, and a wrong ID is ignored. Source port randomisation makes the attacker guess the port as well as the ID.

**Quiz:** What made Kaminsky's 2008 technique so much more dangerous than earlier cache poisoning?
A. It broke the encryption on DNS
B. It required access to the root servers
C. Random uncached names allowed unlimited fresh races, and forged authority records hijacked a whole domain, not one name
D. It worked only against stub resolvers on Windows

*Answer:* C. Random uncached names allowed unlimited fresh races, and forged authority records hijacked a whole domain, not one name. Earlier attacks lost a race and then had to wait out the TTL of the real answer. Asking for names that cannot be in cache removes that wait, and poisoning the delegation (NS plus glue) gives the attacker every name in the zone. Classic DNS has no encryption to break.

## Lesson 11: HTTP: requests, responses, headers and cookies

**HTTP** (Hypertext Transfer Protocol; hypertext is text with links to other text) is the application protocol of the web, defined today by RFC 9110 (meaning) and RFC 9112 (the HTTP/1.1 message format). A client sends a **request**; a server returns a **response**. In HTTP/1.1 both are plain text over a TCP connection, which is why you can type one by hand.

A request has a **request line** (method, target path, version), then **header fields** (`Name: value`, one per line), a blank line, and an optional **body**. A response has a **status line** (version, three-digit status code, reason), headers, a blank line and a body.

```
POST /login HTTP/1.1
Host: shop.example
Content-Type: application/x-www-form-urlencoded
Content-Length: 19

user=ana&pw=hunter2

HTTP/1.1 302 Found
Location: /account
Set-Cookie: session=8f3a1c9e; Secure; HttpOnly; SameSite=Lax
Content-Length: 0
```
*A login request and its response, as they look on the wire. Over plain HTTP, every observer on the path sees the password and the session cookie (and modern browsers refuse a Secure cookie set over plain HTTP, so in practice this exchange belongs on HTTPS).*

**Methods** say what the client wants (RFC 9110): `GET` fetch, `HEAD` fetch headers only, `POST` submit data for processing, `PUT` replace a resource, `DELETE` remove it, `OPTIONS` ask what is allowed, `CONNECT` open a tunnel through a proxy (an intermediary that relays requests, lesson 13). GET, HEAD and OPTIONS are **safe** (they should not change anything on the server); PUT and DELETE are also **idempotent** (repeating them has the same effect as doing them once). Servers that change data on a GET break these promises, and attackers notice.

**Status codes** come in five classes: **1xx** informational, **2xx** success (200 OK), **3xx** redirection (301 Moved Permanently, 302 Found, 304 Not Modified), **4xx** client error (400 Bad Request, 401 Unauthorized, meaning "not authenticated", 403 Forbidden, 404 Not Found), **5xx** server error (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable).

**Animation: Logging in: how a cookie turns stateless HTTP into a session**
1. The browser asks for the login page. HTTP itself is stateless: each request stands alone, and the server does not remember the browser between requests.
2. The user submits the form: a POST with the username and password in the body.
3. Correct password. The server creates a random session ID, stores it, and returns it in a Set-Cookie header with a redirect.
4. From now on the browser attaches Cookie: session=... to every request to that site. The server looks the ID up and knows who is asking.
5. Attacker's view: the cookie is a bearer token. Whoever presents it is Ana, no password needed. Over plain HTTP anyone on the path can copy it.

**Cookies** (RFC 6265) are small name and value pairs a server asks the browser to store and send back. Their attributes are security controls:

- `Secure`: send the cookie only over secure (HTTPS) connections.
- `HttpOnly`: do not expose it to scripts in the page, which limits theft through injected JavaScript.
- `SameSite` (`Strict`, `Lax` or `None`, documented on [MDN's Set-Cookie page](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)): whether to send it on requests that start from other sites, a defence against cross-site request forgery (CSRF: another site makes your browser send a request to this one, and the browser attaches your cookie, so the request runs as you).
- `Domain`, `Path`, `Expires` and `Max-Age`: where and how long the cookie applies.

The web security courses go deep on cookies and sessions; here the point is that a session cookie is a credential travelling in a header.

```
import socket

request = (
    "GET / HTTP/1.1\r\n"
    "Host: example.com\r\n"          # required in HTTP/1.1 (RFC 9112)
    "User-Agent: course-demo\r\n"
    "Connection: close\r\n"
    "\r\n"                            # blank line: end of headers
)
with socket.create_connection(("example.com", 80)) as s:   # plain HTTP, port 80
    s.sendall(request.encode())
    response = b""
    while chunk := s.recv(4096):
        response += chunk

head, _, body = response.partition(b"\r\n\r\n")
print(head.decode())          # status line and headers, e.g. "HTTP/1.1 200 OK"
```
*Python: an HTTP/1.1 request typed by hand over a TCP socket. In code, a line ends with the two characters carriage return and line feed.*

> **tip:** Defender's view: web server **access logs** record the client address, time, method, path, status code, size and user agent of every request. Patterns to know: bursts of 404s across many paths (content discovery scanning), many 401s or failed POSTs to /login from one source (password guessing), and 5xx spikes (something broke, possibly under attack).

**Quiz:** A log shows 3,000 requests in two minutes from one IP, almost all `404 Not Found`, for paths like `/admin`, `/backup.zip`, `/.git/config`. What is most likely happening?
A. A user with a broken bookmark
B. Automated scanning for forgotten or sensitive files
C. A denial-of-service attack using amplification
D. Normal search engine indexing

*Answer:* B. Automated scanning for forgotten or sensitive files. Thousands of guessed paths in a short time, mostly missing, are the fingerprint of a content discovery scanner looking for admin panels, backups and exposed repositories. The rare 200 among them is the line to investigate first.

**Quiz:** A session cookie is set with `HttpOnly` but not `Secure`, and the site is also reachable over plain HTTP. What risk remains?
A. Scripts in the page can read the cookie
B. The cookie is sent to every other website
C. None, HttpOnly covers both cases
D. The browser may send the cookie over an unencrypted connection, where anyone on the path can read it

*Answer:* D. The browser may send the cookie over an unencrypted connection, where anyone on the path can read it. HttpOnly only hides the cookie from page scripts. Without Secure, the browser will include it on plain http:// requests to the site, and those cross the network in clear text. Set both, and serve the site only over HTTPS.

## Lesson 12: HTTPS and TLS at a glance: what encryption hides and what it does not

Everything so far crosses the network readable by anyone on the path. **TLS** (Transport Layer Security, version 1.3 defined in RFC 9846) fixes that for one connection. It is the successor to **SSL** (Secure Sockets Layer), whose last version, SSL 3.0, was formally deprecated in 2015 ([RFC 7568](https://www.rfc-editor.org/rfc/rfc7568)); people still say "SSL" out of habit. **HTTPS** is simply HTTP sent inside a TLS connection, normally on TCP port 443.

RFC 9846 states the three things TLS provides: **authentication** (the server always proves who it is, with a certificate: a document, signed by a trusted authority, that binds the server's name to its public key. In public key cryptography each party has a key pair: a public key anyone may know and a private key only the owner holds; a signature made with the private key can be checked with the public key, so only the real owner can produce it), **confidentiality** (only the two endpoints can read the data) and **integrity** (data cannot be changed in transit without detection).

**Animation: A TLS 1.3 handshake, simplified**
1. After the TCP handshake, the client sends ClientHello: supported ciphers, a key share for agreeing on keys, and the server name it wants (SNI, server name indication). All in clear, unless Encrypted Client Hello (ECH, RFC 9849) hides the name.
2. ServerHello returns the server's key share. Both sides can now compute the same secret keys, which an eavesdropper who saw both key shares cannot.
3. RFC 9846: all handshake messages after ServerHello are encrypted. The server sends its certificate, a signature proving it holds the matching private key, and Finished.
4. The client checks the certificate is valid for the name it asked for and signed by an authority it trusts, then sends its own Finished. One round trip after TCP, the request can go.
5. HTTP now travels inside encrypted TLS records. The path sees records of certain sizes at certain times, not their content.

```
import socket, ssl

ctx = ssl.create_default_context()      # verifies the certificate chain and the host name
with socket.create_connection(("example.com", 443)) as raw:              # TCP handshake
    with ctx.wrap_socket(raw, server_hostname="example.com") as tls:     # TLS handshake, sends SNI
        print(tls.version())             # for example 'TLSv1.3'
        print(tls.getpeercert()["subject"])
        tls.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
        print(tls.recv(100))             # the same HTTP as before, now inside TLS
```
*Python's ssl module turns the plain socket from lesson 11 into HTTPS. If the certificate does not match the name, wrap_socket raises an error instead of connecting.*

**Animation: What a network observer can still see**
1. Plain HTTP: everything is visible to anyone on the path, from addresses to the password in the body.
2. HTTPS: the path, headers, cookies and body are encrypted. Addresses and ports must stay visible so routers can deliver the packets.
3. Still visible: the DNS lookup before the connection (classic DNS is plaintext), the SNI in the ClientHello, and the size and timing of records. Together these usually reveal which site you visit.
4. With encrypted DNS (DNS over HTTPS) the lookup is hidden too. Addresses and traffic shape remain, and so does the SNI unless the site and browser use Encrypted Client Hello (RFC 9849).

**Attacker's view.** TLS defeats passive eavesdropping and tampering on the path, which is why ARP spoofing or a rogue Wi-Fi point mostly yields ciphertext against a well-configured site. Attackers then go for what TLS does not cover: the user clicking through a certificate warning, a site still reachable over plain HTTP (sites close that gap with HSTS, HTTP Strict Transport Security, a header that tells browsers to use only HTTPS for that site and not to let users click through certificate errors), stolen cookies at the endpoint, or a look-alike domain with its own perfectly valid certificate. Attackers also use HTTPS themselves, so malware's traffic blends in with normal browsing.

**Defender's view.** Encryption blinds network sensors to content. Defenders work with what remains (DNS logs, SNI, certificate details, flow records of who talked to whom, how much and how regularly) or decrypt at a point they control, such as a company proxy (next lesson). Certificates, certificate authorities and TLS's internals are the subject of the TLS and PKI (public key infrastructure) course.

> **key:** TLS protects the content of one connection between two endpoints. It does not hide who talks to whom, it does not make the server trustworthy, and it does not protect data once it is decrypted at either end.

**Quiz:** An analyst can no longer read HTTP bodies since the company moved to HTTPS. Which question can they still answer from network data alone?
A. Which internal laptop connected to which external server name, when, and how much data moved
B. Which password a user typed on a login form
C. Which file path the user downloaded
D. What the session cookie value was

*Answer:* A. Which internal laptop connected to which external server name, when, and how much data moved. Addresses, ports, timing and volumes are in the IP and TCP headers, and the server name is in the DNS query and the SNI. The password, path and cookie are inside the encrypted HTTP message.

**Quiz:** A user connects to `https://bank.example`. Why can a device in the middle (say, after ARP spoofing) not simply read the traffic by pretending to be the bank?
A. Because ARP spoofing does not work on Wi-Fi
B. Because the device cannot present a certificate for bank.example signed by an authority the browser trusts, so the handshake fails or warns
C. Because TLS hides the IP addresses
D. Because port 443 cannot be intercepted

*Answer:* B. Because the device cannot present a certificate for bank.example signed by an authority the browser trusts, so the handshake fails or warns. The device can relay packets, but to decrypt it must complete the TLS handshake as bank.example, and that requires a trusted certificate and the matching private key. Without them the browser shows an error. On a site with HSTS the browser does not even offer to continue; otherwise the attack depends on the user ignoring the warning, or on the device trusting the interceptor's certificate authority, as company proxies arrange.

## Lesson 13: Proxies, VPNs and firewalls

Real networks rarely connect a laptop straight to a server. Traffic passes through **intermediaries** that relay, wrap or filter it, and each one changes what the attacker and the defender can see.

RFC 9110 names the HTTP intermediaries precisely. A **proxy** (a stand-in acting for someone else) is chosen by the client, usually by configuration, and forwards its requests. A **gateway** (a different meaning from the default gateway router of lessons 5 and 6), better known as a **reverse proxy**, sits in front of servers and receives requests as if it were the server, then forwards them inbound. A **tunnel** blindly relays bytes between two connections without reading them, for example after an HTTP `CONNECT`.

**Animation: Forward proxy and reverse proxy**
1. A company's forward proxy: employees' browsers send all web requests through it. The company can log, filter and, if devices trust its certificate, decrypt and inspect.
2. A website's reverse proxy: every visitor connects to it. It terminates TLS, filters attacks and spreads requests across application servers that are never exposed directly.
3. Consequence for logs: the application servers see the reverse proxy's address as the client. The real client address arrives in a header such as Forwarded (RFC 7239), which is only trustworthy if the proxy itself set it.
4. Consequence for attackers: a forward proxy is a single choke point that sees every request, and a reverse proxy is the only door into the application. Both are high-value targets and high-value log sources.

A **VPN** (virtual private network: it behaves like a private link between you and a remote network, while actually running over shared public links) wraps your whole IP packets inside encrypted packets addressed to a VPN server. The server unwraps them and sends them on as if you were on its network. WireGuard, a modern VPN protocol, for example sends all its packets over UDP.

Companies use VPNs to give remote staff access to internal networks. Consumers use them to hide their traffic from the local network or ISP. In both cases the protection is between you and the VPN server only: beyond it, your traffic is as visible as before, and the VPN operator sees all of it.

**Animation: Encapsulation inside a VPN tunnel**
1. The original packet: laptop 10.8.0.2 (its address inside the VPN) to an internal server 10.1.2.3, carrying HTTP.
2. The VPN encrypts the whole original packet, headers included.
3. Then it adds a new outer IP and UDP header: from the laptop's real address to the VPN server. This is what crosses the coffee shop Wi-Fi.
4. The local network sees only 'laptop talks UDP to VPN server', with sizes and timing. The VPN server removes the outer layer and forwards the original packet inside.

A **firewall** is a device or program that allows or blocks traffic between networks according to rules. NIST (the US National Institute of Standards and Technology) describes the main kinds in its firewall guidelines, SP 800-41:

- **Packet filters** judge each packet alone by its addresses, ports and protocol.
- **Stateful inspection** also keeps a **state table** of connections (addresses, ports, connection state) and checks each packet against it, so a packet that claims to belong to an established connection that does not exist is dropped.
- **Application firewalls** understand application protocols, the "layer 7" devices of lesson 2.

NIST recommends **deny by default**: block everything not expressly permitted. Filtering incoming traffic is **ingress filtering** (a broader sense than the anti-spoofing BCP 38 filtering of lesson 4); filtering outgoing traffic is **egress filtering**, which can stop, for example, an infected machine from attacking others.

**Animation: Evaluating packets against a small inbound ruleset**
1. Simplified model: rules are checked top to bottom and the first match decides. Rule 1 allows HTTPS from anywhere; rule 2 allows SSH only from the internal 10/8 network; rule 3 denies everything else.
2. A TCP packet from an external address to port 443 matches rule 1: allowed.
3. An external packet to SSH port 22: rule 1 fails (port), rule 2 fails (source not in 10/8), rule 3 matches: denied. The scanner from lesson 8 sees 'filtered'.
4. An internal admin at 10.0.5.9 connects to port 22: rule 2 matches, allowed.
5. Ordering bug: if 'any any any DENY' were moved above rule 1, nothing would ever be allowed; if a broad ALLOW sat on top, the deny would never be reached. Review rule order, not just rules.

```
import ipaddress as ip

RULES = [  # (protocol, source network, destination port, action); None means any
    ("tcp", "0.0.0.0/0", 443, "ALLOW"),
    ("tcp", "10.0.0.0/8", 22, "ALLOW"),
    (None,  "0.0.0.0/0", None, "DENY"),
]

def decide(proto, src, dport):
    for r_proto, r_src, r_port, action in RULES:          # top to bottom
        if (r_proto in (None, proto)
                and ip.ip_address(src) in ip.ip_network(r_src)
                and r_port in (None, dport)):
            return action                                  # first match wins
    return "DENY"                                          # nothing matched: deny by default

print(decide("tcp", "198.51.100.7", 443))   # ALLOW (rule 1)
print(decide("tcp", "198.51.100.7", 22))    # DENY  (rule 3)
print(decide("tcp", "10.0.5.9", 22))        # ALLOW (rule 2)
```
*The same simplified first-match ruleset as the figure, as code. Real firewalls add state tracking, interfaces, directions and logging.*

> **warn:** A VPN is not anonymity and a firewall is not a security boundary for everything. The VPN provider sees what your ISP used to see, and a firewall that allows port 443 allows every attack that arrives over port 443. Each control answers one question; know which one.

**Quiz:** A web application's logs show every request coming from 10.0.0.5, its own reverse proxy. An incident responder needs the attacker's real IP. Where should they look?
A. Nowhere, the real address is lost forever
B. In the application server's ARP cache
C. In the reverse proxy's own logs, or a forwarding header the proxy itself added
D. In the attacker's Set-Cookie header

*Answer:* C. In the reverse proxy's own logs, or a forwarding header the proxy itself added. The reverse proxy accepted the original connection, so its logs hold the client address, and it can pass that on in a header such as Forwarded. A forwarding header sent by the client itself proves nothing, since clients can write any header they like.

**Quiz:** Using the ruleset above, an external host sends a TCP packet to port 3389. What happens, and which recommendation does that reflect?
A. Denied by rule 3, reflecting NIST's deny-by-default advice
B. Allowed by rule 1, because it is TCP
C. Allowed by rule 2, because 3389 is a user port
D. Dropped by NAT, not by the firewall

*Answer:* A. Denied by rule 3, reflecting NIST's deny-by-default advice. Rules 1 and 2 require ports 443 and 22, so neither matches; the final rule denies. Because the ruleset ends in a catch-all deny, a service someone forgets to list stays blocked rather than exposed.

## Lesson 14: Reading a packet capture like a defender

A **packet capture** records copies of the packets that pass a point in the network, usually into a **pcap** file (packet capture, the format of the libpcap library). Two tools dominate. **tcpdump** is a command-line program that captures and prints packets, one line each. **Wireshark** (formerly called Ethereal, per its FAQ) is a graphical analyzer: a packet list, a pane that decodes every header field of the selected packet layer by layer, and the raw bytes. Both read the same files.

Where you capture decides what you see. As lesson 3 showed, a switch sends your port only your own traffic plus broadcasts. To watch other machines, defenders capture on the hosts themselves, on a gateway, or on a switch **mirror port** configured to copy traffic to a sensor.

Two kinds of filter, easy to confuse:

- A **capture filter** decides which packets are recorded at all. It uses the [pcap-filter](https://www.tcpdump.org/manpages/pcap-filter.7.html) language of the libpcap library (often called BPF syntax, because libpcap compiles it into programs for BPF, the Berkeley Packet Filter, the packet-filtering engine inside the operating system kernel): `tcp port 443`, `host 192.168.1.66`, `arp or udp port 53`.
- A **display filter** is Wireshark's language for hiding and showing packets already captured, using named fields: `tcp.flags.syn == 1 && tcp.flags.ack == 0`, `dns.qry.name contains "example"`, `http.request.method == "POST"`, `arp.duplicate-address-detected`, `tcp.analysis.retransmission`.

```
# Capture DNS and HTTPS on your own lab interface into a file (needs admin rights)
sudo tcpdump -n -i eth0 -w lab.pcap 'udp port 53 or tcp port 443'

# Read it back later, showing only connection attempts (SYN without ACK)
tcpdump -n -r lab.pcap 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'

# -n  no name lookups (faster, and does not send DNS queries that tip anyone off)
# -w  write raw packets to a file;  -r  read packets from a file
```
*tcpdump basics. Open the same lab.pcap in Wireshark to explore it with display filters.*

**Animation: Reading an illustrative capture line by line**
1. Lines 1 and 2: the laptop asks who has the gateway's IP and gets the router's MAC (ending 53:fe). Normal start of any conversation.
2. Lines 3 and 4: a DNS query with ID 4660 ('+' means recursion desired) for an A record; the answer has 1 answer record, 198.51.100.10. Numbers in parentheses are DNS message lengths.
3. Lines 5 to 7: the handshake to port 443. In tcpdump flags, S is SYN, . is ACK, P is PSH, R is RST, F is FIN. It prints the first sequence numbers in full, then relative ones (ack 1).
4. Line 8: 517 bytes with PSH and ACK right after the handshake on port 443: almost certainly a TLS ClientHello. From here on, content is encrypted.
5. Lines 9 to 11: 192.168.1.66 sends SYN to port 22, gets SYN-ACK, and answers with RST instead of completing. That is a half-open SYN scan finding an open port.
6. Lines 12 to 14: same source, same source port, next ports 23 and 25. Port 23 answers RST (closed), 25 is silent (filtered). One host walking through ports: a scan.
7. Line 15: a new ARP reply says 192.168.1.1 is now at ..53:66, not the router's ..53:fe. One IP, two MACs within seconds: likely ARP spoofing, right after a scan. Escalate.

**What defenders look for in captures and flow data:**

1. **Scanning:** one source, many destination ports or hosts, many SYNs with RST or no reply.
2. **Layer 2 trickery:** one IP claimed by two MACs, unexpected DHCP servers.
3. **DNS oddities:** bursts of random subdomains of one domain, very long names (possible DNS tunnelling: data smuggled out inside query names), many failed lookups (the 'name error' response code, usually called NXDOMAIN), lookups of freshly registered names.
4. **Cleartext secrets:** Telnet, FTP (File Transfer Protocol) or HTTP logins and session cookies crossing the wire unencrypted.
5. **Beaconing:** a host contacting the same external address at regular intervals, a common sign of malware checking in with its controller.
6. **Volume anomalies:** traffic ratios that flip, as GitHub saw in 2018.

> **warn:** Captures contain other people's data: passwords, messages, cookies. Capture only on networks and machines you own or are explicitly authorised to monitor, keep the files protected, and delete them when done. Intercepting others' traffic without authorisation is illegal in most countries (the security basics course covers the law).

**Practice legally.** Download real traces from the [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures) page and find the handshakes, DNS lookups and ARP exchanges from this course. Capture your own traffic at home while browsing a few sites. Then try forensics and network challenges on [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University), the beginner wargames on [OverTheWire](https://overthewire.org/wargames/), the free rooms on [TryHackMe](https://tryhackme.com/), and the free defensive investigations on [Blue Team Labs Online](https://blueteamlabs.online/).

**Quiz:** In Wireshark you want only packets where a host tries to open a TCP connection. Which display filter is right?
A. tcp port 80
B. tcp.flags.syn == 1 && tcp.flags.ack == 0
C. tcp[tcpflags] & tcp-syn != 0
D. tcp.flags.reset == 1

*Answer:* B. tcp.flags.syn == 1 && tcp.flags.ack == 0. A connection attempt is the first handshake segment: SYN set, ACK not set. `tcp port 80` and the `tcp[tcpflags]` expression are capture filter (pcap-filter) syntax, not display filter syntax, and the `tcp[tcpflags]` one would also match SYN-ACKs. Resets are a different event.

**Quiz:** A capture shows a laptop resolving a random-looking 40-character subdomain of the same unknown domain every 60 seconds, each followed by a small HTTPS connection to the same IP. What is the best reading?
A. Normal software update checks, nothing to see
B. An ARP spoofing attack in progress
C. A TCP SYN flood against the laptop
D. Possible malware beaconing to a controller, worth isolating the host and investigating

*Answer:* D. Possible malware beaconing to a controller, worth isolating the host and investigating. Regular timing, a single unknown destination and machine-generated names are classic beaconing signs. Legitimate software can beacon too, so the next step is to check the domain and the process on the host, but this pattern deserves investigation.

## Sources

- [Nmap Network Scanning: TCP SYN (Stealth) Scan](https://nmap.org/book/synscan.html)
- [memcached 1.5.6 release notes (UDP disabled by default)](https://github.com/memcached/memcached/wiki/ReleaseNotes156)
