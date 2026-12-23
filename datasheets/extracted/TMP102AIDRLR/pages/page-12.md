
![](../images/TMP102AIDRLR.pdf-0012-02.png)

<!-- Start of picture text -->
1 9 1 9<br>SCL �<br>SDA 1 0 0 1 0 A1 (1) A0 (1) R/W 0 0 0 0 0 0 P1 P0 �<br>Start�By ACK�By ACK�By<br>Master Device Device<br>Frame�1�Two-Wire�Slave�Address�Byte Frame�2�Pointer�Register�Byte<br>1 9 1 9<br>SCL<br>(Continued)<br>SDA<br>D7 D6 D5 D4 D3 D2 D1 D0 D7 D6 D5 D4 D3 D2 D1 D0<br>(Continued)<br>ACK�By ACK�By Stop�By<br>Device Device Master<br>Frame�3�Data�Byte�1 Frame�4�Data�Byte�2<br>NOTE:�(1)�The�value�of�A0�and�A1�are�determined�by�the�ADD0�pin.<br><!-- End of picture text -->

**Figure 8. Two-Wire Timing Diagram for Write Word Format** 

![](../images/TMP102AIDRLR.pdf-0012-04.png)

<!-- Start of picture text -->
1 9 1 9<br>SCL �<br>SDA 1 0 0 1 0 A1(1) A0(1) R/W 0 0 0 0 0 0 P1 P0<br>Start�By ACK�By ACK�By Stop�By<br>Master Device Device Master<br>Frame�1�Two-Wire�Slave�Address�Byte Frame�2�Pointer�Register�Byte<br>1 9 1 9<br>(Continued)SCL �<br>SDA 1 0 0 1 0 A1(1) A0(1) R/W D7 D6 D5 D4 D3 D2 D1 D0 �<br>(Continued)<br>Start�By ACK�By From ACK�By<br>Master Device Device Master(2)<br>Frame�3�Two-Wire�Slave�Address�Byte Frame�4�Data�Byte�1�Read�Register<br>1 9<br>SCL<br>(Continued)<br>SDA<br>D7 D6 D5 D4 D3 D2 D1 D0<br>(Continued)<br>From ACK�By Stop�By<br>Device Master(3) Master<br>Frame�5�Data�Byte�2�Read�Register<br>NOTE: (1)�The�value�of�A0�and�A1�are�determined�by�the�ADD0�pin.<br>(2)�Master�should�leave�SDA�high�to�terminate�a�single-byte�read�operation.<br><!-- End of picture text -->

- (3)�Master�should�leave�SDA�high�to�terminate�a�two-byte�read�operation. 

**Figure 9. Two-Wire Timing Diagram for Read Word Format** 

