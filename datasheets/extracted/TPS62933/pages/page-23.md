The minimum VIN without frequency foldback is: 

![](../images/TPS62933.pdf-0023-03.png)

In TPS6293x, a frequency foldback scheme is employed once tON_MIN or tOFF_MIN is triggered, which can extend the maximum duty cycle or lower the minimum duty cycle. 

The on time decreases while VIN voltage increases. Once the on time decreases to tON_MIN, the switching frequency starts to decrease while VIN continues to go up, which lowers the duty cycle further to keep VOUT in regulation according to Equation 7. 

The frequency foldback scheme also works once larger duty cycle is needed under low VIN condition. The frequency decreases once the device hits its tOFF_MIN, which extends the maximum duty cycle according to Equation 8. A wide range of frequency foldback allows the TPS6293x output voltage to stay in regulation with a much lower supply voltage VIN, which allows a lower effective dropout. 

With frequency foldback, VIN_MAX is raised, and VIN_MIN is lowered by decreased fSW. 

![](../images/TPS62933.pdf-0023-08.png)

<!-- Start of picture text -->
1300 1500<br>1200<br>1250<br>1100<br>1000<br>1000<br>900 750<br>800<br>500<br>700<br>250<br>600 Iout=3A Iout=1.5A<br>Iout=1.5A Iout=3A<br>500 0<br>12 14 16 18 20 22 24 26 28 30 4 5 6 7 8 9 10 11 12<br>Vin (V) Vin (V)<br>Figure 9-5. Frequency Foldback at tON_MIN, Figure 9-6. Frequency Foldback at tOFF_MIN,<br>VOUT = 1.8 V, fSW = 1200 kHz VOUT = 5 V, fSW = 1200 kHz<br> (kHz)<br>fSW<br>Frequency (kHz)<br><!-- End of picture text -->

###### **9.3.10 Frequency Spread Spectrum** 

To reduce EMI, the TPS62932, TPS62933, TPS62933P, and TPS62933O introduce frequency spread spectrum. The jittering span is typically Δfc = ±6% of the switching frequency with the modulation frequency of fm = fSW / 128. The purpose of spread spectrum is to eliminate peak emissions at specific frequencies by spreading emissions across a wider range of frequencies than a part with fixed frequency operation. Figure 9-7 shows the frequency spread spectrum modulation. Figure 9-8 shows the energy is spread out at the center frequency, fc. 

