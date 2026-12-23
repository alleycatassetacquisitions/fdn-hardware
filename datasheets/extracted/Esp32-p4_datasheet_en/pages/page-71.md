– interface are multiplexed with GPIO49 GPIO54 via IO MUX. Three sets of signals can be used in any combination. 

The pins for the MII interface, MDIO interface, and other interfaces can be chosen from any GPIOs via the GPIO Matrix. 

#### 4.2.2.13 Two-Wire Automotive Interface (TWAI) 

ESP32-P4 contains three TWAI controllers. Each controller can individually be connected to a TWAI bus via an external transceiver. 

- external transceiver. Feature List _•_ Compatibility with ISO 11898-1 protocol (CAN Specification 2.0) _•_ Standard Frame Format (11-bit ID) and Extended Frame Format (29-bit ID) _•_ Bit rates from 1 Kbit/s to 1 Mbit/s _•_ Multiple modes of operation: – Normal – Listen-only (no influence on bus) 

- – Self-test (no acknowledgment required during data transmission) 

- _•_ 64-byte Receive FIFO _•_ Special transmissions: – Single-shot transmissions (does not automatically re-transmit upon error) 

- – Self-reception (the TWAI controller transmits and receives messages simultaneously) 

- _•_ Acceptance Filter (supports Single and Dual-filter modes) _•_ Error detection and handling: – Error counters – Configurable error warning limit 

- – Error code capture 

- – Arbitration lost capture 

- – Automatic transceiver standby 

- Pin Assignment 

##### Feature List 

Pin Assignment 

The pins for the two-wire automotive interface can be chosen from any GPIOs via the GPIO Matrix. 

4.2.2.14 SD/MMC Host Controller (SDHOST) 

ESP32-P4 has an SD/MMC Host Controller. 

