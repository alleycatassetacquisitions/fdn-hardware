   - DMA-controlled single transfer or segmented transfer as slave: data length is unlimited 

- Configurable bit read/write order 

- Independent interrupts for CPU-controlled transfer and DMA-controlled transfer 

- Configurable clock polarity and phase 

- Four SPI clock modes: mode 0–mode 3 

_•_ Multiple CS lines as master 

- GP-SPI2: CS0–CS5 

- – GP-SPI3: CS0–CS2 

- _•_ Able to communicate with SPI devices, such as a sensor, a screen controller, as well as a flash or RAM chip 

- LP-SPI is a simplified version of GP-SPI and has a subset of GP-SPI’s features: _•_ Works as a master or as a slave _•_ Half- and full-duplex communications _•_ CPU-controlled transfer _•_ 1-bit SPI data mode _•_ Configurable module clock frequency: – Master: up to 40 MHz – Slave: up to 40 MHz 

- _•_ Configurable data length: – CPU-controlled transfer as master or as slave: 1–64 bytes 

- _•_ Configurable bit read/write order _•_ Interrupts for CPU-controlled transfer _•_ Configurable clock polarity and phase _•_ Four SPI clock modes: mode 0–mode 3 _•_ One CS line as master: CS0 _•_ Wake-up feature as slave (the only new feature compared with GP-SPI) 

- Pin Assignment The Flash SPI interface uses the dedicated digital pins 27–33.–33.33. 

- LP-SPI is a simplified version of GP-SPI and has a subset of GP-SPI’s features: _•_ Works as a master or as a slave _•_ Half- and full-duplex communications 

Pin Assignment The Flash SPI interface uses the dedicated digital pins 27–33.–33.33. 

The GP-SPI2 controller includes one four-line interface and one eight-line interface. The pins connected to – the four-line interface are multiplexed with GPIO6 GPIO11 via the IO MUX. The pins connected to the eight-line – interface are multiplexed with GPIO28 GPIO38, UART0 interface, and the first RMII interface of EMAC controller via the IO MUX. If high-speed performance is not critical for the GP-SPI2 interface, you can select pins from any GPIOs via the GPIO Matrix. 

For GP-SPI3, the pins used can be chosen from any GPIOs via the GPIO Matrix. 

