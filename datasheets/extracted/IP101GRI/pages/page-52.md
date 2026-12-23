
![](../images/IP101GRI.pdf-0052-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

IP101G can sleep or wake up by MAC manual set in WOL+ slave mode. There is an example as the following figure. Setting to wake up by magic packets or the link status changed, and use an active-low INTR (interrupt) to notify the MAC when sense any WOL+ events. 

![](../images/IP101GRI.pdf-0052-02.png)

![](../images/IP101GRI.pdf-0052-03.png)

![](../images/IP101GRI.pdf-0052-04.png)

![](../images/IP101GRI.pdf-0052-05.png)

<!-- Start of picture text -->
Power on<br>Enable INTR pin<br>(Write)P16R17[15]=1<br>Disable Mask<br>(Write)P16R17[11:8]=4'b0000<br>SEL_INTR32<br>(Write)P16R29[2]=1<br>Select Slave mode & Active Low INTR<br>(Write)P4R16[14:13]=2'b00<br>Wake up by receiving magic packets<br>(Write)P4R16[11:10]=2'b10<br>Magic packet MAC_ADDR<br>(Write)P5R16[15:0]=0x1122<br>(Write)P5R16[15:0]=0x3344<br>(Write)P5R16[15:0]=0x5566<br>WOL+ Enable<br>(Write)P4R16[15]=1<br>1<br>Normal mode<br>2<br>No<br>INTR goes low<br>Yes<br>WOL+ status<br>(Read)P17R17[2:0]<br>Case: others Case: 0X1 Case: 101 Case: 010<br>1 (Write) P4R16[5]=1 (Write) P4R16[5]=1<br>Wake up Sleep<br>Wait 5sec for 2<br>PHY linkup<br>1<br><!-- End of picture text -->

![](../images/IP101GRI.pdf-0052-06.png)

![](../images/IP101GRI.pdf-0052-07.png)

Figure 15 MAC control sleep or wake up programming guide 

