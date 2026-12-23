##### **8.1.4.5 7-Bit addressing** 

During the I<sup>2</sup> C-bus address procedure, the first byte after the START condition is used to determine which slave will be selected by the master. 

Several address numbers are reserved. During device configuration, the designer must ensure that collisions with these reserved addresses cannot occur. Check the _I_<sup>_2_</sup> _C-bus specification_ for a complete list of reserved addresses. 

The I<sup>2</sup> C-bus address specification is dependent on the definition of pin EA. Immediately after releasing pin NRSTPD or after a power-on reset, the device defines the I<sup>2</sup> C-bus address according to pin EA. 

If pin EA is set LOW, the upper 4 bits of the device bus address are reserved by NXP Semiconductors and set to 0101b for all MFRC522 devices. The remaining 3 bits (ADR_0, ADR_1, ADR_2) of the slave address can be freely configured by the customer to prevent collisions with other I<sup>2</sup> C-bus devices. 

If pin EA is set HIGH, ADR_0 to ADR_5 can be completely specified at the external pins according to <u>Table 5 on page 9. ADR_6 is always set to logic 0.</u> 

In both modes, the external address coding is latched immediately after releasing the reset condition. Further changes at the used pins are not taken into consideration. Depending on the external wiring, the I<sup>2</sup> C-bus address pins can be used for test signal outputs. 

![](../images/MFRC522_NXP.pdf-0019-10.png)

<!-- Start of picture text -->
MSB LSB<br>bit 6 bit 5 bit 4 bit 3 bit 2 bit 1 bit 0 R/W<br>slave address 001aak591<br><!-- End of picture text -->

![](../images/MFRC522_NXP.pdf-0019-11.png)

<!-- Start of picture text -->
Fig 16. First byte following the START procedure<br><!-- End of picture text -->

##### **8.1.4.6 Register write access** 

To write data from the host controller using the I<sup>2</sup> C-bus to a specific register in the MFRC522 the following frame format must be used. 

- The first byte of a frame indicates the device address according to the I<sup>2</sup> C-bus rules. 

- The second byte indicates the register address followed by up to n-data bytes. 

In one frame all data bytes are written to the same register address. This enables fast FIFO buffer access. The Read/Write (R/W) bit is set to logic 0. 

