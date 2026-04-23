  ## Module – 03 (PHY Layer)

---

## 1. What are the different 802.11 PHY layer standards? Compare their characteristics.

| Standard | Frequency | Max Speed | Technology |
|----------|----------|----------|------------|
| 802.11a  | 5 GHz    | 54 Mbps  | OFDM |
| 802.11b  | 2.4 GHz  | 11 Mbps  | DSSS |
| 802.11g  | 2.4 GHz  | 54 Mbps  | OFDM |
| 802.11n  | 2.4/5 GHz| 600 Mbps | MIMO |
| 802.11ac | 5 GHz    | ~3.5 Gbps| MU-MIMO |
| 802.11ax | 2.4/5/6 GHz | ~9.6 Gbps | OFDMA |

---

## 2. What are DSSS and FHSS? How do they work?

**DSSS (Direct Sequence Spread Spectrum):**
- Spreads signal over wider frequency  
- Uses chipping code  
- More resistant to interference  

**FHSS (Frequency Hopping Spread Spectrum):**
- Rapidly switches frequencies  
- Reduces interference  
- More secure  

---

## 3. Modulation schemes in PHY layer

| Modulation | Description | Performance |
|------------|------------|------------|
| BPSK | 1 bit/symbol | Low speed, robust |
| QPSK | 2 bits/symbol | Moderate |
| 16-QAM | 4 bits/symbol | Higher speed |
| 64-QAM | 6 bits/symbol | High speed |
| 256-QAM | 8 bits/symbol | Very high speed |

👉 Higher modulation = higher speed but needs better signal quality  

---

## 4. Significance of OFDM in WLAN

- Splits signal into multiple subcarriers  
- Reduces interference  
- Improves data rate  
- Efficient spectrum usage  

---

## 5. Wi-Fi frequency bands and channels

- **2.4 GHz:** Long range, more interference  
- **5 GHz:** Higher speed, less interference  
- **6 GHz:** Latest, very high speed  

Channels divide spectrum to avoid overlap  

---

## 6. Role of Guard Interval

- Prevents signal overlap (ISI)  
- Adds delay between symbols  

**Short GI:**
- Reduces delay  
- Increases data rate  
- Slightly more error-prone  

---

## 7. Structure of 802.11 PHY frame

Components:
- Preamble  
- Header  
- Payload  

---

## 8. Difference between OFDM and OFDMA

| Feature | OFDM | OFDMA |
|--------|------|------|
| Users | Single | Multiple |
| Efficiency | Moderate | High |
| Usage | Older Wi-Fi | Wi-Fi 6 |

---

## 9. Difference between MIMO and MU-MIMO

| Feature | MIMO | MU-MIMO |
|--------|------|--------|
| Users | Single | Multiple |
| Streams | Multiple | Multiple users |
| Efficiency | Medium | High |

---

## 10. What are PPDU, PLCP, PMD?

- **PPDU:** Physical layer frame  
- **PLCP:** Interface between MAC & PHY  
- **PMD:** Handles transmission over medium  

---

## 11. Types of PPDU

- Legacy PPDU  
- HT PPDU (802.11n)  
- VHT PPDU (802.11ac)  
- HE PPDU (802.11ax)  

Each improves speed, efficiency, and features  

---

## 12. How is data rate calculated?

Data Rate depends on:
- Bandwidth  
- Modulation  
- Coding rate  
- Number of spatial streams  

Higher values → higher throughput  

---
