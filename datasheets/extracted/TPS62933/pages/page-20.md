
![](../images/TPS62933.pdf-0020-03.png)

###### where 

- RT is the value of RT timing resistor in kΩ. 

- fSW is the switching frequency in kHz. 

**Table 9-1. RT Pin Resistor Settings** 


Figure 9-3 indicates the required resistor value for RT to set a desired switching frequency. 

![](../images/TPS62933.pdf-0020-10.png)

<!-- Start of picture text -->
2200<br>2000<br>1800<br>1600<br>1400<br>1200<br>1000<br>800<br>600<br>400<br>200<br>0<br>8 18 28 38 48 58 68 78 88 98 108 118<br>RT (kohm)<br> (kHz)<br>fSW<br><!-- End of picture text -->

**Figure 9-3. Switching Frequency vs RT** 

There are four cases where the switching frequency does not conform to the condition set by the RT pin: 

- Light load operation (PFM mode) 

- Low dropout operation 

- Minimum on-time operation 

- Current limit tripped 

Under all of these cases, the switching frequency folds back, meaning it is less than that programmed by the RT pin. During these conditions, the output voltage remains in regulation, except for current limit operation. 

###### **9.3.6 Enable and Adjusting Undervoltage Lockout** 

The EN pin provides electrical ON and OFF control of the device. When the EN pin voltage exceeds the enable threshold voltage, VEN_RISE, the TPS6293x begins operation. If the EN pin voltage is pulled below the disable threshold voltage, VEN_FALL, the converter stops switching and enters shutdown mode. 

The EN pin has an internal pullup current source, which allows the user to float the EN pin to enable the device. If an application requires control of the EN pin, use an open-drain or open-collector or GPIO output logic to interface with the pin. 

The TPS6293x implements internal undervoltage-lockout (UVLO) circuitry on the VIN pin. The device is disabled when the VIN pin voltage falls below the internal VIN_UVLO threshold. The internal VIN_UVLO threshold has a hysteresis of typical 300 mV. If an application requires a higher UVLO threshold on the VIN pin, the EN pin can

## Structured tables

- [•f is the switching frequency in kHz. SWTable 9-1. RT Pin Resistor Settings](../tables/page-20-f-is-the-switching-frequency-in-khz-swtable-9-1-rt-pin-resistor-settings.yaml)
