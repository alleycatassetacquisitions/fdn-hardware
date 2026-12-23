
![](../images/IP101GRI.pdf-0045-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

##### **5.1.4 Flexible Clock Source** 

While set COL/RMII pin to logic 1, 50MHz reference clock will be provided by IP101G in RMII mode. For this configuration, RMII reference clock output for IP101G is from RXCLK/50M_CLKO. Clock skew could be eliminated by adding an external buffer and placing equal trace lengths between buffer outputs and each chip. 

The flexible clock source is list as the following table. 

Table 3 Flexible Clock Source Setting 

![](../images/IP101GRI.pdf-0045-05.png)


![](../images/IP101GRI.pdf-0045-07.png)

![](../images/IP101GRI.pdf-0045-08.png)

![](../images/IP101GRI.pdf-0045-09.png)

![](../images/IP101GRI.pdf-0045-10.png)

![](../images/IP101GRI.pdf-0045-11.png)

![](../images/IP101GRI.pdf-0045-12.png)

![](../images/IP101GRI.pdf-0045-13.png)

![](../images/IP101GRI.pdf-0045-14.png)

![](../images/IP101GRI.pdf-0045-15.png)

![](../images/IP101GRI.pdf-0045-16.png)

![](../images/IP101GRI.pdf-0045-17.png)

![](../images/IP101GRI.pdf-0045-18.png)

![](../images/IP101GRI.pdf-0045-19.png)

![](../images/IP101GRI.pdf-0045-20.png)

![](../images/IP101GRI.pdf-0045-21.png)

![](../images/IP101GRI.pdf-0045-22.png)

![](../images/IP101GRI.pdf-0045-23.png)

Figure 10 IP101GR need add a buffer if RXCLK/50M_CLK push over two device 

##### **5.1.5 Auto-Negotiation and Related Information** 

IP101G supports clause 28 in the IEEE 802.3u standard. IP101G can be operated either in 10Mbps/100Mbps or half/full duplex transmission mode. IP101G also supports flow control mechanism to prevent any collision in the network. If the other end does not support Auto-Negotiation function, IP101G will link at half duplex mode and enter parallel detection. 

At beginning of auto-negotiation, IP101G will advertise its own ability by sending FLP waveform out to the other end and also listening signals from the other end. IP101G will place itself into correct connection speed depends on the received signals. If NLP signal is replied from the other end, IP101G will enter 10Mbps, while active idle pulses (unique 100Mbps pattern) IP101G will go to 100Mbps mode instead.

## Structured tables

- [Table 3Flexible Clock Source Setting](../tables/page-45-table-3flexible-clock-source-setting.yaml)
