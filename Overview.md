---

## AudioWorm
This project aims to create a decentralised content distribution system designed for live events and environments. 

It uses a hybrid daisychain-like network topology between small low-energy devices to share files across very long distances. Each user device can receive the file through BLE communication protocols to trigger playback with visual effects (via a display or leds).

File acceptance requires a physical gesture from the user, detected through onboard sensors, to enhance interactivity and consent in participation.

User engagement data, such as time of interaction, can be logged and tracked in a blockchain, to enable data analytics for campaign managers or advertisers. This can be used to analyse and develop engagement and participation strategies.

---

## BlowChain: FileShare

**BlowChain** is an innovative embedded system that enables secure, peer-to-peer file transfers triggered by a simple **blow of air**. An onboard air pressure sensor detects the user's breath, prompting a **Bluetooth Low Energy (BLE)** file exchange. Each transfer event is securely logged to a **blockchain ledger**, ensuring transparent and tamper-proof tracking.

---

## BlowChain: LockBox

### Current Problem
❌ **Traditional Lockboxes:**  
   - Single shared access code → weak security & no accountability.
   - Manual logs → unreliable auditing.

❌ **Digital Alternatives:**  
   - Internet-dependent → vulnerable to remote attacks.
   - Centralized databases → risk of data breaches.

### Solution
*Blowchain* proposes an advanced digital lockbox for user specific high security scenarios, combining environmental sensing, offline architecture, and blockchain-backed accountability so that users can remove user error from lockbox security.

### Core Security Features  
| Feature | Benefit |  
|---------|---------|  
| **Human Presence Detection** <br>(CO₂ + particle sensors) | Prevents spoofing by verifying live human access attempts. |  
| **Blockchain Immutable Logs** | Tamper-proof record of all access events (successful/failed). |  
| **Dynamic Access Tokens** <br>(NFT-based credentials) | Time-bound, revocable permissions per user (no static codes). |  
| **Tamper Detection** <br>(Magnetometer trigger) | Alerts + logs forced entry attempts in real time. |  
| **Offline-First Design** <br>(BLE-only to base station) | No direct internet exposure → immunity to remote hacking. |  

### How It Works  
1. **User approaches** → Sensors verify human presence.
2. **BLE connects** → Token validity checked via local base station.
3. **Access granted/denied** → Event cryptographically signed.
4. **Log written** → To blockchain via base station.
5. **Syncs** → key metrics to the cloud for remote monitoring.

**Use Cases:**  
- Real estate (secure property showings).
- Rental units (self-check-in with logs).
- Shared facilities (granular access control).
- Companies that create or access intellectual property that needs to be stored.

---