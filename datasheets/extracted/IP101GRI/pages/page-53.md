
![](../images/IP101GRI.pdf-0053-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

#### **5.4 LED Mode Configuration** 

IP101G provides 2 LED operation modes, 

**LED Mode 1** (default): 

Table 7 LED Mode 1 Function 


**LED Mode 2** (could be set by pulling up pin CRS/LEDMOD with a 4.7K resistor): 

Table 8 LED Mode 2 Function 


#### **5.5 LED Blink Timing** 

![](../images/IP101GRI.pdf-0053-10.png)

Table 9 LED Blink Timing 


#### **5.6 Repeater Mode** 

To enter Repeater mode, one can set 1 to bit 2 of Register 16 will allow IP101G to enter Repeater mode. If IP101G is used in repeater, CRS will be high if IP101G is in a process of receiving packets. While IP101G is used in a network interface card, CRS will be generated in both transmitting and receiving packets. 

#### **5.7 Interrupt** 

IP101G provides 4 kinds of interrupt function: speed change, duplex change, link change and arbiter state change. Interrupt masks could be selected by Reg 17, and an active low interrupt will be sent from INTR or INTR_32 pin when event occurs. 

#### **5.8 Miscellaneous** 

ISET pin should be connected to GND via a 6.19K ohm resistor with 1% accuracy to ensure a correct driving current for transmit DAC.

## Structured tables

- [LED Mode 1 (default): Table 7LED Mode 1 Function](../tables/page-53-led-mode-1-default-table-7led-mode-1-function.yaml)
- [LED Mode 2 (could be set by pulling up pin CRS/LEDMOD with a 4.7K resistor): Table 8LED Mode 2 Function](../tables/page-53-led-mode-2-could-be-set-by-pulling-up-pin-crs-ledmod-with-a-4-7k-resistor-table.yaml)
- [5.5 LED Blink Timing Table 9LED Blink Timing](../tables/page-53-5-5-led-blink-timing-table-9led-blink-timing.yaml)
