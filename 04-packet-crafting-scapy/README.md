# Packet Crafting and Network Traffic Analysis with Scapy

## Overview

This project demonstrates hands-on network protocol analysis, packet capture, and custom packet crafting using Scapy and Wireshark.

The objective was to understand network communication at the packet level, manipulate protocol fields, capture network responses, and analyze traffic within a controlled virtual environment.

## Lab Environment

- **Testing machine:** Kali Linux
- **Target machine:** Metasploitable
- **Source IP:** 10.6.6.128
- **Target IP:** 10.6.6.129
- **Virtualization:** VMware
- **Network:** Private virtual lab network
- **Tools:** Python, Scapy 2.6.1, Wireshark

> All active security tests were performed against an intentionally vulnerable virtual machine in an authorized lab environment.

## Objectives

- Explore packet structures and protocol fields
- Capture and filter network traffic
- Export captured packets in PCAP format
- Analyze network communications with Wireshark
- Craft custom ICMP and TCP packets
- Interpret TCP flags and target responses

## 1. Network Protocol Exploration

Scapy was used to explore supported network protocols and inspect IPv4 packet fields.

```python
ls(IP)
```

The exploration provided insight into several important IPv4 fields:

| Field | Purpose |
|---|---|
| src | Source IP address |
| dst | Destination IP address |
| ttl | Time to live |
| proto | Encapsulated protocol |
| chksum | Header checksum |
| flags | Fragmentation control |

Understanding these fields provides the foundation for packet manipulation and network security analysis.

## 2. Packet Capture and Filtering

Network traffic was captured on the eth0 interface using Scapy.

A protocol-specific filter was applied to capture ten ICMP packets.

```python
a = sniff(iface="eth0", filter="icmp", count=10)
a.summary()
```

![ICMP traffic capture](images/01-icmp-traffic-capture.png)

The capture contained:

- Five ICMP Echo Requests
- Five ICMP Echo Replies
- Bidirectional communication between Kali Linux and Metasploitable

The results demonstrated successful communication between the two virtual machines and the ability to isolate specific network protocols from surrounding traffic.

## 3. PCAP Export and Wireshark Analysis

The captured packets were exported into a PCAP file.

```python
wrpcap("capture1.pcap", a)
```

The file was subsequently opened in Wireshark for graphical traffic analysis.

![Wireshark PCAP analysis](images/02-wireshark-pcap-analysis.png)

Wireshark confirmed the ICMP request and reply sequence, including source and destination addresses, packet lengths, sequence numbers, and timing information.

This demonstrates how programmatically captured network traffic can be analyzed using dedicated packet inspection tools.

## 4. Custom ICMP Packet Crafting

A custom ICMP packet containing a harmless text payload was created and transmitted to the target machine.

```python
send(IP(dst="10.6.6.129")/ICMP()/"Ceci est un test")
```

![Custom ICMP packet](images/03-custom-icmp-packet.png)

Scapy confirmed that the packet was transmitted successfully.

A subsequent traffic capture showed ICMP Echo Request and Echo Reply packets, alongside other network traffic such as ARP and UDP.

This exercise demonstrated the ability to construct packets programmatically rather than relying exclusively on standard networking utilities.

## 5. TCP SYN Packet Crafting

A TCP SYN packet was constructed to investigate the response of the target's SMB service on port 445.

```python
send(IP(dst="10.6.6.129")/TCP(dport=445, flags="S"))
```

![TCP SYN packet](images/04-tcp-syn-packet.png)

The resulting network traffic was captured and analyzed.

![TCP SYN-ACK response](images/05-tcp-syn-ack-response.png)

The following TCP flags were observed:

| Flag | Meaning | Interpretation |
|---|---|---|
| S | SYN | Connection initiation |
| SA | SYN-ACK | Target acknowledges the connection request |
| R | RST | Connection reset |

The target returned a SYN-ACK response, confirming that TCP port 445 was open and listening.

A subsequent RST packet was observed instead of a completed TCP connection.

This experiment illustrates the protocol-level behavior underlying TCP SYN scanning techniques used by network reconnaissance tools.

## Key Results

| Test | Result |
|---|---|
| IPv4 protocol inspection | Successful |
| ICMP traffic capture | 10 packets captured |
| PCAP export | Successful |
| Wireshark analysis | ICMP communication verified |
| Custom ICMP packet transmission | Successful |
| TCP SYN packet transmission | Successful |
| TCP port 445 | SYN-ACK response received |

## Security Applications

Packet crafting and network traffic analysis are valuable in several cybersecurity domains:

- Network reconnaissance and protocol analysis
- Intrusion detection and network monitoring
- Network troubleshooting
- Firewall behavior analysis
- Security control validation
- Digital forensics and incident investigation

Understanding packet-level communication helps security professionals interpret scanning results and identify abnormal network behavior.

## Conclusion

This project demonstrates the practical use of Scapy for packet capture, protocol inspection, and custom network packet generation.

Combining Scapy with Wireshark provided both programmatic and graphical approaches to analyzing network communication.

The exercises strengthened my understanding of IPv4, ICMP, TCP flags, and the packet-level mechanisms behind network reconnaissance.

## Skills Demonstrated

- Python-based network packet manipulation
- Network protocol analysis
- Packet sniffing and filtering
- PCAP generation and analysis
- Wireshark traffic inspection
- ICMP and TCP packet crafting
- TCP flag interpretation
