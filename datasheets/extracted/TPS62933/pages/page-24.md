
![](../images/TPS62933.pdf-0024-02.png)

<!-- Start of picture text -->
fmax = fc * (1 + 6%)<br>Center Frequency fc<br>fmin = fc * (1 - 6%)<br><!-- End of picture text -->

![](../images/TPS62933.pdf-0024-03.png)

<!-- Start of picture text -->
Modulation Frequency fm = fsw/128<br><!-- End of picture text -->

**Figure 9-7. Frequency Spread Spectrum Diagram** 

![](../images/TPS62933.pdf-0024-05.png)

<!-- Start of picture text -->
Energy<br>fm<br>fc Frequency<br><!-- End of picture text -->

**Figure 9-8. Energy vs Frequency** 

###### **9.3.11 Overvoltage Protection** 

The device incorporates an output overvoltage protection (OVP) circuit to minimize output voltage overshoot. The OVP feature minimizes the overshoot by comparing the FB pin voltage to the OVP threshold. If the FB pin voltage is greater than the OVP threshold of 115%, the high-side MOSFET is turned off, which prevents current from flowing to the output and minimizes output overshoot. When the FB pin voltage drops lower than the OVP threshold minus hysteresis, the high-side MOSFET is allowed to turn on at the next clock cycle. This function is non-latch operation. 

###### **9.3.12 Overcurrent and Undervoltage Protection** 

The TPS6293x incorporates both peak and valley inductor current limits to provide protection to the device from overloads and short circuits and limit the maximum output current. Valley current limit prevents inductor current run-away during short circuits on the output, while both peak and valley limits work together to limit the maximum output current of the converter. Hiccup mode is also incorporated for sustained short circuits. 

The high-side switch current is sensed when it is turned on after a set blanking time (tON_MIN), the peak current of high-side switch is limited by the peak current threshold, IHS_LIMIT. The current going through low-side switch is also sensed and monitored. When the low-side switch turns on, the inductor current begins to ramp down. 

As the device is overloaded, a point is reached where the valley of the inductor current cannot reach below ILS_LIMIT before the next clock cycle, then the low-side switch is kept on until the inductor current ramps below 

