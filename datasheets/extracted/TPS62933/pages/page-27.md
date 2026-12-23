approaches the output voltage, the off time of the high-side MOSFET starts to approach the minimum value. Beyond this point, the switching frequency becomes erratic and the output voltage can fall out of regulation. To avoid this problem, the TPS6293x automatically reduces the switching frequency (on-time extension function) to increase the effective duty cycle and maintain in regulation until the switching frequency reach to the lowest limit of about 140 kHz, the period is equal to tON_MAX + tOFF_MIN (7.14 μS typical). In this condition, the difference voltage between VIN and VOUT is defined as dropout voltage. The typical overall dropout characteristics can be found as Figure 9-9. 

![](../images/TPS62933.pdf-0027-03.png)

<!-- Start of picture text -->
5.5<br>5<br>4.5<br>4<br>3.5<br>Io=0.5A<br>Io=3A<br>3<br>4 4.5 5 5.5 6 6.5 7 7.5 8<br>Vin (V)<br>Vout (V)<br><!-- End of picture text -->

**Figure 9-9. Overall Dropout Characteristic, VOUT = 5 V** 

###### **9.4.7 Minimum On-Time Operation** 

Every switching converter has a minimum controllable on time dictated by the inherent delays and blanking times associated with the control circuits, which imposes a minimum switch duty cycle and, therefore, a minimum conversion ratio. The constraint is encountered at high input voltages and low output voltages. To help extend the minimum controllable duty cycle, the TPS6293x automatically reduces the switching frequency when the minimum on-time limit is reached. This way, the converter can regulate the lowest programmable output voltage at the maximum input voltage. Use Equation 13 to find an estimate for the approximate input voltage for a given output voltage before frequency foldback occurs. The values of tON_MIN and fSW can be found in Section 8.5. 

![](../images/TPS62933.pdf-0027-07.png)

As the input voltage is increased, the switch on time (duty-cycle) reduces to regulate the output voltage. When the on time reaches the minimum on time, tON_MIN, the switching frequency drops while the on time remains fixed. 

###### **9.4.8 Shutdown Mode** 

The EN pin provides electrical ON and OFF control for the device. When VEN is below typical 1.1 V, the TPS6293x is in shutdown mode. The device also employs VIN UVLO protection. If VIN voltage is below their respective UVLO level, the converter is turned off too. 

