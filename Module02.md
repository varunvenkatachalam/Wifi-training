## Module – 02

---

## 1. Brief about Split MAC architecture and how it improves AP performance

**Split MAC Architecture** divides MAC layer functions between:
- Access Point (AP) → Real-time operations  
- Wireless LAN Controller (WLC) → Management & control  

### Split:

**AP (Distributed MAC):**
- Frame transmission/reception  
- ACK handling  
- Encryption/decryption  

**WLC (Centralized MAC):**
- Authentication  
- Policy enforcement  
- Roaming management  

### Advantages:
- Reduces AP processing load  
- Centralized management  
- Faster roaming  
- Better scalability  

---

## 2. Describe CAPWAP and explain flow between AP and Controller

**CAPWAP (Control And Provisioning of Wireless Access Points)** is used to manage APs centrally.

### Flow:
1. AP boots up  
2. Gets IP via DHCP  
3. Discovers WLC  
4. Establishes CAPWAP tunnel  
5. Downloads configuration  
6. Starts serving clients  

---

## 3. CAPWAP in OSI model & tunnels

### OSI Layer:
- Layer 3 (Network Layer) using UDP  

### Two tunnels:

**Control Tunnel:**
- Management traffic  
- Authentication & configuration  
- Encrypted (DTLS)  

**Data Tunnel:**
- Carries client data  
- Can be encrypted or plain  

---

## 4. Difference between Lightweight APs and Cloud-based APs

| Feature | Lightweight AP | Cloud-based AP |
|--------|---------------|---------------|
| Controller | On-prem WLC | Cloud |
| Management | Local | Remote |
| Deployment | Enterprise | Scalable |
| Cost | High setup | Subscription |

---

## 5. How CAPWAP tunnel is maintained

- Keep-alive messages  
- Heartbeat mechanism  
- Reconnect if failure  

---

## 6. Difference between Sniffer mode and Monitor mode

| Feature | Sniffer Mode | Monitor Mode |
|--------|-------------|-------------|
| Purpose | Packet capture | Monitoring |
| Use case | Troubleshooting | Security |
| Traffic | Specific packets | All channels |

---

## 7. Best AP mode if WLC is in WAN

**FlexConnect Mode**

### Why:
- Local switching  
- Works during WAN failure  
- Low latency  

---

## 8. Challenges with autonomous APs (>50)

- No centralized management  
- Difficult configuration  
- High maintenance  
- No seamless roaming  
- Security issues  

---

## 9. If WLC goes down (Lightweight AP - Local mode)

- AP disconnects from WLC  
- Clients drop  
- No new connections  
- Network stops  

---
