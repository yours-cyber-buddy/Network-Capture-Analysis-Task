# HTTP Capture Analysis

## 1. Traffic Generation
- **Tool / Command used:**  
  ```bash
  curl http://neverssl.com
  ```
- This command generates HTTP GET requests to the website `neverssl.com` over TCP port 80. Only plaintext HTTP traffic is captured.

---

## 2. Packet Capture Details
- **Tool used:** Wireshark (GUI on Linux)
- **Capture filter:**  
  ```
tcp port 80
  ```
- **Display filter (for analysis):**  
  ```
http
  ```
- The capture contains TCP three-way handshake packets and HTTP request/response packets.
- Number of HTTP requests captured: typically 4 per short session.

---

## 3. Wireshark / Packet Fields
For each HTTP packet, key fields include:

| Field | Description |
|-------|-------------|
| Source IP / Port | IP and port of the client sending the request |
| Destination IP / Port | IP and port of the server receiving the request (usually port 80) |
| Method | HTTP request method (e.g., GET, POST) |
| Host | Host header indicating the requested server |
| Request URI | Resource path being requested |
| Status Code | HTTP response code (e.g., 200 OK) |
| Content-Type | Type of response content |
| Content-Length | Size of the response payload |

- TCP handshake (SYN, SYN-ACK, ACK) occurs before HTTP requests.  
- Requests and responses are sent in plaintext.

---

## 4. Identification / Protocol Recognition
- HTTP packets can be identified in Wireshark by:
  - **Protocol column:** shows `HTTP`  
  - **Info column:** `GET /` or `200 OK`  
  - **Port numbers:** TCP port 80  
  - Methods like GET, POST, HEAD indicate HTTP requests.
- Response packets contain status codes and headers indicating server response.

---

## 5. Handshake / Communication Flow
- HTTP over TCP involves the following flow:
  1. TCP three-way handshake: SYN ➔ SYN-ACK ➔ ACK  
  2. HTTP GET request sent from client to server  
  3. Server sends HTTP response with status code, headers, and content  
  4. TCP connection may close or keep-alive may maintain the session

---

## 6. Observations / Extra Notes
- HTTP requests are visible in plaintext, so headers and payload can be inspected.  
- Each GET request corresponds to a unique response.  
- Useful for troubleshooting web requests, latency, and header/content verification.  
- Only HTTP traffic on port 80 is captured; HTTPS traffic is encrypted and requires TLS capture.

---

**File included:**  
- `http.pcap` — contains the captured HTTP requests and responses.
