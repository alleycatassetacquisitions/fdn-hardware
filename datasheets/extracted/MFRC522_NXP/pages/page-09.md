##### **Standard performance MIFARE and NTAG frontend** 

![](../images/MFRC522_NXP.pdf-0009-03.png)

<!-- Start of picture text -->
ISO/IEC 14443 A framing at 106 kBd<br>start<br>8-bit data 8-bit data 8-bit data<br>odd odd odd<br>start bit is 1 parity parity parity<br>ISO/IEC 14443 A framing at 212 kBd, 424 kBd and 848 kBd even<br>start parity<br>8-bit data 8-bit data 8-bit data<br>odd odd<br>start bit is 0 parity parity<br>burst of 32 even parity at the<br>subcarrier clocks end of the frame<br>001aak585<br><!-- End of picture text -->

**Fig 6. Data coding and framing according to ISO/IEC 14443 A** 

The internal CRC coprocessor calculates the CRC value based on ISO/IEC 14443 A part 3 and handles parity generation internally according to the transfer speed. Automatic parity generation can be switched off using the MfRxReg register’s ParityDisable bit. 

### **8.1 Digital interfaces** 

#### **8.1.1 Automatic microcontroller interface detection** 

The MFRC522 supports direct interfacing of hosts using SPI, I<sup>2</sup> C-bus or serial UART interfaces. The MFRC522 resets its interface and checks the current host interface type automatically after performing a power-on or hard reset. The MFRC522 identifies the host interface by sensing the logic levels on the control pins after the reset phase. This is done using a combination of fixed pin connections. <u>Table 5</u> shows the different connection configurations. 

**Table 5. Connection protocol for detecting different interface types**

## Structured tables

- [configurations. Table 5.Connection protocol for detecting different interface types](../tables/page-09-configurations-table-5-connection-protocol-for-detecting-different-interface-typ.yaml)
