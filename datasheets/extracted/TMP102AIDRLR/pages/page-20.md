## **8 Application and Implementation** 

#### **NOTE** 

Information in the following applications sections is not part of the TI component specification, and TI does not warrant its accuracy or completeness. TI’s customers are responsible for determining suitability of components for their purposes. Customers should validate and test their design implementation to confirm system functionality. 

### **8.1 Application Information** 

The TMP102 device is used to measure the PCB temperature of the board location where the device is mounted. The programmable address options allow up to four locations on the board to be monitored on a single serial bus. 

### **8.2 Typical Application** 

![](../images/TMP102AIDRLR.pdf-0020-08.png)

<!-- Start of picture text -->
Supply Voltage<br>1.4 V to 3.6 V<br>Supply Bypass<br>Capacitor<br>Pullup Resistors 0.01 µF<br>5 k �<br>TMP102<br>Two-Wire 1 6<br>Host Controller SCL SDA<br>2 5<br>GND V+<br>3 4<br>ALERT ADD0<br><!-- End of picture text -->

**Figure 14. Typical Connections** 

#### **8.2.1 Design Requirements** 

The TMP102 device requires pullup resistors on the SCL, SDA, and ALERT pins. The recommended value for the pullup resistors is 5-k Ω . In some applications the pullup resistor can be lower or higher than 5 k Ω but must not exceed 3 mA of current on any of those pins. A 0.01- μ F bypass capacitor on the supply is recommended as shown in Figure 14. The SCL and SDA lines can be pulled up to a supply that is equal to or higher than V+ through the pullup resistors. To configure one of four different addresses on the bus, connect the ADD0 pin to either the GND, V+, SDA, or SCL pin. 

#### **8.2.2 Detailed Design Procedure** 

Place the TMP102 device in close proximity to the heat source that must be monitored, with a proper layout for good thermal coupling. This placement ensures that temperature changes are captured within the shortest possible time interval. To maintain accuracy in applications that require air or surface temperature measurement, care must be taken to isolate the package and leads from ambient air temperature. A thermally-conductive adhesive is helpful in achieving accurate surface temperature measurement. 

