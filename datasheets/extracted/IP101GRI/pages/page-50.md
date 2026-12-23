
![](../images/IP101GRI.pdf-0050-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

In slave mode, a WOL+ interrupt will take place if no any frame for a period time and the WOL+ function only be asserted by CPU through SMI interface to write WOL+ control register (Page4 Reg16[5]). 

Table 6 WOL+ operation mode 


- Once IP101G enters to power-saving mode (speed down to 10Mbps when sleep), it shall wake up if a) Disable WOL+ function (Page4 Reg16.15); 

   - b) Sense magic packet; 

   - c) Sense link change; 

   - d) Sense any packet; 

The packet format of Magic packet is showing as follows, source address=0x112233445566 for example, repeat this source address 16 times at least. 

###### **Received Packet** 

![](../images/IP101GRI.pdf-0050-10.png)

![](../images/IP101GRI.pdf-0050-11.png)

![](../images/IP101GRI.pdf-0050-12.png)

![](../images/IP101GRI.pdf-0050-13.png)

<!-- Start of picture text -->
0xFFFFFFFFFFFF<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br>0x112233445566<br><!-- End of picture text -->

Figure 13 Magic Packet Format

## Structured tables

- [Table 6WOL+ operation mode](../tables/page-50-table-6wol-operation-mode.yaml)
