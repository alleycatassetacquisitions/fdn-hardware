##### **8.1.3.3 UART framing** 

**Table 11. UART framing** 


**Remark:** The LSB for data and address bytes must be sent first. No parity bit is used during transmission. 

**Read data:** To read data using the UART interface, the flow shown in Table 12 must be used. The first byte sent defines both the mode and the address. 


![](../images/MFRC522_NXP.pdf-0013-09.png)

<!-- Start of picture text -->
ADDRESS<br>RX<br>SA A0 A1 A2 A3 A4 A5 (1) R/W SO<br>DATA<br>TX<br>SA D0 D1 D2 D3 D4 D5 D6 D7 SO<br>MX<br>DTRQ<br>001aak588<br>(1) Reserved.<br>Fig 9. UART read data timing diagram<br><!-- End of picture text -->

**Write data:** To write data to the MFRC522 using the UART interface, the structure shown in <u>Table 13</u> must be used. 

The first byte sent defines both the mode and the address.

## Structured tables

- [UART framing Table 11.UART framing](../tables/page-13-uart-framing-table-11-uart-framing.yaml)
- [used. The first byte sent defines both the mode and the address. Table 12.Read data byte order](../tables/page-13-used-the-first-byte-sent-defines-both-the-mode-and-the-address-table-12-read-dat.yaml)
