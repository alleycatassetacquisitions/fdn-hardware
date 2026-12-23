- Alignment: 

   - GDMA-AHB: 

      - Descriptor address: 1-word aligned 

      - Data address and length (only internal memory is accessible): no requirements 

   - GDMA-AXI: 

* Descriptor address: 2-word aligned 

- Data address and length: · Internal memory and non-encrypted external memory address space: no requirements · Encrypted external memory address space: 16-byte aligned 

- _•_ Linked list of descriptors _•_ INCR burst transfer when accessing memory _•_ Three transmit channels and three receive channels for each controller _•_ Software-configurable selection of peripheral requesting its service _•_ Configurable channel priority and weight arbitration _•_ Support for memory transfer _•_ CRC calculation of data 

- 4.1.2.2 VDMA Controller (VDMA) DMA (Direct Memory Access) enables direct access to system memory or peripherals without CPU involvement. The VDMA controller on ESP32-P4 is a general-purpose DMA that performs high-speed data transfer from memory to memory, from memory to peripheral, and from peripheral to memory. The VDMA complies with the AXI3 protocol and includes two AXI master interfaces. This design allows users to select between the two interfaces for data transfer dynamically. Feature List _•_ Four channels for unidirectional data transfer from source to destination _•_ Two AXI master interfaces _•_ Handshake with MIPI DSI (Display Serial Interface) and ISP (Image Signal Processor) _•_ Memory-to-memory, ISP-to-memory, and MIPI DSI-to-memory transfer types _•_ Multiple levels of DMA transfer hierarchy 

#### 4.1.2.2 VDMA Controller (VDMA) 

DMA (Direct Memory Access) enables direct access to system memory or peripherals without CPU involvement. The VDMA controller on ESP32-P4 is a general-purpose DMA that performs high-speed data transfer from memory to memory, from memory to peripheral, and from peripheral to memory. The VDMA complies with the AXI3 protocol and includes two AXI master interfaces. This design allows users to select between the two interfaces for data transfer dynamically. 

Feature List _•_ Four channels for unidirectional data transfer from source to destination 

_•_ Configurable transfer type, transfer length, and transfer size for each channel 

- Single-block transfer 

- Multi-block transfer based on contiguous address, automatic reloading register configuration, shadow registers, and linked lists 

- Independent configuration of multi-block transfer type for source transfer and destination transfer 

