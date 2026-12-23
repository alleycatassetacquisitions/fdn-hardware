##### **16.1.3.4 Example: Output test signals RxActive and TxActive** 

<u>Figure 31 shows the RxActive and TxActive test signals relating to RF communication.</u> The AnalogTestReg register is set to CDh. 

- At 106 kBd, RxActive is HIGH during data bits, parity and CRC reception. Start bits are not included 

- At 106 kBd, TxActive is HIGH during start bits, data bits, parity and CRC transmission 

- At 212 kBd, 424 kBd and 848 kBd, RxActive is HIGH during data bits and CRC reception. Start bits are not included 

- At 212 kBd, 424 kBd and 848 kBd, TxActive is HIGH during data bits and CRC transmission 

![](../images/MFRC522_NXP.pdf-0086-09.png)

<!-- Start of picture text -->
001aak600<br>(1)<br>(2)<br>(3)<br>10  μ s/div<br><!-- End of picture text -->

   - (1) RxActive (2 V/div) on pin AUX1. 

   - (2) TxActive (2 V/div) on pin AUX2. 

   - (3) RF field. 

- **Fig 31. Output RxActive on pin AUX1 and TxActive on pin AUX2** 

