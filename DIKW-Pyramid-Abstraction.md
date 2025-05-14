---

# AudioWorm
Wisdom: Understanding the engagement patterns of different users and demographics, alongside interaction types, allow for event organisers to more strategically develop interactive content, optimised for participation and content delivery, to help achieve campaign goals for live events.

⇧

Knowledge: Analysing organised metrics reveal which demographic groups are most likely to engage with the system, optimal times to engage the audience during the event, and effectiveness of different methods of physical interaction. 

⇧

Information: The data can be organised into demographic groups, providing metrics about file acceptance rate, duration of physical interaction with the device, and frequency of engagement with the system.

⇧

Data: The raw data for the system consists of individual user interactions with the devices, including the time of interaction, and sensor readings reflecting engagement with the device.

---

# BlowChain: LockBox

## 1. Data (Raw Inputs)
- **Environmental Sensors**:  
  - CO₂ levels (ppm)  
  - VOC/particle concentrations  
  - Magnetometer readings (μT)  
- **Authentication**:  
  - BLE token packets  
  - Timestamps of access attempts  
- **Physical Security**:  
  - Door open/close state (reed switch)  
  - Accelerometer spikes (impact detection)  

## 2. Information (Structured Events)
| Event Type               | Example Log Entry                          |
|--------------------------|------------------------------------------|
| Valid Access             | "2023-11-20 14:30: Token #A1B2 → LockBox12 OPEN" |
| Failed Attempt           | "2023-11-20 14:32: Invalid token (CO₂=420ppm)" |
| Tamper Alert             | "2023-11-20 14:35: Magnet spike (23μT → forced entry?)" |

## 3. Knowledge (Patterns & Insights)
- **Security Trends**:  
  - "83% of unauthorized attempts occur when CO₂ < 300ppm (bot/spoofing)"  
  - "Token revocations reduce breach windows by 67%"  
- **Hardware Performance**:  
  - "Magnetometer false positives: 2% in high-EMF environments"  

## 4. Wisdom (Strategic Actions)
### 🔒 **Security Policies**
- Auto-lock after 2 failed attempts + CO₂ verification  
- Geofence tokens to expire when user leaves 500m radius  

### 🛠 **Product Optimization**
- Replace reed switches with hall-effect sensors (durability)  
- Add passive IR to complement CO₂ human detection  

### 📊 **Business Value**
- **Real Estate**: Reduce property showing thefts by 91%  
- **IP Protection**: Tamper-proof logs satisfy ISO 27001 audits 

---