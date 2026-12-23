##### **Standard performance MIFARE and NTAG frontend** 

![](../images/MFRC522_NXP.pdf-0022-03.png)

<!-- Start of picture text -->
8-bit master code 0000 1xxx A t1<br>S tH<br>SDA high<br>SCL high 1 2 to 5 6 7 8 9<br>F/S mode<br>Sr 7-bit SLA R/W A n + (8-bit data       +      A/A) Sr P<br>SDA high<br>SCL high 1 2 to 5 6 7 8 9 1 2 to 5 6 7 8 9<br>If P then<br>HS mode F/S mode<br>If Sr (dotted lines)<br>then HS mode<br>tH<br>tFS<br>= Master current source pull-up<br>msc618<br>= Resistor pull-up<br><!-- End of picture text -->

**Fig 19. I**<sup>**2**</sup> **C-bus HS mode protocol frame** 

