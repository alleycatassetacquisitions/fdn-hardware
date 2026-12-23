#### **7.4.3 Shutdown Mode (SD)** 

The Shutdown-mode bit saves maximum power by shutting down all device circuitry other than the serial interface, reducing current consumption to typically less than 0.5 μ A. Shutdown mode enables when the SD bit is 1; the device shuts down when current conversion is completed. When SD is equal to 0, the device maintains a continuous conversion state. 

#### **7.4.4 One-Shot/Conversion Ready (OS)** 

The TMP102 device features a one-shot temperature measurement mode. When the device is in Shutdown Mode, writing a 1 to the OS bit starts a single temperature conversion. During the conversion, the OS bit reads '0'. The device returns to the shutdown state at the completion of the single conversion. After the conversion, the OS bit reads 1. This feature reduces power consumption in the TMP102 device when continuous temperature monitoring is not required. 

As a result of the short conversion time, the TMP102 device achieves a higher conversion rate. A single conversion typically takes 26 ms and a read can take place in less than 20 μ s. When using One-Shot Mode, 30 or more conversions per second are possible. 

#### **7.4.5 Thermostat Mode (TM)** 

The thermostat-mode bit indicates to the device whether to operate in comparator mode (TM = 0) or Interrupt mode (TM = 1). 

#### **_7.4.5.1 Comparator Mode (TM = 0)_** 

In Comparator mode (TM = 0), the Alert pin is activated when the temperature equals or exceeds the value in the T(HIGH) register and remains active until the temperature falls below the value in the T(LOW)register. For more information on the comparator mode, see the _High- and Low-Limit Registers_ section. 

#### **_7.4.5.2 Interrupt Mode (TM = 1)_** 

In Interrupt mode (TM = 1), the Alert pin is activated when the temperature exceeds T(HIGH) or goes below T(LOW) registers. The Alert pin is cleared when the host controller reads the temperature register. For more information on the interrupt mode, see the _High- and Low-Limit Registers_ section. 

### **7.5 Programming** 

#### **7.5.1 Pointer Register** 

Figure 12 illustrates the internal register structure of the TMP102 device. The 8-bit Pointer Register of the device is used to address a given data register. The Pointer Register uses the two least-significant bytes (LSBs) (see Table 15 and Table 16) to identify which of the data registers must respond to a read or write command. Table 6 identifies the bits of the Pointer Register byte. During a write command, P2 through P7 must always be '0'. Table 7 describes the pointer address of the registers available in the TMP102 device. The power-up reset value of P1 and P0 is 00. By default, the TMP102 device reads the temperature on power up. 

