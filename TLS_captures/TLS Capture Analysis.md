# TLS/HTTPS Capture Analysis

## 1. Traffic Generation
- **Tool / Command used:**  
  ```bash
curl https://tryhackme.com
```
- This generates HTTPS requests over TCP port 443. The traffic is encrypted using TLS (version 1.2 or 1.3).

---

## 2. Packet Capture Details
- **Tool used:** Wireshark (GUI on Linux)
- **Capture filter:**  
  ```
tcp port 443
  ```
- **Display filter (for analysis):**  
  ```
tls || ssl
  ```
- Capture includes TLS handshake packets and encrypted application data.
- Number of packets captured depends on handshake and the requested content size.

---

## 3. Wireshark / Packet Fields
Key fields in a TLS/HTTPS packet include:

| Field | Description |
|-------|-------------|
| Source IP / Port | Client IP and port |
| Destination IP / Port | Server IP and port (usually 443) |
| Protocol | TLS or SSL version (e.g., TLS 1.2, TLS 1.3) |
| Handshake Type | Client Hello, Server Hello, Certificate, Finished |
| Cipher Suites | Algorithms proposed and negotiated for encryption |
| Encrypted Application Data | Actual payload, cannot be decrypted without keys |

- TLS handshake includes negotiation of encryption, certificates, and session keys.
- Application data is encrypted and not visible in plaintext.

---

## 4. Identification / Protocol Recognition
- TLS/HTTPS packets can be identified in Wireshark by:
  - **Protocol column:** TLS, SSL
  - **Port number:** TCP 443
  - **Handshake messages:** Client Hello, Server Hello, Certificate exchange
- Wireshark shows metadata of handshake but not actual payload content.

---

## 5. Handshake / Communication Flow
- TLS handshake flow:
  1. Client sends **Client Hello** with supported TLS versions and cipher suites.
  2. Server responds with **Server Hello** and certificate.
  3. Client validates certificate, exchanges keys, and both derive session keys.
  4. Encrypted application data is transmitted.
- TCP handshake (SYN, SYN-ACK, ACK) occurs before TLS handshake.

---

## 6. Observations / Extra Notes
- TLS/HTTPS ensures encryption of application data, protecting confidentiality and integrity.
- Wireshark allows inspection of handshake messages and metadata, but content is encrypted.
- Observed TLS versions: 1.2 and 1.3, both widely used.
- Useful for analyzing handshake behavior, cipher negotiation, and certificate validation.

---

**File included:**  
- `tls_https.pcap` — contains the captured TLS/HTTPS traffic.
