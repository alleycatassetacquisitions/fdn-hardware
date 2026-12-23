###### **Table 14. Address byte 0 register; address MOSI** 


#### **8.1.4 I**<sup>**2**</sup> **C-bus interface** 

An I<sup>2</sup> C-bus (Inter-IC) interface is supported to enable a low-cost, low pin count serial bus interface to the host. The I<sup>2</sup> C-bus interface is implemented according to NXP Semiconductors’ _I_<sup>_2_</sup> _C-bus interface specification, rev. 2.1, January 2000_ . The interface can only act in Slave mode. Therefore the MFRC522 does not implement clock generation or access arbitration. 

![](../images/MFRC522_NXP.pdf-0016-07.png)

<!-- Start of picture text -->
PULL-UP PULL-UP MFRC522<br>NETWORK NETWORK<br>SDA<br>SCL<br>MICROCONTROLLER<br>I2C<br>CONFIGURATION<br>EA<br>WIRING<br>ADR_[5:0]<br>001aak590<br>Fig 11. I 2 C-bus interface<br><!-- End of picture text -->

The MFRC522 can act either as a slave receiver or slave transmitter in Standard mode, Fast mode and High-speed mode. 

SDA is a bidirectional line connected to a positive supply voltage using a current source or a pull-up resistor. Both SDA and SCL lines are set HIGH when data is not transmitted. The MFRC522 has a 3-state output stage to perform the wired-AND function. Data on the I<sup>2</sup> C-bus can be transferred at data rates of up to 100 kBd in Standard mode, up to 400 kBd in Fast mode or up to 3.4 Mbit/s in High-speed mode. 

If the I<sup>2</sup> C-bus interface is selected, spike suppression is activated on lines SCL and SDA as defined in the I<sup>2</sup> C-bus interface specification. 

See Table 155 on page 79 for timing requirements.

## Structured tables

- [Table 14.Address byte 0 register; address MOSI](../tables/page-16-table-14-address-byte-0-register-address-mosi.yaml)
