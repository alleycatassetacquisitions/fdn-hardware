
![](../images/IP101GRI.pdf-0048-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

another device P16Reg29 to default setting, and IP101G read/write command should change “PHY address” value at the same time. 

#### **5.3 Power Management Tool** 

- IP101G provides rich power management tool to save the power consumption. They are z APS, auto power saving while Link-off 

- z 802.3az, protocol based power saving 

- z PWD, force power down z WOL+, light traffic power saving 

##### **5.3.1 Auto Power Saving Mode** 

![](../images/IP101GRI.pdf-0048-07.png)

![](../images/IP101GRI.pdf-0048-08.png)

APS mode while link is down, MDC and MDIO are kept activated. IP101G will send NLP every 256ms or (256*N)ms during APS sleeping mode, and the symbol N is an integer such as 2,3,4… random seed for power saving. 

![](../images/IP101GRI.pdf-0048-10.png)

![](../images/IP101GRI.pdf-0048-11.png)

![](../images/IP101GRI.pdf-0048-12.png)

![](../images/IP101GRI.pdf-0048-13.png)

![](../images/IP101GRI.pdf-0048-14.png)

![](../images/IP101GRI.pdf-0048-15.png)

![](../images/IP101GRI.pdf-0048-16.png)

