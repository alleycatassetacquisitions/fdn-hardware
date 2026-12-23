###### **10.2.2 Detailed Design Procedure** 

###### **_10.2.2.1 Custom Design With WEBENCH® Tools_** 

Create a custom design with the TPS6293x using the WEBENCH<sup>®</sup> Power Designer. 

1. Start by entering the input voltage (VIN), output voltage (VOUT), and output current (IOUT) requirements. 

2. Optimize the design for key parameters such as efficiency, footprint, and cost using the optimizer dial. 

3. Compare the generated design with other possible solutions from Texas Instruments. 

The WEBENCH Power Designer provides a customized schematic along with a list of materials with real-time pricing and component availability. 

In most cases, these actions are available: 

- Run electrical simulations to see important waveforms and circuit performance 

- Run thermal simulations to understand board thermal performance 

- Export customized schematic and layout into popular CAD formats 

- Print PDF reports for the design, and share the design with colleagues 

Get more information about WEBENCH tools at www.ti.com/WEBENCH. 

###### **_10.2.2.2 Output Voltage Resistors Selection_** 

The output voltage is set with a resistor divider from the output node to the FB pin. TI recommends using 1% tolerance or better divider resistors. Referring to the application schematic of Figure 10-1, start with 10.2 kΩ for R7 and use Equation 14 to calculate R6 = 53.6 kΩ. To improve efficiency at light loads, consider using larger value resistors. If the values are too high, the converter is more susceptible to noise and voltage errors from the FB input leakage current are noticeable. 

![](../images/TPS62933.pdf-0029-17.png)

Table 10-2 shows the recommended components value for common output voltages. 

###### **_10.2.2.3 Choosing Switching Frequency_** 

The choice of switching frequency is a compromise between conversion efficiency and overall solution size. Higher switching frequency allows the use of smaller inductors and output capacitors, and hence, a more compact design. However, lower switching frequency implies reduced switching losses and usually results in higher system efficiency, so the 500-kHz switching frequency was chosen for this example, remove the jumper on JP2 and leave RT pin floating. 

Please note the switching frequency is also limited by the following as mentioned in Section 9.3.9: 

- Minimum on time of the integrated power switch 

- Input voltage 

- Output voltage 

- Frequency shift limitation 

###### **_10.2.2.4 Soft-Start Capacitor Selection_** 

The large CSS can reduce inrush current when driving large capacitive load. 33 nF is chosen for C4, which sets the soft-start time, tSS, to approximately 5 ms. 

In addition, the SS pin cannot be floated, so a minimum 6.8-nF capacitor must be connected at this pin. 

###### **_10.2.2.5 Bootstrap Capacitor Selection_** 

A 0.1-µF ceramic capacitor must be connected between the BST to SW pins for proper operation. TI recommends to use a ceramic capacitor with X5R or better grade dielectric. The capacitor C5 must have a 16-V or higher voltage rating. 

In addition, adding one BST resistor R4 to reduce the spike voltage on the SW node, TI recommends the resistance smaller than 10 Ω be used between BST to the bootstrap capacitor. 

