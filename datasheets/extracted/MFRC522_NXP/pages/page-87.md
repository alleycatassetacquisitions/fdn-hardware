##### **16.1.3.5 Example: Output test signal RX data stream** 

<u>Figure 32 shows the data stream that is currently being received. The TestSel2Reg</u> register’s TestBusSel[4:0] bits are set to 07h to enable test bus signals on pins D1 to D6; see Section 16.1.2 on page 82. The TestSel1Reg register’s TstBusBitSel[2:0] bits are set to 06h (pin D6 = s_data) and AnalogTestReg register is set to FFh (TstBusBit) which outputs the received data stream on pins AUX1 and AUX2. 

![](../images/MFRC522_NXP.pdf-0087-05.png)

<!-- Start of picture text -->
001aak601<br>(1)<br>(2)<br>20  μ s/div<br><!-- End of picture text -->

**Fig 32. Received data stream on pins AUX1 and AUX2** 

##### **16.1.3.6 PRBS** 

The pseudo-random binary sequences PRBS9 and PRBS15 are based on ITU-TO150 and are defined with the TestSel2Reg register. Transmission of either data stream is started by the Transmit command. The preamble/sync byte/start bit/parity bit are automatically generated depending on the mode selected. 

**Remark:** All relevant registers for transmitting data must be configured in accordance with ITU-TO150 before selecting PRBS transmission. 

