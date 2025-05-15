---

# Audioworm

This project aims to create a decentralised content distribution system designed for live events and environments. 

It uses a hybrid daisychain-like network topology between small low-energy devices to share files across very long distances. Each user device can receive the file through BLE communication protocols to trigger playback with visual effects (via a display or leds).

File acceptance requires a physical gesture from the user, detected through onboard sensors, to enhance interactivity and consent in participation.

User engagement data, such as time of interaction, can be logged and tracked in a blockchain, to enable data analytics for campaign managers or advertisers. This can be used to analyse and develop engagement and participation strategies.

| **Equipment** | **Function** |
|-|-|
Thingy52                |   |
M5Stack Core2           |   |
nrf52840 DK             |   |
Disco L475              |   |
M5 stack speaker (I2S)  |   |
PC                      |   |

--

# AudioWorm
Wisdom: Understanding the engagement patterns of different users and demographics, alongside interaction types, allow for event organisers to more strategically develop interactive content, optimised for participation and content delivery, to help achieve campaign goals for live events.

⇧

Knowledge: Analysing organised metrics reveal which demographic groups are most likely to engage with the system, optimal times to engage the audience during the event, and effectiveness of different methods of physical interaction. 

⇧

Information: The data can be organised into demographic groups, providing metrics about file acceptance rate, duration of physical interaction with the device, and frequency of engagement with the system.

⇧

Data: The raw data for the system consists of individual user interactions with the devices, including the time of interaction, and sensor readings reflecting engagement with the device.

---

---

## BlowChain: FileShare
**Long Title:**  
*Air-Triggered Peer-to-Peer File Transfer with Secure Blockchain Logging*

**BlowChain** is an innovative embedded system that enables secure, peer-to-peer file transfers triggered by a simple **blow of air**. An onboard air pressure sensor detects the user's breath, prompting a **Bluetooth Low Energy (BLE)** file exchange. Each transfer event is securely logged to a **blockchain ledger**, ensuring transparent and tamper-proof tracking.

### 1. Fully Functional Embedded System Prototype
**Deliverable:**  
A working prototype integrating the air pressure sensor, BLE communication, and blockchain logging on a microcontroller platform (e.g. B-L475E-IOT01A).

**KPIs:**  
- The system can detect a blow with >???? (ASK DHANAN FOR %) accuracy under normal indoor conditions.
- Sensor response time is less than 500 ms from blow to system trigger.
- Error margin?
---

### 2. BLE Peer-to-Peer Transfer Module
**Deliverable:**  
Implementation of BLE-based file transmission between two devices upon a triggered event.

**KPIs:**  
- BLE connection setup time < 2 seconds.
- File transfer success rate ≥ 90% for payloads up to 100 KB.
- Transfer latency ≤ 3 seconds for 100 KB payloads at ≤ 1-meter range.

---

### 3. Blockchain Event Logging Subsystem
**Deliverable:**  
A lightweight blockchain or hash-chain ledger that logs each transfer event with timestamp, device ID, and hash of payload.

**KPIs:**  
- 100% of file transfers are logged immutably with unique identifiers.
- Event retrieval and verification time < 1 second per record.
- No duplicate or lost log entries.

---

### 4. Integrated Web Dashboard or CLI Tool  -ASK GROUP IF WE WANT TO DO CORE DISPLAY / WEB DISPLAY / INSTEAD OF COMMAND LINE
**Deliverable:**  
A command-line tool to review transfer logs from the blockchain, including timestamps and device information.

**KPIs:**  
- All blockchain entries visible and verifiable through the dashboard within 2 seconds of event.
- Usability rating ≥ 4/5 from peer review (user experience and clarity). If we test, need further discurssion. 

---

### 5. Comprehensive Technical Documentation - COmplete task?!?
**Deliverable:**  
Complete documentation covering system architecture, firmware code, BLE protocol flow, blockchain schema, and usage instructions.

**KPIs:**  
- Documentation covers all core modules with >90% completeness.
- Peer-reviewed by at least 2 external reviewers with average rating ≥ 4.5/5.
- Readability score (Flesch Reading Ease) ≥ 60.

---

Other potential deliverables:
- Pass X% test case coverage of at least 80%
- Sensor calibration and signal help - air pressure is BAD so maybe not. 
- File Transfer Mechanism (time/success rate/amount of data)
- Power management (active power draw/ battery uptime/ idle power)
- Security and Encryption Framework (all files encrypted before/ hashes match/ resilience from attacks)

---
