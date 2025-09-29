# Network Capture Analysis Task

## Overview
This repository contains the analysis of captured network traffic for multiple protocols. The goal is to observe, analyze, and understand different network protocols using Wireshark.

## Protocols Included
1. **DNS**
2. **HTTP**
3. **ICMP**
4. **UDP**
5. **TLS/HTTPS**

Each protocol has its own folder containing the `.pcap` capture file and a detailed analysis markdown file explaining the capture process, packet structure, identification, communication flow, and observations.

## Repository Structure
```
Network-Capture-Analysis/
│
├── README.md                # This overview file
│
├── DNS/                     # DNS protocol capture and analysis
│   ├── dns.pcap             # Captured DNS packets
│   └── dns_analysis.md      # Detailed DNS capture analysis
│
├── HTTP/                    # HTTP protocol capture and analysis
│   ├── http.pcap            # Captured HTTP packets
│   └── http_analysis.md     # Detailed HTTP capture analysis
│
├── ICMP/                    # ICMP protocol capture and analysis
│   ├── icmp.pcap            # Captured ICMP packets
│   └── icmp_analysis.md     # Detailed ICMP capture analysis
│
├── UDP/                     # UDP protocol capture and analysis
│   ├── udp.pcap             # Captured UDP packets
│   └── udp_analysis.md      # Detailed UDP capture analysis
│
└── TLS-HTTPS/               # TLS/HTTPS protocol capture and analysis
    ├── tls_https.pcap       # Captured TLS/HTTPS packets
    └── tls_https_analysis.md# Detailed TLS/HTTPS capture analysis
```

## Objectives
- Capture live network packets for various protocols.
- Identify and analyze packet structure using Wireshark.
- Understand communication flow and protocol behavior.
- Practice packet filtering, observation, and analysis techniques.

## Summary of Protocols
- **DNS:** Capture of queries and responses over UDP port 53, identification using Transaction ID, flags, questions, and answers.
- **HTTP:** Capture of HTTP GET requests and responses over TCP port 80, identification using methods, headers, and status codes.
- **ICMP:** Capture of Echo Request and Echo Reply messages, identification using Type and Code fields.
- **UDP:** Capture of connectionless traffic, identification using source/destination ports and packet lengths.
- **TLS/HTTPS:** Capture of encrypted traffic over TCP port 443, analysis of TLS handshake and cipher negotiation.

## References
- Wireshark User Guide: https://www.wireshark.org/docs/
- RFC 1035: Domain Names - Implementation and Specification
- RFC 791: Internet Protocol
- RFC 793: Transmission Control Protocol (TCP)
- RFC 768: User Datagram Protocol (UDP)
- RFC 792: Internet Control Message Protocol (ICMP)
- TLS Protocol Specifications: https://www.rfc-editor.org/rfc/rfc8446
