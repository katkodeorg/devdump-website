# Network traffic analysis: Wireshark, Zeek and Suricata

Capture traffic at scale and read pcaps. Filter in Wireshark, pivot through Zeek logs and tune Suricata rules. Fingerprint TLS with JA3 and JA4, find beacons and DNS C2, extract files and work a real infection.

Security · Core · 15 lessons · about 200 minutes · https://devdump.katkode.com/courses/network-traffic-analysis

Why it matters: GCIA, CySA+ and BTL1 all test packet and log analysis; Security+ SY0-801 Security Operations domain (27%); SOC/IR postings name Wireshark/Zeek/Suricata. Existing courses have one pcap lesson.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Choose packets, flows, Zeek logs or alerts to answer a question, and size capture storage and sensor placement
- Read the headers of a pcap file, and write Wireshark display filters that avoid the any/all and existence traps
- Pivot through Zeek's conn, dns, http, ssl, x509 and files logs with uid, fuid and Community ID
- Explain how Suricata content modifiers, sticky buffers and EVE flow_id work, and tune noisy rules
- Compute JA3 and JA4 from a ClientHello, and explain what JARM, JA3S and default certificates reveal about C2
- Score beaconing with robust statistics, and find DNS C2 and tunnels per domain, as in the SUNBURST case
- Extract files from traffic safely and identify their types, and run a network investigation from the first alert to its scope

## Lesson 1: Packets, flows and logs: three kinds of network evidence

**Network traffic analysis** means answering questions about a network from records of its traffic. Which machine talked to which? When, how much, and what did they say? **NSM** (network security monitoring) is the practice of collecting those records all the time. Then the answers already exist when an alert or an incident arrives.

Here is a tiny example from the Zeek documentation. A workstation at 192.168.4.37 downloads a 179 KB Windows program over plain HTTP. You can keep the same download in three very different forms:

1. **Packets**: all 222 packets (93 from the client, 129 from the server) and every byte. As a pcap (packet capture) file, they take about 198 KB.
2. **A flow record**: one line. It says that 192.168.4.37 talked to 23.195.64.241 on TCP port 80, how many packets and bytes went each way, and when.
3. **Transaction logs**: three short lines from Zeek. They say that the client asked `download.microsoft.com` for `wfetch.exe` with a `Wget` user agent. The client got status 200, and the body was a Windows executable.

**Animation: One sensor, four kinds of output**
1. A passive sensor receives a copy of the traffic (lesson 2 covers how). Everything an analyst later knows about the network comes from what this box chose to keep.
2. Full packet capture keeps every byte in pcap files. It answers any question about content, but it fills disks fastest, so it is kept for days.
3. Flow records (NetFlow or IPFIX, from the prerequisite course) keep only who, when and how much. Tiny, so they can be kept for months, but they never show content.
4. Zeek writes transaction logs: one line per connection, DNS query, HTTP request, TLS handshake or file. Far smaller than packets, far richer than flows.
5. Suricata writes alerts when traffic matches a rule. Alerts point at the moment to look; the other three stores say what happened around it.

Each form answers different questions:

- **Packets** answer everything the wire carried: the exact bytes of a request, a downloaded file, a password sent in clear text. Packets cannot read inside encryption any more than you can.
- **Flows** answer *who, when, how much, how often*. That is enough to spot scanning, beaconing (regular check-ins to a server) and large uploads. Flows are cheap enough to keep for a year.
- **Transaction logs** answer protocol questions. Which DNS names did a host look up? Which URLs did it fetch? Which TLS server name and certificate did the server offer? Which files crossed the wire, and what were their hashes?
- **Alerts** answer *did anything match what we already know is bad*. Alerts are only as good as the rules. They say nothing about traffic that no rule describes.

This course teaches the three tools that produce most of this evidence in teams that use open-source tools: **Wireshark** for packets, **Zeek** for logs and **Suricata** for alerts. Then it teaches the analysis techniques that build on these tools.

```
# How much disk does a day of monitoring cost? (illustrative model, stated assumptions)
link_bps    = 10e9      # a 10 Gb/s internet link
utilisation = 0.30      # average use over the day, one direction
conns_per_s = 5000      # new connections per second (assumption for a mid-size site)
conn_line   = 400       # bytes per JSON conn.log line (Zeek docs examples: 363 and 370)
day = 86400

pcap_bytes = link_bps * utilisation / 8 * day
conn_bytes = conns_per_s * conn_line * day
print(f"full packets: {pcap_bytes/1e12:6.1f} TB/day")
print(f"conn.log:     {conn_bytes/1e9:6.1f} GB/day")
print(f"ratio:        {pcap_bytes/conn_bytes:6.0f} to 1")
disk = 200e12           # 200 TB of sensor disk for packets
print(f"200 TB holds {disk/pcap_bytes:.1f} days of full packets")

# full packets:   32.4 TB/day
# conn.log:      172.8 GB/day
# ratio:           188 to 1
# 200 TB holds 6.2 days of full packets
```
*Network speeds use bits per second, and disks use bytes, so divide by 8. The numbers come from a model with the assumptions in the comments. They are not a measurement of any real site. The model counts one direction. A full-duplex link carries traffic both ways, so capturing both can double it.*

**Animation: Full packet capture: terabytes per day**
1. At 10 Gb/s and 30% average use, full capture writes about 32 TB a day (the code above). Drag utilisation and link speed to see how fast it grows.
2. A 1 Gb/s office link at the same 30% writes about 3.2 TB a day: full capture is affordable at the edge of a small site, painful in a data centre.
3. A busy 40 Gb/s link at 50% would write over 200 TB a day. This is why big networks keep packets for days, or only for chosen traffic, and keep logs for months.

So most teams keep **layers with different retention** (how long you keep each kind of record):

- Packets go in a rolling buffer that overwrites the oldest files. They last days.
- Transaction logs and alerts go in a search platform. They last months.
- Flow records last longest of all.

An investigation then works backwards. Alerts and logs find the moment. Packets, if they still exist, prove the detail.

A note on encryption: most traffic today uses TLS (Transport Layer Security). The packets of a TLS session show the handshake and the sizes, not the content. So the value moves towards metadata: names, certificates, timing and fingerprints. Lessons 9 to 13 use this metadata.

> **key:** Packets are the most complete evidence and the most expensive to keep. For anything older than a few days, logs and flows are the evidence you will have. So design your monitoring around the questions that you will need to answer months later.

**Predict:** Your sensor keeps 6 days of pcap and a year of Zeek conn.log. Legal asks about 40 days ago. Did host 10.0.4.17 send anything to 198.51.100.23, and if so, what? What can you answer?

*Answer:* You can answer **whether, when and how much**. Zeek's conn.log has every connection between the two addresses 40 days ago. It records timestamps, durations, byte counts and the service that Zeek recognised. You cannot answer **what** the host sent, because the sensor overwrote the packets 34 days ago. If the connection used TLS, you could not have read the content anyway. But the ssl.log would still give the server name.

This is the normal shape of a real investigation.

**Quiz:** A team wants to detect a workstation that uploads 5 GB to an unknown server at night. They have 4,000 hosts, want a cheap method and want a year of history. Which evidence fits best?
A. Flow records or Zeek conn.log, which record bytes per connection
B. Full packet capture on every link, kept for a year
C. Suricata alerts only, since a rule will match the upload
D. Wireshark running on the analyst's laptop

*Answer:* A. Flow records or Zeek conn.log, which record bytes per connection. Volume questions need byte counts per connection. Flows and conn.log record these counts in a few hundred bytes per connection. A year of full packets for 4,000 hosts is enormous. A Suricata rule fires only if someone wrote a rule for this traffic. A laptop that runs Wireshark sees only its own traffic.

**Quiz:** Even when you can afford to store it, full packet capture usually loses value against modern HTTPS traffic. Why?
A. Because pcap files cannot store encrypted packets
B. Because Wireshark refuses to open TLS traffic
C. Because TLS hides the content and leaves the handshake, sizes and timing, which logs already summarise
D. Because HTTPS packets are too large for the snapshot length

*Answer:* C. Because TLS hides the content and leaves the handshake, sizes and timing, which logs already summarise. A pcap stores the packets of a TLS session perfectly well. But without the session keys, their content is unreadable. What remains (server name, certificate, sizes, timing) is exactly what Zeek and Suricata already record in compact form. Packets still matter for plaintext protocols, for decrypting your own lab traffic, and for proving details.

## Lesson 2: Capturing at scale: taps, mirror ports, drops and retention

Before any analysis, a sensor must receive a faithful copy of the traffic. The prerequisite course introduced the two placements from NIST SP 800-94. (NIST is the US National Institute of Standards and Technology.)

- **Inline**: traffic passes through the sensor, so the sensor can block it.
- **Passive**: the sensor watches a copy of the traffic.

Analysis sensors are almost always passive. Examples are Zeek, packet recorders and Suricata in alert-only mode. The question is where the copy comes from.

Tiny example: a branch office has one 1 Gb/s link to the internet. You want every packet on that link. You can ask the switch to copy the traffic to a spare port. Or you can put a small device in the cable itself.

NIST SP 800-94 describes both options, and one more device. The first option is a **spanning port**: a switch port that you configure to receive a copy of traffic from other ports. Other names for it are mirror port, or SPAN port after Cisco's name for the feature (Switched Port Analyzer).

A spanning port is "relatively easy and inexpensive". But NIST gives three warnings:

- If someone configures the switch wrongly, the port "might not be able to see all the traffic".
- Also, "when a switch is under heavy loads, its spanning port might not be able to see all traffic, or spanning might be temporarily disabled".
- Many switches have only one spanning port.

The other two devices:

- A **network tap** is "a direct connection between a sensor and the physical network media itself, such as a fiber optic cable". It gives the sensor "a copy of all network traffic being carried by the media". Installing a tap usually needs downtime, and you have to buy taps.
- An **IDS load balancer** (often sold as a packet broker) collects copies from several taps or spanning ports. It gives each sensor the share or the kind of traffic that the sensor should see.

**Animation: Why a mirror port drops packets when the network is busy**
1. Simplified model. A full-duplex 1 Gb/s link carries up to 1 Gb/s in each direction at once. Quiet hour: 0.3 Gb/s in plus 0.2 Gb/s out fits easily into a 1 Gb/s mirror port.
2. Busy hour: 0.8 Gb/s in plus 0.6 Gb/s out. The copy of both directions is 1.4 Gb/s, but the mirror port can only send 1 Gb/s to the sensor.
3. The switch silently discards the excess, about 0.4 Gb/s here, and the sensor never knows those packets existed. Zeek shows the gaps as missed bytes and capture loss.

Even with a perfect copy, the sensor itself can lose or distort packets. **Arkime** is an open-source system for full packet capture and indexing. Its old name was Moloch. The Arkime FAQ lists the usual causes:

- **NIC offloads.** NIC means network interface card. Modern cards "defragment packets or reassemble tcp sessions and pass the results to the host". The FAQ says this is "NOT what we want for packet captures, we want what is actually on the network". Turn those features off on capture interfaces.
- **Ring buffer and MTU.** Raise the card's receive ring to its maximum. Set the MTU of the capture interface to at least 1600. (MTU means maximum transmission unit, the largest packet the interface accepts.) The reason: mirrored traffic often carries extra encapsulation headers.
- **Disk speed.** Network speed is in bits, and disk speed is in bytes. Arkime advises running at no more than 80% of the measured write speed of the disk.

```
# Capture interface tuning based on the Arkime FAQ (run on your own sensor)
ethtool -g eth0                               # show the maximum ring buffer size
ethtool -G eth0 rx 4096 tx 4096               # raise the ring buffer
ethtool -K eth0 rx off tx off sg off tso off gso off gro off lro off  # offloads off
ip link set eth0 mtu 1600                     # room for encapsulation headers
```
*ethtool shows and changes network card settings on Linux. gro and lro (generic and large receive offload) merge incoming packets. With them on, the capture shows giant packets that never existed on the wire. tso and gso do the same for packets that the host sends.*

**Measure loss, do not assume it is zero.** Zeek writes a `capture_loss.log`. This log estimates missing traffic from gaps in TCP sequence numbers. The Zeek documentation stresses that a value of 0.41 means 0.41%, not 41%. Per connection, the `missed_bytes` field in conn.log counts bytes that Zeek knows it never saw.

Suricata writes capture counters in periodic EVE stats events. (EVE is the JSON event output of Suricata.) Its quickstart shows the counter `stats.capture.kernel_packets`. A sensor that silently drops 5% of packets will miss alerts and leave holes in files. You only find out if you look.

**At scale**, packets go to a recorder that indexes them. Arkime was "created to replace commercial full packet systems at AOL in 2012". It writes standard pcap files to local disk. It sends session metadata to OpenSearch or Elasticsearch (search databases). Arkime "can scale to handle tens of gigabits/sec". Its pcap retention is "based on available sensor disk space".

**Security Onion** is a free platform that bundles Suricata, Zeek and the Elastic Stack. It gives you a ready-made sensor and analyst console.

**Animation: A typical monitoring stack at a network edge**
1. A tap on the internet link copies every packet in both directions, including when the network is busy.
2. A packet broker (NIST's IDS load balancer) receives the copy and sends it to several sensors, possibly filtered or split by flow.
3. Zeek, Suricata and a packet recorder such as Arkime each process the same copy. None of them has an IP address on its capture interface (NIST calls this stealth mode).
4. Logs and alerts flow to a search platform kept for months; packets stay on the recorder's disk for days. Analysts query both.

**Where you put sensors decides what you can see.**

- A sensor outside the firewall sees attacks that the firewall blocked. A sensor inside sees the traffic that passed the firewall.
- NAT (network address translation) hides which internal machine made a connection. A sensor on the outside of the NAT device sees internal hosts only after NAT. So place the edge sensor on the inside, or correlate with NAT logs.
- Traffic between internal hosts (lateral movement) never crosses the edge at all. To see it, you need sensors at internal choke points, such as the links into server networks. Host telemetry is the other option.

> **warn:** Monitoring captures other people's data. NIST SP 800-86 advises these controls:
> 
> - written policies on what analysts may monitor without approval
> - a formal request and approval process before anyone records the traffic of a particular user
> - warning banners on systems
> - rules for handling passwords or private messages that analysts see by accident
> 
> Capture only networks that you own or have authorisation to monitor.

**Quiz:** Your Zeek sensor on a mirror port shows many conn.log entries with large missed_bytes. This happens only during the busiest hours. What is the most likely cause?
A. Attackers are deleting packets to hide from the sensor
B. The switch's mirror port is oversubscribed and drops part of the copy under load
C. Zeek cannot parse TCP during busy hours
D. The snapshot length is too small

*Answer:* B. The switch's mirror port is oversubscribed and drops part of the copy under load. NIST SP 800-94 warns that a spanning port may not see all traffic under heavy load. Both directions of a busy link together can exceed the speed of the mirror port. The switch then discards the excess silently. A tap or a faster mirror port fixes the problem. A snapshot length problem would truncate every packet, not only at busy times.

**Quiz:** A capture shows TCP segments of 60,000 bytes on an Ethernet network with an MTU of 1500. What is the best explanation?
A. An attacker is sending oversized packets
B. Ethernet allows 60,000-byte frames by default
C. Wireshark joined the packets when it opened the file
D. The capture was made with large receive or segmentation offload enabled, so the card merged packets before the capture saw them

*Answer:* D. The capture was made with large receive or segmentation offload enabled, so the card merged packets before the capture saw them. Offload features let the card or kernel combine packets into large ones before the host gets them. The capture then records packets that never existed on the wire. The Arkime FAQ tells you to disable these features on capture interfaces.

## Lesson 3: Inside a pcap file: headers, snap length, timestamps and integrity

Every tool in this course reads and writes **pcap** files. pcap means packet capture. It is the "savefile" format of the libpcap library behind tcpdump. If you know the format byte by byte, several common problems make sense: truncated packets, wrong times, and files that a tool refuses to open.

Tiny example: a lab file holds two packets, one DNS query and one TCP SYN. The file is 185 bytes long:

- a 24-byte file header
- for each packet, a 16-byte record header followed by the bytes of the packet (75 and 54)

The libpcap `pcap-savefile` manual defines the layout:

- **File header (24 bytes).** It starts with a 4-byte **magic number**, 0xa1b2c3d4, which also shows the byte order. A reader that sees 0xd4c3b2a1 knows that the writer used the opposite byte order. The value 0xa1b23c4d means nanosecond timestamps. Next come the version (2.4), two unused fields, the **snapshot length** and the **link-layer type** (1 means Ethernet).
- **Record header (16 bytes per packet).** It holds the timestamp in seconds since 1 January 1970 UTC, then microseconds (or nanoseconds). Then come the **captured length** and the **original length**.

The snapshot length (snaplen) is the largest number of bytes that the capture keeps per packet: "packets longer than the snapshot length are truncated". When the two lengths differ, the capture cut the packet short. You know how big the packet was, but not what the rest said.

Wireshark and tshark save by default in the newer **pcapng** format (pcap next generation). One pcapng file can hold several interfaces, per-packet comments and more. Its [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-opsawg-pcapng/) notes that libpcap reads only some pcapng files.

**Animation: The first 40 bytes of lab.pcap**
1. Bytes 0 to 3: the magic number. Written little-endian (least significant byte first), so 0xa1b2c3d4 appears reversed as d4 c3 b2 a1. A reader on a big-endian machine would know to swap every field.
2. Bytes 4 to 7: version 2.4. Bytes 8 to 15: two fields that writers set to zero and readers must ignore.
3. Bytes 16 to 19: snaplen 0xffff = 65535, so nothing was cut. Bytes 20 to 23: link type 1, Ethernet: every packet starts with an Ethernet header.
4. The first record header. 0x6553f100 = 1700000000 seconds (14 November 2023, 22:13:20 UTC), plus 0x0001adb0 = 110000 microseconds.
5. Captured length 0x4b = 75 and original length 75: the whole DNS packet was kept. The 75 packet bytes follow, then the next record header.

```
import struct, sys

with open(sys.argv[1], "rb") as f:
    magic, major, minor, _, _, snaplen, linktype = struct.unpack("<IHHiIII", f.read(24))
    print(f"magic {magic:#x}  version {major}.{minor}  snaplen {snaplen}  linktype {linktype}")
    n = 0
    while hdr := f.read(16):
        sec, usec, caplen, origlen = struct.unpack("<IIII", hdr)
        data = f.read(caplen)
        n += 1
        ethertype = struct.unpack("!H", data[12:14])[0]
        src = ".".join(map(str, data[26:30])); dst = ".".join(map(str, data[30:34]))
        print(f"#{n} t={sec}.{usec:06d} caplen={caplen} origlen={origlen} "
              f"ethertype={ethertype:#06x} {src} -> {dst} proto={data[23]}")

# $ python3 read_pcap.py lab.pcap
# magic 0xa1b2c3d4  version 2.4  snaplen 65535  linktype 1
# #1 t=1700000000.110000 caplen=75 origlen=75 ethertype=0x0800 192.0.2.10 -> 192.0.2.53 proto=17
# #2 t=1700000000.160000 caplen=54 origlen=54 ethertype=0x0800 192.0.2.10 -> 198.51.100.7 proto=6
```
*A pcap reader in 14 lines, run on a two-packet lab file. It assumes a little-endian file of Ethernet frames that carry IPv4, as lab.pcap is. '<' means little-endian for the pcap headers. '!' means network byte order (big-endian) for the packet's own fields. Protocol 17 is UDP and 6 is TCP.*

```
$ tcpdump -n -tt -r lab.pcap
reading from file lab.pcap, link-type EN10MB (Ethernet)
1700000000.110000 IP 192.0.2.10.53000 > 192.0.2.53.53: 6699+ A? www.example.com. (33)
1700000000.160000 IP 192.0.2.10.49822 > 198.51.100.7.443: Flags [S], seq 1000, win 64240, length 0

$ shasum -a 256 lab.pcap
57fe571f0fad9de92e6f5a78daed94b064d7629e6691f2ca5e9d1ad955168b32  lab.pcap
```
*tcpdump decodes the same file. -tt prints the raw epoch timestamps from the record headers, and -n skips name lookups. 6699 is the DNS transaction ID 0x1a2b in decimal. The + means recursion desired.*

**Time is evidence.** A pcap timestamp is the time on the sensor's clock when the packet arrived. The file stores it as UTC epoch seconds, and tools show it in any time zone you choose.

[NIST SP 800-86](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf) is the NIST guide to forensics in incident response. It lists a wrong system clock among the common problems with timestamps. It recommends NTP (Network Time Protocol) to keep clocks synchronised. Suppose that the sensor's clock drifts by 5 minutes. Then every timeline that merges pcap times with firewall, proxy and host logs is off by 5 minutes. Check sensor time sync before you need it.

**Integrity is evidence too.** A capture may become evidence in a disciplinary case or a court. If so, follow these steps:

1. Hash the capture as soon as you collect it, as above.
2. Record who collected it, when and from where.
3. Work on copies.

A cryptographic hash such as SHA-256 is a fixed-length fingerprint of the file. The hash changes completely if even one byte changes. So the hash later proves that the file is unaltered. NIST SP 800-86 also suggests keeping copies of original logs as well as centralised or interpreted copies. Keep them in case anyone questions the copying.

**Predict:** A capture used snaplen 64. A 75-byte DNS packet arrives. What do the two length fields say, and what can an analyst still see?

*Answer:* Captured length **64**, original length **75**. The capture keeps the first 64 bytes:

- the 14-byte Ethernet header
- the 20-byte IP header
- the 8-byte UDP header
- 22 bytes of the DNS message, which ends partway through the query name

The analyst sees who sent what to whom, and how big it was. The analyst does not see the full name that the host looked up. Small snaplens were common when disks were small. For security work, capture whole packets unless you have a reason not to.

> **tip:** Sometimes a tool shows 'packet size limited during capture'. Or a dissector (a protocol decoder) reports a malformed packet near the end of a frame. In both cases, compare the captured and original lengths first. Truncation is a property of the capture, not of the traffic.

**Quiz:** A colleague's capture tool writes timestamps in nanoseconds. Which field tells a pcap reader to read the second time field as nanoseconds, not microseconds?
A. The link-layer type
B. The snapshot length
C. The magic number
D. The version number

*Answer:* C. The magic number. The pcap-savefile manual says that the magic number 0xa1b23c4d (instead of 0xa1b2c3d4) marks a file whose packet timestamps are seconds and nanoseconds. The magic number also shows the byte order of the writer.

**Quiz:** Two analysts merge a pcap from a sensor with Windows logs from the victim host. Every network event appears exactly 7 minutes before the matching host event. What should they suspect first?
A. A clock offset between the sensor and the host, so one source must be corrected before building the timeline
B. The attacker altered the pcap
C. Packets take 7 minutes to cross a LAN
D. pcap timestamps are always in local time

*Answer:* A. A clock offset between the sensor and the host, so one source must be corrected before building the timeline. A constant offset across many events is the sign of clocks that disagree. pcap stores UTC epoch time from the sensor's clock. If either clock is wrong, every merged event shifts. Measure the offset from a shared event, such as one known connection. Correct the offset and document the correction.

## Lesson 4: Wireshark display filters: asking precise questions of packets

The prerequisite course showed the three panes of Wireshark. It also showed the difference between a capture filter (decides what Wireshark records) and a display filter (decides what Wireshark shows). This lesson is about writing display filters well. On a capture of a million packets, the filter *is* the investigation.

A display filter is a question about **fields**. Fields are named values that Wireshark's dissectors (the decoders for each protocol) extract from every packet. Tiny example: `dns.qry.name.len > 50` shows only DNS packets whose query name is longer than 50 characters. This filter is a quick first look for tunnelling.

The field names come from Wireshark's [display filter reference](https://www.wireshark.org/docs/dfref/). If you click a field in the details pane, the status bar shows its name.

The grammar, from the `wireshark-filter` manual:

- **Existence:** a bare name tests presence. `tls` shows packets with a TLS layer. `http.user_agent` shows HTTP messages that carry a User-Agent header.
- **Comparison:** `==`, `!=`, `>`, `<`, `>=`, `<=` (or `eq`, `ne`, `gt` and so on). IP fields accept subnets: `ip.addr == 10.4.19.0/24`.
- **Search:** `contains` looks for a string or bytes. `matches` (or `~`) applies a regular expression (a pattern language for matching text). The match is **case-insensitive by default**.
- **Membership:** `tcp.port in {80, 443, 8080}` and ranges such as `{4430..4434}`.
- **Slices:** `eth.src[0:3] == 00:00:83` compares the first three bytes (a vendor prefix).
- **Functions:** `len()`, `count()`, `upper()`, `lower()`, and address tests such as `ip_rfc1918()` for private addresses.
- **Layers:** `ip.src#2` is the source address of the *inner* IP header in tunnelled traffic.
- **Logic:** `not`/`!`, `and`/`&&`, `xor`/`^^`, `or`/`||`, in that order of precedence. Use parentheses, and do not rely on the precedence.

**The trap: fields that appear more than once.** In one packet, `ip.addr` has two values: the source and the destination. The manual defines `==` as "any field must be equal" but `!=` as "all fields must be not equal". It also adds explicit forms: `===` (all equal) and `!==` (any not equal).

A second trap: every comparison carries a hidden existence test. Take the manual's example, `ip.dst ne 224.1.2.3`. This filter also hides every packet that has no `ip.dst` at all, such as ARP. To hide one address but keep non-IP packets, write `not ip.dst eq 224.1.2.3`.

**Animation: Evaluating filters against two packets**
1. Packet A is a DNS query from 10.0.0.5 to 8.8.8.8, so ip.addr holds two values. Line 1: any value equal to 10.0.0.5? Yes, so A is shown.
2. Line 2: != means all values differ. 10.0.0.5 does not differ, so A is hidden. This is how to remove one host's traffic in both directions.
3. Line 3: !== means any value differs. 8.8.8.8 differs, so A is shown. Almost every packet passes this filter, which is rarely what anyone wants.
4. Packet B is an ARP request: it has no IP layer at all. Line 4 needs ip.dst to exist before comparing, so B is hidden even though its destination is not 224.1.2.3.
5. Line 5 negates the whole test 'ip.dst exists and equals 224.1.2.3'. For B that test is false, so the negation is true and B is shown. The manual recommends this form.
6. Line 6 combines tests on one packet: a TCP SYN without ACK (a connection attempt) from one host. Line 7 shows TLS ClientHellos whose server name contains 'update', any case.

```
tls.handshake.type == 1                          # every TLS ClientHello (type 1)
tls.handshake.extensions_server_name             # ...that carries a server name (SNI)
dns.qry.name.len > 50                            # very long DNS query names
dns.flags.rcode == 3                             # NXDOMAIN answers: the name does not exist
http.request && !http.user_agent                 # HTTP requests with no User-Agent at all
http.request.method in {"POST", "PUT"}           # uploads
http.host matches "^[0-9.]+(:[0-9]+)?$"         # requests addressed to a bare IP
x509sat.UTF8String == "Internet Widgits Pty Ltd" # OpenSSL's default certificate organisation
tcp.port == 443 && tcp.len > 0 && !tls           # payload on 443 that did not parse as TLS
```
*Hunting filters to try on practice captures. Every field name is from Wireshark's display filter reference. The 'Internet Widgits' filter comes from Unit 42's IcedID walkthrough in lesson 15.*

Two working habits make filters faster:

1. **Build from the packet, not from memory.** Right-click a field in the details pane and choose *Apply as Filter* or *Prepare as Filter*. Wireshark writes the exact field name and value. Then edit the filter.
2. **Add columns for the fields you filter on.** Right-click a field and choose *Apply as Column*. The packet list becomes a table of, for example, time, source, server name and user agent. Unit 42 (the threat research team of Palo Alto Networks) recommends this column setup before its Wireshark exercises.

Remember that display filters run after full dissection of the whole file. So on very large captures, it is faster to reduce the file first with a capture filter, or with tshark (next lesson).

**Predict:** You want packets on TCP port 443 that are not TLS. The goal is to find a backdoor that only pretends to be HTTPS. Why does `tcp.port == 443 && !tls` show thousands of innocent packets? How does the refined filter in the list above help?

*Answer:* Most TCP packets carry no TLS at all. Handshake SYNs, pure ACKs and FINs have no payload. So they have no TLS layer and match `!tls`. The extra test `tcp.len > 0` keeps only packets that carry data.

Some innocent packets remain. One TLS record can span several TCP segments. Wireshark then attaches the TLS layer to the last segment. It marks the earlier ones as segments of a reassembled PDU (protocol data unit), so they also lack a TLS layer. The result is a short list. Inspect it by following the streams.

> **warn:** In current Wireshark, `ip.addr != X` and `!(ip.addr == X)` both remove every packet to or from X. But `!==` keeps almost everything. Sometimes a filter shows surprisingly many or few packets. Then check which of the any/all forms you used. Also check whether a hidden existence test removed packets without the field.

**Quiz:** You want to hide all traffic to and from your own workstation, 10.0.0.5, and see everything else. Which filter does this, according to the wireshark-filter manual?
A. ip.addr !== 10.0.0.5
B. ip.src != 10.0.0.5
C. ip.addr contains 10.0.0.5
D. ip.addr != 10.0.0.5

*Answer:* D. ip.addr != 10.0.0.5. != means all values of ip.addr differ from 10.0.0.5. So Wireshark hides any packet with 10.0.0.5 as source or destination. !== means any value differs, which keeps packets with one other address. ip.src != hides only one direction. You cannot use contains on IP addresses, which are atomic fields.

**Quiz:** The filter `http.user_agent matches "python"` shows packets whose User-Agent is 'Python-urllib/3.12'. A colleague expected no match because of the capital P. Who is right, and why?
A. The colleague: matches is case-sensitive like grep
B. You: matches is case-insensitive by default in Wireshark; add (?-i) to make it case-sensitive
C. Neither: matches only works on numbers
D. The colleague: User-Agent values are always lower-cased by the dissector

*Answer:* B. You: matches is case-insensitive by default in Wireshark; add (?-i) to make it case-sensitive. The manual says that matches applies a PCRE2 (Perl Compatible Regular Expressions) pattern. The pattern is case-insensitive by default, and the manual shows (?-i) to force case sensitivity. contains, by contrast, compares exact bytes.

## Lesson 5: From overview to stream: the Wireshark workflow, decryption and tshark

Scrolling through a large capture is the slowest way to find anything. Analysts work from the top down, in four steps:

1. **Overview**: what is in here?
2. **Narrow**: which hosts and conversations matter?
3. **Follow**: what did they say?
4. **Extract**: save the objects and indicators.

Tiny example: a 300 MB practice capture from an infected office.

- The overview shows 40 hosts.
- Conversations, sorted by bytes, shows one workstation that pulls 273 KB from a cloud storage site. The download comes right after a request to a bare IP address.
- When you follow that stream, you see the redirect.
- When you export the object, you get the downloaded archive.

Four steps take a few minutes.

**Animation: The top-down workflow and the Wireshark feature for each step**
1. Overview: Statistics, Protocol Hierarchy shows the share of packets and bytes per protocol. Odd protocols or a large 'Data' share (payload no dissector recognised) are the first leads.
2. Narrow: Statistics, Conversations and Endpoints list every pair and every address with packets, bytes, start time, duration and bits per second. Sort by bytes or duration.
3. Follow: Analyze, Follow, TCP Stream (or TLS, HTTP, HTTP/2, QUIC, the UDP transport under HTTP/3) shows one conversation as the applications saw it, and sets the filter tcp.stream eq N.
4. Extract: File, Export Objects saves HTTP, SMB (Windows file sharing) and other transferred files; Expert Information lists anomalies such as retransmissions and malformed packets.
5. Expert Information is, in the user guide's words, 'the starting point for investigation, not the stopping point': its absence does not mean all is well.

**How Wireshark decides what a packet is.** Each protocol has a dissector. Wireshark picks the next dissector in two ways:

- "static routes": registered port numbers, such as 80 for HTTP
- **heuristic** dissectors, which guess from the content, such as a known sequence of bytes at the start of the payload

The user guide warns that Wireshark "won't know if you use a common protocol on an uncommon TCP port, e.g., using HTTP on TCP port 800". When a stream on an odd port shows as raw `Data`, use **Analyze, Decode As**. This feature tells Wireshark which dissector to apply.

Now the attacker's view of the same fact. Malware often talks on ports chosen for the reputation of their protocols (443, 53, 80), not for their content. A dissector that guesses by port will then mislabel the traffic. So check what the payload contains.

**Decrypting TLS in your own lab.** A **key log file** is a text file of per-session secrets. Firefox, Chrome and curl write this file when you set the `SSLKEYLOGFILE` environment variable. To be precise, their TLS libraries write it: NSS, OpenSSL or BoringSSL. Wireshark's TLS wiki calls the key log file "a universal mechanism that always enables decryption, even if a Diffie-Hellman (DH) key exchange is in use".

[RFC 9850](https://www.rfc-editor.org/rfc/rfc9850) (July 2026) now documents the format. The RFC is informational. It states that the format is "intended for use in systems where TLS only protects test data".

The older alternative is to give Wireshark the private RSA key of the server. This method works only in limited cases. The wiki lists the conditions: the session did not use (EC)DHE key exchange, the session was not resumed, and it was not TLS 1.3. (EC)DHE means ephemeral Diffie-Hellman: a fresh key pair for every session.

So on a production network, you will not decrypt other people's sessions with Wireshark. Where an organisation decrypts at all, it does so at a proxy that it controls, under policy.

**Animation: Decrypting your own browser's TLS with a key log file**
1. Lab setup: start the browser with SSLKEYLOGFILE pointing to a file, and capture on the same machine.
2. The TLS handshake crosses the wire as usual. The capture holds ciphertext only.
3. Meanwhile the browser's TLS library appends the session's secrets to the key log file. Nothing about the network traffic changes.
4. Encrypted application data flows: HTTP/2 requests and responses inside TLS records.
5. Wireshark reads the pcap plus the key log file (TLS preference tls.keylog_file) and shows the decrypted HTTP/2 under each TLS record.

> **warn:** A key log file is the key to every session it lists. Treat it like a password file:
> 
> - Create it only for test traffic on your own machine.
> - Store it with the capture under the same protection.
> - Delete both when you are done.
> 
> Never set SSLKEYLOGFILE on a machine that others use.

**tshark for scale.** tshark is the command-line version of Wireshark. It has the same dissectors and the same display filter language, but no GUI. So it runs on servers and in scripts. Its native file format is pcapng. These options are worth memorising:

- `-r file` read a capture; `-Y 'filter'` apply a display filter; `-q` print only statistics.
- `-T fields -e field ...` print chosen fields as columns, ready for sort, uniq or a spreadsheet.
- `-z io,phs` protocol hierarchy; `-z conv,tcp` TCP conversations; `-z follow,tcp,ascii,N` one stream; `-z expert` expert information.
- `--export-objects http,dir/` save every HTTP object to a directory.
- `-2` two-pass analysis. Some fields need "future knowledge" (like 'response in frame') or reassembly. The second pass fills them in correctly.

```
# Overview: protocol mix and the biggest TCP conversations
tshark -r case.pcapng -q -z io,phs
tshark -r case.pcapng -q -z conv,tcp

# Every TLS ClientHello as a table: time, client, server, name, JA4 fingerprint
tshark -r case.pcapng -Y 'tls.handshake.type == 1' -T fields \
    -e frame.time_epoch -e ip.src -e ip.dst \
    -e tls.handshake.extensions_server_name -e tls.handshake.ja4

# Count DNS names per client, most frequent first
tshark -r case.pcapng -Y 'dns.flags.response == 0' -T fields -e ip.src -e dns.qry.name \
    | sort | uniq -c | sort -rn | head

# Save every object transferred over HTTP (opens nothing, just writes files)
tshark -r case.pcapng --export-objects http,objects/
```
*Commands to run on your own practice captures. tls.handshake.ja4 exists in Wireshark 4.2 and later (lesson 10 explains JA4). The backslashes continue a shell command on the next line.*

**Quiz:** A stream to TCP port 8443 shows in Wireshark only as 'Data', but the bytes start with 'GET /update HTTP/1.1'. What is the right next step?
A. Use Decode As to dissect TCP port 8443 as HTTP, then read the requests
B. Conclude the traffic is encrypted
C. Delete the packets because Wireshark cannot read them
D. Re-capture with a larger snapshot length

*Answer:* A. Use Decode As to dissect TCP port 8443 as HTTP, then read the requests. Wireshark chose no HTTP dissector, because 8443 is not a port that it maps to plain HTTP and no heuristic matched. The payload is plainly HTTP, so Decode As fixes the dissection. The user guide gives the same example with HTTP on port 800.

**Quiz:** You captured a colleague's HTTPS session to an internal server on the corporate network and want to read it. Which statement is correct?
A. Setting SSLKEYLOGFILE on your own machine lets you decrypt it
B. Wireshark decrypts TLS 1.3 automatically when Expert Info is enabled
C. Without that session's secrets, you cannot decrypt it; TLS 1.3 always uses ephemeral key exchange (forward secrecy), so the server's private key does not help
D. tshark can decrypt it with -2

*Answer:* C. Without that session's secrets, you cannot decrypt it; TLS 1.3 always uses ephemeral key exchange (forward secrecy), so the server's private key does not help. Decryption needs the per-session secrets that only the two endpoints know. A key log file from your own machine contains only your own sessions. Wireshark's TLS wiki says that RSA private-key decryption does not work with TLS 1.3 or with (EC)DHE key exchange. And beyond the technical answer, you need authorisation to read the traffic of a colleague.

## Lesson 6: Zeek: events, conn.log and protocol detection by content

**Zeek** is a passive network monitor. It turns traffic into structured logs.

Zeek's documentation tells the history. Vern Paxson, then a researcher at Lawrence Berkeley National Laboratory (LBNL), designed the first version in 1995. Paxson called it **Bro**, as an "Orwellian reminder that monitoring comes hand in hand with the potential for privacy violations". In 2018 the project renamed it Zeek, to avoid the connotations of "bro culture". Version 3.0 (2019) was the first release under the new name. You will still see "Bro" in older papers and scripts.

Tiny example: one HTTP request crosses the wire. Zeek does not raise an alarm. Zeek writes a conn.log line for the TCP connection and an http.log line for the request. The same connection ID links the two lines. Then Zeek lets you decide what is interesting.

The [architecture page](https://docs.zeek.org/en/master/about/architecture.html) describes two layers:

1. The **event engine** "reduces the incoming packet stream into a series of higher-level events". These events are "policy-neutral": they say what the engine saw, not whether it matters. Every HTTP request becomes an `http_request` event. The event carries the addresses, ports, URI and version. Inside the engine, a pipeline does packet analysis (from the link layer upwards) and session analysis (application protocols). The pipeline also does file analysis (files carried inside sessions).
2. The **script interpreter** runs event handlers written in Zeek's own scripting language. "All of Zeek's default output comes from scripts included in the distribution". Scripts write conn.log, dns.log and the other logs, and you can change, extend or add to these scripts. Scripts can keep state across connections, raise notices and run external programs.

**Animation: From packets to logs inside Zeek**
1. Packets arrive from a capture interface or a pcap file (zeek -r file.pcap).
2. Packet analysis decodes link, IP and TCP or UDP layers and tracks connections. Session analysis runs the application protocol analyzers chosen for each connection.
3. The engine emits events such as connection_established, dns_request, http_request and file_new. They describe facts, with no judgement.
4. Scripts handle the events. The default scripts write the logs; site scripts can add fields, track state and raise notices (notice.log).
5. Each log line carries the connection's uid, so one connection's records in conn.log, http.log, ssl.log and files.log can be joined later.

**conn.log in depth.** The prerequisite course used `conn_state` and `history` to spot scans. The other fields matter as much:

- `uid`: Zeek's unique ID for the connection. You use it to find related lines in other logs.
- `duration`, `orig_bytes`, `resp_bytes`: how long the connection lasted, and how many **payload** bytes each side sent. `orig_ip_bytes` and `resp_ip_bytes` count whole IP packets, headers included.
- `missed_bytes`: bytes Zeek knows it never saw (gaps in the TCP stream). Non-zero values mean capture loss or asymmetric routing. Any file or content from that connection may then be incomplete.
- `service`: the application protocol that Zeek **confirmed** by parsing it. This protocol may differ from what the port suggests. An empty value means no analyzer recognised the payload.
- `local_orig`, `local_resp`: whether each side is inside the networks you declared as local.

Zeek writes a conn.log line only when the connection ends or an inactivity timeout expires. So a connection that stays open for hours appears only after it closes. Even after the end, the line can come late. Zeek's docs note the delay "may be up to an hour" when Zeek missed the final FIN or RST. The docs point to the zeek-long-connections package. Its conn_long.log first reports a connection after 10 minutes by default.

**Dynamic protocol detection (DPD).** Zeek starts analyzers with signatures that "match typical protocol dialogues". Zeek's documentation says it does this "Rather than selecting which application protocol analyzer to use based on a connection's server port". Zeek then confirms each analyzer by parsing. Zeek can also "turn off analyzers when it becomes obvious that they are parsing the wrong protocol". Zeek logs problems in `analyzer.log`.

DPD gives defenders two strong signals:

- a known protocol on a port where it does not belong (HTTP on 8080 is normal; HTTP on 53 is not)
- a well-known port carrying something no analyzer recognises

The docs' own example is a client that sent a TLS ClientHello to port 443. The client got back a plain-text `HTTP/1.1 400 Bad Request`. The TLS analyzer failed, and analyzer.log recorded the failure.

```
$ zeek -r case.pcap LogAscii::use_json=T      # writes conn.log, dns.log ... as JSON lines

# Port 443 connections where no analyzer confirmed a protocol (service is unset)
$ jq -c 'select(."id.resp_p" == 443 and .service == null)
         | {uid, src: ."id.orig_h", dst: ."id.resp_h", duration, orig_bytes, resp_bytes}' conn.log
{"uid":"CbQ2lab0002","src":"10.0.4.33","dst":"198.51.100.23","duration":3605.2,"orig_bytes":48211,"resp_bytes":9204}

# A protocol Zeek recognised on a port other than its usual one
$ jq -c 'select(.service == "http" and ."id.resp_p" != 80)
         | {uid, dst: ."id.resp_h", port: ."id.resp_p", service}' conn.log
{"uid":"CcQ3lab0003","dst":"192.0.2.77","port":8080,"service":"http"}
```
*jq is a command-line JSON query tool. The jq output is real. We ran it on three lab conn.log lines written for this lesson. Zeek omits unset fields, and jq reads them as null. The suspicious line is an hour-long connection to 443. It sent more than it received and never parsed as TLS.*

**Case: Operation Aurora (2009 to 2010).** On 12 January 2010 Google [disclosed](https://googleblog.blogspot.com/2010/01/new-approach-to-china.html) what had happened. In mid-December, Google said, it had "detected a highly sophisticated and targeted attack on our corporate infrastructure originating from China". Google also said the attackers had targeted "at least twenty other large companies".

[Wired's reporting](https://www.wired.com/2010/01/operation-aurora/) on the analysis by the antivirus company McAfee described the chain of the attack:

1. Employees visited a malicious website. How the attackers lured them was still unclear at the time.
2. The attackers exploited Internet Explorer through an unknown flaw. The flaw is CVE-2010-0249, which Microsoft fixed with the out-of-band bulletin MS10-002 on 21 January 2010.
3. The victims' machines downloaded malware in encrypted stages.
4. One program opened "an encrypted covert channel that masqueraded as an SSL connection".

Data went to command-and-control (C2) servers in Illinois, Texas and Taiwan. C2 servers send malware its instructions. McAfee said the attacks appeared to begin on 15 December. According to McAfee, the attacks stopped on 4 January, when those servers shut down. McAfee named the operation after a file folder called "Aurora". The compiler left that folder in the malware.

The network lesson: traffic on port 443 that **is not TLS** stands out. Any tool that checks content instead of trusting ports can see it.

```
# Suricata: established TCP to port 443 where protocol detection failed
alert tcp $HOME_NET any -> $EXTERNAL_NET 443 (msg:"LOCAL non-TLS traffic on TCP 443"; flow:established,to_server; app-layer-protocol:failed; classtype:policy-violation; sid:1000201; rev:1;)
```
*app-layer-protocol:failed matches flows where Suricata's protocol detection failed (Suricata rules keyword docs). Zeek's equivalent signal is an empty service field or an analyzer.log entry. Expect some benign hits, such as custom VPNs or odd appliances. Each hit is worth one look.*

**Quiz:** conn.log shows a 2-hour connection from a workstation to an internet address on port 443. The service field is unset, orig_bytes is 4.1 MB and resp_bytes is 60 KB. Which reading is best?
A. Normal HTTPS browsing: port 443 is always TLS
B. Worth investigating: no analyzer confirmed TLS, the session is long, and the client sent far more than it received
C. A capture problem, because unset service always means packet loss
D. A DNS tunnel, because DNS uses port 443

*Answer:* B. Worth investigating: no analyzer confirmed TLS, the session is long, and the client sent far more than it received. Zeek sets service only when an analyzer confirms the protocol by parsing it. So an unset service on 443 means the payload did not look like TLS. A long session that uploads more than it downloads adds to the concern. Unset service does not by itself mean capture loss. But heavy loss can stop an analyzer from confirming, so check missed_bytes too.

**Quiz:** Why does Zeek write all of its standard logs from scripts instead of hard-coding them in the engine?
A. Because the engine cannot see application protocols
B. Because scripts run faster than compiled code
C. Because logs must be written in JSON
D. So that sites can change, extend or add logs and detection logic without modifying the event engine

*Answer:* D. So that sites can change, extend or add logs and detection logic without modifying the event engine. The architecture page says the engine produces policy-neutral events. It also says 'all of Zeek's default output comes from scripts included in the distribution'. Zeek separates facts (events) from policy (scripts). That separation is what lets each site decide what to log and what to flag.

## Lesson 7: Zeek's protocol logs and pivoting with uid, fuid and Community ID

conn.log says that two machines talked. The protocol logs say what they talked about. An investigation moves between these logs by **pivoting**: you take an identifier from one record and search for it in other logs.

Tiny example from the Zeek documentation: conn.log shows that 192.168.4.37 received 179,604 bytes from 23.195.64.241 on port 80. The connection's uid, `CzoFRWTQ6YIzfFXHk`, finds the http.log line. That line shows that the client fetched `wfetch.exe` from `download.microsoft.com`. The file ID in that line then finds the files.log entry: a Windows executable of 179,272 bytes, extracted to disk.

The logs you will use most, with the fields that matter:

- **dns.log**: `query`, `qtype_name` (A, AAAA, TXT, CNAME ...), `rcode_name` (NOERROR, NXDOMAIN ...), `answers` and their `TTLs`, `rtt`. Each line holds one query and response pair.
- **http.log**: `method`, `host`, `uri`, `user_agent`, `status_code`, `request_body_len`, `response_body_len`. The fields `orig_fuids`/`resp_fuids` and `resp_mime_types` link to files. MIME types (from Multipurpose Internet Mail Extensions) are standard format labels such as image/png.
- **ssl.log**: `version`, `cipher`, `curve`, `server_name` (the SNI), `established`, `resumed`. For TLS 1.2, ssl.log also has `cert_chain_fps`, the fingerprints of the certificates the server sent. Zeek's docs show that with TLS 1.3 "there is no mention of certificates in the ssl.log", because TLS 1.3 encrypts them. With Encrypted Client Hello, even `server_name` disappears.

- **x509.log**: one line per distinct certificate, keyed by `fingerprint`. Zeek deduplicates these lines and logs them again daily by default. x509.log has no uid, so reach connections through ssl.log. Fields: `certificate.subject`, `certificate.issuer`, `certificate.serial`, validity dates, `san.dns` names.

- **files.log**: one line per file seen in any protocol. The fields are `fuid`, the carrying connection's `uid`, and `source` (HTTP, SMTP, FTP, SMB ...). Next come `mime_type` detected from content and `is_orig` (false means the server sent the file). Last come `seen_bytes`, `total_bytes`, `missing_bytes`, and `extracted` if you enabled extraction.

**Animation: Pivoting through three logs with jq**
1. Start from conn.log: one HTTP connection, completed normally (SF), with about 180 KB from the server. Its uid is the key for everything else.
2. Same uid in http.log: a GET for wfetch.exe from download.microsoft.com, made by Wget on Linux. User agents can be forged, so treat it as a claim.
3. http.log also names the body's file ID (fuid) and the MIME type Zeek detected from the content: application/x-dosexec, a Windows executable.
4. The fuid finds files.log: all 179,272 bytes seen, none missing, sent by the server (is_orig false), and extracted to disk under that name.
5. resp_bytes (179,604) exceeds the file (179,272) by the 332 bytes of HTTP response headers: the numbers agree, so the file is complete.

**Pivoting between tools.** Zeek's uid exists only in Zeek. Suricata has its own `flow_id`, an endpoint agent has process records, and a firewall has its own IDs. You can join these records by matching addresses, ports and protocol. But that join is tedious and error-prone. Which side is the source, and what about the reply direction?

**Community ID** is a specification published on GitHub by the network security company Corelight. It standardises a flow hash that every tool can compute the same way:

1. Order the two endpoints so the numerically smaller IP:port comes first.
2. Concatenate a 2-byte seed, both addresses, the protocol number, a zero byte and both ports in network byte order.
3. Hash the result with SHA-1.
4. Base64-encode the hash (write the bytes as text).
5. Prefix the version `1:`.

The ordering gives both directions of a connection the same ID. Zeek has supported Community ID natively since version 6.0 (`policy/protocols/conn/community-id-logging.zeek`). Suricata adds a `community_id` field to EVE records when you set `community-id: true`. The seed must match across all sensors.

```
import base64, hashlib, ipaddress, struct

def community_id_v1(saddr, daddr, sport, dport, proto, seed=0):
    s, d = ipaddress.ip_address(saddr).packed, ipaddress.ip_address(daddr).packed
    if (s, sport) > (d, dport):                 # order endpoints: smaller IP:port first
        s, d, sport, dport = d, s, dport, sport
    data = struct.pack("!H", seed) + s + d + struct.pack("!BBHH", proto, 0, sport, dport)
    return "1:" + base64.b64encode(hashlib.sha1(data).digest()).decode()

# Zeek's documentation example: 141.142.228.5:59856 to 192.150.187.43:80 over TCP (6)
print(community_id_v1("141.142.228.5", "192.150.187.43", 59856, 80, 6))
# The reply direction gives the same ID
print(community_id_v1("192.150.187.43", "141.142.228.5", 80, 59856, 6))

# 1:yvyB8h+3dnggTZW0UEITWCst97w=
# 1:yvyB8h+3dnggTZW0UEITWCst97w=
```
*The output matches the value that Zeek's documentation prints for the same flow with its built-in community_id_v1 function. ICMP needs extra mapping of type and code to ports, which we omit here.*

**Predict:** A Suricata alert's EVE record has community_id 1:yvyB8h+3dnggTZW0UEITWCst97w=. What do you search for in Zeek? What do you expect to find?

*Answer:* Search Zeek's conn.log for the same string (with community ID logging enabled). You expect exactly the connection the alert fired on, in either direction. From the connection's uid you can pivot to http.log, ssl.log or files.log. Those logs hold the protocol details that the alert does not carry. If nothing matches, check that both tools use the same seed and that the times line up. Community IDs repeat whenever a new connection reuses the same 5-tuple, so always match on time as well.

> **key:** Two IDs carry most investigations. Zeek's uid joins logs about one connection. The fuid joins logs about one file. Community ID extends the join to other tools. Learn to move between these IDs quickly: that movement is most of the job.

**Quiz:** An analyst has an ssl.log line for a suspicious TLS 1.3 connection. They search x509.log for its certificate, but find nothing. Why?
A. Zeek never logs certificates
B. The certificate is in files.log instead
C. TLS 1.3 encrypts the server's certificate, so a passive sensor cannot see it unless traffic is decrypted
D. x509.log only records client certificates

*Answer:* C. TLS 1.3 encrypts the server's certificate, so a passive sensor cannot see it unless traffic is decrypted. Zeek's ssl.log documentation shows no certificate information with TLS 1.3. The reason: the server sends the Certificate message after the handshake keys are in place. With TLS 1.2 the certificate crosses in clear text and appears in x509.log. The server name (SNI) is still visible unless the connection uses Encrypted Client Hello.

**Quiz:** Suricata logs a connection as 10.0.4.17:51000 to 203.0.113.5:443. Your endpoint agent logs the same connection from the server's reply packet, as 203.0.113.5:443 to 10.0.4.17:51000. Will their Community IDs (same seed) match?
A. Yes, because the algorithm orders the endpoints before hashing, so both directions give the same ID
B. No, because source and destination are swapped
C. Only if both tools use JSON output
D. Only for UDP

*Answer:* A. Yes, because the algorithm orders the endpoints before hashing, so both directions give the same ID. The specification removes direction: it puts the numerically smaller IP:port first before hashing. That ordering is exactly what makes Community ID useful across tools that disagree on which side started the flow.

## Lesson 8: Suricata in depth: how rules match, EVE output and tuning

**Suricata** describes itself as "a high performance Network IDS, IPS and Network Security Monitoring engine". Suricata is open source under the GNU GPL version 2. The **OISF** (Open Information Security Foundation), a non-profit, develops it. The prerequisite course dissected one rule into action, header and options. This lesson covers how those options find bytes, what Suricata writes out, and how analysts keep alerts useful.

Tiny example from Suricata's quickstart: load the free **ET Open** ruleset (Emerging Threats Open, a community ruleset). Then run `curl http://testmynids.org/uid/index.html` on a monitored host. Suricata produces the alert `GPL ATTACK_RESPONSE id check returned root`. The body of the test page contains the text that a Unix `id` command prints for the superuser. The rule looks for that text.

```
alert ip any any -> any any (msg:"GPL ATTACK_RESPONSE id check returned root"; content:"uid=0|28|root|29|"; classtype:bad-unknown; sid:2100498; rev:7; metadata:created_at 2010_09_23, confidence Medium, signature_severity Informational, updated_at 2019_07_26;)
```
*The real rule from ET Open (emerging-attack_response.rules). |28| and |29| are hex bytes for '(' and ')', so the content is uid=0(root). The rule watches any IP traffic. So a command's output that returns over any protocol can trigger it.*

**How content matching works.** `content` looks for exact bytes. The match is case-sensitive unless `nocase` follows. Modifiers say where to look:

- `depth:N` checks only the first N bytes. `offset:N` starts the search N bytes in. `startswith` is shorthand for `depth` equal to the pattern's length with `offset:0`.
- `distance:N` (relative) means the next pattern may start anywhere from N bytes after the previous match. `within:N` means the next pattern must fall within N bytes after the previous match.
- `bsize` tests a buffer's length, and `dsize` tests a packet payload's size. `pcre` applies a regular expression. `pcre` is slow, so pair it with a content.

**Sticky buffers** point matching at a parsed field instead of raw bytes. After `http.host;`, `tls.sni;` or `dns.query;`, the following `content` applies to that field only. Suricata parses the protocol first. So `http.host` matches the Host header wherever it appears, and works on any port where Suricata detects HTTP.

**Animation: Relative content matching on one HTTP request line**
1. The bytes of a request line, 24 bytes long (sp marks a space). Rule options run left to right, each one searching from where the last match ended.
2. content:"GET "; depth:4; must lie inside the first 4 bytes. It matches bytes 0 to 3, and the match pointer moves to byte 4.
3. content:".php"; distance:0; within:10; may start right after byte 3 and must end within 10 bytes of it (byte 13). Found at bytes 6 to 9.
4. content:"HTTP/1.1"; distance:1; starts searching at least one byte after the .php match. Found at bytes 16 to 23, so all three contents matched.
5. A variant with content:"id="; offset:20; fails: searching only from byte 20, the bytes are /1.1 and id= appears earlier, at 11 to 13. One failed option means no alert.

**State across packets.** `flow:established,to_server` restricts a rule to the client-to-server side of a connection that completed its handshake. For UDP, the connection must have seen traffic both ways. `flowbits` lets one rule set a flag on a flow and another rule test the flag later. So a rule can say "this is the second step of something the first rule saw". `threshold` and `detection_filter` count matches before alerting.

**Output: EVE JSON.** EVE (Extensible Event Format) writes one JSON object per line. Each object has an `event_type`, such as `alert`, `http`, `dns`, `tls`, `fileinfo`, `flow`, `anomaly`, `stats` and more. Every record for the same flow carries the same `flow_id`. So `jq 'select(.flow_id==...)' eve.json` gathers an alert together with that flow's HTTP request, file information and final flow summary. Enable `community-id` to join with Zeek as well.

```
# Local rules: a sticky buffer, a relative match, state, and a threshold

alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LOCAL HTTP request to a raw IP address"; flow:established,to_server; http.host; pcre:"/^[0-9]{1,3}(\.[0-9]{1,3}){3}(:[0-9]+)?$/"; classtype:policy-violation; sid:1000301; rev:1;)

alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LOCAL HTTP GET with no User-Agent"; flow:established,to_server; http.method; content:"GET"; http.user_agent; absent; classtype:policy-violation; sid:1000302; rev:1;)

alert tls $HOME_NET any -> $EXTERNAL_NET any (msg:"LOCAL TLS to a server name on the watch list"; tls.sni; dataset:isset,watch-sni, type string, load watch-sni.lst; classtype:policy-violation; sid:1000303; rev:1;)
```
*Example rules for your own sensor (local sids start at 1000000). The absent keyword checks that a sticky buffer does not exist. The dataset keyword matches the buffer against a list in a file (for type string, one base64-encoded value per line). Test each rule on practice pcaps first.*

**Keeping alerts useful.** A rule is a hypothesis. The first week on real traffic tests it. Analysts deal with noise in three ways:

1. **Tune the rule:** narrow the header (`$HOME_NET` to `$EXTERNAL_NET`), add `flow`, and anchor contents with `depth` or sticky buffers.
2. **Threshold or suppress:** `threshold.config` can limit how often a rule alerts. It can also `suppress` a rule entirely or for specific addresses, for example a vulnerability scanner you run yourself.
3. **Manage rulesets as code:** `suricata-update` is "the official way to update and manage rules". Keep local changes (disabled sids, modified rules) in version control, so the next update does not undo them.

Signature detection still has the limit that the prerequisite quoted from NIST. It is excellent on known patterns and weak on new ones. Lessons 9 to 13 cover techniques that do not need a known pattern.

> **key:** Every Suricata alert should send you to the flow behind it. Pull the EVE records with the same flow_id, or the Zeek logs with the same Community ID. Then decide from the full conversation, not from the alert message alone.

**Quiz:** A rule has content:"admin"; content:".php"; distance:0; within:6;. Which payload makes it match?
A. /admin/login.php
B. /php/admin
C. /ADMIN.php
D. /admin.php

*Answer:* D. /admin.php. After the rule matches admin, .php must begin at or after the end of admin (distance:0). It must also lie entirely within the next 6 bytes (within:6). In /admin.php, .php follows immediately. In /admin/login.php, .php starts 6 bytes later and ends 10 bytes after admin, which is too far. The path /php/admin has no .php after admin. The path /ADMIN.php fails because content is case-sensitive without nocase.

**Quiz:** An alert fired on an HTTP response. In eve.json, how do you find the HTTP request, file information and byte counts of that same connection?
A. Search for the same signature ID
B. Select every record with the alert's flow_id
C. Search for the same timestamp
D. Read fast.log, which contains the full request

*Answer:* B. Select every record with the alert's flow_id. Suricata gives all records about one flow the same flow_id. Its EVE documentation shows jq selecting on flow_id to gather the alert, http, fileinfo, anomaly and flow events together. A signature ID matches every flow that triggered the rule. Timestamps differ between event types.

## Lesson 9: What TLS still reveals, and fingerprinting clients with JA3

Encryption hides content, not behaviour. Before a TLS session has any keys, the client sends a **ClientHello** in clear text. The ClientHello holds:

- the TLS versions the client supports
- its list of **cipher suites** (combinations of algorithms), in preference order
- a list of **extensions**. These include **SNI** (Server Name Indication, the name of the site the client wants) and **ALPN** (Application-Layer Protocol Negotiation, such as h2 for HTTP/2). They also include the key-exchange groups the client supports and the signature algorithms it accepts.

The server's **ServerHello** answers with its choices.

Tiny example: two programs connect to the same website. One is a browser, and one is a Python script. Both send valid ClientHellos. But the browser sends its own list of ciphers and extensions in its own order. Python sends whatever its TLS library (usually OpenSSL) offers by default. A sensor that sees only the handshake can already tell the two programs apart.

What a passive sensor can see depends on the TLS version:

- **TLS 1.2:** the sensor sees the ClientHello and ServerHello. It also sees the server's **certificate** in clear text, so Zeek's x509.log and Suricata's `tls.cert_*` keywords work.
- **TLS 1.3** (RFC 9846): the hellos are still visible, but TLS 1.3 encrypts the certificate. Zeek's documentation shows ssl.log keeping only server name, version, cipher and curve.
- **Encrypted Client Hello** (ECH, [RFC 9849](https://www.rfc-editor.org/rfc/rfc9849), March 2026) encrypts the real ClientHello, including SNI and ALPN. The real hello travels inside an outer hello. The outer hello names only the provider's client-facing server (its `public_name`). The RFC itself notes ECH "is not in itself sufficient to protect the identity of the server". DNS lookups and server IP addresses can still reveal the server, unless DNS traffic is also encrypted.

The structure of the hello is still visible in every case. Fingerprinting uses that structure.

**JA3** turns a ClientHello into a short fingerprint that you can share. John Althouse, Jeff Atkinson and Josh Atkins created JA3 at Salesforce in 2017. The earlier TLS fingerprinting research of Lee Brotherston, author of the FingerprinTLS tool, inspired them. The JA3 README gives the method:

1. Take five fields as decimal numbers, in this order: `SSLVersion,Cipher,SSLExtension,EllipticCurve,EllipticCurvePointFormat`
2. Join values inside a field with `-`, and join fields with `,`.
3. Take the MD5 hash of the string (a 128-bit digest written as 32 hex characters).

The README's example `769,47-53-5-10-49161-49162-49171-49172-50-56-19-4,0-10-11,23-24-25,0` hashes to `ada70206e40642a3e4461f35503241d5`.

JA3 ignores **GREASE** values (Generate Random Extensions And Sustain Extensibility, [RFC 8701](https://www.rfc-editor.org/rfc/rfc8701)). GREASE values are reserved dummy values such as 0x0a0a and 0x1a1a. Browsers insert them at random so that servers learn to tolerate unknown values. Without the GREASE rule, the same browser would produce a new JA3 on every connection.

**JA3S** does the same for the ServerHello (`SSLVersion,Cipher,SSLExtension`). A server answers a given client the same way every time. So the pair JA3 plus JA3S fingerprints the whole negotiation.

```
import hashlib, ssl
from tls_parse import parse_client_hello     # reads the fields out of the bytes (not shown)

GREASE = {0x0a0a + 0x1010 * i for i in range(16)}   # 0x0a0a ... 0xfafa, reserved by RFC 8701

def client_hello_bytes(server_name="example.com"):
    ctx = ssl.create_default_context()
    ctx.set_alpn_protocols(["h2", "http/1.1"])
    out = ssl.MemoryBIO()
    tls = ctx.wrap_bio(ssl.MemoryBIO(), out, server_hostname=server_name)
    try:
        tls.do_handshake()            # writes a real ClientHello into 'out', then waits
    except ssl.SSLWantReadError:
        pass                          # for a ServerHello that never comes: no network used
    return out.read()

def ja3(h):
    f = lambda xs: "-".join(str(x) for x in xs if x not in GREASE)
    s = f"{h['version']},{f(h['ciphers'])},{f(h['exts'])},{f(h['groups'])},{f(h['formats'])}"
    return s, hashlib.md5(s.encode()).hexdigest()

print(ssl.OPENSSL_VERSION)
s, digest = ja3(parse_client_hello(client_hello_bytes()))
print(s)
print(digest)
```
*Python's ssl module writes a genuine ClientHello into memory. tls_parse is a 25-line parser (not shown). It walks the record's length-prefixed fields and returns version, ciphers, exts, groups, formats, versions, alpn and sigalgs. Run it on your own machine: the result depends on your TLS library.*

```
$ python3 ja3_demo.py          # Python linked to OpenSSL
OpenSSL 4.1.0 23 Oct 2026
771,4866-4867-4865-49196-49200-49195-49199-52393-52392-49188-49192-49187-49191-159-158-107-103,65281-11-10-35-22-23-13-43-45-51-0-16,4588-4587-4590-29-23-30-24-25-41-256-257,0
72d7d4e38c1ae87df7e249bcfa404051

$ /usr/bin/python3 ja3_demo.py # the system Python, linked to LibreSSL
LibreSSL 2.8.3
771,52393-52392-52394-49200-49196-49192-49188-49172-49162-159-107-57-65413-196-136-129-157-61-53-192-132-49199-49195-49191-49187-49171-49161-158-103-51-190-69-156-60-47-186-65-255,0-11-10-35-13-16,29-23-24,0
a90d7be7e610500140ab790873da8a2e
```
*Same script, same machine, two TLS libraries, two fingerprints. 771 is 0x0303 (TLS 1.2 in the legacy version field). Extension 43 announces TLS 1.3 support. Group 4588 is X25519MLKEM768, the post-quantum hybrid from RFC 10024, which the newer OpenSSL offers first.*

**Animation: From ClientHello fields to a JA3 string (OpenSSL client above)**
1. Field 1, the legacy version: 771 (0x0303). Every TLS 1.2 and 1.3 client sends this value here, so it rarely distinguishes anything on its own.
2. Field 2, cipher suites in the client's order: 17 of them, TLS 1.3 suites (4865 to 4867) first. Order and choice are set by the library and the application.
3. Field 3, extension types in the order sent: 12 extensions, ending with 0 (SNI) and 16 (ALPN). This order is the most distinctive part, and the most fragile (lesson 10).
4. Fields 4 and 5: supported groups (elliptic curves, now also post-quantum hybrids) and point formats. Joined with commas, the string's MD5 is 72d7d4e38c1ae87df7e249bcfa404051.

**How defenders use JA3.** The JA3 README lists published examples, with the warning that they are "just examples, not indicative of all versions ever":

- the standard client of Tor (the anonymity network): `e7d705a3286e19ea42f587b344ee6865`
- Trickbot malware: `6734f37431670b3ab4292b8f60f29984`
- Emotet: `4d7a28d6f2263ed61de88ca66eb011e3`

A rare JA3 seen from one workstation, to a server no one else uses, is a lead.

Althouse's [JA3 and JA3S blog](https://engineering.salesforce.com/tls-fingerprinting-with-ja3-and-ja3s-247362855967/) compares JA3 to the TLS equivalent of a User-Agent string: common software shares fingerprints. The blog's example uses Metasploit's Meterpreter and Cobalt Strike's Beacon. These are the implants of two attack frameworks. An implant is a program left running on a compromised machine (lesson 11 covers Cobalt Strike). Both implants use the Windows TLS stack, so on Windows 10 they share JA3 values with legitimate programs.

The **server's** answer separated them. In the blog's tests, their command-and-control (C2) servers ran on Kali Linux, a Linux distribution built for penetration testing. These servers replied in a way that normal servers did not. So those JA3 values, combined with one specific JA3S, identified each tool. Zeek (as a package), Suricata (`ja3.hash`), Wireshark (`tls.handshake.ja3`), Arkime and many commercial tools support JA3.

> **warn:** A fingerprint identifies a TLS library and its configuration, not an intention. Python, Go and Windows programs share fingerprints with malware written in the same language or on the same stack. Use JA3 to cluster and to rank leads, never as a verdict on its own.

**Quiz:** Why does JA3 drop GREASE values before hashing?
A. Browsers insert randomly chosen GREASE values, so keeping them would give the same browser a different fingerprint on each connection
B. They are encrypted and cannot be read
C. GREASE values only appear in server hellos
D. RFC 8701 forbids logging them

*Answer:* A. Browsers insert randomly chosen GREASE values, so keeping them would give the same browser a different fingerprint on each connection. GREASE (RFC 8701) reserves values like 0x0a0a that clients add at random to keep servers tolerant of unknown values. These values carry no information about the client. Keeping them would make one browser look like many. The JA3 README says JA3 ignores them, so programs that use GREASE still produce a single hash.

**Quiz:** A TLS 1.3 connection with Encrypted Client Hello crosses your sensor. Which statement is true?
A. You can still read the real server name from the outer ClientHello's SNI
B. ECH encrypts the IP addresses as well
C. The real server name and ALPN are encrypted; the outer hello names only the client-facing server, and the server's certificate is encrypted too
D. ECH only works with TLS 1.2

*Answer:* C. The real server name and ALPN are encrypted; the outer hello names only the client-facing server, and the server's certificate is encrypted too. RFC 9849 encrypts the inner ClientHello, including SNI and ALPN. The outer hello carries the public_name of the client-facing server. TLS 1.3 already encrypts certificates. ECH does not encrypt IP addresses. That is why the RFC says ECH alone does not hide the server's identity.

## Lesson 10: JA4 and JARM: fingerprints that survive shuffling, and server scans

JA3 hashes the extensions **in the order sent**. In 2023 that assumption broke. Chromium has a feature called ["TLS ClientHello extension permutation"](https://chromestatus.com/feature/5124606246518784), and Chrome enables it by default from Chrome 110. The feature randomises "the order of TLS ClientHello extensions, to reduce potential ecosystem brittleness". Google did not want servers to depend on one fixed order. Every Chrome connection now produces a different JA3.

Malware authors had already done something similar with ciphers. They randomised cipher order to evade JA3. The JA4 documentation calls this trick "cipher stunting".

Tiny example: take the OpenSSL ClientHello from lesson 9 and shuffle only its extension order, as Chrome does. The result is the same program with the same capabilities, but a new JA3 every time.

```
import random
from ja_fingerprints import client_hello_bytes, parse, ja3, ja4

h = parse(client_hello_bytes())
print("original  JA3", ja3(h)[1], " JA4", ja4(h))
random.seed(1)
for i in range(3):                         # extension order randomised, as Chromium now does
    shuffled = dict(h, exts=random.sample(h["exts"], len(h["exts"])))
    print("shuffled  JA3", ja3(shuffled)[1], " JA4", ja4(shuffled))

# original  JA3 72d7d4e38c1ae87df7e249bcfa404051  JA4 t13d1712h2_ab0a1bf427ad_e44827223d20
# shuffled  JA3 0e4b4431432d1637b30f0387faead317  JA4 t13d1712h2_ab0a1bf427ad_e44827223d20
# shuffled  JA3 fa6e906a5b7ab698e9c36bc4bad7382c  JA4 t13d1712h2_ab0a1bf427ad_e44827223d20
# shuffled  JA3 25df8367e657822b0cd19d1e8a214862  JA4 t13d1712h2_ab0a1bf427ad_e44827223d20
```
*Real output. ja_fingerprints holds the lesson 9 code plus the ja4 function shown below. JA3 changes with every shuffle. JA4 does not change, because it sorts the lists before hashing.*

**JA4** keeps JA3's idea but fixes its weaknesses. Althouse created JA4, and FoxIO published it in September 2023. FoxIO is the company where John Althouse, JA3's original author, now maintains his TLS fingerprinting work. The JA4 format is `a_b_c`.

Part **a** is readable. It has five pieces:

1. `t` for TLS over TCP (`q` for QUIC, which carries TLS 1.3 over UDP; `d` for DTLS, Datagram TLS).
2. The TLS version, taken from the supported_versions extension when present (`13`).
3. `d` if SNI is present (going to a domain), or `i` if not (going to an IP address).
4. The number of ciphers and the number of extensions, as two digits each, GREASE excluded.
5. The first and last characters of the first ALPN value (`h2`, or `00` for none).

Part **b** is the first 12 hex characters of the SHA-256 of the cipher list, written as 4-digit hex and **sorted**.

Part **c** is the same for the **sorted** extension list without SNI and ALPN (already in a). After a `_`, part c adds the signature algorithms in their original order.

Sorting removes the randomisation. Adding signature algorithms restores uniqueness. The parts are also separate, so you can hunt on part of a fingerprint. The README describes an internet scanner that changed one cipher constantly. The scanner produced endless JA3s but a constant JA4 `a` and `c`.

```
def ja4(h, proto="t"):
    nog = lambda xs: [x for x in xs if x not in GREASE]
    vers = {0x0304: "13", 0x0303: "12", 0x0302: "11", 0x0301: "10"}
    v = vers.get(max(nog(h["versions"])) if h["versions"] else h["version"], "00")
    sni = "d" if 0 in h["exts"] else "i"
    a1 = h["alpn"][0] if h["alpn"] else ""
    alpn = (a1[0] + a1[-1]) if a1 else "00"
    c, e = nog(h["ciphers"]), nog(h["exts"])
    a = f"{proto}{v}{sni}{min(len(c),99):02d}{min(len(e),99):02d}{alpn}"
    sha12 = lambda s: hashlib.sha256(s.encode()).hexdigest()[:12]
    b = sha12(",".join(f"{x:04x}" for x in sorted(c)))
    ext_s = ",".join(f"{x:04x}" for x in sorted(x for x in e if x not in (0, 16)))
    sig_s = ",".join(f"{x:04x}" for x in h["sigalgs"])
    return f"{a}_{b}_{sha12(ext_s + ('_' + sig_s if sig_s else ''))}"
```
*Simplified from FoxIO's JA4 specification: it skips the rules for non-alphanumeric ALPN bytes, DTLS versions and empty lists. We fed it the spec's own example lists. The same hashing then gives the published parts 8daaf6152771 and e5627efa2ab1.*

**Animation: Reading t13d1712h2_ab0a1bf427ad_e44827223d20**
1. t: TLS over TCP. 13: TLS 1.3, read from the supported_versions extension (the legacy version field says 1.2).
2. d: an SNI extension is present, so the client named a domain. A client connecting straight to an IP address would show i.
3. 17 ciphers and 12 extensions, two digits each, GREASE excluded. These counts alone already separate many applications.
4. h2: first and last characters of the first ALPN value, h2 (HTTP/2); http/1.1 would give h1. Then come b and c, the sorted-list hashes (first 6 of 12 characters shown).

JA4 itself is open source under the BSD 3-Clause licence, like JA3. The wider **JA4+** family uses the FoxIO License. This licence permits internal use but requires a licence to sell JA4+ in a product. The family includes JA4S for server responses, JA4H for HTTP clients, JA4X for how a certificate was generated, JA4SSH, JA4T for TCP and more.

Wireshark (4.2 and later) shows `tls.handshake.ja4`. Suricata matches `ja4.hash` and `ja3.hash` as sticky buffers. FoxIO's own warning: fingerprints "will change as application TLS libraries are updated, about once a year". So maintain your lists.

**JARM** works the other way round: it is an **active** scanner of servers. Salesforce released JARM in November 2020. Althouse built it with Andrew Smart, RJ Nunnally and Mike Brady. JARM sends 10 specially crafted ClientHellos to a server. It records which version and cipher the server picks for each one, plus the server's extensions. The result is a 62-character fingerprint:

- 30 characters encode the 10 choices (`000` for a refusal).
- 32 characters are a truncated SHA-256 of the extensions.

Servers built from the same software and configuration give the same JARM.

> **warn:** JARM sends traffic to the server you fingerprint. Scan only servers that you own or have permission to test. Or use data from internet scanning services that already publish JARM values. Passive fingerprints (JA3, JA4, JA4S) need nothing but your own sensor.

**Quiz:** Since version 110, Chrome randomises extension order. Which fingerprint of Chrome stays stable from one connection to the next?
A. JA3, because GREASE values are removed
B. JA4, because it sorts ciphers and extensions before hashing
C. Neither, all TLS fingerprints are now useless
D. JA3S, because it covers the client

*Answer:* B. JA4, because it sorts ciphers and extensions before hashing. JA3 hashes extensions in the order sent, so permutation changes JA3 every time. GREASE removal does not help with ordering. JA4 sorts the cipher and extension lists, so the same set gives the same hash. JA3S fingerprints the server's reply, not the client.

**Quiz:** Two clients have JA4 fingerprints t13d1516h2_8daaf6152771_e5627efa2ab1 and t13d1516h2_8daaf6152771_02713d6af862. What can you conclude?
A. They are the same client
B. One of them is using QUIC
C. One connected to an IP address instead of a domain
D. Same TLS version, SNI use, counts, ALPN and cipher set, but different extensions or signature algorithms: related or similar software, not identical

*Answer:* D. Same TLS version, SNI use, counts, ALPN and cipher set, but different extensions or signature algorithms: related or similar software, not identical. Parts a and b match: same protocol, version, SNI presence, counts, first ALPN value and cipher set. Part c differs, so the sorted extensions or the signature algorithms differ. That difference shows the point of JA4's a_b_c design: partial matches carry meaning. QUIC would start with q. A client going to an IP would show i instead of d.

## Lesson 11: Case: hunting Cobalt Strike servers by certificate, JARM and quirks

**Cobalt Strike**, in its own manual's words, "is a platform for adversary simulations and red team operations" (authorised teams who play the attacker). Fortra publishes its documentation. In 2019, Recorded Future (a threat intelligence company) named the producer as Strategic Cyber LLC. It gave the price as a USD 3,500 licence with annual renewals.

An operator runs a **team server**. Compromised machines run its implant, **Beacon**. Beacon checks in over HTTP or HTTPS (the manual describes other channels too). Cracked copies became a standard tool of criminal intrusions. That is why defenders hunt for its servers.

Tiny example: a workstation makes a small HTTPS connection every minute to an address that no one else in the company uses. The server presents a certificate that nobody changed from the product's default. One field in x509.log is enough to make the server suspicious.

[Recorded Future's 2019 research](https://www.recordedfuture.com/research/cobalt-strike-servers) summarised how defenders could find team servers. It started from Strategic Cyber's own "Team Server Population Study" and added Fox-IT's finding:

- **The default certificate.** Team servers ship with a self-signed certificate (SHA-256 `87f2085c32b6a2cc709b365f55873e207a9caa10bffecf2fd16d3cf9d94d390c`, serial number **146473198**). The certificate identifies them "unless the administrator changes it". Recorded Future judged this "the surest method".
- **Port 50050/TCP**, the default controller port. The research calls it "a port unlikely to be found open on other servers".
- **The web server's quirks.** The team server's web server was based on NanoHTTPD, an open-source Java web server. [Fox-IT](https://blog.fox-it.com/2019/02/26/identifying-cobalt-strike-team-servers-in-the-wild/), a security company, saw an "extraneous space" at the end of its status line (`200 OK ` before the line break). Fox-IT used scan data from the security company Rapid7. It counted 7,718 hosts with this quirk between January 2015 and February 2019. Cobalt Strike 3.13, released on 2 January 2019, removed the space.

None of these indicators is proof alone. For high-confidence calls, Recorded Future used corroboration: the default certificate plus open port 50050 plus the NanoHTTPD response.

**Animation: What a sensor sees when Beacon reaches a default team server**
1. Beacon opens TLS to the team server. Its ClientHello comes from the Windows TLS stack, so its JA3 matches many legitimate Windows programs.
2. The server answers. Its ServerHello gives a JA3S; Salesforce's JA3 blog showed that the Windows JA3 values plus one specific JA3S picked out default Cobalt Strike servers.
3. With TLS 1.2 the certificate crosses in clear text. Zeek's x509.log records serial 08BB00EE (146473198 in hex); Suricata's tls.cert_serial can match it.
4. Encrypted check-ins follow at the configured interval. Content is hidden, but the rhythm is not (lesson 12).
5. With TLS 1.3 the certificate is encrypted, so the passive certificate check fails. JA4S, rare-destination analysis, timing, or scan data (JARM, JA4X) take over.

```
# Suricata: the default team server certificate (visible with TLS 1.2 and earlier)
alert tls $EXTERNAL_NET any -> $HOME_NET any (msg:"LOCAL Cobalt Strike default certificate serial"; flow:established,to_client; tls.cert_serial; content:"08:BB:00:EE"; classtype:trojan-activity; sid:1000401; rev:1;)

# Zeek: the same serial in x509.log, and certificates with OpenSSL's default organisation
jq -c 'select(."certificate.serial" == "08BB00EE")' x509.log
jq -c 'select(."certificate.subject" | test("Internet Widgits Pty Ltd"))' x509.log

# Python check of the conversion
python3 -c 'print(f"{146473198:08X}")'          # prints 08BB00EE
```
*Suricata writes serials as colon-separated hex bytes (its docs show 5C:19:B7:...). Zeek writes them as plain hex; find the connections by fingerprint in ssl.log cert_chain_fps. Test both formats on a practice capture before you trust either. A format mismatch silently matches nothing.*

**JARM at internet scale.** Salesforce released JARM in November 2020. Its README listed Cobalt Strike's default fingerprint, `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1`. As of October 2020, the fingerprint had zero overlap with the Alexa top 1 million websites (a popularity ranking).

An internet-wide scan with the internet data company SecurityTrails found what the blog believed was "most, if not all" Cobalt Strike servers listening on 443. The scan also found false positives: Burp Collaborator (another security tool), assorted legitimate servers and a point-of-sale system. JARM fingerprints a server's TLS stack and configuration, so unrelated servers built the same way can share a fingerprint.

The blog separates them by history. "Malicious C2s are generally ephemeral" (short-lived), while legitimate servers keep the same attributes for years. A JARM match on a server that appeared two months ago is far more interesting than a match on one unchanged for over a year.

**Default certificates beyond Cobalt Strike.** Unit 42's IcedID walkthrough (lesson 15) found the malware's command-and-control servers using self-signed certificates. The certificates had OpenSSL's default values: organisation "Internet Widgits Pty Ltd" and state "Some-State". The same values also appear with other malware such as Bumblebee. Legitimate public sites almost never present such certificates.

**Why these indicators decay.** The **Pyramid of Pain** comes from a March 2013 post by David Bianco, a detection specialist, on the blog Enterprise Detection & Response. The pyramid ranks indicators by how much it hurts an attacker when defenders block them. Hash values are at the bottom. Then come IP addresses, domain names, network and host artifacts, and tools. Tactics, techniques and procedures (TTPs) are at the top.

A default certificate is a network artifact. A careful operator finds it trivial to replace, but careless operators often leave it alone. The JA3 blog makes the same argument for fingerprints. Its detection was "based on the infrastructure and technology, not on destination IPs, domains, or certs". That detection kept working when the testers moved to new IPs, domains and certificates.

Defenders also act beyond their own networks. In June 2024, the UK's National Crime Agency led an international operation against unlicensed Cobalt Strike. Of 690 flagged IP addresses that ran unlicensed Cobalt Strike, the operation [took down 593](https://www.nationalcrimeagency.gov.uk/news/national-crime-agency-leads-international-operation-to-degrade-illegal-versions-of-cobalt-strike).

> **key:** Hunt with layers. Start with a cheap exact indicator (default serial, OpenSSL default subject). Add a fingerprint of the software (JA3S, JA4S, JARM). Then add behaviour (timing, rarity, newly seen servers). Each layer catches what the others miss. Corroboration turns leads into findings.

**Quiz:** x509.log shows a certificate with serial 08BB00EE. The connection goes from a finance workstation to an unfamiliar internet address. What is the best next step?
A. Ignore it: certificate serials are random
B. Block the whole /8 network immediately and close the case
C. Treat it as a strong lead. Find its connections through ssl.log (x509.log has no uid). Check other hosts that use that address. Seek corroboration, such as port 50050 or a recent first-seen date
D. Re-image every machine in the company

*Answer:* C. Treat it as a strong lead. Find its connections through ssl.log (x509.log has no uid). Check other hosts that use that address. Seek corroboration, such as port 50050 or a recent first-seen date. 0x08BB00EE is 146473198, the default Cobalt Strike certificate serial. Recorded Future called this serial the surest single method. A red-team exercise or a researcher's server could also present it. So confirm with the connection's behaviour and with other hosts' contact with the address before you escalate. Blind mass actions without scoping are not a response plan.

**Quiz:** Why did Recorded Future and the JARM blog both insist on corroborating indicators instead of acting on a single match?
A. Because each indicator alone has false positives, such as unrelated legitimate servers sharing a JARM or NanoHTTPD servers sharing the extra space
B. Because indicators are usually wrong
C. Because the law forbids using one indicator
D. Because JARM only works on port 50050

*Answer:* A. Because each indicator alone has false positives, such as unrelated legitimate servers sharing a JARM or NanoHTTPD servers sharing the extra space. The JARM scan matched Burp Collaborator, a point-of-sale system and other legitimate servers. Fox-IT's space quirk belonged to NanoHTTPD in general. Independent indicators combined (certificate, port, fingerprint, history) cut false positives sharply.

## Lesson 12: Finding beacons with robust statistics: the RITA approach

Most implants do not hold a connection open. They **beacon**: wake up, ask their command-and-control (C2) server for work, sleep, repeat. Operators add **jitter**, a random variation of each sleep, so the check-ins are not perfectly regular. This lesson builds a regularity score that works on a whole network's logs.

Tiny example: a host contacts one server 60 times in an hour, with gaps between 54 and 60 seconds. Then the laptop's lid closes for an hour, and the next gap is 3,600 seconds. Is it still a beacon? A good score should say yes.

The simple score is the **coefficient of variation** (CV): standard deviation of the gaps divided by their mean. A perfect beacon has CV 0. The weakness: mean and standard deviation are **not robust**. One extreme value drags both. In the example, the single one-hour gap pushes the CV from 0.03 to 3.92, making a textbook beacon look more irregular than a person browsing.

**RITA** (Real Intelligence Threat Analytics) is an open-source tool by Active Countermeasures. It "ingests Zeek Logs" and looks for beaconing, long connections and DNS tunnelling. RITA uses statistics built on medians and quartiles instead, which ignore a few outliers:

- **Quartiles** Q1, Q2 (the median) and Q3 split the sorted gaps into four equal groups; the **IQR** (interquartile range) is Q3 minus Q1.
- **Bowley skewness** compares the distances from the median to each quartile: 0 if symmetric, towards +1 or minus 1 if the gaps bunch on one side.
- **MAD** (median absolute deviation) is the median distance of the gaps from their median: a robust measure of spread.

$$
\text{skew} = \frac{Q_1 + Q_3 - 2Q_2}{Q_3 - Q_1}, \qquad \text{MAD} = \operatorname{median}_i\, |g_i - Q_2|, \qquad \text{score}_{ts} = \frac{(1 - |\text{skew}|) + \frac{Q_2 - \text{MAD}}{Q_2}}{2}
$$
*RITA's timestamp subscore, from its source (analysis/beacons.go). RITA sets skewness to 0 when the IQR is under 10 seconds or the median equals a quartile. It floors the MAD term at 0. A score of 1 means perfectly regular.*

```
import random
from statistics import mean, median, pstdev

def quartiles(xs):
    """Q1, Q2, Q3 as the Go stats library RITA uses computes them (halves exclude the median)."""
    xs = sorted(xs); n = len(xs); h = n // 2
    return median(xs[:h]), median(xs), median(xs[h + n % 2:])

def ts_score(gaps):
    """RITA-style regularity score in [0, 1]: 1 means every gap is identical."""
    q1, q2, q3 = quartiles(gaps)
    skew = (q1 + q3 - 2 * q2) / (q3 - q1) if q3 - q1 >= 10 and q2 not in (q1, q3) else 0.0
    mad = median(abs(x - q2) for x in gaps)          # median absolute deviation
    mad_score = max(0.0, (q2 - mad) / q2) if q2 >= 1 else 1.0
    return round(((1 - abs(skew)) + mad_score) / 2, 3)

random.seed(7)
draw = lambda f, n=59: [f() for _ in range(n)]       # 59 gaps = 60 connections
hosts = {
    "implant, 60 s, 10% jitter": draw(lambda: random.uniform(54, 60)),
    "updater, every 3600 s":     draw(lambda: 3600),
    "random 60 to 180 s":        draw(lambda: random.uniform(60, 180)),
    "person browsing":           draw(lambda: random.expovariate(1 / 120)),
}
hosts["implant + one 1 h sleep"] = hosts["implant, 60 s, 10% jitter"] + [3600]

for name, g in hosts.items():
    q1, q2, q3 = quartiles(g)
    print(f"{name:26s} median {q2:6.1f}s  IQR {q3 - q1:5.1f}  "
          f"CV {pstdev(g) / mean(g):4.2f}  score {ts_score(g):.3f}")
```
*Synthetic gaps for five host pairs; the output shows only the timestamp subscore. RITA computes the subscore per source and destination pair from conn.log.*

```
implant, 60 s, 10% jitter  median   56.5s  IQR   3.0  CV 0.03  score 0.987
updater, every 3600 s      median 3600.0s  IQR   0.0  CV 0.00  score 1.000
random 60 to 180 s         median  121.9s  IQR  60.7  CV 0.28  score 0.876
person browsing            median   54.3s  IQR 161.5  CV 1.17  score 0.334
implant + one 1 h sleep    median   56.6s  IQR   3.0  CV 3.92  score 0.987
```
*Real output of the script above. One hour-long gap wrecks the CV (0.03 to 3.92) but leaves the robust score unchanged at 0.987.*

**Animation: Regularity of five host pairs: robust score versus CV**
1. RITA-style timestamp score (1 = perfectly regular). The implant and the updater top the list; the person browsing scores 0.334.
2. Coefficient of variation for the same pairs (0 = perfectly regular). One hour of sleep makes the implant look the least regular of all.
3. Note the updater: perfectly regular and perfectly benign. Regularity ranks candidates; it does not decide what is malicious.

**Animation: How much does jitter hide a beacon from this score?**
1. For gaps spread evenly between (1 minus j) times the interval and the interval, the median is I(1 minus j/2), MAD is jI/4 and skew is 0, so the score works out to 1 minus j/(8 minus 4j).
2. Even at 50% jitter the score is still 0.917, and at 100% (gaps anywhere from 0 to the interval) it is 0.75: uniform jitter is symmetric, so skewness never penalises it.

Timing is one of four subscores. RITA's default configuration weights each subscore at 0.25:

- **timestamp** consistency (above)
- **data size** consistency (the same statistics on bytes per connection: check-ins with nothing to do are all about the same size)
- **duration** (how much of the dataset's time span the connections cover, and for how many consecutive hours)
- a **histogram** subscore (connections spread evenly across the hours of the day, rather than in a burst)

A pair needs at least 4 connections before RITA scores it.

**Triage the ranking.** The top of any beacon list is full of benign software: update checkers, antivirus, time sync, monitoring agents, chat clients. Analysts cut it down with:

1. **Prevalence:** how many internal hosts talk to that destination. One host is interesting; 3,000 hosts is an update service.
2. **Age and reputation:** when was the domain first seen in your logs or registered.
3. **Process:** which program made the connections, from endpoint telemetry.
4. **Allowlists:** remove destinations you have already explained, and review the list periodically.

> **key:** Medians and quartiles let a beacon survive sleeps, reboots and network outages that wreck a mean. Score regularity robustly, then rank by rarity: a regular connection that only one machine in the company makes is the classic lead.

**Quiz:** An implant's operator raises jitter from 10% to 50% to avoid detection. Using the formula in this lesson, roughly what happens to its timestamp score?
A. It falls from about 0.99 to about 0.33, the level of a person browsing
B. It rises to exactly 1.0
C. It becomes undefined because skewness divides by zero
D. It falls only slightly, from about 0.987 to about 0.917, so the pair still ranks as very regular

*Answer:* D. It falls only slightly, from about 0.987 to about 0.917, so the pair still ranks as very regular. With 1 minus j/(8 minus 4j): j = 0.1 gives 0.987 and j = 0.5 gives 0.917. Uniform jitter is symmetric, so skewness stays near 0 and only the MAD term drops. Human traffic comes in bursts and scores far lower: its gaps have a heavy skew and a wide spread.

**Quiz:** Your beacon report's top entry: 2,800 internal hosts each contact the same destination every 3,600 seconds exactly, with identical response sizes. What is the best conclusion?
A. A company-wide compromise: isolate all 2,800 hosts
B. Almost certainly managed software checking for updates or reporting telemetry; verify the destination and owner, then allowlist it so real outliers surface
C. A DNS tunnel
D. Capture loss on the sensor

*Answer:* B. Almost certainly managed software checking for updates or reporting telemetry; verify the destination and owner, then allowlist it so real outliers surface. Very high prevalence plus perfect regularity is the signature of software deployed everywhere, such as an updater. Confirm what it is (destination owner, process on one host) and allowlist it. A real implant usually shows the opposite pattern: regular timing to a destination that only one or a few hosts ever contact.

## Lesson 13: DNS as a control channel: tunnels, generated names and SUNBURST

The prerequisite course showed DNS tunnelling query by query: long, random-looking first labels, TXT records, high entropy. At network scale, that view drowns in noise. Content delivery networks and security products also generate long random-looking names. The more reliable view is **per domain**. Ask three questions:

- How many *different* names under one domain does a client look up?
- How many clients do it?
- Is the domain new to you?

Tiny example: in an hour, one workstation looks up `www.example.com` 90 times (one name, many times: normal caching behaviour). Another looks up 120 different names under one domain, each used once. The second pattern is how data moves through DNS. Every new piece of data needs a new name, or the resolver would answer from its cache.

```
import random, string
from collections import defaultdict

def base_domain(q):
    return ".".join(q.split(".")[-2:])        # simplified: real tools use the Public Suffix List

random.seed(11)
rand = lambda n: "".join(random.choices(string.ascii_lowercase + string.digits, k=n))
log = []                                       # (client, query) pairs, as if read from dns.log
for _ in range(400):
    log.append(("10.0.4.21", random.choice(["www.example.com", "mail.example.com",
                "cdn.example.org", "api.example.org", "login.example.net"])))
for _ in range(120):                            # tunnel: a new long label every query
    log.append(("10.0.4.17", rand(40) + ".t.example.net"))
for _ in range(30):                             # SUNBURST-shaped: short bursts of unique labels
    log.append(("10.0.9.5", rand(random.randint(16, 32)) + ".appsync-api.us-east-1.avsvmcloud.com"))

stats = defaultdict(lambda: {"queries": 0, "names": set(), "clients": set()})
for client, q in log:
    s = stats[base_domain(q)]
    s["queries"] += 1; s["names"].add(q); s["clients"].add(client)

print(f"{'domain':16s} {'queries':>7s} {'unique names':>12s} {'clients':>7s}")
for d, s in sorted(stats.items(), key=lambda kv: -len(kv[1]["names"])):
    print(f"{d:16s} {s['queries']:7d} {len(s['names']):12d} {len(s['clients']):7d}")

# domain           queries unique names clients
# example.net          194          121       2
# avsvmcloud.com        30           30       1
# example.org          154            2       1
# example.com          172            2       1
```
*Synthetic lab data. Sorting domains by the number of unique names puts the tunnel and the SUNBURST-shaped traffic at the top. This happens even though example.net also carries a normal login name.*

**Generated names.** Some malware does not even need a fixed domain. MITRE ATT&CK technique T1568.002 describes **DGAs** (domain generation algorithms). DGAs "dynamically identify a destination domain for command and control traffic rather than relying on a list of static IP addresses or domains". A DGA makes the channel harder to block or take over.

Defenders look for bursts of lookups for never-seen names. Many of these lookups fail with NXDOMAIN, because the attacker registered only a few of the names.

**Case: SUNBURST (2020).** On 13 December 2020, the Mandiant team at the security company FireEye [disclosed a backdoor in SolarWinds software](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/). The analysis now lives on Google Cloud's blog. SolarWinds' digitally signed Orion IT-management software had shipped a backdoored component, which Mandiant named SUNBURST.

On the same day, CISA (the US Cybersecurity and Infrastructure Security Agency) issued [Emergency Directive 21-01](https://www.cisa.gov/news-events/directives/ed-21-01-mitigate-solarwinds-orion-code-compromise). The directive ordered federal agencies to disconnect affected Orion products, versions 2019.4 through 2020.2.1 HF1. The backdoor's network behaviour is an excellent example of quiet DNS command and control.

What Mandiant's two reports describe:

1. **Patience.** The backdoor ran only if its file was last written 12 to 14 days earlier or more ("a dormant period of up to two weeks"). It first checked connectivity by resolving `api.solarwinds.com`. On an Orion server, that SolarWinds name looks normal.
2. **Generated subdomains.** It resolved DGA-built names under `avsvmcloud[.]com`. Each name ended in one of four suffixes, such as `.appsync-api.us-east-1.avsvmcloud[.]com`. The first label joined a victim ID with "a reversible encoding of the victims local machine domain name". So the query itself reported which organisation the backdoor was in.
3. **Orders in DNS answers.** The authoritative server for the domain acted as a "C2 coordinator". An A record in certain address ranges meant keep beaconing. Other ranges switched the backdoor to active mode. Ranges including 20.140.0.0/15 and the private ranges triggered a permanent **killswitch**. After an activating A record, a **CNAME** answer named the HTTPS server for real commands.

4. **Irregular timing.** The backdoor waited between generated lookups. Mandiant describes the wait as "any random value from the ranges 1 to 3 minutes, 30 to 120 minutes, or on error conditions up to 420 to 540 minutes". Its HTTP traffic imitated the Orion Improvement Program protocol. It waited at least a minute between callouts.

**Animation: SUNBURST's two-stage control channel (simplified from Mandiant)**
1. After 12 to 14 dormant days, the backdoor checks connectivity with an ordinary-looking lookup through the company's own DNS resolver.
2. It resolves a generated name. The resolver forwards it to the attacker's authoritative server: the query itself carries the encoded victim domain.
3. The answer's IP range is the order. Here: keep beaconing. The backdoor sleeps minutes to hours, then asks again with a new name.
4. For a chosen victim: an A record in an activating range, then a CNAME naming the HTTPS command server. (These answers also come back through the internal resolver; the arrows skip it.)
5. Second stage: HTTPS to the CNAME target, disguised as the Orion Improvement Program, at least a minute between callouts.
6. For uninteresting victims: an A record in a killswitch range (such as 20.140.0.0/15) disables the backdoor for good.

**What a defender's DNS logs show.** Mandiant recommended "reviewing DNS logs to confirm the presence of a victim's domain in SUNBURST C2 coordinator traffic". Researchers, for example at the security company Kaspersky, [decoded the subdomains](https://securelist.com/sunburst-connecting-the-dots-in-the-dns-requests/99862/). The decoded names showed which organisations the attackers had profiled. Mandiant also noted that CNAME resolutions for subdomains of avsvmcloud[.]com suggest follow-on activity. In log terms:

- A server that rarely browses (an Orion server) suddenly queries a domain that no other host uses, with a **unique name every time**. The per-domain view above flags this pattern. Per-query entropy and timing statistics struggle here: random waits of minutes to hours defeat regularity scores.
- **CNAME answers** for that domain, followed by HTTPS to the named host.

**Where to log DNS matters.** A sensor on the internet link sees the *resolver* making every query. To know which client asked, log at the internal resolver, or put a sensor between the clients and the resolver. Encrypted DNS to outside resolvers (DoH, DoT) bypasses both. So block or monitor encrypted DNS on managed networks.

> **key:** Judge DNS by domain, not by query. Look at unique names per domain, clients per domain, the first-seen date, and the answer types (TXT, NXDOMAIN, CNAME chains). Tunnels and DGA-driven channels need a new name for every message. Normal software keeps asking for the same few names.

**Quiz:** Your Zeek sensor sits on the internet link, outside the internal DNS resolver. A DNS tunnel runs from one workstation. What does dns.log show as the client?
A. The internal resolver's IP address, because the resolver makes the outbound query on the client's behalf
B. The workstation's IP address
C. The attacker's IP address
D. Nothing, because Zeek ignores recursive queries

*Answer:* A. The internal resolver's IP address, because the resolver makes the outbound query on the client's behalf. The workstation asks the internal resolver, and the resolver asks the internet. A sensor outside sees only the resolver's queries, so every tunnelled name appears to come from the resolver. To match queries to hosts, log at the resolver itself or monitor the client side.

**Quiz:** SUNBURST waited a random 1 to 3 minutes, or 30 to 120 minutes, between DNS lookups. Which detection approach suits that best?
A. Timing regularity alone, because the waits are perfectly periodic
B. Blocking all DNS queries longer than 20 characters
C. Per-domain analysis: a rare domain receiving a unique subdomain on every query from one server, plus CNAME answers
D. Looking for port 53 traffic on non-standard ports

*Answer:* C. Per-domain analysis: a rare domain receiving a unique subdomain on every query from one server, plus CNAME answers. The mixture of random waits from minutes to hours defeats regularity scoring. The DGA, by contrast, must produce a fresh name per query under one parent domain, and per-domain counting exposes that pattern. Blocking long names would break many legitimate services. Also, SUNBURST used normal DNS through the normal resolver.

## Lesson 14: Extracting files from traffic: reassembly, true types and hashes

Some protocols do not encrypt their content: HTTP, SMTP email, FTP and unencrypted SMB file sharing. When a file crosses the network in one of these protocols, the packets hold every byte of the file. If you rebuild the file, you can hash it, check its reputation, and hand it to malware analysts. You can often do so before anyone has found the infected host.

Tiny example: the HTTP download from lesson 7. 129 server packets carried 179,604 bytes of TCP payload. Strip 332 bytes of HTTP headers and you have the 179,272-byte program, byte for byte. By hand, you would need to reassemble TCP in order, remove the headers, and undo chunked transfer encoding and compression. The tools do this work for you.

**Animation: From packets to a file you can hash**
1. Packets arrive possibly out of order, retransmitted, split at arbitrary points. A file is just bytes spread over many TCP segments.
2. TCP reassembly puts the stream back in sequence order and removes duplicates. Gaps (lost packets) leave holes that no tool can fill.
3. The application parser finds where the body starts and ends: HTTP headers removed, chunked encoding joined, gzip undone. Suricata's docs note its HTTP parser does the dechunking and unzipping.
4. The body is typed from its content (magic bytes), hashed, and optionally written to disk. Each tool logs the metadata even when it does not keep the file.

**Three tools, three styles.**

- **Wireshark, File, Export Objects** lists every object in a chosen protocol, such as HTTP, SMB, IMF (Internet Message Format) email and others. For each object, it shows the packet number, hostname, content type, size and file name (for HTTP, the last part of the URI). It saves the objects you pick. `tshark --export-objects http,dir/` saves all of them at once.
- **Zeek** logs every file it sees in files.log, with `fuid`, `mime_type`, sizes and, if configured, hashes. But its documentation stresses that an entry "does not mean that Zeek necessarily extracted file content". You configure extraction, for example only for MIME type `application/x-dosexec`. Zeek names extracted files after the source and fuid, such as `HTTP-FBbQxG1GXLXgmWhbk9.exe`.

- **Suricata** extracts files from HTTP, SMTP, FTP, NFS, SMB and HTTP/2 when a rule says `filestore`. It logs `fileinfo` records in EVE with hashes. It names stored files by their SHA-256, in directories `00` to `ff`. Its `file-store.stream-depth` setting (1 MB by default, per the documentation) limits how far into a stream Suricata reassembles. So Suricata can truncate larger files unless you raise the setting.

```
import hashlib

# The server's half of one reassembled TCP stream (as Follow TCP Stream would show it)
stream = (b"HTTP/1.1 200 OK\r\n"
          b"Content-Type: image/jpeg\r\n"
          b"Content-Length: 64\r\n\r\n"
          + b"MZ" + b"\x90\x00" + b"\x00" * 60)          # lab stand-in body, not a real program

head, _, body = stream.partition(b"\r\n\r\n")
headers = dict(l.split(b": ", 1) for l in head.split(b"\r\n")[1:])
body = body[:int(headers[b"Content-Length"])]

MAGIC = {b"MZ": "Windows executable (MZ header)", b"%PDF": "PDF document",
         b"PK\x03\x04": "ZIP archive (also docx, xlsx, jar)", b"\xff\xd8\xff": "JPEG image"}
real = next((v for k, v in MAGIC.items() if body.startswith(k)), "unknown")

print("declared type:", headers[b"Content-Type"].decode())
print("magic bytes:  ", body[:4].hex(" "), "=", real)
print("size:         ", len(body), "bytes")
print("sha256:       ", hashlib.sha256(body).hexdigest())

# declared type: image/jpeg
# magic bytes:   4d 5a 90 00 = Windows executable (MZ header)
# size:          64 bytes
# sha256:        40517a7274f989a4a9deb13160f0695772bfda13826b4e67a01140ef95432c5a
```
*Real output. A server can label anything image/jpeg, but the first bytes say what the file is. Zeek's mime_type and Suricata's magic come from the content in the same way. That is why a .jpg that is in fact a program stands out.*

**Then what?** Hash first, open never. Search the SHA-256 in your threat intelligence, VirusTotal (a service that scans submitted files with many antivirus engines) or MalwareBazaar (a public malware sample database). Zeek's own files.log walkthrough ends with a hash lookup in VirusTotal's command-line tool.

Before you trust a hash, check `missing_bytes` (Zeek) or truncation flags. A file with a hole hashes differently from the original. So "no results" may only mean "incomplete copy".

**Handle samples safely.** Extracted files may be live malware. Malware-traffic-analysis.net warns there is "a risk of infection if you handle these files on a Windows host". The site shares samples only inside password-protected ZIP archives (Unit 42's quiz archive uses the password `infected`). Unit 42 recommends that you review malicious Windows traffic from a non-Windows system. Keep samples on an isolated analysis machine and never double-click them.

**Limits.** Without the keys, you cannot extract anything from HTTPS, encrypted SMB3 or other TLS-protected transfers. Only the size and timing of the transfer remain, plus the server name. That is why HTTP-only extraction still matters. Malware often fetches its next stage over plain HTTP, as the IcedID case in lesson 15 shows.

> **warn:** A hash lookup that returns nothing does not mean a file is safe. New and targeted malware is unknown by definition. Treat unknown executables from unusual sources as suspicious until someone analyses them.

**Quiz:** Zeek's files.log shows an HTTP response with mime_type application/x-dosexec. http.log says the server sent Content-Type image/png. What explains the difference?
A. Zeek misread the file
B. Zeek types files from their content (magic bytes), while Content-Type is whatever the server chose to claim; an executable disguised as an image is a classic red flag
C. PNG files always start with MZ
D. The client changed the type during download

*Answer:* B. Zeek types files from their content (magic bytes), while Content-Type is whatever the server chose to claim; an executable disguised as an image is a classic red flag. Content-Type is a header that the sender controls. Zeek's file analysis identifies the type from the bytes themselves. So an MZ header marks a Windows executable regardless of the label. The mismatch is worth an alert of its own.

**Quiz:** Suricata stored a 4 MB file from a download. Its SHA-256 does not match the vendor's published hash for that file. The sensor shows no packet loss. What should you check first?
A. Whether SHA-256 is broken
B. Whether the vendor publishes hashes in uppercase
C. Whether the file went over UDP
D. Whether file-store.stream-depth or the reassembly depth cut the file short

*Answer:* D. Whether file-store.stream-depth or the reassembly depth cut the file short. Suricata's documentation says stored file size depends on file-store.stream-depth. If that setting is unset, it depends on the stream reassembly depth. Beyond that depth, Suricata can truncate the file. A truncated file hashes differently. Compare the stored size with the Content-Length or Zeek's total_bytes.

## Lesson 15: Network forensics for incident response: a worked IcedID investigation

In an incident, network evidence answers questions that host evidence cannot answer alone:

- **which** machine was first and **when** it started
- **what** it downloaded and **who else** it talked to
- whether it **spread**, and what **left** the network

Hosts can be wiped, and hosts can lie. A passive sensor that the attacker never touched is an independent witness.

The working method combines everything in this course:

1. **Scope with logs** (months of retention): conn.log, dns.log, ssl.log, alerts. Find every host that touched the indicators.
2. **Confirm with packets** (days of retention): follow streams, export objects, decode what the logs only summarise.
3. **Build one timeline in UTC.** Pivot with uid, fuid and Community ID, and correct any clock offsets.
4. **Preserve and document**: hash captures and exported files, keep originals, and record every step. NIST SP 800-86 stresses following "consistent processes" and documenting "all actions performed".

**Worked case: Unit 42's IcedID quiz.** In May 2023, Brad Duncan of Unit 42 published a Wireshark quiz, then a full answer walkthrough. The quiz comes from a real infection in a lab Active Directory environment. Active Directory (AD) is Microsoft's directory service that stores a Windows domain's users and computers.

**IcedID** (also called BokBot) is Windows malware. In Unit 42's words, it "can lead to ransomware".

The setup for analysts: LAN segment 10.4.19.0/24, domain `boogienights.live`, a domain controller at 10.4.19.19, three Windows clients, one pcap. The questions: when did the infection start? What are the infected client's IP address, MAC address, hostname and user account? Is there follow-up activity?

The answers: infection started **19 April 2023 at 15:31 UTC**; client **10.4.19.136**, MAC **14:58:d0:2e:c5:ae**, hostname **DESKTOP-SFF9LJF**, user **csilva**; follow-up: **BackConnect** traffic (a separate channel that, in this pcap, carried the operators' commands).

**Animation: The IcedID infection chain as the pcap shows it (Unit 42)**
1. 15:31:08 UTC: the victim's browser sends plain HTTP straight to an IP address, GET /main.php. Requests to a bare IP over port 80 are a classic first lead (filter: http.request plus the client IP).
2. The response is a 302 redirect to a Firebase Storage URL, a legitimate Google cloud storage service abused to host the payload.
3. HTTPS to firebasestorage.googleapis.com: about 273 KB flows to the victim. Encrypted, but URLhaus (a public database of malware URLs) had already tagged that URL as IcedID: a password-protected ZIP holding Scan_Inv.exe.
4. 15:35:39 UTC: the installer sends GET / over plain HTTP to skigimeetroc[.]com with no User-Agent and an odd cookie, and receives a gzip binary that becomes the persistent malware.
5. 15:36:41 UTC onwards: HTTPS command and control to two random-looking domains, both with self-signed certificates using OpenSSL defaults (Internet Widgits Pty Ltd).
6. Later: BackConnect on TCP 443 to 193.149.176[.]100. Following the streams shows encoded data, then a readable command listing the domain's computers, and directory listings of the victim's drives.

**How Unit 42 found each answer**, with techniques from this course:

- **The start:** filter web traffic for the client and look for HTTP to a bare IP address (lesson 4). Follow the TCP stream to see the redirect (lesson 5).
- **The installer:** the request with no User-Agent stands out (`http.request && !http.user_agent`). Its cookie encodes host details: Unit 42 explains that the `_u=` parameter is hex-encoded text.
- **The C2:** the filter `x509sat.UTF8String == "Internet Widgits Pty Ltd"` finds the self-signed certificates (lesson 11). These certificates point straight at the two C2 IP addresses.

- **BackConnect:** IcedID had moved BackConnect from TCP 8080 to 443 that month, "making it harder to find". Follow the streams to that IP and you see readable commands and output. So the traffic is not an ordinary TLS session (lesson 6: trust content, not ports).
- **Victim identity:** get the user from Kerberos (the Windows domain login protocol) with `kerberos.CNameString`. Get the full name from LDAP (Lightweight Directory Access Protocol) with `ldap.AttributeDescription == "givenName"`. Get the hostname from Windows host announcements with `ip contains "DESKTOP-"`. Get the MAC from any frame of that IP.

```
# IcedID installer cookie from Unit 42's walkthrough: _u=<hex>:<hex>:<hex>
u = "4445534B544F502D534646394C4A46:6373696C7661:46353431423635424230383346354633"
host_hex, user_hex, other_hex = u.split(":")
print("hostname:", bytes.fromhex(host_hex).decode())
print("user:    ", bytes.fromhex(user_hex).decode())
print("third:   ", bytes.fromhex(other_hex).decode(), "(meaning not determined by Unit 42)")

# hostname: DESKTOP-SFF9LJF
# user:     csilva
# third:    F541B65BB083F5F3 (meaning not determined by Unit 42)
```
*Real output. The malware's own beacon reported the hostname and user the analyst was looking for, in clear text over HTTP. Unit 42 notes the cookie's parameters are unique to IcedID, so they also make a strong network signature.*

**From one host to the whole network.** The pcap answered questions about one client. In a real incident, you would then take the indicators to months of Zeek and DNS logs. Ask which other hosts contacted any of them, and when.

The indicators are the bare IP, the Firebase URL, skigimeetroc[.]com, the two C2 domains and IPs, and the BackConnect IP. They also include the OpenSSL-default certificate and the cookie pattern. Unit 42's indicator list publishes exactly these values.

Indicators near the bottom of the Pyramid of Pain (IPs, domains) change between campaigns. So also hunt for the behaviours: HTTP to bare IPs, requests without a User-Agent, self-signed certificates on new domains, non-TLS traffic on 443.

**Practise legally.** You can practise everything here without touching anyone else's network:
- Unit 42's [IcedID quiz](https://unit42.paloaltonetworks.com/wireshark-quiz-icedid/) and [answers](https://unit42.paloaltonetworks.com/wireshark-quiz-icedid-answers/).
- Protocol samples from the [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures); run Zeek scripts in the browser at [try.zeek.org](https://try.zeek.org/).
- A full sensor and console with [Security Onion](https://securityonion.net/) on your own lab network.
- Network forensics and IDS challenges on [Blue Team Labs Online](https://blueteamlabs.online/) and free rooms on [TryHackMe](https://tryhackme.com/).

> **warn:** Capture and analyse only traffic that you own or have authorisation to monitor. Practice pcaps of real infections contain working malware, and sometimes real personal data from the lab. Open them on an isolated, non-Windows machine, and never run extracted files.

> **key:** Network forensics is pivoting with discipline. Use logs to scope and packets to prove. Keep one UTC timeline and record every step. The attacker controls the infected host, but they rarely control your sensor.

**Quiz:** Which single filter would most quickly show the infected host's first contact with attacker infrastructure in the IcedID pcap?
A. tcp.flags.syn == 1
B. dns.qry.name contains "microsoft"
C. http.request with the clients' subnet, looking for requests addressed to a bare IP
D. tls.handshake.type == 2

*Answer:* C. http.request with the clients' subnet, looking for requests addressed to a bare IP. Unit 42 starts with a basic web filter. They look for unencrypted HTTP to an IP address without a domain, which revealed GET /main.php at 15:31:08. SYN packets alone show every connection, and ServerHellos (type 2) show every TLS session. A Microsoft name filter targets nothing in this chain.

**Quiz:** After the pcap work, which step turns a one-host answer into an incident scope?
A. Searching months of Zeek, DNS and alert logs for every indicator and behaviour found, to list all hosts that touched them
B. Re-imaging the infected host immediately
C. Deleting the pcap to protect privacy
D. Blocking port 443 at the firewall

*Answer:* A. Searching months of Zeek, DNS and alert logs for every indicator and behaviour found, to list all hosts that touched them. The pcap covers one host for a short window, but logs with long retention cover everyone. Search them for the IPs, domains, certificate pattern and behaviours. That search finds other victims and the first moment of compromise. Containment comes next, informed by that scope. Blocking 443 would stop the business, not the attacker.

## Sources

- [libpcap: pcap-savefile(5), the pcap file format](https://www.tcpdump.org/manpages/pcap-savefile.5.html)
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-94.pdf)
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf)
- [Arkime: large scale full packet capture and indexing (GitHub)](https://github.com/arkime/arkime)
- [Arkime FAQ (packet drops, NIC offloads, disk sizing)](https://arkime.com/faq)
- [Wireshark: wireshark-filter(4), display filter syntax](https://www.wireshark.org/docs/man-pages/wireshark-filter.html)
- [Wireshark: tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html)
- [Wireshark wiki: TLS decryption with key log files](https://wiki.wireshark.org/TLS)
- [Zeek documentation: architecture](https://docs.zeek.org/en/master/about/architecture.html)
- [Zeek documentation: history (Bro, 1995, renamed 2018)](https://docs.zeek.org/en/master/about/history.html)
- [Zeek documentation: conn.log](https://docs.zeek.org/en/master/logs/conn.html)
- [Zeek documentation: files.log and file extraction](https://docs.zeek.org/en/master/logs/files.html)
- [Zeek documentation: ssl.log (TLS 1.3, ECH, JA3)](https://docs.zeek.org/en/master/logs/ssl.html)
- [Zeek documentation: DPD and analyzer.log](https://docs.zeek.org/en/master/reference/logs/analyzer.html)
- [Corelight: Community ID flow hashing specification](https://github.com/corelight/community-id-spec)
- [Suricata documentation: payload keywords](https://docs.suricata.io/en/latest/rules/payload-keywords.html)
- [Suricata documentation: EVE JSON format](https://docs.suricata.io/en/latest/output/eve/eve-json-format.html)
- [Salesforce: JA3, a method for profiling SSL/TLS clients](https://github.com/salesforce/ja3)
- [FoxIO: JA4 TLS client fingerprinting, technical details](https://github.com/FoxIO-LLC/ja4/blob/main/technical_details/JA4.md)
- [Salesforce: Easily identify malicious servers on the internet with JARM](https://engineering.salesforce.com/easily-identify-malicious-servers-on-the-internet-with-jarm-e095edac525a/)
- [Active Countermeasures: RITA beacon scoring source (beacons.go)](https://github.com/activecm/rita/blob/main/analysis/beacons.go)
- [Mandiant: SUNBURST additional technical details](https://cloud.google.com/blog/topics/threat-intelligence/sunburst-additional-technical-details/)
- [Recorded Future: A multi-method approach to identifying rogue Cobalt Strike servers](https://www.recordedfuture.com/research/cobalt-strike-servers)
- [Unit 42: Answers to the Wireshark quiz for IcedID](https://unit42.paloaltonetworks.com/wireshark-quiz-icedid-answers/)
