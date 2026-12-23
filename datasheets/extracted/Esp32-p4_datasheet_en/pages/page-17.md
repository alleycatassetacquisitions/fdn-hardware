_Control_ . 

2. In column Pin Providing Power, regarding pins powered by VDD_LP / VDD_BAT: 

   - Pin Providing Power (either VDD_LP or VDD_BAT) can be configured via a register . 

3. Default drive strength for IO pins is 20 mA except for GPIO24 and GPIO25 which have default drive strength of 40 mA. 

4. Column Pin Settings shows predefined settings at reset and after reset with the following abbreviations: 

   - IE – input enabled 

   - WPU – internal weak pull-up resistor enabled 

   - USB_PU – USB pull-up resistor enabled 

- by the USB pull-up. The USB pull-up is controlled by USB_SERIAL_JTAG_DP/DM_PULLUP and the pull-up resistor value is controlled by USB_SERIAL_JTAG_PULLUP_VALUE. 

- – When the USB function is disabled, USB pins are used as regular GPIOs and the pin’s internal weak pull-up and pull-down resistors are disabled by default (configurable by IO_MUX_GPIOx_FUN_WPU/WPD). 

- 5. Depends on the value of EFUSE_DIS_PAD_JTAG _•_ 0 (default), input enabled, pull-up resistor enabled (IE = 1, WPU = 1) _•_ 1, input disabled, in high impedance state (IE = 0) 

