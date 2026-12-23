## **15. Application information** 

A typical application diagram using a complementary antenna connection to the MFRC522 is shown in <u>Figure 27.</u> 

The antenna tuning and RF part matching is described in the application note Ref. 1 and <u>Ref. 2.</u> 

![](../images/MFRC522_NXP.pdf-0081-06.png)

<!-- Start of picture text -->
supply<br>DVDD AVDD TVDD<br>3 15 12<br>CRx<br>PVDD RX<br>2 17<br>R1 Cvmid<br>PVSS VMID<br>5 16 R2<br>NRSTPD TX1 L0 C1 Ra<br>6 11 antenna<br>host<br>interface MFRC522 C0 C2<br>MICRO- TVSS<br>10, 14 Lant<br>PROCESSOR<br>C0 C2<br>IRQ TX2 L0 C1 Ra<br>23 13<br>AVSS DVSS<br>18 4<br>21 22<br>OSCIN OSCOUT<br>27.12 MHz<br>001aaj636<br>Fig 27. Typical application diagram<br><!-- End of picture text -->

