# UDP Capture Analysis

## 1. Traffic Generation
- **Tool / Command used:**  
  ```bashc
nc -u 127.0.0.1 5000

```
- These commands generate UDP packets to the specified destination and port.
- UDP is connectionless, so no handshake is required.

---

## 2. Packet Capture Details
- **Tool used:** Wireshark (GUI on Linux)
- **Capture filter:**  
  ```
udp
  ```
- **Display filter (for analysis):**  
  ```
udp
  ```
- The capture contains packets sent and received over UDP.  
- Number of packets captured: depends on the number of queries or traffic generated.

---

## 3. Wireshark / Packet Fields
Key fields in a UDP packet include:

| Field | Description |
|-------|-------------|
| Source IP / Port | IP and port of the sender |
| Destination IP / Port | IP and port of the receiver |
| Length | Length of the UDP payload |
| Checksum | Validates integrity of the UDP packet |

- UDP is **connectionless**; there is no handshake like TCP.  
- Packets may arrive out of order and duplicates may occur; the protocol itself provides no recovery.

---

## 4. Identification / Protocol Recognition
- UDP packets can be identified in Wireshark by:
  - **Protocol column:** shows `UDP`  
  - **Source/Destination ports** indicate which service or application is being used (e.g., DNS queries use port 53)  
  - No sequence numbers or acknowledgment fields (unlike TCP)

---

## 5. Handshake / Communication Flow
- UDP is connectionless: packets are sent directly from source to destination.  
- Communication flow:
  1. Client sends UDP packet to destination port.  
  2. Server may respond with a UDP packet if required.  
- Each packet is independent; no built-in flow control or acknowledgment.

---

## 6. Observations / Extra Notes
- UDP is used in scenarios requiring low-latency or multicast traffic (DNS, VoIP, streaming, etc.).  
- Packets are small and lightweight; good for quick queries or streaming data.  
- Wireshark allows you to inspect UDP payloads and source/destination information.

---

**File included:**  
- `udp.pcap` — contains the captured UDP packets.
