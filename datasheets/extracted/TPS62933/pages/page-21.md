be configured as shown in Figure 9-4. When using the external UVLO function, setting the hysteresis at a value greater than 500 mV is recommended. 

The EN pin has a small pullup current, Ip, which sets the default state of the EN pin to enable when no external components are connected. The pullup hysteresis current, Ih, is used to control the hysteresis voltage for the UVLO function when the EN pin voltage crosses the enable threshold. Use Equation 3 and Equation 4 to calculate the values of R1 and R2 for a specified UVLO threshold. Once R1 and R2 are settled down, VEN can be calculated by Equation 5, which must be lower than 5.5 V with the maximum VIN. 

![](../images/TPS62933.pdf-0021-03.png)

<!-- Start of picture text -->
VIN Device<br>R1<br>Ip Ih<br>EN<br>R2<br><!-- End of picture text -->

**Figure 9-4. Adjustable VIN Undervoltage Lockout** 

![](../images/TPS62933.pdf-0021-05.png)

![](../images/TPS62933.pdf-0021-06.png)

![](../images/TPS62933.pdf-0021-07.png)

![](../images/TPS62933.pdf-0021-08.png)

![](../images/TPS62933.pdf-0021-09.png)

where 

- Ip is 0.7 µA. 

- Ih is 1.4 µA. 

- V is 1.17 V. EN_FALL 

- V is 1.21 V. EN_RISE 

- VSTART is the input voltage enabling the device. 

- VSTOP is the input voltage disabling the device. 

###### **9.3.7 External Soft Start and Prebiased Soft Start** 

The SS pin of TPS62932, TPS62933, and TPS62933F are used to minimize inrush current when driving capacitive load. The devices use the lower voltage of the internal voltage reference, VREF, or the SS pin voltage as the reference voltage and regulates the output accordingly. A capacitor on the SS pin to ground implements a soft-start time. The device has an internal pullup current source that charges the external soft-start capacitor. Use Equation 6 to calculate the soft-start time (tSS, 0% to 100%) and soft-start capacitor (CSS). 

