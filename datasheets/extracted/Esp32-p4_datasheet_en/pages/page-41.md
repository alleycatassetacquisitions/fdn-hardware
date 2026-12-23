- Channel disabling without data loss 

- Channel suspension, resume, and abortion 

- Configurable priorities among arbitration channels 

- Flow control using VDMA or peripherals 

- Programmable mapping between peripherals and channels 

#### 4.1.2.3 2D-DMA Controller (2D-DMA) 

- The 2D-DMA controller is a DMA (Direct Memory Access) dedicated to two-dimensional image processing. addition to all the features of GDMA-AXI, it includes support for macroblock reordering and color space conversion (CSC) to better meet the data transfer requirements from JPEG and PPA. Notably, the 2D-DMA facilitates memory-to-memory transfers, enabling the movement of macroblocks between different segments of memory address space while concurrently performing color space conversion. Feature List _•_ One AXI master interface _•_ Data transfer with unaligned starting addresses _•_ Memory-to-memory, peripheral-to-memory (RX), and memory-to-peripheral (TX) data transfer _•_ Three memory-to-peripheral channels, and two peripheral-to-memory channels _•_ Support for PPA and JPEG Codec _•_ Macroblock reordering _•_ Color space conversion _•_ Configurable channel priority and weight Memory Organization 

- This subsection describes the memory arrangement to explain how data is stored, accessed, and managed for efficient operation. 4-1 _Address Mapping Structure_ illustrates the address mapping structure of ESP32-P4. 

##### Feature List 

4.1.3 Memory Organization 

This subsection describes the memory arrangement to explain how data is stored, accessed, and managed for efficient operation. Figure 4-1 _Address Mapping Structure_ illustrates the address mapping structure of ESP32-P4. 

