## **9 Power Supply Recommendations** 

The TMP102 device operates with power supply in the range of 1.4 to 3.6 V. The device is optimized for operation at 3.3-V supply but can measure temperature accurately in the full supply range. 

A power-supply bypass capacitor is required for proper operation. Place this capacitor as close as possible to the supply and ground pins of the device. A typical value for this supply bypass capacitor is 0.01 μ F. Applications with noisy or high-impedance power supplies may require additional decoupling capacitors to reject power-supply noise. 

## **10 Layout** 

### **10.1 Layout Guidelines** 

Place the power-supply bypass capacitor as close as possible to the supply and ground pins. The recommended value of this bypass capacitor is 0.01 μ F. Additional decoupling capacitance can be added to compensate for noisy or high-impedance power supplies. Pull up the open-drain output pins (SDA , SCL and ALERT) through 5- k Ω pullup resistors. 

### **10.2 Layout Example** 

![](../images/TMP102AIDRLR.pdf-0022-09.png)

<!-- Start of picture text -->
Via to Power or<br>Ground Plane<br>Pullup Resistors Via to Internal Layer<br>SCL SDA<br>Supply Voltage<br>GND V+<br>ALERT ADD0<br>Supply Bypass<br>Capacitor<br>Ground Plane for<br>Thermal Coupling<br>to Heat Source<br>Serial Bus Traces<br>Heat Source<br><!-- End of picture text -->

**Figure 17. TMP102 Layout Example** 

