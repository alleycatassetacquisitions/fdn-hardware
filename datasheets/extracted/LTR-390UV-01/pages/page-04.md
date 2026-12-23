
![](../images/LTR-390UV-01.pdf-0004-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

## **3. Application Circuit** 

![](../images/LTR-390UV-01.pdf-0004-03.png)

##### **I/O Pins Configuration Table** 

|<br>**Pin**|**g**<br>**I/O Type**|<br>**Symbol**|**Description**|
|---|---|---|---|
|1||VDD|Power Supply Voltage|
|2||NC|No connection to this pin|
|3||GND|Ground|
|4|I|SCL*|I<sup>2</sup>C serial clock. This pin is an open drain input.|
|5|O|INT*|Level Interrupt Pin. This pin is an open drain output.|
|6<br>_* Note:_|I/O<br>_For noisy enviro_|SDA*<br>_nment add 10pF_|I<sup>2</sup>C serial data. This pin is an open drain input / output.<br>_capacitor from signal to GND for additional noise filtering_|

- _Note:  For noisy environment, add 10pF capacitor from signal to GND for additional noise filtering._ 

##### **Recommended Application Circuit Components** 

|**Component**|**Recommended Value**|
|---|---|
|Rp1, Rp2, Rp3 [1]|1 kΩto 10 kΩ|
|C1|0.1uF|
|C2|4.7uF|

#### **Notes:** 

[1] Selection of pull-up resistors value is dependent on bus capacitance values. For more details, please refer to I2C Specifications: http://www.nxp.com/documents/user_manual/UM10204.pdf 

