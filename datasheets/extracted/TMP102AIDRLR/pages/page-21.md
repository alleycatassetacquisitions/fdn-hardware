### **Typical Application (continued)** 

The TMP102 device is a very low-power device and generates very low noise on the supply bus. Applying an RC filter to the V+ pin of the TMP102 device can further reduce any noise that the TMP102 device might propagate to other components. R(F) in Figure 15 must be less than 5 k Ω and C(F) must be greater than 10 nF. 

![](../images/TMP102AIDRLR.pdf-0021-04.png)

<!-- Start of picture text -->
Supply Voltage<br>Device R(F) ≤ 5 kΩ<br>SCL SDA<br>GND V+<br>C ≥ 10 nF<br>(F)<br>ALERT ADD0<br>Figure 15. Noise Reduction Techniques<br>of the TMP102 device to a submersion in<br>or the time for the output to reach 63%<br>on the printed circuit board (PCB) that the<br>to a two-layer PCB that measured 0.375 inch<br>100<br>95<br>90<br>85<br>80<br>75<br>70<br>65<br>60<br>55<br>50<br>45<br>40<br>35<br>30<br>25<br>-1 1 3 5 7 9 11 13 15 17 19<br>Time (s)<br>C)Temperature ( q<br><!-- End of picture text -->

#### **8.2.3 Application Curve** 

Figure 16 shows the step response of the TMP102 device to a submersion in an oil bath of 100ºC from room temperature (27ºC). The time-constant, or the time for the output to reach 63% of the input step, is 0.8 s. The time-constant result depends on the printed circuit board (PCB) that the TMP102 device is mounted. For this test, the TMP102 device was soldered to a two-layer PCB that measured 0.375 inch × 0.437 inch. 

**Figure 16. Temperature Step Response** 

