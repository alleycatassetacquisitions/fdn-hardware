- Programming the chip’s flash 

- CPU debugging with compact JTAG instructions 

- A full-speed USB PHY integrated in the chip 

- Two integrated full-speed transceivers 

- Choosing from two full-speed integrated transceivers GPIO24/GPIO25 and GPIO26/GPIO27 

- Supporting USB 2.0 OTG using one of the integrated transceivers while USB Serial/JTAG using the other one 

- Pin Assignment The pins connected to D+ and D- signals for two pairs of USB PHY are multiplexed with GPIO24–GPIO25 and–GPIO25 andGPIO25 and GPIO26–GPIO27.–GPIO27.GPIO27. The USB Serial/JTAG Controller interface can use each of them. By default, the pins are multiplexed with GPIO24–GPIO25.–GPIO25.GPIO25. 4.2.2.12 Ethernet Media Access Controller (EMAC) By using the external Ethernet PHY (physical layer), ESP32-P4 can send and receive data via Ethernet MAC (Media Access Controller) according to the IEEE 802.3 standard. ESP32-P4 Ethernet MAC complies with the following standards: _•_ IEEE 802.3-2002 for Ethernet MAC _•_ IEEE 1588-2008 standard for precise networked clock synchronization _•_ IEEE 802.3 standard Media Independent Interface (MII) and Reduced Media Independent Interface (RMII) 

- _•_ IEEE 802.3az-2010 for Energy Efficient Ethernet _•_ IEEE 802.1Q for VLAN frame format 

- Feature List _•_ Data rates of 10/100 Mbit/s through an external PHY interface _•_ Communication with an external Fast Ethernet PHY through IEEE 802.3-compliant MII and RMII interfaces _•_ Full-duplex and half-duplex modes – Carrier Sense Multiple Access or Collision Detection (CSMA/CD) protocol in half-duplex mode 

- – IEEE 802.3x flow control in full-duplex mode 

- – 

##### Pin Assignment 

Feature List 

- Communication with an external Fast Ethernet PHY through IEEE 802.3-compliant MII and RMII interfaces 

- _•_ Full-duplex and half-duplex modes 

   - Optional forwarding of received pause control frame to the user application in full-duplex mode 

   - Back-pressure flow control in half-duplex mode 

   - Automatic transmission of zero-quanta pause frame on deassertion of flow control input in full-duplex mode 

- Preamble and start-of-frame data (SFD) insertion in Transmit, and deletion in Receive paths 

- Automatic CRC and padding (all 0) generation controllable on a per-frame basis 

