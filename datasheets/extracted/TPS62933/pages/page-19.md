Switching loss is further reduced in PFM operation due to less frequent switching actions. Since the integrated current comparator catches the peak inductor current only, the average load current entering PFM mode varies with the applications and external output LC filters. 

In PFM mode, the high-side MOSFET is turned on in a burst of one or more pulses to provide energy to the load. The duration of the burst depends on how long it takes the feedback voltage catches VREF. The periodicity of these bursts is adjusted to regulate the output, while zero current crossing detection turns off the low-side MOSFET to maximize efficiency. This mode provides high light-load efficiency by reducing the amount of input supply current required to regulate the output voltage at small loads. This trades off very good light-load efficiency for larger output voltage ripple and variable switching frequency. 

###### **9.3.3 Voltage Reference** 

The internal reference voltage, VREF, is designed at 0.8 V (typical). The negative feedback system of converter produces a precise ±2% feedback voltage, VFB, over full temperature by scaling the output of a temperaturestable internal band-gap circuit. 

###### **9.3.4 Output Voltage Setting** 

A precision 0.8-V reference voltage, VREF, is used to maintain a tightly regulated output voltage over the entire operating temperature range. The output voltage is set by a resistor divider from the output voltage to the FB pin. TI recommends using 1% tolerance resistors with a low temperature coefficient for the FB divider. Select the bottom-side resistor, RFBB, for the desired divider current and use Equation 1 to calculate the top-side resistor, RFBT. Lower RFBB increases the divider current and reduces efficiency at very light load. Larger RFBB makes the FB voltage more susceptible to noise, so larger RFBB values require a more carefully designed feedback path on the PCB. Setting RFBB = 10 kΩ and RFBT in the range of 10 kΩ to 300 kΩ is recommended for most applications. 

The tolerance and temperature variation of the resistor dividers affect the output voltage regulation. 

![](../images/TPS62933.pdf-0019-09.png)

<!-- Start of picture text -->
VOUT<br>RFBT<br>FB<br>RFBB<br><!-- End of picture text -->

**Figure 9-2. Output Voltage Setting** 

![](../images/TPS62933.pdf-0019-11.png)

<!-- Start of picture text -->
V OUT - VREF<br>R FBT = VREF × R FBB<br><!-- End of picture text -->

![](../images/TPS62933.pdf-0019-12.png)

###### where 

- VREF is the 0.8 V (the internal reference voltage). 

- RFBB is 10 kΩ (recommended). 

###### **9.3.5 Switching Frequency Selection** 

The switching frequency is set by the condition of the RT input. The condition of this input is detected when the device is first enabled. Once the converter is running, the switching frequency selection is fixed and cannot be changed until the next power-on cycle or EN toggle. Table 9-1 shows the selection programming. In adjustable frequency mode, the switching frequency can be set between 200 kHz and 2200 kHz by proper selection of RT resistor. See Equation 2. 

