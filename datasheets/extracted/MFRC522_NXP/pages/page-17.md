##### **8.1.4.1 Data validity** 

Data on the SDA line must be stable during the HIGH clock period. The HIGH or LOW state of the data line must only change when the clock signal on SCL is LOW. 

![](../images/MFRC522_NXP.pdf-0017-05.png)

<!-- Start of picture text -->
SDA<br>SCL<br>data line change<br>stable; of data<br>data valid allowed mbc621<br><!-- End of picture text -->

**Fig 12. Bit transfer on the I**<sup>**2**</sup> **C-bus** 

##### **8.1.4.2 START and STOP conditions** 

To manage the data transfer on the I<sup>2</sup> C-bus, unique START (S) and STOP (P) conditions are defined. 

- A START condition is defined with a HIGH-to-LOW transition on the SDA line while SCL is HIGH. 

- A STOP condition is defined with a LOW-to-HIGH transition on the SDA line while SCL is HIGH. 

The I<sup>2</sup> C-bus master always generates the START and STOP conditions. The bus is busy after the START condition. The bus is free again a certain time after the STOP condition. 

The bus stays busy if a repeated START (Sr) is generated instead of a STOP condition. The START (S) and repeated START (Sr) conditions are functionally identical. Therefore, S is used as a generic term to represent both the START (S) and repeated START (Sr) conditions. 

![](../images/MFRC522_NXP.pdf-0017-13.png)

<!-- Start of picture text -->
SDA SDA<br>SCL SCL<br>S P<br>START condition STOP condition<br>mbc622<br><!-- End of picture text -->

**Fig 13. START and STOP conditions** 

##### **8.1.4.3 Byte format** 

Each byte must be followed by an acknowledge bit. Data is transferred with the MSB first; see Figure 16. The number of transmitted bytes during one data transfer is unrestricted but must meet the read/write cycle format. 

