---

## AudioWorm
Wisdom: Understanding the engagement patterns of different users and demographics, alongside interaction types, allow for event organisers to more strategically develop interactive content, optimised for participation and content delivery, to help achieve campaign goals for live events.

⇧

Knowledge: Analysing organised metrics reveal which demographic groups are most likely to engage with the system, optimal times to engage the audience during the event, and effectiveness of different methods of physical interaction. 

⇧

Information: The data can be organised into demographic groups, providing metrics about file acceptance rate, duration of physical interaction with the device, and frequency of engagement with the system.

⇧

Data: The raw data for the system consists of individual user interactions with the devices, including the time of interaction, and sensor readings reflecting engagement with the device.

---

## BlowChain: LockBox

## **1. Data (Raw Inputs)**
### **FileShare**
- Air pressure sensor readings (breath detection)
- Bluetooth MAC addresses of paired devices  
- Timestamps of file transfer requests  
- Blockchain transaction hashes  

### **LockBox**  
- CO₂/VOC levels (human presence)  
- Magnetometer data (tamper attempts)  
- BLE token validation packets  
- Access event timestamps  

---

## **2. Information (Structured Data)**
### **FileShare**
- "User blew at 14:30 → sent 'Contract.pdf' to Device B via BLE"  
- "File hash 0x3a7b... logged to Hedera blockchain at 14:31"  

### **LockBox**  
- "Token #4593 (expires 18:00) → granted access to LockBox #12 at 15:45"  
- "Tamper alert: Magnetometer spike detected at 16:20 → logged"  

---

## **3. Knowledge (Patterns & Insights)**
### **FileShare**
- Breath-triggered transfers reduce accidental shares by 40% vs buttons  
- 80% of files are shared between 9AM-12PM (peak collaboration)  

### **LockBox**  
- Revoked tokens reduce unauthorized access by 92% vs static codes  
- 70% of tamper attempts occur on weekends (unmonitored locations)  

---

## **4. Wisdom (Strategic Decisions)**
### **FileShare**
✅ **Action**: Optimize BLE mesh networking for office environments  
✅ **Policy**: Auto-archive files unclaimed after 7 days  

### **LockBox**  
✅ **Action**: Geofence tokens for real estate showings  
✅ **Policy**: Cloud alerts after 2 failed attempts + CO₂ mismatch  

---

---