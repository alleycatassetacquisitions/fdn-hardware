##### External Flash and RAM 

ESP32-P4 supports SPI, Dual SPI, Quad SPI, QPI interfaces that allow connection to external flash; supports OPI and HPI interfaces that allow connection to external RAM. 

The external flash and RAM can be mapped into the CPU instruction memory space and read-only data memory space. The external RAM can also be mapped into the CPU data memory space. ESP32-P4 supports up to 64 MB of external flash and 64 MB of external RAM, and hardware encryption/decryption based on XTS-AES to protect users’ programs and data in flash and external RAM. 

- Through high-speed caches, ESP32-P4 can support at a time up to: _•_ External flash or RAM mapped into 64 MB instruction space as individual blocks of 64 KB _•_ External RAM mapped into 64 MB data space as individual blocks of 64 KB. 8-bit, 16-bit, 32-bit, and 128-bit reads and writes are supported. External flash can also be mapped into 64 MB data space as individual blocks of 64 KB, supporting 8-bit, 16-bit, 32-bit, and 128-bit reads. 

- Note: After ESP32-P4 is initialized, firmware can customize the mapping of external RAM or flash into the CPU address space. 

- 4.1.3.2 eFuse Controller ESP32-P4 contains a 4096-bit eFuse memory to store parameters and user data. The parameters include control parameters for some hardware modules, system data parameters and keys used for the encryption/decryption module. Once an eFuse bit is programmed to 1, it can never be reverted to 0. Feature List _•_ 4096-bit one-time programmable memory (including up to 1792 bits reserved for custom use) _•_ Configurable write protection _•_ Configurable read protection _•_ Various hardware encoding schemes against data corruption 

- 4.1.3.3 Cache ESP32-P4 employs the two-level cache structure. Feature List _•_ 

Through high-speed caches, ESP32-P4 can support at a time up to: 

#### 4.1.3.2 eFuse Controller 

![](../images/Esp32-p4_datasheet_en.pdf-0043-07.png)

<!-- Start of picture text -->
ESP32-P4 contains a 4096-bit eFuse memory to store parameters and user data. The parameters include<br>control parameters for some hardware modules, system data parameters and keys used for the<br>encryption/decryption module. Once an eFuse bit is programmed to 1, it can never be reverted to 0.<br><!-- End of picture text -->

##### Feature List 

_•_ Various hardware encoding schemes against data corruption 4.1.3.3 Cache ESP32-P4 employs the two-level cache structure. Feature List 

- 16 KB of L1 instruction cache, 64 B of block size, four-way set associative 

- 64 KB of L1 data cache, 64 B of block size, two-way set associative, supporting two writing strategies write-through and write-back 

- 128 KB/256 KB/512 KB of L2 cache, 64 B/128 B of block size, eight-way set associative 

- Cacheable and non-cacheable access 

- Pre-load function 

