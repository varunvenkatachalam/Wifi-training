## module – 06

---

## 1. What are the pillars of Wi-Fi security?

- Confidentiality → Protect data from unauthorized access  
- Integrity → Ensure data is not altered  
- Authentication → Verify identity of users/devices  

---

## 2. Difference between authentication and encryption

- **Authentication:** Verifies identity (who you are)  
- **Encryption:** Protects data (scrambles information)  

---

## 3. Differences between WEP, WPA, WPA2, WPA3

| Feature | WEP | WPA | WPA2 | WPA3 |
|--------|-----|-----|------|------|
| Security | Weak | Improved | Strong | Very Strong |
| Encryption | RC4 | TKIP | AES | AES + SAE |
| Key Mgmt | Static | Dynamic | Strong | Advanced |

---

## 4. Why WEP is insecure?

- Uses weak RC4 encryption  
- Static keys  
- Easily crackable  

---

## 5. Why WPA2 was introduced?

- To replace WPA  
- Uses AES encryption  
- Provides stronger security  

---

## 6. Role of PMK in 4-way handshake

- PMK (Pairwise Master Key) is the base key  
- Used to generate session keys (PTK)  
- Ensures secure communication  

---

## 7. How 4-way handshake ensures mutual authentication

- Both client and AP prove they have PMK  
- Exchange nonces (ANonce, SNonce)  
- Generate PTK securely  

---

## 8. What happens if wrong passphrase is used?

- PMK mismatch  
- Handshake fails  
- Client cannot connect  

---

## 9. What problem does WPA/WPA2 solve?

- Fixes WEP vulnerabilities  
- Improves encryption  
- Prevents unauthorized access  

---

## 10. How WPA3 enhances security

- Uses SAE (Simultaneous Authentication of Equals)  
- Protects against brute-force attacks  
- Forward secrecy  
- Stronger encryption  

---

