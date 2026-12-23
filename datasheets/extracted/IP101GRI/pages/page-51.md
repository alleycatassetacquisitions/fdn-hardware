
![](../images/IP101GRI.pdf-0051-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

IP101G can sleep or wake up automatically in WOL+ master mode. There is an example as the following figure. Setting to wake up by any packets or the link status changed, and use an active-high INTR (interrupt) to notify the MAC when sense any WOL+ events. 

![](../images/IP101GRI.pdf-0051-02.png)

![](../images/IP101GRI.pdf-0051-03.png)

![](../images/IP101GRI.pdf-0051-04.png)

![](../images/IP101GRI.pdf-0051-05.png)

<!-- Start of picture text -->
Power on<br>Enable INTR pin<br>(Write)P16R17[15]=1<br>Disable Mask<br>(Write)P16R17[11:8]=4'b0000<br>SEL_INTR32<br>(Write)P16R29[2]=1<br>Select Master mode & Active High INTR<br>(Write)P4R16[14:13]=2'b11<br>Wake up by receiving any packets<br>(Write)P4R16[11:10]=2'b01<br>Stay the idle state how long to be treat as a WOL+ event<br>(Write)P4R16[7:6]=2'b11<br>WOL+ Enable<br>(Write)P4R16[15]=1<br>1<br>Normal mode<br>2<br>No<br>INTR goes high<br>Yes<br>WOL+ status<br>(Read)P17R17[2:0]<br><!-- End of picture text -->

![](../images/IP101GRI.pdf-0051-06.png)

<!-- Start of picture text -->
Case: 0X0 Case: 1XX Case: 0X1<br>1 Sleep Wake up<br>2 Wait 5sec for<br>PHY linkup<br>1<br><!-- End of picture text -->

![](../images/IP101GRI.pdf-0051-07.png)

![](../images/IP101GRI.pdf-0051-08.png)

Figure 14 Sleep or wake up automatically programming guide 

