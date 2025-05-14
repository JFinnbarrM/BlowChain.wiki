---

# BlowChain: LockBox

Tamper Detector Threads:
1. Gets, decodes, and publishes magnetometer data to a message primitive.
2. Advertises an encrypted BLE GATT service peripheral to transmit live magnetometer recordings.

Human Presence Authenticator Threads:  
1. Gets, decodes, and publishes gas sensor data to a message primitive.
2. Advertises an encrypted BLE GATT service peripheral to transmit live gas sensor recordings.
3. Manages the blockchain of recorded events.
4. Starts a BLE Mesh node to manage blockchain syncing.

Keypad Display Threads:  
1. Records keypad presses, and publishes numbers entered to a message primitive.
2. Advertises an encrypted BLE GATT service peripheral to transmit live keypad presses.

Base:
1. Connects to the Tamper Detector encrypted BLE GATT service to get magneometer recordings.
2. Connects to the Human Presence Authenticator encrypted BLE GATT service to get gas sensor recordings.
3. Connects to the Keypad Display encrypted BLE GATT service to get keypad presses.
4. Rotates the servo motor between locked and unlocked positions.
5. Runs an aggregating thread that decides what event has occurred from the inputs.
6. Manages the blockchain of recorded events.
7. Starts a BLE Mesh node to manage blockchain syncing.

PC:
1. Thread that configures metrics from blockchain data and sends them to the cloud dashboard.
2. Manages the blockchain of recorded events.
3. Starts a BLE Mesh node to manage blockchain syncing.
4. Uploads to and verifies with a public blockchain based on hashes of the IoT blockchain to preserve data security.

---