##### **7 Detailed Description** 

###### **7.1 Overview** 

The SN65DSI83 DSI to FlatLink bridge device features a single-channel MIPI<sup>®</sup> D-PHY receiver front-end configuration with four lanes per channel operating at 1 Gbps per lane; a maximum input bandwidth of 4 Gbps. The bridge decodes MIPI DSI 18 bpp RGB666 and 24 bpp RGB888 packets and converts the formatted video data stream to a FlatLink compatible LVDS output operating at pixel clocks operating from 25 MHz to 154 MHz, offering a Single-Link LVDS with four data lanes per link. 

###### **7.2 Functional Block Diagram** 

![](../images/SN65DSI83ZXHR.pdf-0013-06.png)

<!-- Start of picture text -->
AVCC A_Y0P<br>ERR<br>AGND A_Y0N<br>VCC ULPS A_Y1P<br>ERR<br>GND LANE A_Y1N<br>LPRX 8 MERGE A_Y2P<br>DA0P 18<br>A_Y2N<br>HSRX LVDS<br>DA0N SERIALIZER A_CLKP<br>DATA LANE 0 EOT 18 A_CLKN<br>DA1P DATA LANE 1 8 SOT DSI PACKET A_Y3P<br>DA1N (Circuit same as DATA LANE 0) 32 PROCESSORS A_Y3N<br>DA2P DATA LANE 2 8<br>DA2N (Circuit same as DATA LANE 0) DE<br>VS<br>DA3P DATA LANE 3 8 HS<br>DA3N (Circuit same as DATA LANE 0)<br>CHANNEL<br>FORMATTER<br>ULPS PARTIAL<br>ULPS<br>LPRXLPRX LVDSPLL<br>DACP PLL<br>Lock<br>DACN HSRXHSRX CLOCK CIRCUITS<br>CLK LANE PIXEL CLOCK<br>PLL Lock<br>Logic Clocks SCL<br>CSR<br>2 SDA<br>HS Clock LOCAL I2C<br>Sourced<br>M /N Pixel CSR READ IRQ<br>Clock PLL CSR WRITE<br>ADDR<br>Clock Dividers<br>REFCLK<br>Reset EN<br>RSVD1<br>SN65DSI83<br>RSVD2<br><!-- End of picture text -->

