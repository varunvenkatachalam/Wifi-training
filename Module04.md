## Module – 04 (MAC Layer)

---

## 1. Significance of MAC layer and its position in OSI model

The MAC (Media Access Control) layer is part of the **Data Link Layer (Layer 2)** in the OSI model.

### Significance:
- Controls access to wireless medium  
- Handles frame transmission  
- Uses MAC addresses for identification  
- Provides reliability (ACK, retransmission)  

---

## 2. 802.11 MAC Header Frame Format

### Fields:
- Frame Control → Defines frame type  
- Duration → Time for transmission  
- Address 1 → Receiver  
- Address 2 → Transmitter  
- Address 3 → BSSID  
- Sequence Control → Order tracking  
- Address 4 (optional)  
- QoS Control (optional)  

---

## 3. MAC layer functionalities

### Management Plane:
- Authentication  
- Association  
- Beaconing  
- Scanning  

### Control Plane:
- RTS/CTS  
- ACK  
- Block ACK  

### Data Plane:
- Data transmission  
- Frame aggregation  
- Error handling  

---

## 4. Scanning process and types

### Types:
- Passive Scanning → listens for beacon  
- Active Scanning → sends probe request  

### Steps:
1. Scan channels  
2. Detect AP  
3. Select best AP  

---

## 5. Client association process

1. Scanning  
2. Authentication  
3. Association request  
4. Association response  
5. Data transfer begins  

---

## 6. EAPOL 4-way handshake

### Steps:
1. AP sends ANonce  
2. Client sends SNonce  
3. Key generation (PTK)  
4. Secure communication starts  

### Keys:
- PMK → Master key  
- PTK → Session key  
- GTK → Group key  

---

## 7. Power saving schemes in MAC layer

### Mechanisms:
- Legacy Power Save  
- U-APSD (Unscheduled APSD)  
- WMM Power Save  

### Function:
- Devices sleep to save battery  
- AP buffers data  

---

## 8. Medium Access Control methodologies

- CSMA/CA → Avoid collisions  
- RTS/CTS → Reduce collisions  
- Backoff algorithm  

---

## 9. Block ACK mechanism

- Acknowledges multiple frames at once  

### Advantages:
- Reduces overhead  
- Improves efficiency  
- Increases throughput  

---

## 10. A-MSDU, A-MPDU, A-MSDU in A-MPDU

### A-MSDU:
- Combines multiple MSDUs into one frame  

### A-MPDU:
- Combines multiple MPDUs  

### A-MSDU in A-MPDU:
- Nested aggregation  
- Higher efficiency  

---

