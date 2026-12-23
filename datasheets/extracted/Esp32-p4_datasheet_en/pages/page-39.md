#### 4.1.1.4 Low-Power CPU 

ESP32-P4 integrates an LP 32-bit RISC-V single-core processor. This LP CPU is designed as a simplified, low-power replacement of HP CPU in sleep modes. It can be also used to supplement the functions of the HP CPU in normal working mode. The LP CPU and LP memory remain powered on in Deep-sleep mode. Hence, the developer can store a program for the LP CPU in the LP memory to access LP IO, LP peripherals, and real-time timers in Deep-sleep mode. 

##### Feature List 

- Two-stage pipeline that supports a clock frequency of up to 40 MHz 

- _•_ <u>RV32IMAC ISA</u> (instruction set architecture) _•_ 18 vector interrupts _•_ Debug module compliant with RISC-V External Debug Support Version 0.13 with external debugger support over an industry-standard JTAG/USB port 

- _•_ Hardware trigger compliant with RISC-V External Debug Support Version 0.13 with up to 2 breakpoints/watchpoints 

- _•_ Core performance metric events _•_ Wake-up interrupt for HP CPU _•_ Access to HP memory and LP memory _•_ Access to the entire peripheral address space System DMA 

- This subsection describes the system DMA. 4.1.2.1 GDMA Controller (GDMA-AHB, GDMA-AXI) General Direct Memory Access (GDMA) is a feature that allows peripheral-to-memory, memory-to-peripheral, and memory-to-memory data transfer at high speed. The CPU is not involved in the GDMA transfer and therefore is more efficient with less workload. ESP32-P4 has two types of general-purpose DMA controllers, namely GDMA-AHB and GDMA-AXI, to directly access the AHB bus or the AXI bus respectively. Feature List _•_ Architecture: 

4.1.2 System DMA 

![](../images/Esp32-p4_datasheet_en.pdf-0039-06.png)

<!-- Start of picture text -->
This subsection describes the system DMA.<br><!-- End of picture text -->

4.1.2.1 GDMA Controller (GDMA-AHB, GDMA-AXI) General Direct Memory Access (GDMA) is a feature that allows peripheral-to-memory, memory-to-peripheral, and memory-to-memory data transfer at high speed. The CPU is not involved in the GDMA transfer and therefore is more efficient with less workload. ESP32-P4 has two types of general-purpose DMA controllers, namely GDMA-AHB and GDMA-AXI, to directly access the AHB bus or the AXI bus respectively. 

Feature List 

– GDMA-AHB: AHB bus architecture 

   - GDMA-AXI: AXI bus architecture, which gives the possibility to complete up to eight transactions out of order and up to eight outstanding transactions 

- Programmable length of data to be transferred in bytes 

- Access via any address and size 

