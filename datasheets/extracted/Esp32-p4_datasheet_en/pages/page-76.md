##### Feature List 

- Detection of 14 capacitive touch pins 

- Sampling triggered by software or dedicated hardware timer 

- Two sampling methods: 

   - Pulses from the touch pins used as clock signals to count the sampling period 

   - Pulses from the touch pins used as digital signals; sample the rising edge of the digital signal with the system clock to count the sampling period 

- the system clock to count the sampling period 

- _•_ Scan mode, supporting sequential sampling of multiple touch pins by configuring the Touch FSM. _•_ Timeout mechanism to monitor channel abnormality _•_ Frequency hopping to increase the anti-interference of detection _•_ Proximity sensing mode with up to three configurable channels _•_ Configuration of individual touch sensors to operate normally in sleep mode _•_ Wake-up by touch sensor _•_ Moisture resistance _•_ Waterproof design 

- Pin Assignment – – 

- The pins of the touch sensor are multiplexed with GPIO2 GPIO15, LP_GPIO2 LP_GPIO15, LP_UART interface, and one four-line interface of SPI2. When the pins are configured for the analog function, the multiplexed digital functions are disabled. 4.2.3.2 Temperature Sensor (TSENS) ESP32-P4 provides a temperature sensor for real-time monitoring of temperature changes within the chip. sensor converts analog voltage to digital values and provides compensation for temperature offsets. Feature List _•_ Software-triggered temperature measurement, which once triggered, the sensor continuously measures temperature. Software can read the data at any time. 

- _•_ Hardware-triggered automatic temperature monitoring, supporting two wake-up modes _•_ Configurable temperature offset based on the application scenario for improved accuracy 

##### Pin Assignment 

– – The pins of the touch sensor are multiplexed with GPIO2 GPIO15, LP_GPIO2 LP_GPIO15, LP_UART interface, and one four-line interface of SPI2. When the pins are configured for the analog function, the multiplexed digital functions are disabled. 

4.2.3.2 Temperature Sensor (TSENS) ESP32-P4 provides a temperature sensor for real-time monitoring of temperature changes within the chip. The sensor converts analog voltage to digital values and provides compensation for temperature offsets. Feature List 

_•_ Software-triggered temperature measurement, which once triggered, the sensor continuously measures temperature. Software can read the data at any time. 

- Configurable temperature measurement range 

- Support for Event Task Matrix (ETM)-related events and tasks 

##### Pin Assignment 

The temperature sensor does not directly interact with IOs, so it has no pins assigned. 

Espressif Systems 

