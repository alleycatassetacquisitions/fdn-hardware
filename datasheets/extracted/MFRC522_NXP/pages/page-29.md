#### **8.2.5 CRC coprocessor** 

The following CRC coprocessor parameters can be configured: 

- The CRC preset value can be either 0000h, 6363h, A671h or FFFFh depending on the ModeReg register’s CRCPreset[1:0] bits setting 

- The CRC polynomial for the 16-bit CRC is fixed to x<sup>16</sup> + x<sup>12</sup> + x<sup>5</sup> + 1 

- The CRCResultReg register indicates the result of the CRC calculation. This register is split into two 8-bit registers representing the higher and lower bytes. 

- The ModeReg register’s MSBFirst bit indicates that data will be loaded with the MSB first. 

**Table 17. CRC coprocessor parameters** 


### **8.3 FIFO buffer** 

An 8  64 bit FIFO buffer is used in the MFRC522. It buffers the input and output data stream between the host and the MFRC522’s internal state machine. This makes it possible to manage data streams up to 64 bytes long without the need to take timing constraints into account. 

#### **8.3.1 Accessing the FIFO buffer** 

The FIFO buffer input and output data bus is connected to the FIFODataReg register. Writing to this register stores one byte in the FIFO buffer and increments the internal FIFO buffer write pointer. Reading from this register shows the FIFO buffer contents stored in the FIFO buffer read pointer and decrements the FIFO buffer read pointer. The distance between the write and read pointer can be obtained by reading the FIFOLevelReg register. 

When the microcontroller starts a command, the MFRC522 can, while the command is in progress, access the FIFO buffer according to that command. Only one FIFO buffer has been implemented which can be used for input and output. The microcontroller must ensure that there are not any unintentional FIFO buffer accesses. 

#### **8.3.2 Controlling the FIFO buffer** 

The FIFO buffer pointers can be reset by setting FIFOLevelReg register’s FlushBuffer bit to logic 1. Consequently, the FIFOLevel[6:0] bits are all set to logic 0 and the ErrorReg register’s BufferOvfl bit is cleared. The bytes stored in the FIFO buffer are no longer accessible allowing the FIFO buffer to be filled with another 64 bytes. 

#### **8.3.3 FIFO buffer status information** 

The host can get the following FIFO buffer status information: 

- Number of bytes stored in the FIFO buffer: FIFOLevelReg register’s FIFOLevel[6:0] 

- FIFO buffer almost full warning: Status1Reg register’s HiAlert bit 

© NXP Semiconductors N.V. 2016. All rights reserved.

## Structured tables

- [first. Table 17.CRC coprocessor parameters](../tables/page-29-first-table-17-crc-coprocessor-parameters.yaml)
