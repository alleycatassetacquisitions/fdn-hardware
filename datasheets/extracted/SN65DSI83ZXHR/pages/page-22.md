###### **Note** 

The SN65DSI83 device does not support the DSI virtual channel capability or reverse direction (peripheral to processor) transmissions. 

![](../images/SN65DSI83ZXHR.pdf-0022-04.png)

<!-- Start of picture text -->
DSI<br>Channel A<br><!-- End of picture text -->

![](../images/SN65DSI83ZXHR.pdf-0022-05.png)

<!-- Start of picture text -->
One Video Frame<br>t LINE t LINE t LINE t LINE t LINE t LINE t LINE<br>NOP/ NOP/ NOP/ NOP/ NOP/ NOP/ NOP/<br>... RGB ... RGB ...<br>LP LP LP LP LP LP LP<br>Vertical sync / blanking Active Lines Vertical sync / blanking<br>LP LP<br>VSS HSS HSS HSS NOP/ HSS NOP/ HSS HSS<br><!-- End of picture text -->

![](../images/SN65DSI83ZXHR.pdf-0022-06.png)

<!-- Start of picture text -->
Vertical Blanking Period LVDS Transfer Function<br>t LINE t LINE<br>DSI NOP/ DSI NOP/<br>Channel A LP Channel A LP<br>t W (HS ) t W(HS)<br>HS (1) HS (1)<br>t PD t PD<br>VS (2) VS (2)<br>DE (3) DE (3)<br>DATA 0x000 DATA 0x000<br>VSS HSS<br><!-- End of picture text -->

![](../images/SN65DSI83ZXHR.pdf-0022-07.png)

<!-- Start of picture text -->
Active Video Line LVDS Transfer Function<br>t LINE<br>ChannelDSI RGB NOP/LP ...<br>HS (1)<br>VS (2)<br>DE (3)<br>DATA 0x000 PixelStream Data 0x000 (4)<br>LEGEND<br>VSS DSI Sync Event Packet: V Sync Start<br>HSS DSI Sync Event Packet: H Sync Start<br>RGB A sequence of DSI Pixel Stream Packets<br>and Null Packets<br>NOP/LP DSI Null Packet , Blanking Packet , or a<br>transition to LP Mode<br>LP<br>HSS NOP/ HSS<br><!-- End of picture text -->

(1) The assertion of HS is delayed (t PD) by a programmable number of pixel clocks from the last bit of VSS/HSS packet received on DSI. The HS pulse width (tW(HS)) is also programmable. The illustration shows HS active low. 

(2) VS is signaled for a programmable number of lines (tLINE ) and is asserted when HS is asserted for the first line of the frame . VS is de -asserted when HS is asserted after the number of lines programmed has been reached. The illustration shows VS active low 

(3) DE is asserted when active pixel data is transmitted on LVDS , and polarity is set independent to HS/VS. The illustration shows DE active high 

- (4) After the last pixel in an active line is output to LVDS, the LVDS data is output zero 

###### **Figure 7-12. DSI Channel Transmission and Transfer Function** 

###### **7.5 Programming** 

###### **7.5.1 Local I**<sup>**2**</sup> **C Interface Overview** 

The SN65DSI83 device local I<sup>2</sup> C interface is enabled when EN is input high, access to the CSR registers is supported during ULPS. The SCL and SDA pins are used for I<sup>2</sup> C clock and I<sup>2</sup> C data respectively. The 

