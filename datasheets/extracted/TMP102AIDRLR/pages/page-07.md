## **7 Detailed Description** 

### **7.1 Overview** 

The TMP102 device is a digital temperature sensor that is optimal for thermal-management and thermalprotection applications. The TMP102 device is two-wire, SMBus and I<sup>2</sup> C interface-compatible. The device is specified over an operating temperature range of –40°C to 125°C. See _Functional Block Diagram_ for a block diagram of the TMP102 device. 

The temperature sensor in the TMP102 device is the chip itself. Thermal paths run through the package leads as well as the plastic package. The package leads provide the primary thermal path because of the lower thermal resistance of the metal. 

An alternative version of the TMP102 device is available. The TMP112 device has highest accuracy, the same micro-package, and is pin-to-pin compatible. 

**Table 1. Advantages of TMP112 versus TMP102** 


### **7.2 Functional Block Diagram** 

![](../images/TMP102AIDRLR.pdf-0007-10.png)

<!-- Start of picture text -->
Temperature<br>Diode<br>1 Control 6<br>SCL Temp. SDA<br>Logic<br>Sensor<br>��<br>2 Serial 5<br>GND A/D V+<br>Interface<br>Converter<br>3 Config. 4<br>ALERT OSC and�Temp. ADD0<br>Register<br><!-- End of picture text -->

### **7.3 Feature Description** 

#### **7.3.1 Digital Temperature Output** 

The digital output from each temperature measurement is stored in the read-only temperature register. The temperature register of the TMP102 device is configured as a 12-bit, read-only register (configuration register EM bit = 0, see the _Extended Mode (EM)_ section), or as a 13-bit, read-only register (configuration register EM bit = 1) that stores the output of the most recent conversion. Two bytes must be read to obtain data and are listed in Table 8 and Table 9. Byte 1 is the most significant byte (MSB), followed by byte 2, the least significant byte (LSB). The first 12 bits (13 bits in extended mode) are used to indicate temperature. The least significant byte does not have to be read if that information is not needed. The data format for temperature is summarized in Table 2 and Table 3. One LSB equals 0.0625°C. Negative numbers are represented in binary twos-complement format. Following power-up or reset, the temperature register reads 0°C until the first conversion is complete. Bit D0 of byte 2 indicates normal mode (EM bit = 0) or extended mode (EM bit = 1) , and can be used to distinguish between the two temperature register data formats. The unused bits in the temperature register always read 0.

## Structured tables

- [micro-package, and is pin-to-pin compatible. Table 1. Advantages of TMP112 versus TMP102](../tables/page-07-micro-package-and-is-pin-to-pin-compatible-table-1-advantages-of-tmp112-versus-t.yaml)
