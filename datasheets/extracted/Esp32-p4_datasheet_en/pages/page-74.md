##### Pin Assignment 

The pins for the remote control peripheral can be chosen from any GPIOs via the GPIO Matrix. 

#### 4.2.2.18 Parallel IO Controller (PARLIO) 

ESP32-P4 contains a Parallel IO controller (PARLIO) capable of transferring data between external devices and internal memory on a parallel bus through General Direct Memory Access (GDMA). 

- Feature List _•_ Various clock sources: – Including external IO clock PAD_CLK_TX/RX and internal system clock XTAL_CLK, PLL_F160M_CLK, and RC_FAST_CLK 

- – Maximum IO clock frequency of 40 MHz 

- – Integer and fractional clock frequency division 

- _•_ 1/2/4/8/16-bit configurable data bus width _•_ Full-duplex communication with 16-bit data bus width _•_ Bit reversal when data bus width is 1/2/4-bit _•_ RX unit for receiving IO parallel data, which supports: – Output clock gating 

- – RX unit input and output clock inverse 

- – Various receive modes – Configurable GDMA SUC EOF generation 

- – Configurable IO pin of external enable signal 

- _•_ TX unit for sending IO parallel data, which supports: – Output clock gating 

- – TX unit input and output clock inverse 

- – Configurable TX EOF generation 

- – Valid signal output 

- – Configurable bus idle value 

- Pin Assignment 

##### Feature List 

- Including external IO clock PAD_CLK_TX/RX and internal system clock XTAL_CLK, PLL_F160M_CLK, and RC_FAST_CLK 

- – Maximum IO clock frequency of 40 MHz 

##### Pin Assignment 

The pins for the parallel IO controller can be chosen from any GPIOs via the GPIO Matrix. 

#### 4.2.2.19 BitScrambler 

The ESP32-P4 has an extensive amount of DMA-capable peripherals. These can move data from memory to an external device, and vice versa, without any interference from the CPU. This only works if the external device needs or emits the data in question in the same format as the software expects it: if not, the CPU 

