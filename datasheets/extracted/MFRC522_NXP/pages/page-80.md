##### **Standard performance MIFARE and NTAG frontend** 

![](../images/MFRC522_NXP.pdf-0080-03.png)

<!-- Start of picture text -->
tSCKL tSCKH tSCKL<br>SCK<br>tSLDX<br>tDXSH tSHDX tDXSH<br>MOSI MSB LSB<br>MISO MSB LSB<br>tSLNH<br>NSS<br>001aaj634<br><!-- End of picture text -->

**Remark:** The signal NSS must be LOW to be able to send several bytes in one data stream. To send more than one data stream NSS must be set HIGH between the data streams. 

**Fig 25. Timing diagram for SPI** 

![](../images/MFRC522_NXP.pdf-0080-06.png)

<!-- Start of picture text -->
SDA<br>tf tSU;DAT tSP tr<br>tLOW tf tHD;STA tBUF<br>SCL<br>tr tHIGH tSU;STO<br>tHD;STA tSU;STA<br>S tHD;DAT Sr P S<br>001aaj635<br><!-- End of picture text -->

**Fig 26. Timing for Fast and Standard mode devices on the I**<sup>**2**</sup> **C-bus** 

