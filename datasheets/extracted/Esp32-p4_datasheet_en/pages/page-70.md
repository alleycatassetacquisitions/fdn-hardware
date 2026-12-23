- Options for automatic padding generation for data below the minimum frame length 

- Programmable frame length supporting jumbo frames of up to 16 KB 

- Programmable inter-frame gap (IFG) from 40 to 96 bit times in steps of 8 

- Flexible address filtering modes: 

   - Up to eight 48-bit perfect address filters with per-byte masking 

– Up to eight 48-bit source address (SA) comparisons with per-byte masking 

- Option to pass all multicast addressed frames 

- – Promiscuous mode to pass all frames without filtering for network monitoring 

- – Passes all incoming packets (as per filter) with a status report 

- _•_ Separate 32-bit status returned for transmission and reception packets _•_ IEEE 802.1Q VLAN tag detection for reception frames _•_ Separate transmission, reception, and control interfaces for the application _•_ Management Data Input/Output (MDIO) interface for PHY device configuration and management _•_ Checksum offload for received IPv4 and TCP packets encapsulated by the Ethernet frame _•_ Checking IPv4 header checksum and TCP, UDP, or ICMP checksum encapsulated in IPv4 or IPv6 datagrams 

- _•_ 64-bit timestamp for each transmitted and received frame (see IEEE 1588-2008) _•_ Energy Efficient Ethernet support (see IEEE 802.3az-2010) _•_ CRC replacement, SA insertion/replacement, and VLAN insertion/replacement/deletion in transmit frames 

- _•_ Two FIFOs: 256-byte TX FIFO and 256-byte RX FIFO _•_ Receive status vectors inserted into RX FIFO after the EOF (end of frame) transfer, allowing multiple-frame storage without requiring an additional FIFO for status 

- _•_ Option to forward good runt frames _•_ Statistics generation with pulse signaling for dropped or corrupted frames due to RX FIFO overflow _•_ Automatic re-transmission of collision frames _•_ Frame discarding in cases of late collisions, excessive collisions, excessive deferrals, or underflow conditions 

- _•_ Software control for TX FIFO flushing 

- Receive status vectors inserted into RX FIFO after the EOF (end of frame) transfer, allowing multiple-frame storage without requiring an additional FIFO for status 

Pin Assignment 

The Ethernet media access controller includes three RMII interfaces. The pins connected to the first RMII – interface are multiplexed with GPIO28 GPIO36 and the SPI2 interface via IO MUX. The pins connected to the second RMII interface are multiplexed with GPIO40–GPIO48 via IO MUX. The third RMII interface does not include transmit signals except for the transmit enable signal (RMII_TXEN). The pins connected to the third 

