## 4 Functional Description 

### 4.1 System 

This section describes the core of the chip’s operation, covering its microprocessor, DMA controllers, memory organization, system components, and security features. 

4.1.1 Microprocessor and Master 

- This subsection describes the core processing units within the chip and their capabilities. High-Performance CPU 

- ESP32-P4 has an HP 32-bit RISC-V dual-core processor with the following features: Feature List _•_ Five-stage pipeline that supports clock frequency of up to 360 MHz _•_ <u>RV32IMAFC ISA</u> (instruction set architecture) _•_ Zc extensions (Zcb, Zcmp, and Zcmt) _•_ Custom AI and DSP extension (XespV) _•_ Custom hardware loop instructions (XespLoop) _•_ Compliant with RISC-V Core Local Interrupt (CLINT) _•_ Compliant with RISC-V Core-Local Interrupt Controller (CLIC) _•_ Branch predictor BHT, BTB, and RAS _•_ Up to three hardware breakpoints/watchpoints _•_ Up to 16 PMP/PMA regions _•_ Machine and User privilege modes _•_ USB/JTAG for debugging _•_ Compliant with RISC-V debug specification v0.13 _•_ Offline trace debug that is compliant with RISC-V Trace Specification v2.0 RISC-V Trace Encoder (TRACE) 

- The RISC-V Trace Encoder in the ESP32-P4 chip provides a way to capture detailed trace information from the 

4.1.1.1 High-Performance CPU 

_•_ Offline trace debug that is compliant with RISC-V Trace Specification v2.0 4.1.1.2 RISC-V Trace Encoder (TRACE) 

The RISC-V Trace Encoder in the ESP32-P4 chip provides a way to capture detailed trace information from the High-Performance CPU’s execution, enabling deeper analysis and optimization of the system. It connects to the HP CPU’s instruction trace interface and compresses the information into smaller packets, which are then stored in internal SRAM. 

##### Feature List 

- Compatible with Efficient Trace for RISC-V v2.0 

