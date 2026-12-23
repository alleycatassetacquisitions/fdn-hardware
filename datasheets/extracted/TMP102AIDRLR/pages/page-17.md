
![](../images/TMP102AIDRLR.pdf-0017-02.png)

<!-- Start of picture text -->
THIGH<br>Measured<br>Temperature<br>TLOW<br>Device  ALERT�PIN<br>(Comparator�Mode)<br>POL�=�0<br>Device  ALERT�PIN<br>(Interrupt�Mode)<br>POL�=�0<br>Device  ALERT�PIN<br>(Comparator�Mode)<br>POL�=�1<br>Device  ALERT�PIN<br>(Interrupt�Mode)<br>POL�=�1<br>Read Read Read<br>Time<br><!-- End of picture text -->

**Figure 13. Output Transfer Function Diagrams** 

#### **_7.5.3.4 Fault Queue (F1/F0)_** 

A fault condition exists when the measured temperature exceeds the user-defined limits set in the THIGH and TLOW registers. Additionally, the number of fault conditions required to generate an alert may be programmed using the fault queue. The fault queue is provided to prevent a false alert as a result of environmental noise. The fault queue requires consecutive fault measurements in order to trigger the alert function. Table 12 defines the number of measured faults that may be programmed to trigger an alert condition in the device. For THIGH and TLOW register format and byte order, see the _High- and Low-Limit Registers_ section. 

**Table 12. TMP102 Fault Settings** 


#### **_7.5.3.5 Converter Resolution (R1/R0)_** 

The converter resolution bits, R1 and R0, are read-only bits. The TMP102 converter resolution is set at device start-up to 11 which sets the temperature register to a 12 bit-resolution. 

#### **_7.5.3.6 One-Shot (OS)_** 

When the device is in Shutdown Mode, writing a 1 to the OS bit starts a single temperature conversion. During the conversion, the OS bit reads '0'. The device returns to the shutdown state at the completion of the single conversion. For more information on the one-shot conversion mode, see the _One-Shot/Conversion Ready (OS)_ section. 

#### **_7.5.3.7 EM Bit_** 

The Extended-Mode bit configures the device for Normal Mode operation (EM = 0) or Extended Mode operation (EM = 1). In normal mode, the temperature register, high-limit register, and low-limit register use a 12-bit data format. For more information on the extended mode, see the _Extended Mode (EM)_ section.

## Structured tables

- [T register format and byte order, see the High- and Low-Limit Registers section. LOWTable 12. TMP102 Fault Settings](../tables/page-17-t-register-format-and-byte-order-see-the-high-and-low-limit-registers-section-lo.yaml)
