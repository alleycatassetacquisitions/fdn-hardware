##### **8.1.2.2 SPI write data** 

To write data to the MFRC522 using SPI requires the byte order shown in Table 7. It is possible to write up to n data bytes by only sending one address byte. 

The first send byte defines both the mode and the address byte. 

###### **Table 7. MOSI and MISO byte order** 


[1] X = Do not care. 

**Remark:** The MSB must be sent first. 

##### **8.1.2.3 SPI address byte** 

The address byte must meet the following format. 

The MSB of the first byte defines the mode used. To read data from the MFRC522 the MSB is set to logic 1. To write data to the MFRC522 the MSB must be set to logic 0. Bits 6 to 1 define the address and the LSB is set to logic 0. 

###### **Table 8. Address byte 0 register; address MOSI** 


#### **8.1.3 UART interface** 

##### **8.1.3.1 Connection to a host** 

![](../images/MFRC522_NXP.pdf-0011-17.png)

<!-- Start of picture text -->
MFRC522<br>RX<br>RX<br>TX<br>TX<br>DTRQ<br>DTRQ<br>MX<br>MX<br>001aak587<br>Fig 8. UART connection to microcontrollers<br><!-- End of picture text -->

**Remark:** Signals DTRQ and MX can be disabled by clearing TestPinEnReg register’s RS232LineEn bit.

## Structured tables

- [The first send byte defines both the mode and the address byte. Table 7.MOSI and MISO byte order](../tables/page-11-the-first-send-byte-defines-both-the-mode-and-the-address-byte-table-7-mosi-and.yaml)
- [to 1 define the address and the LSB is set to logic 0. Table 8.Address byte 0 register; address MOSI](../tables/page-11-to-1-define-the-address-and-the-lsb-is-set-to-logic-0-table-8-address-byte-0-reg.yaml)
