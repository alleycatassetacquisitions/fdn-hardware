**Table 158. Test signal descriptions** _…continued_ 

|**AnalogSelAux1[3:0]**<br>**or**<br>**AnalogSelAux2[3:0]**<br>**value**|**Signal on pin AUX1 or pin AUX2**|
|---|---|
|1101|RxActive|
|1110|subcarrier detected|
|1111|TstBusBit|

##### **16.1.3.1 Example: Output test signals TestDAC1 and TestDAC2** 

The AnalogTestReg register is set to 11h. The output on pin AUX1 has the test signal TestDAC1 and the output on pin AUX2 has the test signal TestDAC2. The signal values of TestDAC1 and TestDAC2 are controlled by the TestDAC1Reg and TestDAC2Reg registers. 

<u>Figure 28 shows test signal TestDAC1 on pin AUX1 and TestDAC2 on pin AUX2 when the</u> TestDAC1Reg register is programmed with a slope defined by values 00h to 3Fh and the TestDAC2Reg register is programmed with a rectangular signal defined by values 00h and 3Fh. 

![](../images/MFRC522_NXP.pdf-0084-08.png)

<!-- Start of picture text -->
001aak597<br>(1)<br>(2)<br>100 ms/div<br><!-- End of picture text -->

- (1) TestDAC1 (500 mV/div) on pin AUX1. 

- (2) TestDAC2 (500 mV/div) on pin AUX2. 

**Fig 28. Output test signals TestDAC1 on pin AUX1 and TestDAC2 on pin AUX2** 

##### **16.1.3.2 Example: Output test signals Corr1 and MinLevel** 

<u>Figure 29 shows test signals Corr1 and MinLevel on pins AUX1 and AUX2, respectively.</u> The AnalogTestReg register is set to 24h. 

