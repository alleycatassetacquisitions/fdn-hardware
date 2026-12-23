
![](../images/IS31FL3236A-QFLS2-TR.pdf-0012-01.png)

![](../images/IS31FL3236A-QFLS2-TR.pdf-0012-02.png)

<!-- Start of picture text -->
256<br>224<br>192<br>160<br>128<br>96<br>64<br>32<br>0<br>0 8 16 24 32 40 48 56 64<br>Intensity Steps<br>PWM Data<br><!-- End of picture text -->

**Figure 7** Gamma Correction (64 Steps) 

Note, the data of 32 gamma steps is the standard value and the data of 64 gamma steps is the recommended value. 

### **SHUTDOWN MODE** 

Shutdown mode can be used as a means of reducing power consumption. During shutdown mode all registers retain their data. 

### **Software Shutdown** 

By setting SSD bit of the Shutdown Register (00h) to “0”, the IS31FL3236A will operate in software shutdown mode. When the IS31FL3236A is in software shutdown mode, all current sources are switched off. 

### **Hardware Shutdown** 

The chip enters hardware shutdown when the SDB pin is pulled low. All analog circuits are disabled during hardware shutdown, typical the current consume is 3μA. The chip releases hardware shutdown when the SDB pin is pulled high. When set SDB high, the rising edge will reset the I2C module, but the register information retains. During hardware shutdown state Function Register can be operated. 

### **PWM FREQUENCY SELECT** 

The IS31FL3236 output channels operate with a default PWM frequency of 3kHz. Because all the OUTx channels are synchronized, the DC supply will experience large instantaneous current surges when the OUTx channels turn ON. These current surges will generate an AC ripple on the power supply which cause stress to the decoupling capacitors. 

When the AC ripple is applied to a monolithic ceramic capacitor chip (MLCC) it will expand and contract causing the PCB to flex and generate audible hum in the range of between 20Hz to 20kHz, To avoid this hum, there are many countermeasures, such as selecting the capacitor type and value which will not cause the PCB to flex and contract. 

An additional option for avoiding audible hum is to set the IS31FL3236’s output PWM frequency above the audible range. The Output Frequency Setting Register (4Bh)’s bit D0 can be used to set the switching frequency to 22kHz, which is beyond the audible range. Figure 8 below shows the variation of output PWM frequency across supply voltage and temperature. 

![](../images/IS31FL3236A-QFLS2-TR.pdf-0012-15.png)

<!-- Start of picture text -->
30<br>25<br>85°C<br>20<br>25°C<br>15<br>-40°C<br>10<br>5<br>0<br>2.7 3.1 3.5 3.9 4.3 4.7 5.1 5.5<br>VCC (V)<br>Output PWM Frequency (kHz)<br><!-- End of picture text -->

**Figure 8** VCC vs. Output PWM Frequency 

