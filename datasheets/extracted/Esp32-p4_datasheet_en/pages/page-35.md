In Joint Download Boot mode, users can download binary files into flash using USB, UART0, or SPI slave interface. It is also possible to download binary files into L2MEM and execute them from L2MEM. 

In addition to SPI Boot and Joint Download Boot modes, ESP32-P4 also supports SPI Download Boot mode. For details, please see _<u>ESP32-P4 Technical Reference Manual</u>_ > Chapter _Chip Boot Control_ . 

### 3.2 VDDO_FLASH Voltage Control 

|Y<br>ESP32-P4 supplies power to fash via VDDO_FLASH, which outputs 3.3 V by default. After burning<br>EFUSE_0PXA_TIEH_SEL_0, the output changes to 1.8 V.<br>Table 3-4. VDDO_FLASH Voltage Control<br> <sup>2</sup><br><br>|
|---|
|VDDO_FLASH power source <br>EFUSE_0PXA_TIEH_SEL_0<br>Voltage|
|Flash LDO<br>0<br>3.3 V|
|<br>2<br>1.8 V|
|NA<br>1Boldmarks the default value and confguration.<br>2See Section2.6.2_Power Scheme_.<br>3.3<br>ROM Messages Printing Control|
|MI<br> <br>During the boot process, the messages by the ROM code can be printed to:<br>_•_ (Default) UART0 and USB Serial/JTAG controller<br>_•_ USB Serial/JTAG controller<br>_•_ UART0|
|LI<br>EFUSE_UART_PRINT_CONTROL and GPIO36 control ROM messages printing toUART0as shown in Table3-5<br>_UART0 ROM Message Printing Control_.<br>Table 3-5. UART0 ROM Message Printing Control|
|UART0 ROM Code Printing<br>EFUSE_UART_PRINT_CONTROL<br>GPIO36|
|0<br>Ignored|
|Enabled<br>1<br>0|
|2<br>1|
|1<br>1|
|Disabled<br>2<br>0|
|3<br>Ignored|
|1Boldmarks the default value and confguration.|

EFUSE_DIS_USB_SERIAL_JTAG_ROM_PRINT controls the printing to USB Serial/JTAG controller as shown in Table 3-6 _USB Serial/JTAG ROM Message Printing Control_ . 

