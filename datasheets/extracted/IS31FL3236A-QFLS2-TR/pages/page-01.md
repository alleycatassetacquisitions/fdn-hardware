
![](../images/IS31FL3236A-QFLS2-TR.pdf-0001-02.png)

## **36-CHANNEL LED DRIVER; SELECTABLE PWM FREQUENCY** 

### **GENERAL DESCRIPTION** 

IS31FL3236A is comprised of 36 constant current channels each with independent PWM control, designed for driving LEDs, PWM frequency can be 3kHz or 22kHz. The output current of each channel can be set at up to 38mA (Max.) by an external resistor and independently scaled by a factor of 1, 1/2, 1/3 and 1/4. The average LED current of each channel can be changed in 256 steps by changing the PWM duty cycle through an I2C interface. 

The chip can be turned off by pulling the SDB pin low or by using the software shutdown feature to reduce power consumption. 

IS31FL3236A is available in QFN-44 (5mm×5mm) and eTQFP-48 packages. It operates from 2.7V to 5.5V over the temperature range of -40°C to +85°C and - 40°C to +125°C. 

### **APPLICATIONS** 

- Hand-held devices for LED display 

- LED in home appliances 

### **FEATURES** 

- 2.7V to 5.5V supply 

- I2C interface, automatic address increment function 

- Four selectable I2C addresses 

- SDB rising edge reset I2C module 

- Internal reset register 

- Modulate LED brightness with 256 steps PWM 

- Each channel can be controlled independently 

- Each channel can be scaled independently by 1, 1/2, 1/3 and 1/4 

- PWM frequency selectable 

   - 3kHz (default) 

   - 22kHz 

- -40°C to +85°C temperature range: 

   - IS31FL3236A-QFLS2-TR, QFN-44 (5mm×5mm) 

- -40°C to +125°C temperature range: - IS31FL3236A-QFLS4-TR, QFN-44 (5mm×5mm) 

   - IS31FL3236A-TQLS4-TR, eTQFP-48 

- RoHS & Halogen-Free Compliance 

- TSCA Compliance 

### **TYPICAL APPLICATION CIRCUIT** 

![](../images/IS31FL3236A-QFLS2-TR.pdf-0001-30.png)

<!-- Start of picture text -->
VBattery<br>VBattery<br>VCC<br>OUT1<br>1 F AD<br>0.1 F<br>OUT2<br>VDD OUT3<br>4.7k 4.7k OUT4<br>SDA<br>Micro  SCL IS31FL3236A<br>Controller<br>SDB<br>100k<br>OUT33<br>OUT34<br>R_EXT<br>REXT OUT35<br>3.3k<br>GND OUT36<br>Figure 1   Typical Application Circuit<br><!-- End of picture text -->

**Note 1:** The maximum global output current is set to 23mA when REXT= 3.3kΩ. Please refer Page 11 for setting LED current. 

