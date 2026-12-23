##### **8.1.4.7 Register read access** 

To read out data from a specific register address in the MFRC522, the host controller must use the following procedure: 

- Firstly, a write access to the specific register address must be performed as indicated in the frame that follows 

- The first byte of a frame indicates the device address according to the I<sup>2</sup> C-bus rules 

- The second byte indicates the register address. No data bytes are added 

- The Read/Write bit is 0 

After the write access, read access can start. The host sends the device address of the MFRC522. In response, the MFRC522 sends the content of the read access register. In one frame all data bytes can be read from the same register address. This enables fast FIFO buffer access or register polling. 

The Read/Write (R/W) bit is set to logic 1. 

![](../images/MFRC522_NXP.pdf-0020-11.png)

<!-- Start of picture text -->
write cycle<br>I 2 C-BUS 0<br>S SLAVE ADDRESS (W) A 0 0 JOINER REGISTER A [0:n] DATA A<br>[A7:A0] ADDRESS [A5:A0] [7:0]<br>P<br>read cycle<br>I 2 C-BUS 0<br>S SLAVE ADDRESS (W) A 0 0 JOINER REGISTER A P<br>[A7:A0] ADDRESS [A5:A0]<br>optional, if the previous access was on the same register address<br>[0:n]<br>I 2 C-BUS<br>S SLAVE ADDRESS 1 A [0:n] DATA A<br>[A7:A0] (R) [7:0]<br>DATA<br>A P<br>[7:0]<br>sent by master<br>S start condition A not acknowledge<br>P stop condition W write cycle<br>sent by slave A acknowledge R read cycle<br>001aak592<br>Fig 17. Register read and write access<br><!-- End of picture text -->

All information provided in this document is subject to legal disclaimers. 

© NXP Semiconductors N.V. 2016. All rights reserved. 

