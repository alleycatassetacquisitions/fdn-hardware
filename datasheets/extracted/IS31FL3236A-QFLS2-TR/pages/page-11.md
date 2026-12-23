
![](../images/IS31FL3236A-QFLS2-TR.pdf-0011-01.png)

### **TYPICAL APPLICATION** 

### **PWM CONTROL** 

The PWM Registers (01h~24h) can modulate LED brightness of 36 channels with 256 steps. For example, if the data in PWM Register is “0000 0100”, then the PWM is the fourth step. 

Writing new data continuously to the registers can modulate the brightness of the LEDs to achieve a breathing effect. 

### **REXT** 

The maximum output current of OUT1~OUT36 can be adjusted by the external resistor, REXT, as described in Formula (2). 

![](../images/IS31FL3236A-QFLS2-TR.pdf-0011-08.png)

x = 58.5, VOUT = 0.8V, VEXT = 1.3V. 

The recommended minimum value of REXT is 2kΩ. 

### **CURRENT SETTING** 

The current of each LED can be set independently by the SL bit of LED Control Register (26h~49h). The maximum global current is set by the external register REXT. 

When channels drive different quantity of LEDs, adjust maximum output current according to quantity of LEDs to ensure average current of each LED is the same. 

For example, set REXT = 3.3kΩ then IMAX = 23mA. If OUT1 drives two LEDs and OUT2 drives four LEDs, set the SL bit of LED Control Register (26h) to “01” and SL bit of LED Control Register (27h) to “00”. So the current of OUT1 is IOUT1 = IMAX/2 = 11.5mA and the current of OUT2 is IOUT2 = IMAX = 23mA. The average current of each LED is the same. 

### **GAMMA CORRECTION** 

In order to perform a better visual LED breathing effect we recommend using a gamma corrected PWM value to set the LED intensity. This results in a reduced number of steps for the LED intensity setting, but causes the change in intensity to appear more linear to the human eyes. 

Gamma correction, also known as gamma compression or encoding, is used to encode linear luminance to match the non-linear characteristics of display. Since the IS31FL3236A can modulate the brightness of the LEDs with 256 steps, a gamma correction function can be applied when computing each subsequent LED intensity setting such that the changes in brightness matches the human eye's brightness curve. 

**Table 8  32 Gamma Steps With 256 PWM Steps** 

|C(0)|C(1)|C(2)|C(3)|C(4)|C(5)|C(6)|C(7)|
|---|---|---|---|---|---|---|---|
|0|1|2|4|6|10|13|18|
|C(8)|C(9)|C(10)|C(11)|C(12)|C(13)|C(14)|C(15)|
|22|28|33|39|46|53|61|69|
|C(16)|C(17)|C(18)|C(19)|C(20)|C(21)|C(22)|C(23)|
|78|86|96|106|116|126|138|149|
|C(24)|C(25)|C(26)|C(27)|C(28)|C(29)|C(30)|C(31)|
|161|173|186|199|212|226|240|255|
||224<br>256|||||||
|ta|160<br>192<br>|||||||
|M Da||||||||
|PW|96<br>128|||||||
||64<br>|||||||
||0<br>32<br>|||||||
||0|4<br>8|12<br>In|16<br>tensity St|20<br>24<br>eps|28|32|

**Figure 6** Gamma Correction (32 Steps) 

Choosing more gamma steps provides for a more continuous looking breathing effect. This is useful for very long breathing cycles. The recommended configuration is defined by the breath cycle T. When T=1s, choose 32 gamma steps, when T=2s, choose 64 gamma steps. The user must decide the final number of gamma steps not only by the LED itself, but also based on the visual performance of the finished product. 

**Table 9 64 Gamma Steps With 256 PWM Steps** 

|C(0)|C(1)|C(2)|C(3)|C(4)|C(5)|C(6)|C(7)|
|---|---|---|---|---|---|---|---|
|0|1|2|3|4|5|6|7|
|C(8)|C(9)|C(10)|C(11)|C(12)|C(13)|C(14)|C(15)|
|8|10|12|14|16|18|20|22|
|C(16)|C(17)|C(18)|C(19)|C(20)|C(21)|C(22)|C(23)|
|24|26|29|32|35|38|41|44|
|C(24)|C(25)|C(26)|C(27)|C(28)|C(29)|C(30)|C(31)|
|47|50|53|57|61|65|69|73|
|C(32)|C(33)|C(34)|C(35)|C(36)|C(37)|C(38)|C(39)|
|77|81|85|89|94|99|104|109|
|C(40)|C(41)|C(42)|C(43)|C(44)|C(45)|C(46)|C(47)|
|114|119|124|129|134|140|146|152|
|C(48)|C(49)|C(50)|C(51)|C(52)|C(53)|C(54)|C(55)|
|158|164|170|176|182|188|195|202|
|C(56)|C(57)|C(58)|C(59)|C(60)|C(61)|C(62)|C(63)|
|209|216|223|230|237|244|251|255|

