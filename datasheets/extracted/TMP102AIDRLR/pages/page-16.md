#### **TMP102** 

**Table 9. Byte 2 of Temperature Register**<sup>**(1)**</sup> 


(1) Extended mode 13-bit configuration shown in parenthesis. 

#### **7.5.3 Configuration Register** 

The Configuration Register is a 16-bit read/write register used to store bits that control the operational modes of the temperature sensor. Read/write operations are performed MSB first. Table 10 and Table 11 list the format and the power-up or reset value of the configuration register. For compatibility, Table 10 and Table 11 correspond to the configuration register in the TMP75 device and TMP275 device (for more information see the device data sheets, SBOS288 and SBOS363, respectively). All registers are updated byte by byte. 

**Table 10. Byte 1 of Configuration and Power-Up or Reset Format** 


#### **_7.5.3.1 Shutdown Mode (SD)_** 

The Shutdown-mode bit saves maximum power by shutting down all device circuitry other than the serial interface, reducing current consumption to typically less than 0.5 μ A. Shutdown mode enables when the SD bit is 1; the device shuts down when current conversion is completed. When SD is equal to 0, the device maintains a continuous conversion state 

#### **_7.5.3.2 Thermostat Mode (TM)_** 

The Thermostat mode bit indicates to the device whether to operate in Comparator mode (TM = 0) or Interrupt mode (TM = 1). For more information on comparator and interrupt modes, see the _High- and Low-Limit Registers_ section. 

#### **_7.5.3.3 Polarity (POL)_** 

The polarity bit allows the user to adjust the polarity of the ALERT pin output. If the POL bit is set to 0 (default), the ALERT pin becomes active low. When the POL bit is set to 1, the ALERT pin becomes active high and the state of the ALERT pin is inverted. The operation of the ALERT pin in various modes is illustrated in Figure 13.

## Structured tables

- [SBOS397F –AUGUST 2007–REVISED DECEMBER 2015www.ti.comTable 9. Byte 2 of Temperature Register(1)](../tables/page-16-sbos397f-august-2007-revised-december-2015www-ti-comtable-9-byte-2-of-temperatur.yaml)
