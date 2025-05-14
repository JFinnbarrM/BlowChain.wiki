## AudioWorm
| **Equipment** | **Function** |
|-|-|
Thingy52                |   |
M5Stack Core2           |   |
nrf52840 DK             |   |
Disco L475              |   |
M5 stack speaker (I2S)  |   |
PC                      |   |

---

## BlowChain: LockBox
| **Equipment** | **Role** | **Functions** |
|-|-|-|
Thingy52                | Human presence Auth   | Uses onboard C02/VOC sensors to detect human use |
M5 Stack Core2          | Passcode Entry        | Allows users to enter their passcode             |
nrf52840 DK             | Base                  | Add/remove users                                 |
Disco L475              | Tamper Detector       | Uses magnetometer to detect tampering            |
PC                      | Cloud metrics gateway | Uploads metrics to cloud dashboard               |
Servo                   | Lock mechanism        | Simulates locking/unlocking                      |

Blockchain maintained and synced between:  
1. Thingy52  
2. nrf52840 DK  
3. PC  
4. Other lockboxes in the ecosystem

---