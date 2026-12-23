
![](../images/MFRC522_NXP.pdf-0015-02.png)

<!-- Start of picture text -->
ADDRESS DATA<br>RX<br>SA A0 A1 A2 A3 A4 A5 (1) R/W SO SA D0 D1 D2 D3 D4 D5 D6 D7 SO<br>ADDRESS<br>TX<br>SA A0 A1 A2 A3 A4 A5 (1) R/W SO<br>MX<br>DTRQ<br>001aak589<br>(1) Reserved.<br>Fig 10. UART write data timing diagram<br>Remark:  The data byte can be sent directly after the address byte on pin RX.<br>Address byte:  The address byte has to meet the following format:<br>The MSB of the first byte sets the mode used. To read data from the MFRC522, the MSB is set to logic 1. To write data to the<br>MFRC522 the MSB is set to logic 0. Bit 6 is reserved for future use, and bits 5 to 0 define the address; see Table 14.<br>COMPANY PUBLIC Product data sheet MFRC522<br>pAll information<br>112139<br>Rev. 3.9 — 27 April 2016 jgrovided in this document is subect to leal disclaimers.<br>15 of 95 g© NXP Semiconductors N.V. 2016. All rihts reserved.<br><!-- End of picture text -->

