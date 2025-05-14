---

# BlowChain LockBox: System Integration

## 1. Sensor Integration
| Sensor            | Device       | Data Type       | Integration Method          |
|-------------------|--------------|-----------------|-----------------------------|
| CO₂/VOC           | Thingy:52    | ppm (CO₂), ppb (VOC) | I2C (BME680) → Nordic SDK  |
| Magnetometer      | Disco L475   | μT (XYZ-axis)   | SPI (LIS3MDL) → STM32Cube HAL |
| Touch Input       | M5Stack Core2| Keypress events | GPIO interrupts → ESP-IDF  |
| Servo Control     | nRF52840 DK  | PWM signals     | GPIO → Nordic nRF5 SDK     |

## 2. Data Requirements
| Data Type         | Source        | Usage                          |
|-------------------|---------------|--------------------------------|
| CO₂/VOC levels    | Thingy:52     | Human presence verification    |
| Magnetometer data | Disco L475    | Tamper detection               |
| Passcode hashes   | M5Stack Core2 | User authentication            |
| Blockchain hashes | nRF52840 DK   | Immutable event logging        |

## 4. Device Roles
| Device          | Primary Role                     | Secondary Role           |
|-----------------|----------------------------------|--------------------------|
| Thingy:52      | Human presence verification      | BLE relay                |
| M5Stack Core2  | Passcode entry UI                | Local event display      |
| nRF52840 DK    | Auth processor + BLE base station| Blockchain tx signer     |
| Disco L475     | Tamper detection                | Temp monitoring          |
| PC             | Cloud gateway                   | Dashboard aggregation    |

## 5. Key Processes
1. **User Authentication**:
   - Passcode entered on M5Stack.
   - CO₂/VOC verified by Thingy:52.
   - nRF52840 validates credentials.

2. **Tamper Detection**:
   - Disco L475 monitors magnetometer.
   - Triggers alerts for anomalies.

3. **Data Logging**:
   - All events signed by nRF52840.
   - Batched to blockchain via PC.
   - Key metrics uploaded to cloud summary.

## 6. Security Features
- Multi-factor authentication (CO₂ + passcode).
- Time-bound access tokens.
- Tamper-proof blockchain logs.
- Offline BLE mesh operation.

---