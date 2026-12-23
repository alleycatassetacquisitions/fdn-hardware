**www.ti.com** 

![](../images/TMP102AIDRLR.pdf-0013-02.png)

<!-- Start of picture text -->
ALERT<br>1 9 1 9<br>SCL<br>SDA 0 0 0 1 1 0 0 R/W 1 0 0 1 A1 A0 Status<br>Start�By ACK�By From NACK�By Stop�By<br>Master Device Device Master Master<br>Frame�1�SMBus�ALERT�Response�Address�Byte Frame�2�Slave�Address�From  Device<br>NOTE:�(1)�The�value�of�A0�and�A1�are�determined�by�the�ADD0�pin.<br><!-- End of picture text -->

**Figure 10. Timing Diagram for SMBus Alert** 

### **7.4 Device Functional Modes** 

#### **7.4.1 Continuos-Conversion Mode** 

The default mode of the TMP102 device is continuos conversion mode. During continuos-conversion mode, the ADC performs continuos temperature conversions and stores each results to the temperature register, overwriting the result from the previous conversion. The conversion rate bits, CR1 and CR0, configure the TMP102 device for conversion rates of 0.25 Hz, 1 Hz, 4 Hz, or 8 Hz. The default rate is 4 Hz. The TMP102 device has a typical conversion time of 26 ms. To achieve different conversion rates, the TMP102 device makes a conversion and then powers down to wait for the appropriate delay set by CR1 and CR0. Table 5 lists the settings for CR1 and CR0. 

**Table 5. Conversion Rate Settings** 


After power-up or general-call reset, the TMP102 immediately starts a conversion, as shown in Figure 11. The first result is available after 26 ms (typical). The active quiescent current during conversion is 40 μ A (typical at +27°C). The quiescent current during delay is 2.2 μ A (typical at +27°C). 

![](../images/TMP102AIDRLR.pdf-0013-10.png)

<!-- Start of picture text -->
Delay(1)<br>26ms<br>26ms<br>Startup Start�of<br>Conversion<br><!-- End of picture text -->

(1) Delay is set by CR1 and CR0. 

**Figure 11. Conversion Start** 

#### **7.4.2 Extended Mode (EM)** 

The Extended-Mode bit configures the device for Normal mode operation (EM = 0) or Extended mode operation (EM = 1). In Normal mode, the Temperature Register and high- and low-limit registers use a 12-bit data format. Normal mode is used to make the TMP102 device compatible with the TMP75 device. 

Extended mode (EM = 1) allows measurement of temperatures above 128°C by configuring the Temperature Register, and high- and low-limit registers for 13-bit data format.

## Structured tables

- [settings for CR1 and CR0. Table 5. Conversion Rate Settings](../tables/page-13-settings-for-cr1-and-cr0-table-5-conversion-rate-settings.yaml)
