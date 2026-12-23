Table 3-2. Description of Timing Parameters for the Strapping Pins 

Parameter Description Min (ms) _Setup time_ is the time reserved for the power rails to stabilize bet _SU_ 0 fore the CHIP_PU pin is pulled high to activate the chip. _Hold time_ is the time reserved for the chip to read the strapping t _H_ pin values after CHIP_PU is already high and before these pins 3 start operating as regular IO pins. t _SU_ t _H_ V _IL_nRST_ CHIP_PU V _IH_ Strapping pin Figure 3-1. Visualization of Timing Parameters for the Strapping Pins 3.1 Chip Boot Mode Control GPIO35–GPIO38 control the boot mode after the reset is released. See Table 3-3 _Chip Boot Mode Control_ . Table 3-3. Boot Mode Control Boot Mode GPIO35 GPIO36 GPIO37<sup>3</sup> GPIO38<sup>3</sup> SPI Boot 1 Any value Any value Any value Joint Download Boot<sup>2</sup> 0 1 Any value Any value 1 Bold marks the default value and configuration. 2 Joint Download Boot mode supports the following download methods: _•_ USB Download Boot: – USB-Serial-JTAG Download Boot – USB 2.0 OTG Download Boot _•_ UART Download Boot _•_ SPI Slave Download Boot 3 For details about the functionalities of GPIO37 and GPIO38, see 

|EL<br>GPIO35–GPIO38 control the boot mode after the reset is r<br>_Control_.<br>Table 3-3. Boot M|eleased. See<br>ode Control|Table3-3_C_<br>|_hip Boot Mode_<br>|
|---|---|---|---|
|Boot Mode<br>GPIO35|GPIO36|GPIO37<sup>3</sup>|GPIO38<sup>3</sup>|
|SPI Boot<br>1|Any value|Any value|Any value|
|PR<br>Joint Download Boot<sup>2</sup><br>0<br>1Boldmarks the default value and confg<br>2Joint Download Boot mode supports th<br>_•_USB Download Boot:|1<br>uration.<br>e following d|Any value<br>ownload me|Any value<br>thods:|

_<u>ESP32-P4 Technical Reference Manual</u>_ > Chapter _Chip Boot Control_ . 

In SPI Boot mode, the ROM bootloader loads and executes the program from SPI flash to boot the system. 

