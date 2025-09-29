# DNS Capture Analysis

## 1. Traffic Generation
- **Tool / Command used:**  
  ```bash
  dig tryhackme.com
  ```
- This command generate DNS queries for the domain `tryhackme.com` over UDP by default.

---

## 2. Packet Capture Details
- **Tool used:** Wireshark (GUI on Linux)
- **Capture filter:**  
  ```
udp port 53
  ```
- **Display filter (for analysis):**  
  ```
dns
  ```
- The capture contains both **DNS queries** and **DNS responses**.  
- Number of packets captured: depends on command execution (typically 2–4 per query).

---

## 3. Wireshark / Packet Fields
For each DNS packet, the important fields are:

| Field | Description |
|-------|-------------|
| Transaction ID | Unique identifier for matching request/response |
| Flags | Query/response flags (standard query, recursion desired, authoritative answer) |
| Questions | Number of questions in the query |
| Answer RRs | Number of resource records in the answer section |
| Queries | Domain name and record type requested (e.g., A record for tryhackme.com) |
| Answers | Resolved IP addresses returned by the server |

- DNS packets typically use **UDP**, but TCP is used for larger responses (>512 bytes).  
- Query direction: Client ➔ Server (UDP port 53).  
- Response direction: Server ➔ Client (UDP port 53).

---

## 4. Identification / Protocol Recognition
- DNS packets can be identified in Wireshark by:
  - **Protocol column:** shows `DNS`  
  - **Info column:** `Standard query` (request) or `Standard query response`  
  - **Port numbers:** UDP 53 (source or destination)  
  - Queries contain the requested domain; responses contain resolved IP addresses.

---

## 5. Handshake / Communication Flow
- DNS over UDP is **connectionless**, so no TCP-like handshake occurs.
- Communication flow:
  1. Client sends DNS query packet to server (UDP port 53).  
  2. Server replies with response packet containing requested IP or error.  
- Each query/response pair is **independent** and matched by Transaction ID.

---

## 6. Observations / Extra Notes
- DNS responses are typically small and fast; usually a single request-response per query.  
- If the response is larger than 512 bytes, DNS may use TCP (port 53) to transmit the answer.  
- Captured packets can be used for troubleshooting DNS resolution, latency, or misconfigurations.  
- Wireshark clearly identifies the requested domain and resolved IP addresses in the packet details.

---

**File included:**  
- `dns.pcap` — contains the captured DNS query and response packets.
