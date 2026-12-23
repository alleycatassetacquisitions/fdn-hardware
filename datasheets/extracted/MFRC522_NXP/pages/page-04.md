## **6. Block diagram** 

The analog interface handles the modulation and demodulation of the analog signals. 

The contactless UART manages the protocol requirements for the communication protocols in cooperation with the host. The FIFO buffer ensures fast and convenient data transfer to and from the host and the contactless UART and vice versa. 

Various host interfaces are implemented to meet different customer requirements. 

![](../images/MFRC522_NXP.pdf-0004-07.png)

<!-- Start of picture text -->
REGISTER BANK<br>ANTENNA ANALOG CONTACTLESS<br>INTERFACE UART FIFO SERIAL UART<br>BUFFER<br>SPI HOST<br>I 2 C-BUS<br>001aaj627<br><!-- End of picture text -->

**Fig 1. Simplified block diagram of the MFRC522** 

