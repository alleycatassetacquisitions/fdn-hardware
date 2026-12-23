##### Feature List 

- Control External memory encryption and decryption 

- Control HP core/LP core debugging 

- Control Bus timeout protection 

#### 4.1.4.13 Debug Assistant 

- The Debug Assistant provides a set of functions to help locate bugs and issues during software debugging. offers various monitoring capabilities and logging features to assist in identifying and resolving software errors efficiently. Feature List _•_ Read/write monitoring: Monitors whether the High-Performance dual-core CPU (HP CPU0 and HP CPU1) bus reads from or writes to a specified memory address space. A detected read or write in the monitored address space will trigger an interrupt. 

- _•_ Stack pointer (SP) monitoring: Monitors whether the SP exceeds the specified address space. A bounds violation will trigger an interrupt. 

- _•_ Program counter (PC) logging: Records the PC value. The developer can get the last PC value at the most recent reset of HP CPU0 or HP CPU1. 

- _•_ Bus access logging:: Records the information about bus access. When the HP CPU0, HP CPU1, or the Direct Memory Access controller (DMA) writes a specified value, the Debug Assistant module will record the data type, address of this write operation, and additionally the PC value when the write is performed by HP CPU0 or HP CPU1, and push such information to the HP L2MEM. 

- 4.1.4.14 LP Mailbox ESP32-P4 integrates an LP Mailbox module which provides an efficient inter-core communication mechanism between the LP CPU and HP CPU0/1. The LP Mailbox module comprises of sixteen 32-bit message registers that the LP CPU and HP CPU0/1 can use to store and exchange message. Inter-core communication between LP CPU and HP CPU0/1 is achieved through an interrupt mechanism implemented within the LP Mailbox module. Feature List _•_ Sixteen 32-bit message registers for inter-core communication _•_ LP CPU external interrupt signal 

##### Feature List 

![](../images/Esp32-p4_datasheet_en.pdf-0050-08.png)

<!-- Start of picture text -->
• Bus access logging:: Records the information about bus access. When the HP CPU0, HP CPU1, or the<br>Direct Memory Access controller (DMA) writes a specified value, the Debug Assistant module will record<br>the data type, address of this write operation, and additionally the PC value when the write is performed<br>by HP CPU0 or HP CPU1, and push such information to the HP L2MEM.<br><!-- End of picture text -->

4.1.4.14 LP Mailbox ESP32-P4 integrates an LP Mailbox module which provides an efficient inter-core communication mechanism between the LP CPU and HP CPU0/1. The LP Mailbox module comprises of sixteen 32-bit message registers that the LP CPU and HP CPU0/1 can use to store and exchange message. Inter-core communication between LP CPU and HP CPU0/1 is achieved through an interrupt mechanism implemented within the LP Mailbox module. 

##### Feature List 

_•_ HP CPU0/1 external interrupt signal 

#### 4.1.4.15 Brown-out Detector 

With the Brown-out detector, ESP32-P4 monitors the voltage levels of pins VDD_ANA and VDD_BAT. If the voltage on these pins drops below the predefined threshold (defaulting to 2.7 V), the detector triggers signals to shut down certain power-consuming blocks (e.g., flash), ensuring that the digital module has sufficient time to save and transfer important data. 

