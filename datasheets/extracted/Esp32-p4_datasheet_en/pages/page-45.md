##### LP GPIO matrix has the following features: 

- A full-switching matrix between the LP peripheral input/output signals and the LP GPIO pins 

- 14 LP peripheral input signals sourced from the input of any LP GPIO pins 

- 14 LP peripheral output signals routed to the output of any LP GPIO pins 

- GPIO Filter hardware for input signal filtering 

_•_ GPIO simple input and output 

- LP GPIO Wakeup 

- LP IO MUX has the following feature: _•_ Control of 16 LP GPIO pins (GPIO0–GPIO15) for LP peripherals. _•_ A configuration register provided for each LP GPIO pin, to control the pin’s input/output, pull-up/pull-down, drive strength, function selection, and IO MUX selection. 

- 4.1.4.2 Reset ESP32-P4 provides four types of reset that occur at different levels, namely CPU Reset, Core Reset, System Reset, and Chip Reset. All reset types mentioned above (except Chip Reset) preserve the data stored in internal memory. _•_ Four reset types: – CPU Reset: resets CPU core. HP CPU0, HP CPU1, and LP CPU can be reset independently: * HP CPU0 will be automatically released from reset after chip power-up. * HP CPU1 is at reset by default after chip power-up, and needs to be manually released from reset. 

- * LP CPU is at reset after chip power-up, and needs to be manually released from reset by configuring the power management unit (PMU). 

- – Core Reset: resets the whole digital system except for LP AON. HP core and LP core can be reset independently: HP Core Reset resets HP CPU0, HP CPI1, HP peripherals, HP GPIO, etc., and LP Core Reset resets LP CPU and LP peripherals. 

- – System Reset: resets the whole digital system, including the LP system. 

- – Chip Reset: resets the whole chip. 

- _•_ Software reset and hardware reset: – Software Reset: triggered via software by configuring the corresponding registers of CPU. 

LP IO MUX has the following feature: 

#### 4.1.4.2 Reset 

– Hardware Reset: triggered directly by the hardware. 

4.1.4.3 Clock 

ESP32-P4 clocks are mainly sourced from oscillator (OSC, including Resistor-Capacitor circuit), crystal (XTAL), and PLL circuit, and then processed by the dividers or selectors, which allows most functional modules to select their working clock according to their power consumption and performance requirements. 

