---

# BlowChain: LockBox
Threads running as Bluetooth Peripherals with single Central device connection to Base (hashed for security):  
- Tamper detector  
- Human Presence Authenticator  
- Keypad Display  

Tamper Detector Threads:
1. Gets, decodes, and publishes magnetometer data to a message primitive.
2. Advertises an encrypted BLE GATT service peripheral to transmit live magnetometer recordings.

Human Presence Authenticator Threads:  
1. Gets, decodes, and publishes gas sensor data to a message primitive.
2. Advertises an encrypted BLE GATT service peripheral to transmit live gas sensor recordings.
3. Starts a BLE Mesh node to manage blockchain syncing.

Keypad Display Threads:  
1. Records keypad presses, and publishes numbers entered to a message primitive.
2. Advertises an encrypted BLE GATT service peripheral to transmit live keypad presses.

Base:
1. Connects to the Tamper Detector encrypted BLE GATT service to get magneometer recordings.
2. Connects to the Human Presence Authenticator encrypted BLE GATT service to get gas sensor recordings.
3. Connects to the Keypad Display encrypted BLE GATT service to get keypad presses.
4. Runs an aggregating thread that decides what event has occurred from the input data.
5. Rotates the servo motor between locked and unlocked positions.
6. Starts a BLE Mesh node to manage blockchain syncing.




---