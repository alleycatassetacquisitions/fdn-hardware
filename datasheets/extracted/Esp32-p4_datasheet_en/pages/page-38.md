- Delta address mode and full address mode 

- A filter unit 

- Notifying an instruction address via debug trigger or filter unit 

- Support for the following sideband signals to control trace data flow: 

   - Debugging trigger to start or end encoder 

– When the hart is halted, the encoder can report the last packet and then stop 

- When the hart is reset, the encoder can report the last packet and then stop 

- – Stalling the hart when FIFO is almost full 

- _•_ Arbitrary address range of the trace memory size _•_ Configurable synchronization modes: – Synchronization counter counts by packet 

- – Synchronization counter counts by cycle 

- – Synchronization counter can be disabled 

- _•_ Trace lost status to indicate packet loss _•_ Automatic restart after packet loss _•_ Memory writing in the loop or non-loop mode _•_ Two interrupts: – Triggered when the packet size exceeds the configured memory space 

- – Triggered when a packet is lost 

- _•_ FIFO (128 × 8 bits) to buffer packets _•_ AHB burst transmission with configurable burst length Processor Instruction Extensions 

- The ESP32-P4 HP 32-bit RISC-V dual-core processor supports standard RV32IMAFCZc extensions, and it also contains a custom extended instruction set Xhwlp which reduces the number of instructions in the loop body to improve performance, and a custom AI and DSP extension Xai to improve operation efficiency of specific AI and DSP algorithms. Feature List _•_ 

4.1.1.3 Processor Instruction Extensions 

The ESP32-P4 HP 32-bit RISC-V dual-core processor supports standard RV32IMAFCZc extensions, and it also contains a custom extended instruction set Xhwlp which reduces the number of instructions in the loop body to improve performance, and a custom AI and DSP extension Xai to improve operation efficiency of specific AI and DSP algorithms. 

Feature List 

- Eight new 128-bit general-purpose registers 

- 128-bit vector operations, including complex multiplication, addition, subtraction, multiplication, shifting, and comparison 

- Combined data handling instructions and load/store operation instructions 

- Aligned and unaligned 128-bit vector data load/store 

- Configurable rounding and saturation modes 

