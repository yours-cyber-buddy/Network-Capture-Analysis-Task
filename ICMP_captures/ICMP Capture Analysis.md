# ICMP Capture Analysis

## 1. Traffic Generation
- **Tool / Command used:**  
  ```bash
# Linux (use -c to specify count)
ping -c 5 8.8.8.8

```
- This command sends 5 ICMP Echo Request packets to Google's DNS server (8.8.8.8) and waits for Echo Reply packets.

---

## 2. Packet Capture Details
- **Tool used:** Wireshark (GUI on Linux)
- **Capture filter:**  
  ```
icmp
  ```
- **Display filter (for analysis):**  
  ```
icmp
  ```
- The capture contains both **ICMP Echo Requests** and **ICMP Echo Replies**.  
- Number of packets captured: 10 (5 requests + 5 replies).

---

## 3. Wireshark / Packet Fields
For each ICMP packet, key fields include:

| Field | Description |
|-------|-------------|
| Type | 8 for Echo Request, 0 for Echo Reply |
| Code | Usually 0, specifies ICMP sub-type |
| Checksum | Validates packet integrity |
| Identifier | Matches requests and replies |
| Sequence Number | Tracks packet order |
| Source IP | IP address of the sender |
| Destination IP | IP address of the receiver |

- ICMP packets are **connectionless**. There is no port number, only IP-level communication.

---

## 4. Identification / Protocol Recognition
- ICMP packets can be identified in Wireshark by:
  - **Protocol column:** shows `ICMP`  
  - **Type/Code:** Type 8 = Echo Request, Type 0 = Echo Reply  
  - **Info column:** shows sequence number and identifier  
  - Source and destination IPs indicate the sender and receiver

---

## 5. Handshake / Communication Flow
- ICMP does **not perform a three-way handshake like TCP**.  
- Flow of communication:
  1. Client sends Echo Request to target IP.  
  2. Target responds with Echo Reply.  
- Each request/reply pair is independent and tracked using the Identifier and Sequence Number fields.

---

## 6. Observations / Extra Notes
- ICMP is mainly used for network troubleshooting and diagnostics (e.g., ping).  
- Packets are lightweight and fast, providing immediate feedback on reachability.  
- Sequence numbers help identify lost packets or latency issues.  
- Wireshark clearly separates requests and replies and shows round-trip timing for each.

---

**File included:**  
- `icmp.pcap` — contains the captured ICMP Echo Request and Echo Reply packets.
